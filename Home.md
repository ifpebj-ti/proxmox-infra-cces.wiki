# Proxmox Infra — CCES/IFPE Belo Jardim

Documentação completa de configuração do servidor Proxmox VE da **Coordenação de Curso de Engenharia de Software (CCES)** do IFPE Campus Belo Jardim.

## Índice

| # | Página | Conteúdo |
|---|---|---|
| 1 | [[01 — Hardware e BIOS|01-Hardware-e-BIOS]] | Especificações do hardware e configurações da UEFI/BIOS |
| 2 | [[02 — Instalação do Proxmox|02-Instalacao-Proxmox]] | Instalação do Proxmox VE com ZFS RAID1 e configuração do ARC |
| 3 | [[03 — Rede e Cluster|03-Rede-e-Cluster]] | Configuração básica de rede pós-instalação; switch, cluster e QDevice serão documentados depois |
| 4 | [[04 — Storage|04-Storage]] | Pools ZFS, datasets, storages registrados, mapa de storage |
| 5 | [[05 — Backup|05-Backup]] | Job de backup automático semanal |
| 6 | [[06 — Usuários, Grupos e Permissões|06-Usuarios-Grupos-Permissoes]] | Realms, grupos, roles, ACLs, API tokens, TFA, QEMU Guest Agent |
| 7 | [[07 — GPU Passthrough|07-GPU-Passthrough]] | IOMMU, VFIO, Resource Mappings, guia do pesquisador, SR-IOV/vGPU |
| 8 | [[08 — NFS / Research Data|08-NFS-Research-Data]] | Servidor NFS, permissões, guia do usuário, montagem automática |

## Acesso ao servidor

| Endereço | Tipo |
|---|---|
| `https://172.26.3.10:8006` | IP direto do pve01 (rede institucional IFPE) |
| `https://172.26.3.11:8006` | IP direto do pve02 (rede institucional IFPE) |
| `https://ia.belojardim.ifpe.edu.br:8006` | DNS institucional para acesso ao cluster |
| `https://pve01.cces.belojardim.ifpe.edu.br:8006` | DNS do Servidor 1 |
| `https://pve02.cces.belojardim.ifpe.edu.br:8006` | DNS do Servidor 2 |

> **Nota:** O pve01 e o pve02 estão na rede `172.26.3.0/24` do IFPE Campus Belo Jardim. O DNS institucional permanece como endereço de acesso à interface do cluster. O acesso requer estar na rede interna da instituição ou conectado via VPN.

## Hardware dos Servidores

### pve01 — Servidor 1

| Componente | Especificação |
|---|---|
| Placa-mãe | ASUS TUF GAMING X670E-Plus |
| Processador | AMD Ryzen 9 7950X 16-Core |
| Memória RAM | 64 GB DDR5 (4x 16GB) |
| NVMe (Sistema) | 2x Samsung 990 Pro 4TB (RAID1 ZFS) |
| SSD (Dados) | 1x SSD 20TB |
| GPUs | 2x NVIDIA RTX 4060 (ZOTAC) |

### pve02 — Servidor 2

| Componente | Especificação |
|---|---|
| Placa-mãe | MSI MPG X870E CARBON WIFI |
| Processador | AMD Ryzen 9 9950X 16-Core |
| Memória RAM | 128 GB DDR5 (4x 32GB) |
| NVMe (Sistema) | 2x Samsung 990 Pro 4TB (RAID1 ZFS) |
| SSD (Dados) | 1x SSD 20TB |
| GPUs | 2x NVIDIA GeForce RTX 5060 Ti |

---

*Documento gerado em: 2026-03-20*
*Última atualização: 2026-10-24*
