# 6. Usuários, Grupos, Permissões e Roles

## 6.1. Visão geral da arquitetura de acesso

```
┌──────────────────────────────────────────────────────────────┐
│                        PROXMOX VE                            │
│                                                              │
│  REALMS:                                                     │
│  ├── pam (Linux)   → Admins (acesso SSH + GUI)              │
│  └── pve (Proxmox) → Pesquisadores, Alunos, Serviço        │
│                                                              │
│  GROUPS & ROLES:                                             │
│  ├── admins ────────────→ Administrator em /                │
│  │   ├── elton@pam                                          │
│  │   ├── hitalo@pam                                         │
│  │   └── jailson@pam                                        │
│  │                                                           │
│  ├── researchers-internal → InternalResearcherRole          │
│  │   │                      em /pool/researchers             │
│  │   └── (pesquisadores funcionários do instituto)           │
│  │                                                           │
│  ├── researchers-external → ExternalResearcherRole          │
│  │   │                      em /pool/researchers             │
│  │   └── (pesquisadores visitantes/colaboradores)            │
│  │                                                           │
│  └── students ──────────→ StudentRole em /pool/students     │
│      └── (alunos)                                            │
│                                                              │
│  RESOURCE POOLS:                                             │
│  ├── researchers → VMs/CTs de pesquisa (com acesso a GPU)   │
│  └── students    → VMs/CTs de alunos (sem GPU)              │
│                                                              │
│  SERVICE ACCOUNTS:                                           │
│  ├── terraform-research@pve  → Token: terraform             │
│  └── terraform-students@pve  → Token: terraform             │
│                                                              │
│  API TOKENS (Terraform):                                     │
│  ├── elton@pam!terraform                                    │
│  ├── hitalo@pam!terraform                                   │
│  ├── jailson@pam!terraform                                  │
│  ├── terraform-research@pve!terraform                       │
│  └── terraform-students@pve!terraform                       │
│                                                              │
│  GPUs INSTALADAS:                                            │
│  ├── pve01: RTX 4060 x2                                      │
│  └── pve02: RTX 5060 Ti x2                                   │
│  GPU ACCESS:                                                 │
│  ├── admins               → acesso total                    │
│  ├── researchers-internal → use + modify mappings           │
│  └── researchers-external → use only                        │
│  (alunos NÃO têm acesso a GPU)                              │
└──────────────────────────────────────────────────────────────┘
```

Após a formação do cluster, usuários Proxmox, grupos, roles, pools, ACLs, tokens e configurações de realm são compartilhados por `/etc/pve`. Cadastre ou altere esses itens uma única vez pela GUI de qualquer nó com quorum. Contas Linux usadas pelo realm `pam`, incluindo as dos administradores, continuam locais a cada host. As definições de storage são compartilhadas, mas os dados e a configuração de hardware/VFIO permanecem locais; Resource Mappings e suas ACLs são cluster-wide.

## 6.2. Realms (Autenticação)

| Realm | Uso | Justificativa |
|---|---|---|
| **pam** (Linux PAM) | Admins (Elton, Hítalo, Jailson) | Permite acesso SSH ao host + GUI do Proxmox |
| **pve** (Proxmox VE) | Pesquisadores, alunos e contas de serviço | Isolado ao GUI/API do Proxmox (mais seguro) |

## 6.3. Grupos

Criados em: **Datacenter → Permissions → Groups → Create**

| Grupo | Comentário |
|---|---|
| `admins` | Administradores — Professores e TI |
| `researchers-internal` | Pesquisadores internos — Funcionários do instituto |
| `researchers-external` | Pesquisadores externos — Visitantes e colaboradores |
| `students` | Alunos — Criação e gerenciamento de VMs/CTs |

## 6.4. Resource Pools

Criados em: **Datacenter → Resource Pool → Create**

| Pool | Comentário | Quem acessa |
|---|---|---|
| `researchers` | Pool de recursos de pesquisa (acesso a GPU) | researchers-internal + researchers-external |
| `students` | Pool de recursos dos alunos | students |

## 6.5. Roles (Papéis)

Criadas em: **Datacenter → Permissions → Roles → Create**

### 6.5.1. StudentRole

Role para alunos. Permite criar e gerenciar VMs/CTs, mas **sem acesso a GPU** e sem funcionalidades avançadas.

```
Datastore.AllocateSpace
Datastore.Audit
Pool.Allocate
Pool.Audit
SDN.Use
VM.Allocate
VM.Audit
VM.Backup
VM.Config.CDROM
VM.Config.CPU
VM.Config.Disk
VM.Config.HWType
VM.Config.Memory
VM.Config.Network
VM.Config.Options
VM.Console
VM.GuestAgent.Execute
VM.GuestAgent.Modify
VM.Monitor
VM.PowerMgmt
VM.Snapshot
```

