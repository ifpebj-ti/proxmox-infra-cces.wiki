# 1. Hardware e Configurações da UEFI/BIOS

## Informações do Hardware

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

## Configurações da UEFI/BIOS

Antes de iniciar a instalação do Proxmox, foram realizadas as seguintes configurações na UEFI/BIOS de ambos os servidores, pve01 e pve02:

### Habilitado:
- **Wake-on-LAN (WOL):** permite ligar o servidor remotamente pela rede.
- **Restore on AC Power Loss:** servidor religa automaticamente caso a energia caia.
- **SR-IOV:** habilita Single Root I/O Virtualization para virtualização de dispositivos PCI.
- **SVM (AMD-V):** virtualização de CPU (necessário para VMs).
- **IOMMU:** necessário para GPU passthrough (Advanced → AMD CBS → NBIO → IOMMU → Enabled).
- **ACS Enable:** se disponível, habilitar para melhor separação de grupos IOMMU.

### NÃO habilitado:
- **RAID na UEFI:** o RAID via firmware (AMD RAIDXpert2) foi **desativado**. Os NVMe foram mantidos em modo **AHCI**. O espelhamento é gerenciado pelo ZFS (RAID por software), que é mais confiável e integrado ao Proxmox.

> **Justificativa:** O "RAID" da UEFI em placas AMD é um "fake RAID" (firmware-based). O Linux/Proxmox frequentemente não o reconhece, e o ZFS oferece checksums, self-healing e snapshots nativos — funcionalidades que o fake RAID não possui.

---

← [[Home]] | [[02 — Instalação do Proxmox|02-Instalacao-Proxmox]] →
