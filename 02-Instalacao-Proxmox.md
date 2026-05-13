# 2. Instalação do Proxmox VE

## Configuração do sistema de arquivos na instalação

| Parâmetro | Valor |
|---|---|
| **Filesystem** | ZFS (RAID1) |
| **Discos** | /dev/nvme0n1 + /dev/nvme1n1 (Samsung 990 Pro 4TB) |
| **Compressão** | LZ4 |
| **ARC Size** | 8 GiB |
| **ashift** | 12 |

> **Justificativa do ARC de 8GB:** Com 64GB de RAM total, 8GB para o cache ZFS (ARC) oferece bom equilíbrio entre performance de disco e RAM disponível para VMs/containers. Os NVMe 990 Pro já são extremamente rápidos, reduzindo a necessidade de cache agressivo.

## Configuração do ARC (pós-instalação)

```bash
# /etc/modprobe.d/zfs.conf
# ARC máximo: 8GB
# ARC mínimo: 2GB (evita que o ARC encolha demais sob pressão de memória)
options zfs zfs_arc_max=8589934592
options zfs zfs_arc_min=2147483648
```

```bash
# Aplicar a configuração
update-initramfs -u -k all
reboot
```

## Acesso à interface web

Após a instalação, o Proxmox VE pode ser acessado pelos seguintes endereços:

| Endereço | Tipo |
|---|---|
| `https://172.26.3.10:8006` | IP direto (rede institucional IFPE) |
| `https://ia.belojardim.ifpe.edu.br:8006` | DNS institucional |
| `https://pve01.cces.belojardim.ifpe.edu.br:8006` | DNS do setor CCES |

> **Nota:** O certificado SSL padrão do Proxmox é autoassinado. O navegador exibirá um aviso de segurança — clique em "Avançado" → "Prosseguir" para continuar.

---

← [[01 — Hardware e BIOS|01-Hardware-e-BIOS]] | [[03 — Storage|03-Storage]] →
