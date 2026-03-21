# 4. Job de Backup Automático

Configurado via GUI do Proxmox (Datacenter → Backup):

| Parâmetro | Valor |
|---|---|
| **Agenda** | Todo domingo às 01:00 |
| **Seleção** | Todas as VMs e containers |
| **Storage de destino** | datapool-backups |
| **Retenção** | Últimas 4 cópias |
| **Modo** | Snapshot (padrão) |

---

← [[03 — Storage|03-Storage]] | [[05 — Usuários, Grupos e Permissões|05-Usuarios-Grupos-Permissoes]] →
