# 7. GPU Passthrough — pve01 e pve02

## 7.1. Visão geral

O GPU passthrough atribui uma GPU física diretamente a uma VM. Endereços PCI, grupos IOMMU, drivers, bootloader e configuração VFIO são locais a cada nó. Resource Mappings e ACLs são configurações do cluster.

### Inventário de GPUs por nó

| Nó | GPU | Modelo / IDs PCI | Endereços PCI (VGA + áudio) | Grupo IOMMU observado |
|---|---|---|---|---|
| pve01 | GPU 1 | RTX 4060 ZOTAC; VGA `10de:2882`, áudio `10de:22be` | `01:00.0` + `01:00.1` | 12 + 13 |
| pve01 | GPU 2 | RTX 4060 ZOTAC; VGA `10de:2882`, áudio `10de:22be` | `09:00.0` + `09:00.1` | 29 + 30 (após ACS override, conforme levantamento anterior) |
| pve02 | GPU A | GeForce RTX 5060 Ti PNY; VGA `10de:2d04`, áudio `10de:22eb` | `01:00.0` + `01:00.1` | Grupo 15: as duas funções da GPU |
| pve02 | GPU B | GeForce RTX 5060 Ti PNY; VGA `10de:2d04`, áudio `10de:22eb` | `03:00.0` + `03:00.1` | Grupo 17: as duas funções da GPU |

No pve02, `/proc/cmdline` não contém ACS override, o IOMMU e o interrupt remapping estão ativos, e os grupos 15 e 17 contêm somente as duas funções de cada GPU. Os dados atuais indicam que cada RTX 5060 Ti pode ser passada com sua função de áudio sem ACS override.

### Vídeo do host

No pve01, a referência existente é a iGPU AMD Raphael em `11:00.0`. No pve02, a iGPU AMD Granite Ridge aparece em `7a:00.0`, Grupo IOMMU 33. Confirme o driver em uso no próprio nó antes de depender dela para a saída de vídeo do host; não copie o BDF de um nó para o outro.

### Escopo e compatibilidade

As configurações locais de VFIO e os endereços PCI não são compartilhados entre hosts. Um mapping pode ter entradas por nó, mas o Proxmox valida a identidade dos dispositivos; não associe as RTX 5060 Ti aos mappings existentes das RTX 4060. Uma VM com passthrough só pode iniciar nos nós em que seus dispositivos mapeados estão disponíveis. O passthrough direto também não oferece migração ao vivo normal.

### Regra de exclusividade de GPU:

> ⚠️ **IMPORTANTE:** Uma GPU física só pode ser usada por **uma única VM de cada vez**. Não é possível ligar duas VMs que tenham a mesma GPU mapeada simultaneamente. A segunda VM **falhará ao iniciar** enquanto a primeira estiver ligada.
>
> **Exemplo prático: duas VMs usando mappings diferentes:**
>
> | VM Ana (mapping de uma GPU) | VM Carlos (o mesmo mapping) | Resultado |
> |---|---|---|
> | ✅ Ligada | ❌ Tenta ligar | ❌ **Falha** — mesma GPU |
>
> | VM Ana (mapping de uma GPU) | VM Carlos (mapping de outra GPU disponível no mesmo nó) | Resultado |
> |---|---|---|
> | ✅ Ligada | ✅ Ligada | ✅ **Funciona** — GPUs diferentes |
>
> Com quatro GPUs físicas no cluster, o limite teórico é quatro VMs usando uma GPU cada, desde que as GPUs estejam livres e as VMs sejam executadas nos nós correspondentes. Cada GPU só pode estar atribuída a uma VM ligada por vez.

## 7.2. Runbook do pve01 — RTX 4060

Esta é a sequência completa do pve01. Use somente os BDFs, IDs e grupos registrados para ele; para o pve02, siga o runbook específico da seção 7.3.

### Passo 1 — Habilitar/verificar IOMMU e bootloader

Como o Proxmox foi instalado com ZFS, utiliza **systemd-boot** (não GRUB). A configuração é feita em `/etc/kernel/cmdline`.

### Editar parâmetros do kernel:

```bash
nano /etc/kernel/cmdline
```

