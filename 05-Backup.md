# 5. Backup e Snapshots

## 4.1. Job de Backup Automático (VMs)

Configurado via GUI do Proxmox (Datacenter → Backup):

| Parâmetro | Valor |
|---|---|
| **Agenda** | Todo domingo às 01:00 |
| **Seleção** | Todas as VMs e containers |
| **Storage de destino** | datapool-backups |
| **Retenção** | Últimas 4 cópias |
| **Modo** | Snapshot (padrão) |

## 4.2. ZFS Snapshots — Dados de Pesquisa

O dataset `datapool/research-data` é protegido por snapshots ZFS automatizados via **sanoid**. Isso permite recuperar arquivos deletados acidentalmente e, em último caso, fazer rollback completo do dataset.

### Comandos manuais (referência do admin)

#### Criar snapshot manual

```bash
zfs snapshot datapool/research-data@manual-$(date +%Y-%m-%d_%H%M)
```

#### Listar snapshots

```bash
zfs list -t snapshot -o name,creation,used -r datapool/research-data
```

#### Recuperar arquivo deletado (montar snapshot como somente-leitura)

```bash
# Criar ponto de montagem temporário
mkdir -p /mnt/snap-restore

# Montar snapshot específico (somente-leitura)
mount -t zfs datapool/research-data@autosnap_2026-03-23_00:00:00_daily /mnt/snap-restore

# Copiar o arquivo desejado de volta
cp /mnt/snap-restore/caminho/do/arquivo /datapool/research-data/caminho/do/arquivo

# Desmontar
umount /mnt/snap-restore
```

#### Rollback completo (⚠️ desfaz TUDO após o snapshot)

```bash
# CUIDADO: destrói todos os dados gravados DEPOIS do snapshot escolhido.
# Snapshots mais recentes que o alvo também serão destruídos.

# 1. Parar VMs/containers que usam o dataset (NFS)
# 2. Executar rollback
zfs rollback -r datapool/research-data@autosnap_2026-03-23_00:00:00_daily

# 3. Reiniciar VMs/containers
```

## 4.3. Sanoid — Snapshots Automáticos

O [sanoid](https://github.com/jimsalterjrs/sanoid) gerencia a criação e a retenção de snapshots ZFS automaticamente via cron/systemd timer.

### Instalação

```bash
apt update && apt install -y sanoid
```

> O pacote está disponível nos repositórios padrão do Debian/Proxmox.

### Configuração

Criar a pasta de configuração com `sudo mkdir -p /etc/sanoid` e criar/editar `/etc/sanoid/sanoid.conf`:

```ini
[datapool/research-data]
  use_template = research

[template_research]
  # Um snapshot por dia, mantendo os últimos 7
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

```bash
systemctl enable --now sanoid.timer
```

Verificar se está ativo:

```bash
systemctl status sanoid.timer
```

### Teste manual

```bash
# Executar manualmente para confirmar que funciona
sanoid --take-snapshots --verbose

# Verificar snapshots criados
zfs list -t snapshot -r datapool/research-data
```

## 4.4. Recuperação pelo Usuário (sem intervenção do admin)

O ZFS expõe automaticamente os snapshots no diretório oculto `.zfs/snapshot/` dentro do ponto de montagem. Para que isso funcione via NFS, é preciso habilitar a visibilidade:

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

---

← [[04 — Storage|04-Storage]] | [[06 — Usuários, Grupos e Permissões|06-Usuarios-Grupos-Permissoes]] →
