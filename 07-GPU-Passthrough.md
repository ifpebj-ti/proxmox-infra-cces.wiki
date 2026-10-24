# 7. GPU Passthrough (2x NVIDIA RTX 4060)

## 6.1. Visão geral

O GPU passthrough permite que uma GPU física seja atribuída diretamente a uma VM, com performance nativa. Isso é essencial para workloads de pesquisa com machine learning, deep learning, renderização e computação científica com CUDA.

### Hardware de GPU do servidor:

| GPU | Modelo | PCI Address | Slot físico | Grupo IOMMU |
|---|---|---|---|---|
| **GPU 1** | NVIDIA RTX 4060 (ZOTAC) | `01:00.0` (VGA) + `01:00.1` (Audio) | PCIe x16 Slot 1 (direto do CPU) | 12 + 13 |
| **GPU 2** | NVIDIA RTX 4060 (ZOTAC) | `09:00.0` (VGA) + `09:00.1` (Audio) | PCIe x16 Slot 2 (via chipset X670E) | 29 + 30 |

### Vídeo do host:

O host Proxmox utiliza a **iGPU AMD Raphael** (`11:00.0`, Grupo IOMMU 36) para vídeo básico de console. As duas RTX 4060 ficam **exclusivamente** para passthrough a VMs.

### Regra de exclusividade de GPU:

> ⚠️ **IMPORTANTE:** Uma GPU física só pode ser usada por **uma única VM de cada vez**. Não é possível ligar duas VMs que tenham a mesma GPU mapeada simultaneamente. A segunda VM **falhará ao iniciar** enquanto a primeira estiver ligada.
>
> **Exemplo prático com as 2 GPUs do servidor:**
>
> | VM Ana (gpu-rtx4060-01) | VM Carlos (gpu-rtx4060-01) | Resultado |
> |---|---|---|
> | ✅ Ligada | ❌ Tenta ligar | ❌ **Falha** — mesma GPU |
>
> | VM Ana (gpu-rtx4060-01) | VM Carlos (gpu-rtx4060-02) | Resultado |
> |---|---|---|
> | ✅ Ligada | ✅ Ligada | ✅ **Funciona** — GPUs diferentes |
>
> **Resumo:** Com 2 GPUs físicas, no máximo **2 VMs com GPU** podem rodar ao mesmo tempo, cada uma usando uma GPU diferente. Para que uma GPU fique disponível para outra VM, a VM que a está usando deve ser **desligada** primeiro.

## 6.2. Passo 1 — Habilitar IOMMU no kernel

Como o Proxmox foi instalado com ZFS, utiliza **systemd-boot** (não GRUB). A configuração é feita em `/etc/kernel/cmdline`.

### Editar parâmetros do kernel:

```bash
nano /etc/kernel/cmdline
```

Conteúdo final (tudo em **uma linha só**):

```
root=ZFS=rpool/ROOT/pve-1 boot=zfs amd_iommu=on iommu=pt pcie_acs_override=downstream,multifunction
```

| Parâmetro | Função |
|---|---|
| `amd_iommu=on` | Ativa o IOMMU do processador AMD |
| `iommu=pt` | Modo passthrough — melhor performance para dispositivos que não usam VFIO |
| `pcie_acs_override=downstream,multifunction` | Separa dispositivos em grupos IOMMU individuais (necessário para a GPU 2 — ver seção 6.3) |

### Aplicar e reiniciar:

```bash
proxmox-boot-tool refresh
reboot
```

> ⚠️ **NÃO use `update-grub`!** No Proxmox com ZFS, o bootloader é systemd-boot.

### Verificar se IOMMU está ativo após reiniciar:

```bash
dmesg | grep -i -e DMAR -e IOMMU
```

Saída esperada:
```
AMD-Vi: IOMMU performance counters supported
iommu: Default domain type: Passthrough (set via kernel command line)
```

## 6.3. Nota sobre ACS Override

