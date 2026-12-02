Definir quais dados devem passar pela VPN.



Configurar a política de autenticação IKE.



Definir os parâmetros de criptografia IPsec.



Aplicar a VPN na interface que conecta os roteadores.


access-list 110 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255


Nosso laboratório
1. Infraestrutura física
   Concluído
2. Endereçamento IP
   Concluído
3. Comunicação local
   Concluído
4. Roteamento entre as redes
   Etapa atual
5. VPN IPsec Site-to-Site
   Próxima etapa
6. Demonstração com e sem VPN
   Final


2.1. Nosso plano de endereçamento
Equipamento	Interface	Endereço IP
Router0 (Matriz)	G0/0	192.168.10.1
Router0 (Matriz)	G0/1	10.0.0.1
PC0 (Matriz)	Ethernet	192.168.10.2
Router1 (Filial)	G0/0	192.168.20.1
Router1 (Filial)	G0/1	10.0.0.2
PC1 (Filial)	Ethernet	192.168.20.2