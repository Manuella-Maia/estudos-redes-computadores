# Comandos de configuração de VPN em cada Roteador

>Vídeo de referencia: https://www.youtube.com/watch?v=3_rz0Kwhfh8

## Os comandos utilizados para configurar os roteadores são:

### (Roteador 1)
crypto isakmp policy 10
authentication pre-share
hash sha
encryption aes 256
group 2
lifetime 86400
exit
crypto isakmp key toor address 10.0.0.2 (Roteador 2)
crypto ipsec transform-set TSET esp-aes esp-sha-hmac
access-list 101 permit ip 192.168.10.0 0.0.0.255 192.168.20sho.0 0.0.0.255 (Direção rede 1 y vermelho 2)
crypto map CMAP 10 ipsec-isakmp
set peer 10.0.0.2 (Roteador 2)
match address 101
set transform-set TSET
exit
interface fa0/1 (Interface a Router 2)
crypto map CMAP
do wr

### (Roteador 2)
crypto isakmp policy 10
authentication pre-share
hash sha
encryption aes 256
group 2
lifetime 86400
exit
crypto isakmp key toor address 10.0.0.1 (router 1)
crypto ipsec transform-set TSET esp-aes esp-sha-hmac
access-list 101 permit ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 (Direção vermelha) 2 anos vermelho 1)
mapa criptográfico CMAP 10 ipsec-isakmp
definir peer 10.0.0.1 (Roteador 1)
endereço de correspondência 101
definir conjunto de transformação TSET
saída
interface fa0/1 (interface com um roteador 1)
mapa criptográfico CMAP
faça o que quiser

Os comandos para ver os pacotes enviados e recebidos e verificar o que foi criptografado/desencriptado são:

mostrar criptografia isakmp sa
mostrar criptografia ipsec sa