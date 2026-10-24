# 3. Configuração do Storage

## 3.1. Pool ZFS para dados (SSD 20TB)

Criação do pool no SSD de 20TB para dados de pesquisa, backups e templates:

```bash
zpool create -f \
  -o ashift=12 \
  -O compression=lz4 \
  -O atime=off \
  -O relatime=on \
  -O xattr=sa \
  -O acltype=posixacl \
  datapool /dev/sda
```

## 3.2. Datasets ZFS criados

```bash
# Dados de pesquisa (compartilhados com VMs/CTs via bind mount ou NFS)
zfs create datapool/research-data

# Backups de VMs e containers
zfs create datapool/backups

# ISOs e templates
zfs create datapool/templates
```

### Compressão por dataset:

```bash
# Dados de pesquisa — ZSTD para melhor compressão
zfs set compression=zstd datapool/research-data

# Backups — ZSTD para melhor compressão
zfs set compression=zstd datapool/backups

# Templates — mantém LZ4 (herdado do pool)
```

### TRIM automático para SSD:

```bash
zpool set autotrim=on datapool
```

## 3.3. Datasets removidos (não utilizados)

Datasets inicialmente criados mas removidos por reorganização da estratégia de storage:

```bash
# Removidos pois VMs e CTs ficam no local-zfs (NVMe) para melhor performance
pvesm remove datapool-vms
pvesm remove datapool-cts
zfs destroy datapool/vm-disks
zfs destroy datapool/ct-data
```

> **Justificativa:** Os NVMe 990 Pro em RAID1 (~7.400 MB/s leitura, ~1.400K IOPS) oferecem performance muito superior ao SSD de 20TB para I/O aleatório de VMs e containers. O SSD de 20TB fica reservado para dados de pesquisa, backups e templates.

## 3.4. Storages registrados no Proxmox

```bash
# Storage para backups
pvesm add dir datapool-backups \
  --path /datapool/backups \
  --content backup

# Storage para ISOs, templates e snippets
pvesm add dir datapool-templates \
  --path /datapool/templates \
  --content iso,vztmpl,snippets
```

## 3.5. Storages desabilitados

```bash
# datapool raiz — redundante, causaria confusão
pvesm set datapool --disable 1

# local (/var/lib/vz) — redundante com datapool-templates
pvesm set local --disable 1
```

## 3.6. Storage para VMs e Containers (NVMe — alta performance)

O `local-zfs` (rpool/data nos NVMe 990 Pro em RAID1) foi mantido habilitado como storage principal para discos de VMs e rootfs de containers:

```bash
pvesm set local-zfs --content images,rootdir
```

## 3.7. Dados de pesquisa (fora do Proxmox)

O dataset `datapool/research-data` **não foi registrado como storage no Proxmox** para evitar confusão (aparecia como destino de backup indevido). É acessado diretamente pelas VMs e containers via NFS ([[07 — NFS / Research Data|07-NFS-Research-Data]]) ou bind mount (containers LXC).

## 3.8. Mapa final de storage

```
┌──────────────────────────────────────────────────────────────┐
│              NVMe 990 Pro x2 — RAID1 (~3.6TB)               │
│                     ALTA PERFORMANCE                         │
│                                                              │
│  local-zfs (rpool/data)                                      │
│  → Discos de VMs (I/O rápido, GPU workloads)                │
│  → Rootfs de containers LXC                                  │
├──────────────────────────────────────────────────────────────┤
│                   SSD 20TB — CAPACIDADE                      │
│                                                              │
│  datapool-backups      → Backups de VMs/CTs                  │
│  datapool-templates    → ISOs, Templates, Snippets           │
│  /datapool/research-data → Dados de pesquisa (NFS/bind)      │
├──────────────────────────────────────────────────────────────┤
│  DESABILITADOS:                                              │
│  datapool, local                                             │
└──────────────────────────────────────────────────────────────┘
```

---

← [[02 — Instalação do Proxmox|02-Instalacao-Proxmox]] | [[04 — Backup|04-Backup]] →