A **GPU 2** (`09:00.0`) está conectada via chipset X670E, e originalmente compartilhava o **Grupo IOMMU 17** com a placa de rede Ethernet, controladores USB e SATA. Sem o ACS override, fazer passthrough dessa GPU levaria junto esses dispositivos críticos do host.

O parâmetro `pcie_acs_override=downstream,multifunction` força o kernel a separar todos os dispositivos em grupos IOMMU individuais, resolvendo o problema.

**Antes do ACS override:**
```
Grupo IOMMU 17: GPU 2 + Ethernet + USB + SATA + bridges (impossível fazer passthrough)
```

**Depois do ACS override:**
```
Grupo IOMMU 29: GPU 2 VGA (09:00.0) — isolada ✅
Grupo IOMMU 30: GPU 2 Audio (09:00.1) — isolada ✅
Grupo IOMMU 31: Ethernet (0a:00.0) — isolada ✅
Grupo IOMMU 32: USB (0d:00.0) — isolado ✅
Grupo IOMMU 33: SATA (0e:00.0) — isolado ✅
```

> **Sobre segurança:** O ACS override reduz levemente o isolamento entre dispositivos PCIe. Em ambientes de pesquisa controlados, isso é perfeitamente aceitável. Não é recomendado em ambientes de produção com múltiplos tenants não confiáveis.

## 6.4. Passo 2 — Carregar módulos VFIO no boot

```bash
nano /etc/modules
```

Adicionar ao final:

```
vfio
vfio_iommu_type1
vfio_pci
```

> **Nota:** `vfio_virqfd` não é mais necessário em kernels 6.x+ — já está integrado ao módulo `vfio`.

## 6.5. Passo 3 — Configurar VFIO para capturar as GPUs

As duas GPUs são o mesmo modelo e compartilham os mesmos IDs de dispositivo:
- GPU (VGA): `10de:2882`
- Áudio HDMI: `10de:22be`

```bash
nano /etc/modprobe.d/vfio.conf
```

Conteúdo:

```
options vfio-pci ids=10de:2882,10de:22be
softdep nvidia pre: vfio-pci
softdep nvidia-drm pre: vfio-pci
softdep nouveau pre: vfio-pci
```

| Linha | Função |
|---|---|
| `options vfio-pci ids=...` | Diz ao VFIO para capturar os dispositivos com esses IDs PCI |
| `softdep ... pre: vfio-pci` | Garante que o VFIO carrega **antes** de qualquer driver NVIDIA/nouveau |

## 6.6. Passo 4 — Blacklist dos drivers NVIDIA no host

O host não deve tentar usar as GPUs NVIDIA — ele usa a iGPU AMD Raphael para vídeo.

```bash
nano /etc/modprobe.d/blacklist-nvidia.conf
```

Conteúdo:

```
blacklist nouveau
blacklist nvidia
blacklist nvidia-drm
blacklist nvidia-modeset
blacklist nvidia-uvm
```

## 6.7. Passo 5 — Atualizar initramfs e reiniciar

```bash
update-initramfs -u -k all
reboot
```

## 6.8. Passo 6 — Verificar se VFIO capturou as GPUs

Após reiniciar:

```bash
lspci -nnk | grep -A 3 "NVIDIA"
```

Saída confirmada:

```
01:00.0 VGA compatible controller [0300]: NVIDIA Corporation AD107 [GeForce RTX 4060] [10de:2882] (rev a1)
        Subsystem: ZOTAC International (MCO) Ltd. Device [19da:1726]
        Kernel driver in use: vfio-pci
        Kernel modules: nvidiafb, nouveau
01:00.1 Audio device [0403]: NVIDIA Corporation AD107 High Definition Audio Controller [10de:22be] (rev a1)
        Subsystem: ZOTAC International (MCO) Ltd. Device [19da:1726]
        Kernel driver in use: vfio-pci
        Kernel modules: snd_hda_intel
09:00.0 VGA compatible controller [0300]: NVIDIA Corporation AD107 [GeForce RTX 4060] [10de:2882] (rev a1)
        Subsystem: ZOTAC International (MCO) Ltd. Device [19da:1726]
        Kernel driver in use: vfio-pci
        Kernel modules: nvidiafb, nouveau
09:00.1 Audio device [0403]: NVIDIA Corporation AD107 High Definition Audio Controller [10de:22be] (rev a1)
        Subsystem: ZOTAC International (MCO) Ltd. Device [19da:1726]
        Kernel driver in use: vfio-pci
        Kernel modules: snd_hda_intel
```

✅ **Todos os 4 dispositivos NVIDIA usando `vfio-pci`.**

Verificar que a iGPU AMD continua funcionando:

```bash
lspci -nnk | grep -A 3 "11:00.0"
```

```
11:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Raphael [1002:164e] (rev c1)
        Subsystem: ASUSTeK Computer Inc. Device [1043:8877]
        Kernel driver in use: amdgpu
        Kernel modules: amdgpu
```

✅ **iGPU AMD usando `amdgpu` — host com vídeo funcional.**

## 6.9. Passo 7 — Criar Resource Mappings no Proxmox

Os Resource Mappings permitem que administradores pré-definam GPUs e dispositivos USB com nomes amigáveis. Pesquisadores podem então selecioná-los ao criar VMs, sem precisar saber endereços PCI.

### Configuração feita como `root@pam`:

**Datacenter → Resource Mappings**

#### Mapeamentos PCI (GPUs):

Na seção **PCI Devices**, clique em **Add** para cada GPU:

**GPU 1:**

| Campo | Valor |
|---|---|
| Name | `gpu-rtx4060-01` |
| Description | `NVIDIA RTX 4060 - Slot 1 (PCIe CPU)` |
| Device | `01:00.0` — NVIDIA Corporation AD107 [GeForce RTX 4060] |
| Map All Functions | ✅ (inclui automaticamente `01:00.1` — áudio HDMI) |

**GPU 2:**

| Campo | Valor |
|---|---|
| Name | `gpu-rtx4060-02` |
| Description | `NVIDIA RTX 4060 - Slot 2 (PCIe Chipset)` |
| Device | `09:00.0` — NVIDIA Corporation AD107 [GeForce RTX 4060] |
| Map All Functions | ✅ (inclui automaticamente `09:00.1` — áudio HDMI) |

#### Mapeamento USB (Dongle mouse/teclado):

Na seção **USB Devices**, clique em **Add**:

| Campo | Valor |
|---|---|
| Name | `dongle-usb-mouse-teclado` |
| Description | `Dongle USB para mouse e teclado sem fio` |
| Device | (selecionar o dongle USB na lista) |

### Permissões nos Resource Mappings:

Configuradas em: **Datacenter → Permissions → Add → Group Permission**

| Path | Group | Role | Propagate |
|---|---|---|---|
| `/mapping/pci` | `researchers-internal` | `InternalResearcherRole` | ✅ |
| `/mapping/pci` | `researchers-external` | `ExternalResearcherRole` | ✅ |
| `/mapping/usb` | `researchers-internal` | `InternalResearcherRole` | ✅ |
| `/mapping/usb` | `researchers-external` | `ExternalResearcherRole` | ✅ |

> **Nota:** O grupo `students` **não** recebe permissão em `/mapping/pci` nem `/mapping/usb` — alunos não têm acesso a GPU nem a dispositivos USB passthrough.

## 6.10. Guia do pesquisador: Como criar uma VM com GPU

Este guia é para pesquisadores (internos e externos) que desejam criar uma VM com acesso direto a uma GPU NVIDIA RTX 4060.

### Opção recomendada: Usar um template existente

