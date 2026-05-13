# Proxmox Infra — CCES/IFPE Belo Jardim

Documentação completa de configuração do servidor Proxmox VE da **Coordenação de Curso de Engenharia de Software (CCES)** do IFPE Campus Belo Jardim.

## Índice

| # | Página | Conteúdo |
|---|---|---|
| 1 | [[01 — Hardware e BIOS|01-Hardware-e-BIOS]] | Especificações do hardware e configurações da UEFI/BIOS |
| 2 | [[02 — Instalação do Proxmox|02-Instalacao-Proxmox]] | Instalação do Proxmox VE com ZFS RAID1 e configuração do ARC |
| 3 | [[03 — Storage|03-Storage]] | Pools ZFS, datasets, storages registrados, mapa de storage |
| 4 | [[04 — Backup|04-Backup]] | Job de backup automático semanal |
| 5 | [[05 — Usuários, Grupos e Permissões|05-Usuarios-Grupos-Permissoes]] | Realms, grupos, roles, ACLs, API tokens, TFA, QEMU Guest Agent |
| 6 | [[06 — GPU Passthrough|06-GPU-Passthrough]] | IOMMU, VFIO, Resource Mappings, guia do pesquisador, SR-IOV/vGPU |
| 7 | [[07 — NFS / Research Data|07-NFS-Research-Data]] | Servidor NFS, permissões, guia do usuário, montagem automática |

## Acesso ao servidor

| Endereço | Tipo |
|---|---|
| `https://172.26.3.10:8006` | IP direto (rede institucional IFPE) |
| `https://ia.belojardim.ifpe.edu.br:8006` | DNS institucional |
| `https://pve01.cces.belojardim.ifpe.edu.br:8006` | DNS do setor CCES |

> **Nota:** O servidor está na rede `172.26.3.0/24` do IFPE Campus Belo Jardim. O acesso à interface web do Proxmox requer estar na rede interna da instituição ou conectado via VPN.

## Hardware do Servidor

| Componente | Especificação |
|---|---|
| Placa-mãe | ASUS TUF GAMING X670E-Plus |
| Processador | AMD Ryzen 9 |
| Memória RAM | 64 GB DDR5 (4x 16GB) |
| NVMe (Sistema) | 2x Samsung 990 Pro 4TB (RAID1 ZFS) |
| SSD (Dados) | 1x SSD 20TB |
| GPUs | 2x NVIDIA RTX 4060 (ZOTAC) |

---

*Documento gerado em: 2026-03-20*
*Última atualização: 2026-05-13*
