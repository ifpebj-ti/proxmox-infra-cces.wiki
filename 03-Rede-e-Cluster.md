# 3. Rede e Cluster

Esta página registra as configurações básicas de rede pós-instalação para pve01 e pve02. A configuração do switch, a criação/entrada no cluster e o QDevice serão documentados em uma etapa futura.

## Endereçamento dos hosts

| Host | Endereço IPv4 | Prefixo | Gateway | DNS |
|---|---|---|---|---|
| pve01 | `172.26.3.10` | `/24` | `172.26.3.1` | `172.26.3.1` |
| pve02 | `172.26.3.11` | `/24` | `172.26.3.1` | `172.26.3.1` |

Os dois hosts pertencem à rede `172.26.3.0/24` do IFPE Campus Belo Jardim. O nome curto de cada host é `pve01` ou `pve02`; os FQDNs institucionais usados nesta documentação são `pve01.cces.belojardim.ifpe.edu.br` e `pve02.cces.belojardim.ifpe.edu.br`.

## Bridge de gerenciamento

Ambos os hosts usam a bridge `vmbr0`, associada à interface física `nic0`. Confirme o nome da interface física em cada host antes de aplicar qualquer configuração:

```bash
ip -br link
ip -br address
```

Se a interface não aparecer como `nic0`, substitua o nome nos passos abaixo pelo nome efetivamente apresentado pelo host. Uma configuração de referência em `/etc/network/interfaces` para cada host é:

**pve01**

```text
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 172.26.3.10/24
        gateway 172.26.3.1
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0
```

**pve02**

```text
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 172.26.3.11/24
        gateway 172.26.3.1
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0
```

> Aplique mudanças de rede pela interface web em **Node → System → Network** ou com acesso local/console disponível. Uma configuração incorreta pode interromper o acesso remoto ao host. Preserve as demais interfaces e opções que já existam no arquivo; os exemplos acima mostram somente a configuração mínima da bridge de gerenciamento.

## DNS do host

Configure `172.26.3.1` como servidor DNS em **Node → System → DNS**. Confira o resultado no host:

```bash
cat /etc/resolv.conf
getent hosts pve01.cces.belojardim.ifpe.edu.br
getent hosts pve02.cces.belojardim.ifpe.edu.br
```

## Resolução local entre os nós

Adicione as duas associações a `/etc/hosts` **em ambos os hosts**, mantendo também as entradas locais existentes, como `localhost`:

```text
172.26.3.10 pve01.cces.belojardim.ifpe.edu.br pve01
172.26.3.11 pve02.cces.belojardim.ifpe.edu.br pve02
```

Use os FQDNs institucionais já publicados na tabela de acesso. Evite o sufixo `.local` para esses nomes: ele é reservado para Multicast DNS e pode ser resolvido de forma diferente do DNS unicast.

## Verificações pós-instalação

Execute em cada host e confirme que os resultados correspondem ao próprio nó:

```bash
hostname -f
ip -br address show vmbr0
ip route
cat /etc/resolv.conf
```

Depois, teste o outro host a partir de cada nó:

```bash
# No pve01, teste o pve02
getent hosts pve02
ping -c 3 172.26.3.11
ping -c 3 pve02

# No pve02, teste o pve01
getent hosts pve01
ping -c 3 172.26.3.10
ping -c 3 pve01
```

O `ping` valida resolução de nome e conectividade ICMP básica; por si só, não confirma o funcionamento das portas necessárias ao cluster. A futura etapa de cluster deverá também verificar sincronismo de horário, compatibilidade das versões Proxmox VE, comunicação SSH e rede Corosync antes de iniciar o join.

---

← [[02 — Instalação do Proxmox|02-Instalacao-Proxmox]] | [[04 — Storage|04-Storage]] →