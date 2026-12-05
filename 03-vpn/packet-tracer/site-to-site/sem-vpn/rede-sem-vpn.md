# Rede simples sem VPN (Cisco Packet Tracer)

Rede mínima usada na apresentação para mostrar que, **sem VPN**, o pacote viaja aberto entre as duas redes: quem estiver no caminho consegue ver origem, destino e conteúdo. Ela usa os mesmos IPs da rede com VPN, para que a comparação entre as duas seja direta.

> Arquivo do Packet Tracer: `sem-vpn.pkt`

## Topologia

```
PC0 ---- Router0 ======== Router1 ---- PC1
         (Fa0/0)  (Fa0/1) (Fa0/1) (Fa0/0)
```

- Sem switches: só interessa o trecho entre as duas redes (o link entre os roteadores faz o papel da "internet").
- Equipamentos: 2 roteadores Cisco 2811 (Router0 e Router1) e 2 PCs (PC0 e PC1).

### Cabos

| Ligação | Cabo | Portas |
|---|---|---|
| PC0 ↔ Router0 | Crossover | PC FastEthernet0, Router0 Fa0/0 |
| Router0 ↔ Router1 | Crossover | Fa0/1 de cada roteador |
| PC1 ↔ Router1 | Crossover | PC FastEthernet0, Router1 Fa0/0 |

## Endereçamento

| Dispositivo | Interface | IP | Máscara | Gateway |
|---|---|---|---|---|
| PC0 | FastEthernet0 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC1 | FastEthernet0 | 192.168.20.2 | 255.255.255.0 | 192.168.20.1 |
| Router0 | Fa0/0 | 192.168.10.1 | 255.255.255.0 | n/a |
| Router0 | Fa0/1 | 10.0.0.1 | 255.255.255.252 | n/a |
| Router1 | Fa0/0 | 192.168.20.1 | 255.255.255.0 | n/a |
| Router1 | Fa0/1 | 10.0.0.2 | 255.255.255.252 | n/a |

Redes envolvidas: `192.168.10.0/24` (LAN do PC0), `192.168.20.0/24` (LAN do PC1) e `10.0.0.0/30` (link entre os roteadores).

## Configuração dos roteadores

Abra a aba **CLI** de cada roteador. Se aparecer a pergunta `Would you like to enter the initial configuration dialog?`, responda `no`.

### Router0

```
enable
configure terminal
hostname Router0
interface fa0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface fa0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
 exit
ip route 192.168.20.0 255.255.255.0 10.0.0.2
end
write memory
```

### Router1

```
enable
configure terminal
hostname Router1
interface fa0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit
interface fa0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
 exit
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end
write memory
```

Não há nenhum comando `crypto`: nesta rede não existe VPN nem criptografia.

## Verificação

Em cada roteador:

```
show ip interface brief
show ip route
```

- As duas interfaces devem aparecer `up/up`, com os IPs da tabela acima.
- A tabela de rotas deve ter uma linha `S`: no Router0, para `192.168.20.0/24` via `10.0.0.2`; no Router1, para `192.168.10.0/24` via `10.0.0.1`.

No PC0 (Desktop → Command Prompt):

```
ping 192.168.20.2
```

O primeiro pacote costuma dar timeout por causa da resolução de ARP, e os seguintes respondem. O `TTL=126` confirma que o pacote atravessou os 2 roteadores.

### Problemas encontrados na montagem

- **Cabos vermelhos:** as interfaces dos roteadores vêm desligadas. Aplique `no shutdown` e aguarde alguns segundos (no modo Realtime).
- **`Bad mask /32`:** a máscara do link entre os roteadores é `255.255.255.252` (/30), não `255.255.255.255`.
- **Comandos que não foram aplicados:** o CLI pode perder linhas ao colar blocos grandes. Confira com `show ip interface brief` e `show ip route` e aplique só o que faltou.

## Demonstração do pacote exposto

1. Rode um ping em modo Realtime antes, para resolver o ARP.
2. Mude para o modo **Simulation** e, em **Edit Filters**, deixe só **ICMP**.
3. Use **Add Simple PDU** (envelope fechado) de PC0 para PC1.
4. Avance até o envelope chegar ao link entre os roteadores e clique nele.
5. Abra o **PDU Details** (aba Outbound PDU Details, no Router0).

O que aparece, sem VPN:

| Campo | Valor |
|---|---|
| IP de origem | 192.168.10.2 (PC0) |
| IP de destino | 192.168.20.2 (PC1) |
| Protocolo (PRO) | `0x01` (ICMP) |
| Camada ICMP | Visível (tipo 8, ID, sequência) |

Ou seja, quem estiver no meio do caminho vê **quem fala com quem** e **o conteúdo**.

## Comparação com a rede com VPN

Observando o mesmo ponto (saída do Router0 pelo link Fa0/1):

| Campo | Sem VPN | Com VPN (IPsec) |
|---|---|---|
| IP de origem e destino | 192.168.10.2 → 192.168.20.2 | 10.0.0.1 → 10.0.0.2 (IPs dos roteadores) |
| Protocolo (PRO) | `0x01` (ICMP) | `0x32` (50 em decimal = ESP) |
| Camada ICMP | Visível | Não aparece (fica dentro do ESP, cifrada) |
| Cabeçalho ESP | Não existe | Aparece (SPI, número de sequência e dados cifrados) |

Com a VPN, o atacante ainda vê os IPs dos dois roteadores (eles são necessários para rotear o pacote), mas não vê os IPs dos PCs nem o conteúdo.

## Referência

- Configuração da rede com VPN: ver o documento de comandos de VPN em cada roteador, neste repositório.
- Vídeo de referência da configuração da VPN: https://www.youtube.com/watch?v=3_rz0Kwhfh8