O bloco abaixo registra a linha usada no pve01; `root=ZFS=rpool/ROOT/pve-1` e `boot=zfs` são específicos dessa instalação. Preserve a linha atual. O ACS override faz parte do estado anteriormente registrado no pve01, mas não deve ser copiado para outro nó nem aplicado automaticamente numa nova configuração: confirme a necessidade pelos grupos IOMMU locais, conforme o passo seguinte.

```
root=ZFS=rpool/ROOT/pve-1 boot=zfs amd_iommu=on iommu=pt pcie_acs_override=downstream,multifunction
```

| Parâmetro | Função |
|---|---|
| `amd_iommu=on` | Ativa o IOMMU do processador AMD |
| `iommu=pt` | Modo passthrough — melhor performance para dispositivos que não usam VFIO |
| `pcie_acs_override=downstream,multifunction` | Altera a apresentação dos grupos IOMMU; a avaliação para o pve01 está no passo 2 deste runbook. |

### Aplicar e reiniciar:

```bash
proxmox-boot-tool refresh
reboot
```

> ⚠️ Esta instrução é específica do pve01, cujo bootloader foi identificado como systemd-boot. No pve02, use o procedimento GRUB da seção 7.3 e não execute `proxmox-boot-tool refresh` para aplicar parâmetros de kernel.

### Verificar se IOMMU está ativo após reiniciar:

```bash
dmesg | grep -i -e DMAR -e IOMMU
```

Saída esperada:
```
AMD-Vi: IOMMU performance counters supported
iommu: Default domain type: Passthrough (set via kernel command line)
```

### Passo 2 — Avaliar ACS override no pve01

No levantamento histórico do pve01, o grupo 17 incluía a GPU 2 e dispositivos críticos do host. O parâmetro `pcie_acs_override=downstream,multifunction` foi usado para que o kernel apresentasse grupos separados; isso não cria isolamento de hardware equivalente a ACS real.

O valor abaixo descreve o resultado registrado no pve01, não é recomendação para copiar automaticamente. Se refizer o procedimento, verifique primeiro os grupos sem override e só considere esse parâmetro se não houver alternativa de slot/topologia e o risco de isolamento estiver aceito.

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

> **Sobre segurança:** ACS override pode reduzir o isolamento efetivo entre dispositivos PCIe. Avalie a topologia real e o nível de confiança dos usuários antes de habilitá-lo. No pve02, os grupos atuais já separam cada GPU e sua função de áudio, portanto não aplique override sem uma nova verificação que demonstre necessidade.

### Passo 3 — Carregar módulos VFIO no boot (pve01)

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

### Passo 4 — Configurar VFIO para capturar as GPUs (pve01)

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

### Passo 5 — Blacklist dos drivers NVIDIA no host (pve01)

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

### Passo 6 — Atualizar initramfs e reiniciar (pve01)

```bash
update-initramfs -u -k all
reboot
```

### Passo 7 — Verificar se VFIO capturou as GPUs (pve01)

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

## 7.3. Runbook do pve02 — RTX 5060 Ti

Este runbook descreve a primeira configuração do passthrough das duas RTX 5060 Ti PNY do pve02. O host usa UEFI com GRUB. O diagnóstico confirmou AMD-Vi/IOMMU e interrupt remapping ativos, e grupos isolados por GPU: Grupo 15 (`01:00.0` VGA + `01:00.1` áudio) e Grupo 17 (`03:00.0` VGA + `03:00.1` áudio).

Não altere parâmetros de boot para este procedimento. Não edite `/etc/kernel/cmdline`, não execute `proxmox-boot-tool refresh` ou `update-grub`, e não adicione `amd_iommu=on`, `iommu=pt` ou `pcie_acs_override=downstream,multifunction`. A separação atual dos grupos é suficiente para passthrough de cada GPU com seu áudio.

### Passo 1 — Carregar módulos VFIO no boot

Confira `/etc/modules` e acrescente somente os módulos ausentes:

```text
vfio
vfio_iommu_type1
vfio_pci
```

### Passo 2 — Vincular as GPUs ao VFIO

As duas placas usam VGA `10de:2d04` e áudio HDMI `10de:22eb`. Crie `/etc/modprobe.d/vfio.conf`:

```text
options vfio-pci ids=10de:2d04,10de:22eb
softdep nvidia pre: vfio-pci
softdep nvidia-drm pre: vfio-pci
softdep nouveau pre: vfio-pci
```

Crie `/etc/modprobe.d/blacklist-nvidia.conf`:

```text
blacklist nouveau
blacklist nvidia
blacklist nvidia-drm
blacklist nvidia-modeset
blacklist nvidia-uvm
```

### Passo 3 — Atualizar initramfs e reiniciar

Faça esta etapa durante uma janela de manutenção:

```bash
update-initramfs -u -k all
reboot
```

### Passo 4 — Verificar VFIO e iGPU

Após reiniciar, execute:

```bash
lspci -nnk -d 10de:
lspci -nnk -s 7a:00.0
```

Confirme `Kernel driver in use: vfio-pci` para `01:00.0`, `01:00.1`, `03:00.0` e `03:00.1`. Confirme também que a iGPU AMD `7a:00.0` continua disponível para vídeo do host.

### Passo 5 — Criar mappings PCI

Em **Datacenter → Resource Mappings → PCI Devices**, crie um mapping por GPU, selecione o nó `pve02` e habilite **All Functions**:

| Name sugerido | Dispositivo VGA | Função de áudio incluída |
|---|---|---|
| `gpu-rtx5060ti-pve02-01` | `01:00.0` — RTX 5060 Ti, `10de:2d04` | `01:00.1` — `10de:22eb` |
| `gpu-rtx5060ti-pve02-02` | `03:00.0` — RTX 5060 Ti, `10de:2d04` | `03:00.1` — `10de:22eb` |

Selecione cada dispositivo na GUI para que o Proxmox registre os identificadores reais. Não altere os mappings das RTX 4060 do pve01. Os mappings são cluster-wide; confira as ACLs existentes em `/mapping/pci` antes de criar permissões adicionais. VMs com estes mappings devem executar no pve02 e não devem ser consideradas elegíveis para failover ou migração ao pve01.

## 7.10. Passo 7 — Resource Mappings PCI e USB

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

Os mappings específicos das duas RTX 5060 Ti do pve02 estão documentados na seção 7.3.5. Os mappings das 4060 acima continuam associados ao pve01.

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

## 7.11. Guia do pesquisador: Como criar uma VM com GPU

Este guia é para pesquisadores (internos e externos) que desejam criar uma VM com acesso direto a uma GPU NVIDIA. Escolha um mapping correspondente ao modelo e ao nó onde a VM será executada.

### Opção recomendada: Usar um template existente

Em vez de criar uma VM do zero e instalar o SO manualmente, **recomenda-se clonar um dos templates pré-configurados disponíveis no servidor**. Os templates já possuem SO instalado, QEMU Guest Agent ativo, cloud-init configurado e suporte a chave SSH — a VM fica pronta em segundos.

#### Templates disponíveis

| Template | ID | SO | Descrição |
|---|---|---|---|
| `ubuntu-2404-cloud` | `9000` | Ubuntu 24.04 LTS | Imagem cloud oficial, pré-configurada com cloud-init |

> Novos templates poderão ser adicionados futuramente pelos administradores. Verifique em qual nó o template existe e se o storage está disponível no nó onde a VM com GPU será executada, ou consulte os administradores.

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
4. **Device:** selecione um mapping disponível para o nó/modelo desejado:
   - `gpu-rtx4060-01` e `gpu-rtx4060-02` — RTX 4060 no pve01
   - `gpu-rtx5060ti-pve02-01` e `gpu-rtx5060ti-pve02-02` — RTX 5060 Ti no pve02
5. Marque as opções:
   - ✅ **All Functions** (inclui GPU + áudio HDMI)
   - ✅ **PCI-Express**
6. Opção **Primary GPU:**
   - **Marcar** se deseja conectar um monitor físico na GPU e usar a VM como um "PC dedicado"
   - **Não marcar** se deseja acessar a VM apenas pelo console web do Proxmox (VNC)
7. Clique em **Add**

