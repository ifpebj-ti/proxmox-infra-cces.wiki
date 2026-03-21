# 7. Compartilhamento de Dados de Pesquisa (NFS)

## 7.1. Visão geral

O dataset ZFS `datapool/research-data` (SSD 20TB) é compartilhado com as VMs via **NFS (Network File System)**. Isso permite que pesquisadores e alunos acessem um diretório centralizado de dados diretamente de dentro de suas VMs, sem precisar copiar arquivos entre máquinas.

```
┌─────────────────────────────────────────────────────────┐
│                   Host Proxmox (pve01)                   │
│                                                          │
│  /datapool/research-data (ZFS, ZSTD, 20TB)              │
│  │                                                       │
│  └── NFS Server ──→ 192.168.10.0/24                    │
│                                                          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  VM pesquisador.ana         VM pesquisador.ext.carlos    │
│  ┌─────────────────┐       ┌─────────────────┐         │
│  │ /mnt/research   │       │ /mnt/research   │         │
│  │ (NFS mount)     │       │ (NFS mount)     │         │
│  └─────────────────┘       └─────────────────┘         │
│                                                          │
│  VM aluno.maria                                          │
│  ┌─────────────────┐                                    │
│  │ /mnt/research   │                                    │
│  │ (NFS mount)     │                                    │
│  └─────────────────┘                                    │
└─────────────────────────────────────────────────────────┘
```

> **Nota:** Todas as VMs na rede `192.168.10.0/24` podem montar o compartilhamento — tanto pesquisadores quanto alunos. O controle de acesso a GPU é feito pelo Proxmox (Resource Mappings); o acesso a dados é via NFS.

## 7.2. Configuração do servidor NFS no host Proxmox

### Passo 1 — Instalar o servidor NFS

```bash
apt update
apt install nfs-kernel-server -y
systemctl enable nfs-kernel-server
systemctl start nfs-kernel-server
```

### Passo 2 — Criar grupo compartilhado para permissões

Para que os usuários dentro das VMs possam ler e escrever no compartilhamento sem precisar ser root, foi criado um grupo dedicado no host:

```bash
groupadd -g 1100 research
```

### Passo 3 — Ajustar permissões do diretório

```bash
chown root:research /datapool/research-data
chmod 2775 /datapool/research-data
```

| Permissão | Significado |
|---|---|
| `2` (setgid) | Novos arquivos e pastas criados dentro do diretório herdam automaticamente o grupo `research` |
| `7` (owner — root) | Leitura + escrita + execução |
| `7` (group — research) | Leitura + escrita + execução |
| `5` (others) | Leitura + execução (sem escrita) |

> **O setgid (2) é fundamental:** Garante que todos os arquivos e subdiretórios criados por qualquer VM herdem o grupo `research`, mantendo as permissões consistentes para todos os usuários.

### Passo 4 — Configurar o export NFS

```bash
nano /etc/exports
```

Conteúdo:

```
/datapool/research-data 192.168.10.0/24(rw,sync,no_subtree_check,all_squash,anonuid=0,anongid=1100)
```

| Parâmetro | Função |
|---|---|
| `/datapool/research-data` | Diretório compartilhado |
| `192.168.10.0/24` | Apenas máquinas na rede local do servidor podem acessar |
| `rw` | Leitura e escrita |
| `sync` | Escritas confirmadas em disco antes de responder ao cliente (mais seguro) |
| `no_subtree_check` | Melhora performance e confiabilidade |
| `all_squash` | Mapeia **todos** os usuários das VMs para o usuário/grupo anônimo definido abaixo |
| `anonuid=0` | Usuário anônimo mapeado para `root` (uid 0) no host |
| `anongid=1100` | Grupo anônimo mapeado para `research` (gid 1100) no host |

> **Por que `all_squash`?** Cada VM pode ter usuários com UIDs diferentes. O `all_squash` garante que, independentemente do usuário logado na VM, o acesso ao NFS é feito como `root:research` no host. Combinado com o setgid no diretório, todos os arquivos ficam com o grupo `research` e permissão de escrita para o grupo.

### Passo 5 — Aplicar e verificar

```bash
exportfs -ra
exportfs -v
```

Saída esperada:

```
/datapool/research-data
                192.168.10.0/24(sync,wdelay,hide,no_subtree_check,anonuid=0,anongid=1100,sec=sys,rw,secure,root_squash,all_squash)
```

### Passo 6 — Verificar que o serviço NFS está ativo

```bash
systemctl status nfs-kernel-server
```