### 6.5.2. ExternalResearcherRole

Role para pesquisadores externos. Tudo do StudentRole **mais** acesso a GPU (usar mapeamentos) e clonagem de VMs.

Privilégios adicionais em relação ao StudentRole:
- `Mapping.Audit` — ver mapeamentos de GPU/USB
- `Mapping.Use` — usar GPUs e dispositivos USB mapeados nas VMs
- `VM.Clone` — clonar VMs (útil para replicar ambientes de pesquisa)

```
Datastore.AllocateSpace
Datastore.Audit
Mapping.Audit
Mapping.Use
Pool.Allocate
Pool.Audit
SDN.Use
VM.Allocate
VM.Audit
VM.Backup
VM.Clone
VM.Config.CDROM
VM.Config.CPU
VM.Config.Disk
VM.Config.HWType
VM.Config.Memory
VM.Config.Network
VM.Config.Options
VM.Console
VM.GuestAgent.Execute
VM.GuestAgent.Modify
VM.Monitor
VM.PowerMgmt
VM.Snapshot
```

### 6.5.3. InternalResearcherRole

Role para pesquisadores internos (funcionários). Tudo do ExternalResearcherRole **mais** criação de templates, modificação de mapeamentos de GPU e migração de VMs.

Privilégios adicionais em relação ao ExternalResearcherRole:
- `Datastore.AllocateTemplate` — criar templates a partir de VMs
- `Mapping.Modify` — criar/editar mapeamentos de GPU/USB
- `VM.Migrate` — migrar VMs entre nós (para expansão futura)

```
Datastore.AllocateSpace
Datastore.AllocateTemplate
Datastore.Audit
Mapping.Audit
Mapping.Modify
Mapping.Use
Pool.Allocate
Pool.Audit
SDN.Use
VM.Allocate
VM.Audit
VM.Backup
VM.Clone
VM.Config.CDROM
VM.Config.CPU
VM.Config.Disk
VM.Config.HWType
VM.Config.Memory
VM.Config.Network
VM.Config.Options
VM.Console
VM.GuestAgent.Execute
VM.GuestAgent.Modify
VM.Migrate
VM.Monitor
VM.PowerMgmt
VM.Snapshot
```
### 6.5.4. TemplateCloneRole

Role para students e researchers. Permite clonar o template para aplicação do cloud-init. Use exatamente esse ID ao criar a role e nas ACLs abaixo.

```
VM.Clone
VM.Audit
```

### 6.5.5. Comparativo de permissões entre roles

| Permissão | Student | External Researcher | Internal Researcher |
|---|---|---|---|
| Criar/gerenciar VMs e CTs | ✅ | ✅ | ✅ |
| Snapshots e backups | ✅ | ✅ | ✅ |
| QEMU Guest Agent | ✅ | ✅ | ✅ |
| Usar GPU (Mapping.Use) | ❌ | ✅ | ✅ |
| Ver mapeamentos (Mapping.Audit) | ❌ | ✅ | ✅ |
| Clonar VMs | ❌ | ✅ | ✅ |
| Criar templates | ❌ | ❌ | ✅ |
| Modificar mapeamentos GPU/USB | ❌ | ❌ | ✅ |
| Migrar VMs | ❌ | ❌ | ✅ |

## 6.6. Usuários

### 6.6.1. Usuários administrativos (realm PAM)

O registro do usuário `@pam` no Proxmox é cluster-wide, mas a conta Linux e sua senha são locais. Verifique e crie as contas em cada nó no qual os administradores precisarão autenticar via PAM ou SSH. Não repita `useradd` para contas que já existam.

```bash
# Execute em cada host. Cria e solicita senha apenas para contas ausentes.
for user in elton hitalo jailson; do
	if ! getent passwd "$user" >/dev/null; then
		useradd -m -s /bin/bash "$user"
		passwd "$user"
	fi
done
```

Depois que as contas Linux existirem nos nós necessários, registre cada usuário uma única vez no cluster via **Datacenter → Permissions → Users → Add**:

| Campo | Elton | Hítalo | Jailson |
|---|---|---|---|
| User name | `elton` | `hitalo` | `jailson` |
| Realm | Linux PAM | Linux PAM | Linux PAM |
| Group | `admins` | `admins` | `admins` |
| Expire | never | never | never |
| Enabled | ✅ | ✅ | ✅ |

### 6.6.2. Pesquisadores (realm PVE)

Criados via **Datacenter → Permissions → Users → Add**:

