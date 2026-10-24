# 5. Backup e Snapshots

## 5.1. Jobs de Backup Automático (VMs e containers)

Configure dois jobs independentes via GUI do Proxmox em **Datacenter → Backup**. Cada job deve ser limitado ao nó onde estão os guests e o storage de destino, pois os storages de backup são locais e não compartilhados.

| Parâmetro | Job do pve01 | Job do pve02 |
|---|---|---|
| **Nó** | `pve01` | `pve02` |
| **Agenda** | Todo domingo às 01:00 | Todo domingo às 01:00 |
| **Seleção** | Todas as VMs e containers do pve01 | Todas as VMs e containers do pve02 |
| **Storage de destino** | `datapool-backups` | `datapool-backups-pve02` |
| **Retenção** | Últimas 4 cópias | Últimas 4 cópias |
| **Modo** | Snapshot (padrão) | Snapshot (padrão) |

No formulário de cada job, selecione o nó correspondente no campo **Node**. Assim, o job do pve02 não tentará usar o storage local do pve01, e vice-versa.

## 5.2. ZFS Snapshots — Dados de Pesquisa

Os datasets de pesquisa dos dois hosts são protegidos por snapshots ZFS automatizados via **sanoid**. No pve01, o dataset `datapool/research-data` é exportado por NFS. No pve02, `datapool/research-data-pve02` é local e independente; não é sincronizado nem exportado pelo NFS do pve01. Os snapshots permitem recuperar arquivos alterados ou removidos recentemente e, em último caso, fazer rollback completo do dataset.

### Comandos manuais (referência do admin)

#### Criar snapshot manual

Execute no host que contém o dataset:

```bash
# pve01
zfs snapshot datapool/research-data@manual-$(date +%Y-%m-%d_%H%M)

# pve02
zfs snapshot datapool/research-data-pve02@manual-$(date +%Y-%m-%d_%H%M)
```

#### Listar snapshots

```bash
# pve01
zfs list -t snapshot -o name,creation,used -r datapool/research-data

# pve02
zfs list -t snapshot -o name,creation,used -r datapool/research-data-pve02
```

#### Recuperar arquivo deletado (montar snapshot como somente-leitura)

Execute no host que contém o dataset.

**pve01:**

```bash
mkdir -p /mnt/snap-restore
mount -t zfs datapool/research-data@autosnap_2026-03-23_00:00:00_daily /mnt/snap-restore
cp /mnt/snap-restore/caminho/do/arquivo /datapool/research-data/caminho/do/arquivo
umount /mnt/snap-restore
```

**pve02:**

```bash
mkdir -p /mnt/snap-restore
mount -t zfs datapool/research-data-pve02@autosnap_2026-03-23_00:00:00_daily /mnt/snap-restore
cp /mnt/snap-restore/caminho/do/arquivo /datapool/research-data-pve02/caminho/do/arquivo
umount /mnt/snap-restore
```

#### Rollback completo (⚠️ desfaz TUDO após o snapshot)

```bash
# CUIDADO: destrói todos os dados gravados DEPOIS do snapshot escolhido.
# Snapshots mais recentes que o alvo também serão destruídos.

# 1. Parar as VMs/containers que acessam o dataset; no pve01, considerar os clientes NFS.
# 2. Executar rollback
zfs rollback -r datapool/research-data@autosnap_2026-03-23_00:00:00_daily

# 3. Reiniciar VMs/containers
```

No pve02, use o snapshot correspondente de `datapool/research-data-pve02`. O rollback afeta apenas o dataset local daquele host.

## 5.3. Sanoid — Snapshots Automáticos

