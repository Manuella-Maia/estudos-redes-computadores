# Configuração da VPN IPsec site-to-site (Cisco Packet Tracer)

Comandos usados para configurar a VPN IPsec entre os dois roteadores, protegendo o tráfego entre as redes `192.168.10.0/24` e `192.168.20.0/24`.

> Vídeo de referência: https://www.youtube.com/watch?v=3_rz0Kwhfh8

## Topologia e endereçamento

Mesma base da rede sem VPN (ver `rede-sem-vpn.md`), com os endereços e as rotas já configurados antes de aplicar a VPN.

| Roteador | Rede local | IP do link (Fa0/1) | Peer (outro lado) |
|---|---|---|---|
| Roteador 1 | 192.168.10.0/24 | 10.0.0.1 | 10.0.0.2 |
| Roteador 2 | 192.168.20.0/24 | 10.0.0.2 | 10.0.0.1 |

> No Packet Tracer, o Roteador 1 corresponde ao **Router0** e o Roteador 2 ao **Router1**. Confira no seu arquivo se essa correspondência está certa.

## Configuração

Os dois roteadores usam os mesmos parâmetros de segurança. O que muda é o endereço do peer e o sentido da ACL.

### Roteador 1

```
enable
configure terminal

! Fase 1 (ISAKMP): autenticação e proteção da negociação
crypto isakmp policy 10
 authentication pre-share
 hash sha
 encryption aes 256
 group 2
 lifetime 86400
 exit
crypto isakmp key toor address 10.0.0.2

! Fase 2 (IPsec): como o tráfego de dados será protegido
crypto ipsec transform-set TSET esp-aes esp-sha-hmac

! Tráfego a proteger: rede 1 -> rede 2
access-list 101 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255

! Mapa criptográfico: junta peer, ACL e transform-set
crypto map CMAP 10 ipsec-isakmp
 set peer 10.0.0.2
 match address 101
 set transform-set TSET
 exit

! Aplica na interface que vai para o Roteador 2
interface fa0/1
 crypto map CMAP
 exit
do wr
```

### Roteador 2

```
enable
configure terminal

! Fase 1 (ISAKMP)
crypto isakmp policy 10
 authentication pre-share
 hash sha
 encryption aes 256
 group 2
 lifetime 86400
 exit
crypto isakmp key toor address 10.0.0.1

! Fase 2 (IPsec)
crypto ipsec transform-set TSET esp-aes esp-sha-hmac

! Tráfego a proteger: rede 2 -> rede 1
access-list 101 permit ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255

! Mapa criptográfico
crypto map CMAP 10 ipsec-isakmp
 set peer 10.0.0.1
 match address 101
 set transform-set TSET
 exit

! Aplica na interface que vai para o Roteador 1
interface fa0/1
 crypto map CMAP
 exit
do wr
```

Os blocos precisam ser **espelhados**: a chave (`toor`), a policy e o transform-set têm de ser idênticos nos dois lados. Só mudam o peer, o endereço da chave e a ACL (que inverte origem e destino).

## O que cada comando faz

| Comando | Função |
|---|---|
| `crypto isakmp policy 10` | Cria a política da fase 1 (negociação do túnel) |
| `authentication pre-share` | Os roteadores se autenticam com uma chave pré-compartilhada |
| `hash sha` | Algoritmo de integridade usado na negociação |
| `encryption aes 256` | Criptografia AES de 256 bits na negociação |
| `group 2` | Grupo Diffie-Hellman usado na troca de chaves |
| `lifetime 86400` | Validade da associação de segurança, em segundos (24 horas) |
| `crypto isakmp key toor address <IP>` | Define a chave pré-compartilhada e o peer a que ela se aplica |
| `crypto ipsec transform-set TSET esp-aes esp-sha-hmac` | Fase 2: o ESP cifra com AES e garante integridade e autenticidade com SHA-HMAC |
| `access-list 101 permit ip ...` | Define o tráfego interessante, ou seja, o que deve entrar no túnel |
| `crypto map CMAP 10 ipsec-isakmp` | Cria o mapa criptográfico, que junta peer, ACL e transform-set |
| `set peer` | IP do roteador na outra ponta do túnel |
| `match address 101` | Liga a ACL ao mapa |
| `set transform-set TSET` | Liga o transform-set ao mapa |
| `crypto map CMAP` (na interface) | Ativa a VPN na interface de saída |
| `do wr` | Salva a configuração |

> A chave `toor` serve para a demonstração. Em um ambiente real, use chaves longas e únicas ou certificados.

## Verificação

Gere tráfego antes (por exemplo, `ping 192.168.20.2` do PC0). O primeiro pacote pode dar timeout enquanto o túnel é negociado.

```
show crypto isakmp sa
show crypto ipsec sa
```

- `show crypto isakmp sa`: mostra a associação da fase 1. O estado esperado é `QM_IDLE`.
- `show crypto ipsec sa`: mostra a fase 2, com os contadores `#pkts encrypt` e `#pkts decrypt`, que aumentam a cada ping e provam que o tráfego está sendo cifrado e decifrado.

### Ver o pacote protegido no Packet Tracer

No modo Simulation, com filtros **ICMP** e **ISAKMP**, clique no envelope na saída do Roteador 1 (Outbound PDU Details):

| Campo | Sem VPN | Com VPN |
|---|---|---|
| IPs de origem e destino | 192.168.10.2 → 192.168.20.2 | 10.0.0.1 → 10.0.0.2 |
| Protocolo (PRO) | `0x01` (ICMP) | `0x32` (ESP) |
| Cabeçalho ESP | Não existe | Aparece (SPI, sequência e dados cifrados) |

Os pacotes **ISAKMP** (UDP 500) que aparecem no início são a negociação das chaves. O ESP é o tráfego já protegido.