| Campo | Interno (exemplo) | Externo (exemplo) |
|---|---|---|
| User name | `pesquisador.ana` | `pesquisador.ext.carlos` |
| Realm | Proxmox VE authentication server | Proxmox VE authentication server |
| Group | `researchers-internal` | `researchers-external` |
| Expire | never | `2026-12-31` (final do período) |
| Enabled | ✅ | ✅ |

> **Convenção de nomes:** Pesquisadores externos usam o prefixo `ext.` para fácil identificação visual.

> **Expiração:** Pesquisadores externos têm data de expiração configurada conforme o período de colaboração. A conta é desabilitada automaticamente ao expirar.

### 6.6.3. Alunos (realm PVE)

| Campo | Exemplo |
|---|---|
| User name | `aluno.maria` |
| Realm | Proxmox VE authentication server |
| Group | `students` |
| Expire | `2026-12-31` (final do semestre/ano) |
| Enabled | ✅ |

> **Expiração:** Contas de alunos sempre têm data de expiração. Renovar conforme necessário.

### 6.6.4. Contas de serviço (Terraform)

| Campo | Terraform Research | Terraform Students |
|---|---|---|
| User name | `terraform-research` | `terraform-students` |
| Realm | Proxmox VE authentication server | Proxmox VE authentication server |
| Group | `researchers-internal` | `students` |
| Expire | never | never |
| Comment | Conta de serviço Terraform — Pesquisadores | Conta de serviço Terraform — Alunos |

## 6.7. Permissões (ACLs)

As ACLs ficam na configuração do cluster. Configure cada entrada uma única vez em **Datacenter → Permissions → Add → Group Permission**, conectando-se a qualquer nó com quorum. ACLs para um storage são vinculadas ao ID do storage; a permissão em `datapool-templates` não concede acesso automaticamente a `datapool-templates-pve02`.

### Grupo `admins`:

| Path | Role | Propagate |
|---|---|---|
| `/` | `Administrator` | ✅ |

### Grupo `researchers-internal`:

| Path | Role | Propagate |
|---|---|---|
| `/pool/researchers` | `InternalResearcherRole` | ✅ |
| `/storage/local-zfs` | `InternalResearcherRole` | ✅ |
| `/storage/datapool-templates` | `InternalResearcherRole` | ✅ |
| `/storage/datapool-templates-pve02` | `InternalResearcherRole` | ✅ |
| `/sdn/zones/localnetwork` | `InternalResearcherRole` | ✅ |
| `/mapping/pci` | `InternalResearcherRole` | ✅ |
| `/mapping/usb` | `InternalResearcherRole` | ✅ |
| `/vms/9000` | `TemplateCloneRole` | ✅ |

### Grupo `researchers-external`:

| Path | Role | Propagate |
|---|---|---|
| `/pool/researchers` | `ExternalResearcherRole` | ✅ |
| `/storage/local-zfs` | `ExternalResearcherRole` | ✅ |
| `/storage/datapool-templates` | `ExternalResearcherRole` | ✅ |
| `/storage/datapool-templates-pve02` | `ExternalResearcherRole` | ✅ |
| `/sdn/zones/localnetwork` | `ExternalResearcherRole` | ✅ |
| `/mapping/pci` | `ExternalResearcherRole` | ✅ |
| `/mapping/usb` | `ExternalResearcherRole` | ✅ |
| `/vms/9000` | `TemplateCloneRole` | ✅ |

### Grupo `students`:

| Path | Role | Propagate |
|---|---|---|
| `/pool/students` | `StudentRole` | ✅ |
| `/storage/local-zfs` | `StudentRole` | ✅ |
| `/storage/datapool-templates` | `StudentRole` | ✅ |
| `/storage/datapool-templates-pve02` | `StudentRole` | ✅ |
| `/sdn/zones/localnetwork` | `StudentRole` | ✅ |
| `/vms/9000` | `TemplateCloneRole` | ✅ |

> **Nota:** O grupo `students` **não** possui permissão em `/mapping/pci` nem `/mapping/usb` — alunos não têm acesso a GPU nem a dispositivos USB mapeados.

Os storages de backup têm IDs próprios (`datapool-backups` e `datapool-backups-pve02`). Se pesquisadores ou alunos também precisarem iniciar backups manualmente, navegar/restaurar backups ou alocar dados nesses storages, conceda as permissões apropriadas nos respectivos caminhos `/storage/<storage-id>`. A permissão no pool de VMs não concede acesso ao storage automaticamente. Mantenha cada ACL limitada ao storage e aos grupos previstos pela política de acesso.

## 6.8. API Tokens

Criados em: **Datacenter → Permissions → API Tokens → Add**