Em vez de criar uma VM do zero e instalar o SO manualmente, **recomenda-se clonar um dos templates pré-configurados disponíveis no servidor**. Os templates já possuem SO instalado, QEMU Guest Agent ativo, cloud-init configurado e suporte a chave SSH — a VM fica pronta em segundos.

#### Templates disponíveis

| Template | ID | SO | Descrição |
|---|---|---|---|
| `ubuntu-2404-cloud` | `9000` | Ubuntu 24.04 LTS | Imagem cloud oficial, pré-configurada com cloud-init |

> Novos templates poderão ser adicionados futuramente pelos administradores. Verifique a lista atualizada em **Datacenter → pve01 → ID 9000+** ou consulte os administradores.

#### Como clonar um template

1. Na barra lateral, localize o template desejado (ex: `ubuntu-2404-cloud`, ID 9000)
2. Clique com o botão direito → **Clone**
3. Preencha:
   - **Mode:** `Full Clone`
   - **Target Storage:** `local-zfs`
   - **Name:** nome descritivo (ex: `ml-training-ana`)
   - **Resource Pool:** `researchers` (obrigatório)
4. Clique em **Clone**
5. Após clonar, selecione a nova VM → aba **Hardware** e siga o **Passo 2** abaixo para adicionar a GPU
6. Antes de iniciar, configure o cloud-init: aba **Cloud-Init** → preencha usuário, chave SSH pública e rede → clique em **Regenerate Image**
7. Inicie a VM — na primeira boot, o cloud-init aplica as configurações automaticamente

> **Vendor-data (pacotes pré-instalados):** Ao clonar o template e usar o snippet correspondente, dois perfis de cloud-init estão disponíveis:
>
> | Snippet | Indicado para | O que instala |
> |---|---|---|
> | `vendor-data-base.yaml` | VMs **sem GPU** | qemu-guest-agent + Docker Engine + Compose |
> | `vendor-data-gpu.yaml` | VMs **com GPU** | Base + driver NVIDIA 590 + reboot automático |
>
> Para usar, configure no campo **Vendor Data** da aba Cloud-Init da VM.

> **Instalação manual de drivers:** Se não usar o snippet `vendor-data-gpu.yaml`, instale os drivers NVIDIA manualmente dentro da VM após o primeiro boot (ver **Passo 4** abaixo).

---

### Alternativa: Criar a VM manualmente (do zero)

Se preferir instalar o SO do zero a partir de uma ISO, siga os passos abaixo.

### Passo 1 — Criar a VM

1. Login no Proxmox com sua conta de pesquisador
2. Clique em **Create VM**
3. Aba **General**:
   - **Resource Pool:** `researchers` (obrigatório)
   - **Name:** nome descritivo (ex: `ml-training-ana`)
4. Aba **OS**:
   - Selecionar a ISO do sistema operacional desejado
5. Aba **System** (configurações obrigatórias para GPU passthrough):
   - **Machine:** `q35`
   - **BIOS:** `OVMF (UEFI)`
   - **Add EFI Disk:** ✅
   - **SCSI Controller:** VirtIO SCSI single
6. Aba **Disks**:
   - **Storage:** `local-zfs`
   - **Tamanho:** conforme necessidade (mínimo 32GB para SO + aplicações)
7. Aba **CPU**:
   - **Type:** `host` (obrigatório para passthrough — expõe instruções reais do CPU à VM)
   - **Cores:** conforme necessidade (4+ recomendado para 1 GPU, 8+ para 2 GPUs)
8. Aba **Memory**:
   - **Mínimo:** 8192 MB (8GB) para 1 GPU
   - **Recomendado:** 16384 MB (16GB) para workloads de ML/DL ou 2 GPUs
9. Aba **Network**:
   - **Bridge:** `vmbr0`
10. Clique em **Finish** (não iniciar ainda)

> ⚠️ **IMPORTANTE:** Machine `q35` e BIOS `OVMF (UEFI)` são **obrigatórios** para GPU passthrough funcionar corretamente com GPUs NVIDIA modernas.