O [sanoid](https://github.com/jimsalterjrs/sanoid) gerencia a criação e a retenção de snapshots ZFS automaticamente via systemd timer. A configuração é local a cada host: o pve01 monitora `datapool/research-data`, e o pve02 monitora `datapool/research-data-pve02`. Os dois datasets têm o mesmo perfil de retenção, mas seus snapshots não são compartilhados.

### Instalação

```bash
apt update && apt install -y sanoid
```

> O pacote está disponível nos repositórios padrão do Debian/Proxmox.

### Configuração

Em cada host, criar a pasta de configuração com `mkdir -p /etc/sanoid` e editar `/etc/sanoid/sanoid.conf`.

**Configuração no pve01:**

```ini
[datapool/research-data]
  use_template = research

[template_research]
  frequently = 0
  hourly = 0
  daily = 7
  monthly = 1
  yearly = 0
  autosnap = yes
  autoprune = yes
```

**Configuração no pve02:**

```ini
[datapool/research-data-pve02]
  use_template = research

[template_research]
  frequently = 0
  hourly = 0
  daily = 7
  monthly = 1
  yearly = 0
  autosnap = yes
  autoprune = yes
```

**Explicação do template `research`:**

| Parâmetro | Valor | Por quê |
|---|---|---|
| `frequently` | 0 | Dados de pesquisa não mudam a cada minuto |
| `hourly` | 0 | Snapshots horários seriam excesso para este caso |
| `daily` | 7 | Janela de 7 dias para recuperar arquivos — suficiente para perceber uma exclusão acidental |
| `monthly` | 1 | Um ponto de referência mensal para problemas detectados tardiamente |
| `yearly` | 0 | Não necessário — os backups semanais de VM já cobrem longo prazo |
| `autosnap` | yes | Cria snapshots automaticamente |
| `autoprune` | yes | Remove snapshots expirados automaticamente |

### Ativar o timer do systemd

Execute localmente em cada host após configurar o respectivo dataset:

```bash
systemctl enable --now sanoid.timer
```

Verificar se está ativo:

```bash
systemctl status sanoid.timer
```

### Teste manual

Execute em cada host; confira o dataset correspondente:

```bash
# Executar manualmente para confirmar que funciona
sanoid --take-snapshots --verbose

# pve01
zfs list -t snapshot -r datapool/research-data

# pve02
zfs list -t snapshot -r datapool/research-data-pve02
```

Snapshots no pool local protegem contra erros lógicos recentes, mas não são uma cópia independente contra falha do SSD ou do host.

## 5.4. Recuperação pelo Usuário (sem intervenção do admin)

Esta recuperação pelo usuário aplica-se ao dataset do pve01, exportado via NFS. O ZFS expõe os snapshots no diretório oculto `.zfs/snapshot/` dentro do ponto de montagem; para que isso funcione via NFS, habilite a visibilidade no pve01:

### Habilitar visibilidade dos snapshots (admin — executar uma única vez)

```bash
zfs set snapdir=visible datapool/research-data
```

### Como o pesquisador recupera um arquivo

De dentro da VM, o usuário acessa diretamente os snapshots em `/mnt/research/.zfs/snapshot/`:

```bash
# Listar snapshots disponíveis
ls /mnt/research/.zfs/snapshot/

# Exemplo de saída:
# autosnap_2026-03-17_00:00:00_daily
# autosnap_2026-03-18_00:00:00_daily
# ...
# autosnap_2026-03-23_00:00:00_daily
# autosnap_2026-03-01_00:00:00_monthly

# Navegar até o snapshot desejado e copiar o arquivo
cp /mnt/research/.zfs/snapshot/autosnap_2026-03-22_00:00:00_daily/meu_projeto/dados.csv \
   /mnt/research/meu_projeto/dados.csv
```

> **Nota:** O diretório `.zfs/snapshot/` é somente-leitura. O usuário pode copiar arquivos de lá, mas não pode modificar ou excluir snapshots.

O dataset `datapool/research-data-pve02` não é exportado pelo NFS do pve01. Portanto, os exemplos de `/mnt/research/.zfs/snapshot/` não se aplicam ao pve02; a recuperação desse dataset é feita administrativamente no próprio host, conforme a seção 4.2.

---

← [[04 — Storage|04-Storage]] | [[06 — Usuários, Grupos e Permissões|06-Usuarios-Grupos-Permissoes]] →