> **Nota sobre o checkbox PCI-Express:** em **Advanced → PCI-Express**, o checkbox é o que faz o QEMU anexar a placa a uma árvore PCIe real, em vez da ponte PCI convencional. Sem ele, a guest não vê a capability Express/FLR (Function Level Reset). Para uso normal (CUDA, `nvidia-smi`, treinamento), alguns tutoriais e abstrações ignoram esse checkbox sem consequência prática — o comportamento é idêntico. Porém, ele é **pré-requisito obrigatório para o gpu-unlock** e, provavelmente, para outras técnicas que dependem de FLR. Por isso, a recomendação deste guia é **sempre marcar ✅ PCI-Express** ao adicionar uma GPU.

> **Nota sobre Primary GPU:**
> - **Primary GPU ✅ (marcado):** A VM envia vídeo para a saída HDMI/DP física da GPU. O console web do Proxmox (noVNC) **não terá imagem**. É necessário conectar um monitor físico.
> - **Primary GPU ❌ (desmarcado):** A VM mantém vídeo no console web do Proxmox (noVNC). A GPU fica disponível para computação CUDA, mas **não envia vídeo** para monitor físico após o boot do SO.

> ⚠️ **ATENÇÃO — Exclusividade de GPU:** Cada GPU física só pode ser usada por **uma VM de cada vez**. Se outra VM já estiver ligada usando a mesma GPU que você selecionou, sua VM **não conseguirá iniciar**. Verifique com outros pesquisadores qual GPU está livre, ou escolha a outra GPU disponível. Caso ambas estejam em uso, será necessário aguardar até que uma das VMs seja desligada.

### Passo 2b — Adicionar 2 GPUs à mesma VM (opcional)

É possível passar duas GPUs disponíveis no mesmo nó para uma única VM, para workloads que exijam multi-GPU. Não combine mappings de nós diferentes para tentar executar a VM em um único host:

1. Na aba **Hardware** da VM, clique em **Add** → **PCI Device**
2. Adicione a **primeira GPU** (por exemplo, um mapping do nó escolhido):
   - ✅ All Functions
   - ✅ PCI-Express
   - ✅ **Primary GPU** (apenas nesta — só pode ter uma primária)
3. Clique em **Add** → **PCI Device** novamente
4. Adicione a **segunda GPU** (outro mapping do mesmo nó):
   - ✅ All Functions
   - ✅ PCI-Express
   - ❌ **Primary GPU** (esta fica como secundária)

Dentro da VM, o `nvidia-smi` deverá mostrar duas GPUs. Os BDFs são enumerados pela VM e podem diferir dos endereços do host:

```
+-----------------------------------------------------------------------------------------+
| GPU  Name                     Bus-Id          ...
|============================================== ...
|   0  NVIDIA GeForce RTX 5060 Ti  <BDF da VM> ...
|   1  NVIDIA GeForce RTX 5060 Ti  <BDF da VM> ...
+-----------------------------------------------------------------------------------------+
```

#### Considerações para uso com 2 GPUs:

| Aspecto | Detalhe |
|---|---|
| **VRAM** | A VRAM não se soma automaticamente. Confira a capacidade da placa específica; há variantes de RTX 5060 Ti com capacidades diferentes. O framework de ML/DL gerencia a distribuição |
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

> **Recomendação para o instituto:** Uma GPU por VM pode atender até **quatro pesquisadores simultaneamente** no cluster, duas GPUs por nó, quando todas estiverem livres. Reserve duas GPUs do mesmo nó para uma VM apenas quando o workload precisar de multi-GPU.

### Passo 3 (Opcional) — Adicionar dongle USB para mouse/teclado

Se marcou **Primary GPU** e vai usar com monitor físico:

1. Na aba **Hardware** da VM
2. Clique em **Add** → **USB Device**
3. **Device Type:** selecione **Mapped Device**
4. **Device:** selecione `dongle-usb-mouse-teclado`
5. Clique em **Add**

### Passo 4 — Iniciar a VM e instalar drivers compatíveis

1. Inicie a VM
2. Instale o sistema operacional normalmente
3. Após a instalação, verifique se a GPU é reconhecida:

```bash
lspci | grep -i nvidia
# O modelo e o BDF exibidos dependem da GPU mapeada e do nó de destino.
```

Para Ubuntu, confirme a versão de driver recomendada e compatível com a placa:

4. Instale os drivers NVIDIA:

**Ubuntu:**
```bash
apt update
ubuntu-drivers devices
ubuntu-drivers install
reboot

# Após reiniciar, verificar:
nvidia-smi
```

Para a VM criada com o snippet `vendor-data-gpu.yaml`, o driver NVIDIA 590 é instalado automaticamente pelo cloud-init. Em Debian ou outra distribuição, use os repositórios e a documentação da própria distribuição, confirmando suporte ao modelo da GPU antes de instalar.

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

### Capacidade máxima simultânea de GPU do cluster:

| Configuração | VMs com GPU simultâneas | GPUs por VM | Total de GPUs em uso |
|---|---|---|---|
| 1 GPU por VM, duas em cada nó | **4** | 1 | 4 |
| As duas GPUs de um nó em uma VM; uma GPU por VM no outro nó | **3** | 1 ou 2 | 4 |
| As duas GPUs de cada nó em uma VM | **2** | 2 | 4 |
| Nenhuma VM com GPU ligada | **0** | 0 | 0 (todas livres) |

> **Lembrete:** VMs **sem GPU** (alunos, containers, VMs de desenvolvimento) podem rodar simultaneamente sem limite relacionado a GPU. A restrição de exclusividade se aplica **apenas** ao passthrough de GPU.
>
> Os mappings são locais por nó: uma VM deve usar GPUs disponíveis no mesmo nó. A tabela descreve capacidade física, não garante recursos de CPU/RAM nem posicionamento automático entre nós.

## 7.12. Nota sobre SR-IOV e vGPU (particionamento de GPU)

### O que é SR-IOV / vGPU?
SR-IOV e vGPU são tecnologias diferentes de virtualização de dispositivos. Quando suportada oficialmente pelo hardware e pelos drivers, uma GPU pode expor funções virtuais ou dispositivos mediados para VMs. O exemplo abaixo é conceitual e não representa uma configuração disponível neste cluster:

```
GPU Física (recursos dependem do modelo e da solução)
├── dispositivo virtual → VM-pesquisador-ana
└── dispositivo virtual → VM-pesquisador-carlos
```

Ativar SR-IOV na UEFI/BIOS da placa-mãe não significa que a GPU ofereça SR-IOV ou vGPU. A disponibilidade depende do modelo exato, firmware, driver, versão do hypervisor e, em algumas soluções, licenciamento. O suporte a vGPU não foi validado para as RTX 4060 ou RTX 5060 Ti deste cluster. Não conte com esse recurso para planejamento de capacidade; este guia cobre passthrough integral.

### Estratégia atual do instituto (sem vGPU)

Com quatro GPUs GeForce no cluster (duas RTX 4060 no pve01 e duas RTX 5060 Ti no pve02), a estratégia documentada é o **passthrough direto**:

| Estratégia | Como funciona | Pesquisadores simultâneos com GPU |
|---|---|---|
| **1 GPU por VM** (recomendado) | Cada GPU inteira atribuída a uma VM | Até **4 pesquisadores simultâneos** (2 por nó) |
| **2 GPUs de um nó em 1 VM** | As duas GPUs daquele nó atribuídas à mesma VM | Reduz em uma a quantidade de VMs com GPU que podem usar aquele nó |
| **Time-sharing** | Pesquisadores se revezam no uso das GPUs | **Ilimitado** (porém não simultâneo) |

### Futuro: opções de expansão se a demanda crescer

| Opção | Vantagem | Investimento |
|---|---|---|
| Mais GPUs com passthrough integral | Aumenta a quantidade de GPUs físicas atribuíveis a VMs | Verificar slots, alimentação, refrigeração e suporte do host |
| Hardware com suporte oficial a vGPU | Pode permitir compartilhar recursos entre VMs | Validar compatibilidade, licenciamento e custo vigentes com o fabricante |

> **Recomendação:** dimensione a expansão conforme a demanda e valide preço, compatibilidade, suporte e licenciamento vigentes. Não assuma que SR-IOV/vGPU está disponível porque a opção foi habilitada na UEFI/BIOS.

---

← [[06 — Usuários, Grupos e Permissões|06-Usuarios-Grupos-Permissoes]] | [[08 — NFS / Research Data|08-NFS-Research-Data]] →