### Passo 2 — Adicionar a GPU à VM

1. Selecione a VM criada → aba **Hardware**
2. Clique em **Add** → **PCI Device**
3. **Device Type:** selecione **Mapped Device**
4. **Device:** selecione uma das GPUs disponíveis:
   - `gpu-rtx4060-01` — GPU no Slot 1
   - `gpu-rtx4060-02` — GPU no Slot 2
5. Marque as opções:
   - ✅ **All Functions** (inclui GPU + áudio HDMI)
   - ✅ **PCI-Express**
6. Opção **Primary GPU:**
   - **Marcar** se deseja conectar um monitor físico na GPU e usar a VM como um "PC dedicado"
   - **Não marcar** se deseja acessar a VM apenas pelo console web do Proxmox (VNC)
7. Clique em **Add**

> **Nota sobre Primary GPU:**
> - **Primary GPU ✅ (marcado):** A VM envia vídeo para a saída HDMI/DP física da GPU. O console web do Proxmox (noVNC) **não terá imagem**. É necessário conectar um monitor físico.
> - **Primary GPU ❌ (desmarcado):** A VM mantém vídeo no console web do Proxmox (noVNC). A GPU fica disponível para computação CUDA, mas **não envia vídeo** para monitor físico após o boot do SO.

> ⚠️ **ATENÇÃO — Exclusividade de GPU:** Cada GPU física só pode ser usada por **uma VM de cada vez**. Se outra VM já estiver ligada usando a mesma GPU que você selecionou, sua VM **não conseguirá iniciar**. Verifique com outros pesquisadores qual GPU está livre, ou escolha a outra GPU disponível. Caso ambas estejam em uso, será necessário aguardar até que uma das VMs seja desligada.

### Passo 2b — Adicionar 2 GPUs à mesma VM (opcional)

É possível passar **ambas as RTX 4060** para uma única VM, para workloads que exijam multi-GPU:

1. Na aba **Hardware** da VM, clique em **Add** → **PCI Device**
2. Adicione a **primeira GPU** (ex: `gpu-rtx4060-01`):
   - ✅ All Functions
   - ✅ PCI-Express
   - ✅ **Primary GPU** (apenas nesta — só pode ter uma primária)
3. Clique em **Add** → **PCI Device** novamente
4. Adicione a **segunda GPU** (ex: `gpu-rtx4060-02`):
   - ✅ All Functions
   - ✅ PCI-Express
   - ❌ **Primary GPU** (esta fica como secundária)

Dentro da VM, o `nvidia-smi` mostrará ambas:

```
+-----------------------------------------------------------------------------------------+
| GPU  Name                     Bus-Id          ...
|============================================== ...
|   0  NVIDIA GeForce RTX 4060  00000000:01:00.0 ...
|   1  NVIDIA GeForce RTX 4060  00000000:02:00.0 ...
+-----------------------------------------------------------------------------------------+
```

#### Considerações para uso com 2 GPUs:

| Aspecto | Detalhe |
|---|---|
| **VRAM** | Cada GPU tem 8GB VRAM — **não se somam** automaticamente. São 2x 8GB independentes. O framework de ML/DL gerencia a distribuição |
| **Multi-GPU training** | PyTorch (`DataParallel`, `DistributedDataParallel`) e TensorFlow (`MirroredStrategy`) suportam nativamente múltiplas GPUs |
| **Exclusividade** | Se uma VM estiver usando as 2 GPUs, **nenhuma outra VM** poderá usar GPU até que esta seja desligada |
| **RAM da VM** | Recomendado **16GB+** ao usar 2 GPUs |
| **CPU da VM** | Recomendado **8+ cores** para alimentar ambas as GPUs sem gargalo |

#### Quando usar 1 GPU vs. 2 GPUs por VM:

