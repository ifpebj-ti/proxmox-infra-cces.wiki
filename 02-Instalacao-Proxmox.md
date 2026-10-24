# 2. Instalação do Proxmox VE

## Configuração do sistema de arquivos na instalação

| Parâmetro | Valor |
|---|---|
| **Filesystem** | ZFS (RAID1) |
| **Discos** | /dev/nvme0n1 + /dev/nvme1n1 (Samsung 990 Pro 4TB) |
| **Compressão** | LZ4 |
| **ashift** | 12 |

### Limite máximo do ARC por servidor

| Servidor | RAM | ARC máximo | RAM do host |
|---|---:|---:|---:|
| pve01 | 64 GiB | 8 GiB | 12,5% |
| pve02 | 128 GiB | 16 GiB | 12,5% |

> O limite máximo é um teto, não uma reserva fixa: o ARC pode usar menos memória e encolher sob pressão.

## Configuração do ARC (pós-instalação)

Configure o arquivo `/etc/modprobe.d/zfs.conf` em cada servidor com o valor correspondente:

**pve01**

```bash
# /etc/modprobe.d/zfs.conf
# ARC máximo: 8 GiB
options zfs zfs_arc_max=8589934592
```

**pve02**

```bash
# /etc/modprobe.d/zfs.conf
# ARC máximo: 16 GiB
options zfs zfs_arc_max=17179869184
```

```bash
# Em cada servidor, após editar o zfs.conf correspondente
update-initramfs -u -k all
reboot
```

## Acesso à interface web

Após a instalação, o Proxmox VE pode ser acessado pelos seguintes endereços:

| Endereço | Tipo |
|---|---|
| `https://172.26.3.10:8006` | IP direto do pve01 (rede institucional IFPE) |
| `https://172.26.3.11:8006` | IP direto do pve02 (rede institucional IFPE) |
| `https://ia.belojardim.ifpe.edu.br:8006` | DNS institucional para acesso ao cluster |
| `https://pve01.cces.belojardim.ifpe.edu.br:8006` | DNS do Servidor 1 |
| `https://pve02.cces.belojardim.ifpe.edu.br:8006` | DNS do Servidor 2 |

> **Nota:** O certificado SSL padrão do Proxmox é autoassinado. O navegador exibirá um aviso de segurança — clique em "Avançado" → "Prosseguir" para continuar.

---

← [[01 — Hardware e BIOS|01-Hardware-e-BIOS]] | [[03 — Rede e Cluster|03-Rede-e-Cluster]] →