## 7.3. Guia do usuário: Como acessar os dados de pesquisa na VM

Este guia é para **todos os usuários** (pesquisadores e alunos) que desejam acessar o diretório compartilhado de dados de pesquisa de dentro de suas VMs.

### Passo 1 — Instalar o cliente NFS

Dentro da VM (Ubuntu/Debian):

```bash
sudo apt update
sudo apt install nfs-common -y
```

Dentro da VM (RHEL/Fedora):

```bash
sudo dnf install nfs-utils -y
```

### Passo 2 — Criar o ponto de montagem

```bash
sudo mkdir -p /mnt/research
```

### Passo 3 — Montar o compartilhamento (teste manual)

```bash
sudo mount -t nfs 192.168.10.134:/datapool/research-data /mnt/research
```

### Passo 4 — Verificar se montou

```bash
df -h | grep research
```

Saída esperada:

```
192.168.10.134:/datapool/research-data   19T     0   19T   0% /mnt/research
```

### Passo 5 — Testar leitura e escrita

```bash
# Criar arquivo de teste (sem sudo — usuário normal)
echo "Teste NFS - $(date)" > /mnt/research/teste-nfs.txt

# Ler o arquivo
cat /mnt/research/teste-nfs.txt

# Verificar permissões
ls -la /mnt/research/teste-nfs.txt

# Remover arquivo de teste
rm /mnt/research/teste-nfs.txt
```

> ✅ **A escrita funciona com o usuário normal da VM**, sem necessidade de `sudo` ou `su`. Isso é possível graças à configuração `all_squash` + `anongid=1100` + setgid no diretório do host.

### Passo 6 — Configurar montagem automática no boot

Para que o compartilhamento seja montado automaticamente toda vez que a VM iniciar:

```bash
sudo nano /etc/fstab
```

Adicione a seguinte linha ao final:

```
192.168.10.134:/datapool/research-data /mnt/research nfs defaults,_netdev 0 0
```

| Parâmetro | Função |
|---|---|
| `defaults` | Opções padrão (rw, suid, dev, exec, auto, nouser, async) |
| `_netdev` | Aguarda a rede estar disponível antes de tentar montar (essencial para NFS) |

Testar a configuração do fstab sem reiniciar:

```bash
sudo umount /mnt/research
sudo mount -a
df -h | grep research
```

Se o compartilhamento aparecer, a configuração do fstab está correta e funcionará automaticamente nos próximos boots.

### Resumo dos comandos para configuração rápida

Para copiar e colar de uma vez dentro de uma VM nova (Ubuntu/Debian):

```bash
# Instalar cliente NFS, criar ponto de montagem e montar
sudo apt update && sudo apt install nfs-common -y
sudo mkdir -p /mnt/research
sudo mount -t nfs 192.168.10.134:/datapool/research-data /mnt/research

# Configurar montagem automática no boot
echo "192.168.10.134:/datapool/research-data /mnt/research nfs defaults,_netdev 0 0" | sudo tee -a /etc/fstab

# Verificar
df -h | grep research
```

## 7.4. Acesso em containers LXC (alternativa ao NFS)

Para containers LXC, o acesso ao `research-data` pode ser feito via **bind mount** em vez de NFS, com melhor performance (acesso direto ao filesystem do host):

Adicionar ao arquivo de configuração do container no host:

```bash
# /etc/pve/lxc/<ID>.conf
mp0: /datapool/research-data,mp=/mnt/research
```

> **Nota:** Bind mounts funcionam **apenas em containers LXC**, não em VMs. Para VMs, use NFS conforme descrito acima.

## 7.5. Boas práticas para organização dos dados

Recomenda-se criar subdiretórios dentro de `/mnt/research` para organizar os dados por projeto ou equipe:

```
/mnt/research/
├── projeto-ml-visao/           ← Projeto de Machine Learning
│   ├── datasets/
│   ├── modelos/
│   └── resultados/
├── projeto-nlp/                ← Projeto de NLP
│   ├── corpus/
│   ├── embeddings/
│   └── logs/
├── datasets-compartilhados/    ← Datasets usados por vários projetos
└── tmp/                        ← Arquivos temporários
```

> **Atenção:** O compartilhamento NFS é acessível por **todas as VMs** na rede. Não armazene dados sensíveis ou credenciais no diretório compartilhado. Para dados que precisam de isolamento, use o disco local da VM.

---

← [[06 — GPU Passthrough|06-GPU-Passthrough]] | [[Home]]