| Cenário | Recomendação |
|---|---|
| Treinamento de modelos grandes (LLMs, Vision Transformers) | ✅ 2 GPUs na mesma VM |
| Vários pesquisadores precisam de GPU ao mesmo tempo | ✅ 1 GPU por VM (cada pesquisador com sua VM) |
| Renderização 3D pesada | ✅ 2 GPUs na mesma VM |
| Testes e desenvolvimento geral com CUDA | ✅ 1 GPU por VM (economiza recursos) |
| Inferência de modelos | ✅ 1 GPU por VM (geralmente suficiente) |

> **Recomendação para o instituto:** Na maioria do tempo, **1 GPU por VM** permite atender **2 pesquisadores simultaneamente**. Reservar o modo **2 GPUs na mesma VM** para workloads que realmente exijam treinamento distribuído ou modelos muito grandes.

### Passo 3 (Opcional) — Adicionar dongle USB para mouse/teclado

Se marcou **Primary GPU** e vai usar com monitor físico:

1. Na aba **Hardware** da VM
2. Clique em **Add** → **USB Device**
3. **Device Type:** selecione **Mapped Device**
4. **Device:** selecione `dongle-usb-mouse-teclado`
5. Clique em **Add**

### Passo 4 — Iniciar a VM e instalar drivers

1. Inicie a VM
2. Instale o sistema operacional normalmente
3. Após a instalação, verifique se a GPU é reconhecida:

```bash
lspci | grep -i nvidia
# Esperado: 01:00.0 VGA compatible controller: NVIDIA Corporation AD107 [GeForce RTX 4060]
```

4. Instale os drivers NVIDIA:

**Ubuntu/Debian:**
```bash
apt update
apt install -y nvidia-driver-560
reboot

# Após reiniciar, verificar:
nvidia-smi
```

5. Instale o QEMU Guest Agent:

```bash
apt install qemu-guest-agent -y
systemctl enable qemu-guest-agent
systemctl start qemu-guest-agent
```

6. Desligue a VM, habilite o Guest Agent na VM: **Options → QEMU Guest Agent → Enabled ✅** e ligue novamente a VM.

### Resumo: cenários de uso da GPU

| Cenário | Primary GPU | USB Dongle | Acesso | GPUs | Uso típico |
|---|---|---|---|---|---|
| **Computação headless** (ML/DL via SSH) | ❌ | ❌ | Console web + SSH | 1 ou 2 | Treinamento de modelos, CUDA |
| **Desktop com monitor** (workstation) | ✅ | ✅ | Monitor físico + teclado/mouse | 1 ou 2 | Visualização, renderização, IDE |
| **Desktop remoto** (via RDP/VNC na VM) | ❌ | ❌ | RDP/VNC dentro da VM | 1 ou 2 | Acesso remoto com GPU |
| **Multi-GPU training** | ❌ ou ✅ | Opcional | SSH ou monitor | 2 | LLMs, modelos grandes, DataParallel |

### Capacidade máxima simultânea de GPU do servidor:

| Configuração | VMs com GPU simultâneas | GPUs por VM | Total de GPUs em uso |
|---|---|---|---|
| 1 GPU por VM (2 pesquisadores) | **2** | 1 | 2 |
| 2 GPUs em 1 VM (1 pesquisador) | **1** | 2 | 2 |
| 1 VM com GPU + 1 VM sem GPU | **1 com GPU** + ilimitadas sem | 1 | 1 |
| Nenhuma VM com GPU ligada | **0** | 0 | 0 (ambas livres) |

> **Lembrete:** VMs **sem GPU** (alunos, containers, VMs de desenvolvimento) podem rodar simultaneamente sem limite relacionado a GPU. A restrição de exclusividade se aplica **apenas** ao passthrough de GPU.

## 6.11. Nota sobre SR-IOV e vGPU (particionamento de GPU)

### O que é SR-IOV / vGPU?

