# 3. Rede e Cluster

Esta página registra as configurações básicas de rede pós-instalação para pve01 e pve02, além do procedimento para formar o cluster Proxmox VE e ingressar o segundo nó. A configuração do switch e a implantação de um QDevice permanecem como etapas próprias.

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

O `ping` valida resolução de nome e conectividade ICMP básica; por si só, não confirma o funcionamento das portas necessárias ao cluster. Antes de iniciar o procedimento descrito abaixo, verifique também o sincronismo de horário, a compatibilidade das versões Proxmox VE, a comunicação SSH e a rede Corosync.

## Criação do cluster e ingresso do pve02

O procedimento começa pelo pve01 (`172.26.3.10`), que cria o cluster. Em seguida, o pve02 (`172.26.3.11`) ingressa nesse cluster. Não crie clusters independentes nos dois nós.

### Pré-requisitos

Antes de iniciar, confirme nos dois hosts:

- Os nomes, endereços IP e resolução DNS/`/etc/hosts` estão corretos e não serão alterados durante a operação.
- As versões do Proxmox VE são compatíveis e os relógios estão sincronizados.
- A comunicação entre os nós permite TCP 22 (SSH), TCP 8006 (API do Proxmox para o join assistido pela interface web) e UDP 5405–5412 (Corosync), inclusive nas regras de firewall aplicáveis.
- O endereço escolhido para o Link 0 é alcançável e estável nos dois hosts. Na rede documentada, use `172.26.3.10` no pve01 e `172.26.3.11` no pve02. Uma rede dedicada ao Corosync é recomendável quando disponível; ela não está descrita nesta configuração.
- O pve02 não contém VMs ou containers, nem configurações locais do Proxmox que precisem ser preservadas. O join substitui as configurações do Proxmox em `/etc/pve` no nó ingressante; faça backup e planeje a recuperação antes de prosseguir se houver algo a manter.

### Criar o cluster no pve01

1. Acesse `https://172.26.3.10:8006` e autentique-se no pve01.
2. Abra **Datacenter → Cluster** e selecione **Create Cluster**.
3. Informe um nome único para o cluster. O nome não pode ser alterado depois da criação.
4. Selecione como **Link 0** o endereço de rede do pve01 `172.26.3.10` e crie o cluster. Configure outros links somente se houver redes correspondentes previamente preparadas nos nós.
5. Aguarde a tarefa terminar e confira o estado pelo Shell do pve01:

```bash
pvecm status
pvecm nodes
```

Antes de ingressar o segundo nó, confirme que o cluster está ativo e que o pve01 aparece como membro.

### Ingressar o pve02

1. No pve01, em **Datacenter → Cluster**, abra **Join Information** e selecione **Copy Information**. Trate esse conteúdo como credencial temporária: não o publique nem o inclua em arquivos de documentação.
2. Acesse `https://172.26.3.11:8006` e autentique-se no pve02.
3. Abra **Datacenter → Cluster → Join Cluster**, cole a informação copiada e forneça a senha de `root@pam` do pve01 quando solicitada.
4. Confira o fingerprint e o nó de destino antes de confirmar. Para o Link 0 local do pve02, selecione `172.26.3.11`; o endereço do pve01 deve ser `172.26.3.10`.
5. Confirme o join e aguarde a tarefa concluir. A sessão web do pve02 pode ser interrompida durante a atualização dos certificados; recarregue a página e autentique-se novamente.

### Verificações após o join

No Shell de qualquer um dos nós, confira os membros e o quorum:

```bash
pvecm status
pvecm nodes
```

O resultado esperado é a presença de pve01 e pve02 como membros e `Quorate: Yes`. A lista de nós também deve aparecer em **Datacenter → Cluster**. Se o cluster não estiver com quorum, não faça alterações de configuração; investigue primeiro a conectividade e o estado do Corosync.

Com apenas dois votos e sem QDevice, a indisponibilidade de um nó ou a perda de comunicação entre eles pode retirar o quorum e impedir alterações na configuração do cluster. O QDevice não é pré-requisito para criar o cluster nem para realizar este join; planeje-o como etapa posterior. A configuração de HA também deve ser avaliada separadamente, considerando o quorum e a política de failover.

---

← [[02 — Instalação do Proxmox|02-Instalacao-Proxmox]] | [[04 — Storage|04-Storage]] →