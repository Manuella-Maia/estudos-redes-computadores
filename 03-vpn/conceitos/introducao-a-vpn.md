# Introdução a VPN


## Contexto prévio

Inicialmente quando surgiram as redes de computadores não havia uma preocupação tão grande quanto a segurança como hoje. Naquela época, era difícil imaginar que nos dias de hoje praticamente tudo funcionaria com o auxilio de maquinas [Santini 2005].

Com os avanços tecnológicos, obtemos diversas formas de conectarmos nossas máquinas nas ==🔵redes de computadores.== Tais conexões, nos permitem uma grande redução de custos com infraestrutura e equipamentos, além de possibilitar uma grande variedade de novos serviços.

Com o aumento e  convergência das redes surgem diversos problemas de segurança [Paulsamy and Chatterjee 2003]. Uma forma segura de se garantir ==🔵acesso remoto== a uma rede é o uso de algum protocolo de Virtual Private Network (VPN) - Rede virtual privada.

### Definição de redes de computadores

Rede de computadores é um conjunto de dispositivos interconectados que se comunicam e compartilham informações e recursos por meio de ==🔵transmissão== e protocolos de comunicação.

Esses dispositivos podem ser:
- Computadores e notebooks
- Servidores
- Impressoras
- Roteadores e switches
- Smartphones
- Dispositivos IOT
- Outros

Por exemplo: 

![[Pasted image 20261130193220.png|365]]

Observação: Não é obrigatório que um conjunto de dispositivos estejam conectados a internet para ser considerado uma rede de computadores, apenas por eles estarem interconectados e transmitirem informações e recursos entre si por meio de protocolos e transmissões já é considerado uma rede de computadores.


### Definição de acesso remoto

Acesso remoto é a possibilidade de acessar ou utilizar um dispositivo ou recurso computacional a partir de outro dispositivo, estando fisicamente distante dele.

Por exemplo: 

Imagine que você está em casa e precisa acessar o sistema de login institucional, disponibilizado por um servidor localizado no laboratório da instituição de ensino.

Você utiliza seu notebook para estabelecer uma conexão pela internet com esse serviço, informar suas credenciais e realizar a autenticação remotamente.

1. Você utiliza sua máquina local (notebook) para iniciar uma comunicação.
2. Seu navegador envia uma requisição pela internet.
3. Essa requisição chega a um servidor localizado em outra rede, diferente da sua rede local.
4. O servidor processa a solicitação e disponibiliza uma resposta, recurso ou serviço.
5. Você consegue utilizar esse serviço mesmo estando fisicamente distante da infraestrutura que o disponibiliza.

Alguns exemplos de tecnologias utilizadas:

- **SSH:** permite acessar e administrar remotamente um computador por meio de um terminal.
- **RDP:** permite acessar a interface gráfica de outro computador remotamente.
- **VPN:** permite estabelecer uma conexão privada com uma rede remota.

Uma observação: VPN e acesso remoto não são sinônimos. A VPN pode fornecer conectividade à rede remota, enquanto SSH e RDP permitem acessar serviços ou dispositivos específicos.


### Diferença entre acesso remoto e local

**Cenário: uma empresa possui um servidor interno.**

**Acesso local**: Rede interna

![[Pasted image 20261130200925.png|367]]

Você está dentro da empresa, conectado à rede local, e acessa o servidor utilizando seu endereço IP privado. 

Exemplo: 192.168.1.10 



**Acesso remoto**: Outra localização

![[Pasted image 20261130201057.png|427]]

Você está em casa e precisa acessar o mesmo servidor. Uma VPN pode estabelecer uma conexão segura entre seu dispositivo e a rede da empresa. 

Exemplo: conexão pela internet utilizando um túnel VPN.



## O que é VPN e onde ela entra ?

A sigla VPN significa _Virtual Private Network_, em português, Rede Virtual Privada.

VPN é uma tecnologia que permite estabelecer uma conexão privada e protegida por meio de uma rede pública, como a internet. Ela utiliza mecanismos de criptografia para proteger os dados transmitidos e, dependendo da sua configuração, pode ocultar o endereço IP público original do usuário, contribuindo para sua privacidade e segurança durante a navegação.

Em VPN, a palavra ==🟣Private== corresponde à forma como os dados trafegam, ou seja, os dados são criptografados para garantir a ==🟣privacidade== das informações. O termo _Virtual_ indica que os dispositivos conectados podem estabelecer uma rede lógica de comunicação sem necessariamente estarem no mesmo ambiente físico, podendo estar localizados em diferentes regiões geográficas.

Ao criar uma conexão VPN estamos criando um túnel entre as extremidades da conexão, assim os dados trafegam seguros de uma ponta até outra.