SR-IOV (Single Root I/O Virtualization) e vGPU permitem dividir **1 GPU física** em **múltiplas GPUs virtuais**, cada uma com uma fatia dedicada da VRAM e dos cores CUDA, e passá-las para VMs diferentes simultaneamente:

```
GPU Física (8GB VRAM)
├── vGPU 1 (4GB VRAM) → VM-pesquisador-ana
└── vGPU 2 (4GB VRAM) → VM-pesquisador-carlos
```

Isso aumentaria significativamente a capacidade de atendimento simultâneo do servidor.

### Por que NÃO funciona com a RTX 4060

| Aspecto | Detalhe |
|---|---|
| **Hardware** | O chip AD107 da RTX 4060 **tem** o hardware capaz de SR-IOV |
| **Firmware** | A NVIDIA **bloqueia via firmware** essa funcionalidade em GPUs consumer (GeForce) |
| **Driver** | O driver oficial da NVIDIA **não expõe** vGPU para GPUs GeForce |
| **Licenciamento** | vGPU requer **licença NVIDIA vGPU Software** (paga, por GPU/ano) |

A NVIDIA reserva SR-IOV/vGPU **exclusivamente** para suas GPUs profissionais e datacenter:

| GPU | vGPU / SR-IOV | Tipo | Preço aproximado |
|---|---|---|---|
| GeForce RTX 4060 | ❌ Bloqueado | Consumer | ~$300 |
| GeForce RTX 4090 | ❌ Bloqueado | Consumer | ~$1.600 |
| RTX A4000 / A5000 | ✅ Suportado | Profissional | ~$1.000 - $2.500 |
| NVIDIA A16 (4 GPUs em 1 placa) | ✅ Suportado | Datacenter | ~$3.000 |
| NVIDIA L4 | ✅ Suportado | Datacenter | ~$2.500 |
| NVIDIA L40 / L40S | ✅ Suportado | Datacenter | ~$7.000 - $10.000 |

> ⚠️ **Existe um hack não-oficial** (`vgpu_unlock`) que desbloqueia vGPU em GPUs GeForce. No entanto, é **instável, sem suporte, viola os termos de uso da NVIDIA** e **não é recomendado para ambientes de produção ou pesquisa**.

### Estratégia atual do instituto (sem vGPU)

Com as **2x RTX 4060** disponíveis, a estratégia adotada é o **passthrough direto**:

| Estratégia | Como funciona | Pesquisadores simultâneos com GPU |
|---|---|---|
| **1 GPU por VM** (recomendado) | Cada GPU inteira atribuída a uma VM | **2 pesquisadores simultâneos** |
| **2 GPUs em 1 VM** | Ambas GPUs para uma única VM (multi-GPU) | **1 pesquisador** (com mais poder computacional) |
| **Time-sharing** | Pesquisadores se revezam no uso das GPUs | **Ilimitado** (porém não simultâneo) |

### Futuro: opções de expansão se a demanda crescer

| Opção | Vantagem | Investimento |
|---|---|---|
| **Mais GPUs consumer** (RTX 4060/4070) | Sem custo de licença, passthrough direto, simples | ~$300 cada (necessita slots PCIe disponíveis) |
| **NVIDIA A16** (4 GPUs em 1 placa) | Até 16 vGPUs simultâneas em 1 slot | ~$3.000 + licença vGPU (~$2.000/ano) |
| **NVIDIA L4** | Eficiente para inferência, suporte vGPU | ~$2.500 + licença vGPU |

> **Recomendação:** Para o instituto, comprar **mais GPUs consumer** e fazer passthrough direto tende a ser mais custo-efetivo do que investir em vGPU profissional com licenciamento anual, a menos que a demanda exija muitas vGPUs simultâneas (10+).

---

← [[06 — Usuários, Grupos e Permissões|06-Usuarios-Grupos-Permissoes]] | [[08 — NFS / Research Data|08-NFS-Research-Data]] →
