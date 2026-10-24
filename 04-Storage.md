# 4. Configuração do Storage

Esta página registra o storage local dos dois hosts. Embora ambos usem o nome de pool ZFS `datapool`, cada pool reside em um SSD físico diferente: os dados de um host não ficam automaticamente disponíveis no outro.

## 4.1. Pool ZFS nos SSDs de 20 TB

O mesmo conjunto de propriedades foi usado para criar o pool local em cada host. Confirme o dispositivo do SSD no próprio servidor antes de executar `zpool create`; a opção `-f` pode sobrescrever metadados existentes.

**pve01**

```
bash
zpool create -f \
  -o ashift=12 \
  -O compression=lz4 \
  -O atime=off \
  -O relatime=on \
  -O xattr=sa \
  -O acltype=posixacl \
  datapool /dev/sda
```

**pve02**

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

## 4.2. Datasets por host

No pve01, os datasets são usados para pesquisa, backups e templates:

```bash
zfs create datapool/research-data
zfs create datapool/backups
zfs create datapool/templates

zfs set compression=zstd datapool/research-data
zfs set compression=zstd datapool/backups
zpool set autotrim=on datapool
```

No pve02, foram criados datasets com sufixo do host para deixar explícito que são áreas locais independentes:

```bash
zfs create datapool/research-data-pve02
zfs create datapool/backups-pve02
zfs create datapool/templates-pve02

zfs set compression=zstd datapool/research-data-pve02
zfs set compression=zstd datapool/backups-pve02
zpool set autotrim=on datapool
```

`templates` mantém a compressão LZ4 herdada do pool. Os nomes dos pools iguais não compartilham nem sincronizam os datasets entre os hosts.

## 4.3. Storages de arquivos registrados no Proxmox

Os datasets de backup e templates são registrados como storages do tipo `dir`. Os IDs são diferentes para que os storages locais de cada host não sejam confundidos.

**pve01**

```bash
pvesm add dir datapool-backups \
  --path /datapool/backups \
  --content backup \
  --nodes pve01

pvesm add dir datapool-templates \
  --path /datapool/templates \
  --content iso,vztmpl,snippets \
  --nodes pve01
```

**pve02**

```bash
pvesm add dir datapool-backups-pve02 \
  --path /datapool/backups-pve02 \
  --content backup \
  --nodes pve02

pvesm add dir datapool-templates-pve02 \
  --path /datapool/templates-pve02 \
  --content iso,vztmpl,snippets \
  --nodes pve02
```

Em um cluster, cada `pvesm add` cria uma definição em `/etc/pve/storage.cfg`, compartilhada entre os nós. Execute cada comando uma única vez, a partir do host que contém o caminho local indicado, e informe `--nodes` para que o storage não seja considerado disponível nos demais nós.

O dataset de pesquisa não é registrado como storage de arquivos do Proxmox. No pve01, `datapool/research-data` é exportado via NFS conforme [[08 — NFS / Research Data|08-NFS-Research-Data]]. O dataset `datapool/research-data-pve02` é uma área local independente; não é a mesma exportação NFS e não é sincronizado com o pve01.

## 4.4. Storages para discos de VMs e containers

Nos dois hosts, `local-zfs` usa `rpool/data` nos NVMe 990 Pro em RAID1 para os discos de VMs e rootfs de containers. O SSD de 20 TB fica para capacidade, não para I/O aleatório de VMs.

```bash
pvesm set local-zfs --content images,rootdir
pvesm set local --disable 1
```

Em cluster, `storage.cfg` é compartilhado; execute esses comandos uma única vez em qualquer nó com quorum. Eles alteram a definição compartilhada, não criam nem replicam os pools ou os dados locais.

## 4.5. Storages locais no cluster

A configuração de storages do Proxmox fica em `/etc/pve/storage.cfg` e é compartilhada entre os nós do cluster. Os comandos `pvesm set` e `pvesm add` atualizam esse arquivo; execute cada alteração uma única vez, como `root`, em qualquer nó com quorum. O escopo `--nodes` limita onde a definição pode ser usada, mas não compartilha nem sincroniza os dados dos discos locais.

As definições dos storages locais do pve01 já foram limitadas a `pve01`. Após o join, as definições locais do pve02 não foram preservadas na configuração compartilhada; por isso, adicione-as se ainda não existirem e restrinja-as a `pve02`.

```bash
# Se as definições do pve01 já existirem, apenas confirme/aplique o escopo:
pvesm set datapool-backups --nodes pve01
pvesm set datapool-templates --nodes pve01

# No shell do pve02, adicione cada definição ausente uma única vez:
pvesm add dir datapool-backups-pve02 \
  --path /datapool/backups-pve02 \
  --content backup \
  --nodes pve02

pvesm add dir datapool-templates-pve02 \
  --path /datapool/templates-pve02 \
  --content iso,vztmpl,snippets \
  --nodes pve02
```

Se uma definição já existir, não execute `pvesm add` novamente para o mesmo ID; use `pvesm set <storage-id> --nodes <node>` para ajustar o escopo. Antes de adicionar, confirme que o dataset está montado no host indicado e que o caminho corresponde ao mountpoint esperado. Confira o resultado com `pvesm status` em cada nó; cada storage local deve estar ativo apenas no host que contém seus dados.

O `local-zfs` pode usar o mesmo ID nos dois nós porque ambos têm `rpool/data` com a mesma finalidade; isso ainda não o torna storage compartilhado.

## 4.6. Inventário final

| Host | NVMe para VMs/CTs | Pool no SSD 20 TB | Storages de backup e templates | Dados de pesquisa |
|---|---|---|---|---|
| pve01 | `local-zfs` (`rpool/data`) | `datapool` local | `datapool-backups`, `datapool-templates` | `datapool/research-data`, servido por NFS |
| pve02 | `local-zfs` (`rpool/data`) | `datapool` local | `datapool-backups-pve02`, `datapool-templates-pve02` | `datapool/research-data-pve02`, local e independente |

Backups guardados no SSD do mesmo host não protegem contra falha desse host ou do próprio SSD. Mantenha uma cópia adicional em outro sistema quando houver destino disponível.

---

← [[03 — Rede e Cluster|03-Rede-e-Cluster]] | [[05 — Backup|05-Backup]] →