### Tokens dos administradores (Terraform):

| User | Token ID | Privilege Separation | Expire |
|---|---|---|---|
| `elton@pam` | `terraform` | ❌ Desmarcado | never |
| `hitalo@pam` | `terraform` | ❌ Desmarcado | never |
| `jailson@pam` | `terraform` | ❌ Desmarcado | never |

### Tokens de serviço:

| User | Token ID | Privilege Separation | Expire |
|---|---|---|---|
| `terraform-research@pve` | `terraform` | ❌ Desmarcado | never |
| `terraform-students@pve` | `terraform` | ❌ Desmarcado | never |

> ⚠️ **IMPORTANTE:** O secret de cada token só é exibido uma vez no momento da criação. Deve ser copiado e armazenado em local seguro imediatamente.

## 6.9. TFA (Two-Factor Authentication)

| Quem | TFA | Tipo |
|---|---|---|
| Admins (Elton, Hítalo, Jailson) | **Obrigatório** | TOTP (Google Authenticator, Authy, etc.) |
| Pesquisadores internos | **Recomendado** | TOTP |
| Pesquisadores externos | **Recomendado** | TOTP |
| Alunos | **Recomendado** | TOTP |
| Contas de serviço (terraform-*) | Sem TFA | API tokens não suportam TFA interativo |

### Como configurar o TFA (cada usuário faz no seu primeiro login):

1. Login no Proxmox com a conta pessoal
2. Canto superior direito → nome do usuário → **TFA**
3. **Add** → **TOTP**
4. Escanear QR code com app autenticador
5. Digitar código de verificação → **Add**

### Para forçar TFA no realm PAM (apenas para admins):

> ⚠️ **Só fazer após TODOS os admins terem configurado o TOTP.**

1. **Datacenter → Permissions → Realms**
2. Selecione **pam** → **Edit**
3. TFA: **TOTP**
4. **OK**

## 6.10. Nota importante: `root@pam` vs. usuários com role `Administrator`

O Proxmox possui uma distinção importante entre o superusuário `root@pam` e outros usuários com a role `Administrator`:

| Ação | `root@pam` | Usuário com role `Administrator` |
|---|---|---|
| Criar/gerenciar VMs e CTs | ✅ | ✅ |
| Gerenciar storages | ✅ | ✅ |
| Gerenciar rede | ✅ | ✅ |
| Acessar shell do host | ✅ | ✅ |
| **Modificar permissões/ACLs** | ✅ | ❌ |
| **Criar/editar roles** | ✅ | ❌ |
| **Gerenciar realms** | ✅ | ❌ |

> **Boa prática adotada:** O `root@pam` é utilizado **exclusivamente** para gerenciamento de permissões, roles, ACLs e realms. Todas as demais tarefas administrativas do dia a dia (VMs, storage, rede, etc.) são realizadas com as contas pessoais dos administradores (`elton@pam`, `hitalo@pam`, `jailson@pam`). Isso garante rastreabilidade de ações e segue o princípio de menor privilégio.

## 6.11. QEMU Guest Agent

O QEMU Guest Agent deve ser instalado **dentro de cada VM** para permitir comunicação direta entre o Proxmox e o sistema operacional da VM.

### Funcionalidades habilitadas pelo Guest Agent:

| Funcionalidade | Sem Guest Agent | Com Guest Agent |
|---|---|---|
| Desligamento limpo (shutdown) | Sinal ACPI (pode falhar) | ✅ Desliga o SO corretamente |
| Snapshots consistentes | ❌ Dados podem ficar inconsistentes | ✅ Congela filesystem antes do snapshot |
| Ver IP da VM no Proxmox | ❌ | ✅ |
| Trim/Discard em discos virtuais | ❌ | ✅ Libera espaço no storage |
| Executar comandos remotamente | ❌ Precisa SSH | ✅ Via API/GUI do Proxmox |

### Instalação dentro das VMs:

```bash
# Debian/Ubuntu
apt install qemu-guest-agent -y
systemctl enable qemu-guest-agent
systemctl start qemu-guest-agent

# RHEL/Fedora
dnf install qemu-guest-agent -y
systemctl enable qemu-guest-agent
systemctl start qemu-guest-agent
```

Na configuração da VM no Proxmox: **Options → QEMU Guest Agent → Enabled ✅**

> Os privilégios `VM.GuestAgent.Execute` e `VM.GuestAgent.Modify` foram adicionados a todas as roles customizadas para que todos os usuários possam utilizar as funcionalidades do Guest Agent.

---

← [[05 — Backup|05-Backup]] | [[07 — GPU Passthrough|07-GPU-Passthrough]] →