Diante disso, a VPN deve oferecer ferramentas para permitir o acesso de clientes remotos autorizados aos recursos da rede corporativa e viabilizar a interconexão de redes geograficamente distantes, de forma a possibilitar o acesso de ==🔵filiais== à ==🔵matriz==. Em geral, uma VPN deve estar sempre possibilitando o compartilhamento de recursos e informações, além de assegurar a privacidade e a integridade dos dados que trafegam pela internet.

### O que é rede lógica

**Rede lógica** significa que a conexão é estabelecida por meios tecnológicos, não por uma conexão física direta entre todos os dispositivos.

### Contextualização de VPN no cenário de trabalho (fictício)

Imagine que uma empresa possui uma rede interna com servidores que não devem ficar diretamente acessíveis pela internet.

Um funcionário precisa acessar esses recursos enquanto trabalha de casa.

Uma solução é utilizar uma VPN.

![[Pasted image 20261130202601.png|413]]

A VPN (Virtual Private Network) estabelece uma conexão lógica protegida sobre uma rede existente, geralmente a internet.

Ela pode oferecer:

1. **Confidencialidade:** os dados podem ser criptografados para dificultar que terceiros leiam as informações transmitidas.
2. **Autenticação:** permite verificar a identidade dos usuários ou dispositivos.
3. **Integridade:** mecanismos criptográficos podem ajudar a identificar alterações nos dados transmitidos.

Um detalhe importante: utilizar uma VPN não significa automaticamente que toda a rede estará protegida. Sua segurança depende da configuração, dos protocolos utilizados, da autenticação e das políticas de acesso.

### O que é túnel VPN ?

Quando utilizamos uma VPN para estabelecer uma conexão privada com uma rede de computadores, é criado um canal de comunicação lógico entre o dispositivo e a outra extremidade da conexão.

Esse canal é chamado de **túnel VPN**, pois permite que os dados trafeguem entre as extremidades por meio de uma conexão protegida, geralmente utilizando mecanismos de criptografia.

Para estabelecer essa conexão, o dispositivo precisa utilizar as configurações e os mecanismos de autenticação exigidos pela VPN, garantindo que somente usuários ou dispositivos autorizados consigam acessar os recursos disponibilizados.

**Uma analogia:** imagine que você envia uma encomenda dentro de uma embalagem lacrada. A encomenda passa por diferentes locais até chegar ao destino, mas o conteúdo fica protegido durante o transporte.

![[Pasted image 20261130204552.png|468]]

![[Pasted image 20261130204653.png|470]]

### O que é filiais e matriz no contexto de VPN ?

Filial se trata de um unidade física da empresa localizada em outro lugar geograficamente. 

Matriz é a unidade principal da empresa, onde geralmente estão concertados determinados serviços e recursos admirativos

Imagine uma empresa que possui sua sede em Belo Horizonte e outras unidades em Brasília e São Paulo.

Nesse contexto, a sede em Belo Horizonte representa a matriz da empresa, já que é a unidade principal onde geralmente estão concertados determinados serviços e recursos admirativos. Enquanto Brasília e São Paulo representam as filiais, dado que são outras unidades da mesma empresa, localizadas em regiões diferentes.

![[Pasted image 20261130210211.png|382]]


**Ok mas onde entra a VPN ?**

Imagine que a matriz possui um servidor com um sistema de gerenciamento interno e precisa permitir que as filiais utilizem esse sistema.

Nesse cenário, podemos estabelecer conexões VPN entre as redes das unidades.

Por exemplo:

- A matriz possui sua própria rede local.
- A filial de Brasília possui outra rede local.
- A filial de São Paulo possui uma terceira rede local.
- As VPNs permitem estabelecer comunicações protegidas entre essas redes.

Esse cenário é conhecido como **VPN Site-to-Site (ponto a ponto entre redes)**.

**VPN Site-to-Site: ** Conexão protegida entre redes de diferentes unidades.

## Elementos de uma conexão VPN

Estudar:
- Tutelamento
- Autentificação das Extremidades
- Transporte Subjacente

## Referencias

[VPN Protocolos e Seguranca.pdf](https://www.lncc.br/~borges/doc/VPN%20Protocolos%20e%20Seguranca.pdf)

[Cybersecurity-Docs/01-Conceitos-Fundamentais/vpn.md at master · pcanossa/Cybersecurity-Docs](https://github.com/pcanossa/Cybersecurity-Docs/blob/master/01-Conceitos-Fundamentais/vpn.md)
[O Que É VPN, Como Funciona e Porque Você Deve Usar uma](https://www.hostinger.com/pt/tutoriais/o-que-e-vpn/)