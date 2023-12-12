# Introdução 
A rede a seguir é uma continuação da atividade, dentro da proposta a empresa anterior cresceu e agora possui uma filial, fomos novamente contratados para montar a rede dessa empresa e agora também conectar os dois prédios.

# Contexto 
Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede está funcionando perfeitamente! A empresa cresceu tanto que agora tem FILIAIS! E NOVAMENTE o proprietário quer contar com você para ampliar a rede!!! 
A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para você que quer uma nova rede no segundo prédio com novamente 25 computadores.  Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja, você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com roteadores sem fio. 

# Rede Filial 
[Rede filial]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/ccd2e48c-1d4e-4171-a913-2888434641bf)

### Requisitos
20 computadores 
5 notebooks
2 wifi's
1 servidor
2 hub's
1 siwtch 
Cabos Copper Straight-Through
Cabos Serial DCE


## Configuração e Montagem
A rede de classe A foi colocada em um switch 2960-24TT com 2 hub's-PT cada um com 5 computadores em cada, utilizando o cabo Coppet Straight-Through, os demais computadores foram conectados diretamente no switch, a rede também possui um servidor para distribuição de ip DHCP e por fim conectado ao roteador pela porta gigabitEthernet 0/0/0
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/33c952ef-ee2b-45f2-a5f6-779b3b9ce30f)


### Rede cabeada 
A rede cabeada deve ser de classe A e usar uma máquina de endereços automáticos. 

#### Configurando o servidor

Como usaremos um servidor DHCP para fornecer endereçamento automático para a rede, precisamos configurar somente com as informações da rede. 

Primeiro entramos no servido e na parte de Services, clicamos em DHCP 
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/3825183e-edc0-4078-8391-89bad0c07131)

Lá devemos adicionar todas as configurações do nosso endereçamento 
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/82605cbb-08cc-4765-940a-ec7256670e16)


Primeiro ativamos o serviço selecionando Service on
Pool Name é o nome dado aquela configuração de rede
Informamos o gateway da rede, nesse caso o 10.14.2.1
Informamos o DNS, nesse caso 1.1.1.1
Indicamos o endereço de ip em que ele irá começar a distribuir, informamos a rede e sub-rede e o último dígito delimita a identificação das máquinas na rede e vai começar do 3, o endereço completo é 10.14.2.3.
Informamos a máscara, nesse caso 255.255.255.0 
Informamos o máximo de ip's que queremos nessa rede, nesse caso devemos considerar que o endereço do servidor não está disponível (10.14.2.2), o endereço de gateway não está disponível (10.14.2.1), o endereço de rede não está disponível (10.14.2.0) e o de broadcast não está disponível (10.14.2.255), sobrando 252 dos 256 endereços de rede. 

Todas as configurações essenciais foram feitas, apertamos em salvar e está pronto no servidor. 

Por fim, precisamos configurar o ip do servidor 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/7683a1d2-b95b-4cf2-a15b-c69a1e0c9b35)

Em dekstop, clicamos em Ip configuration. 

As configurações escolhidas foram 
ip - 10.14.2.2 
máscara - 255.255.255.0 
Gateway - 10.14.2.1
DNS - 1.1.1.1 

Feito isso, para configurar a rede nos computadores é somente selecionar a opção DHCP 
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/c816c858-4604-46a4-9631-7e6f76e86e14)

O dispositivo irá requisitar as informações ao servidor e então irá configurar automaticamente. 

Vale ressaltar que o servidor está conectado no mesmo switch que os computadores, logo os computadores conseguem "encontra-lo" para requisitar o endereçamento. 

### Configurando o roteador

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/ac64b453-c95f-4e05-91cc-13432b641c25)

No roteador foi adicionado o gateway da rede 


### Rede wifi
Para a rede wifi ela deve ser de classe B e com roteadores para duas salas, foi escolhido e homerRouter e um access point 

#### Configurando o wifi
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/9027dee6-2876-40bd-b533-0f08dbbb4af5)

Para configurar o wifi entramos na aba GUI, na primeira página já temos algumas informações como endereços wan e lan do roteador. 

O roteador wifi funciona com duas redes, uma comunica internamente (lan) e outra externamente (wan), por essa característica devemos configurar duas sub-redes.

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/da428164-638d-440e-9311-9d8d555932bf)

Aqui podemos configurar o ip da rede externa, foi escolhido o ip 128.16.2.2, máscara 255.255.255.0, gateway 128.16.2.1, DNS 1.1.1.1 

 
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/02e0758a-bd48-4f5d-89f8-fb682e4c7df2)

Aqui podemos configurara a rede interna e ela funciona com o serviço DHCP, comecemos com Router Ip, o endereço de ip é 128.16.3.1, máscara 255.255.255.0 
O serviço DHCP foi selecionado para Enabled que torna ele ativo. 
Indicamos o ip de início 128.16.3.[100], nesse caso ele irá começar do 100.
Definimos o máximo de usuários, foi escolhido 50. 
E por fim o DNS 1.1.1.1 
Somente essas configurações são necessárias para o funcionamento de endereço.

Mas precisamos também configurar a forma de acesso

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/b8b0237c-85c6-40ba-a82d-ed5b426c3d58)

Clicando em wireless temos algumas configurações, entre elas o nome da rede que foi alterado para redeClasseB, somente esta foi feita por aqui. 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/81edab70-9e87-4af1-a30a-999c6bc43a77)

Em Wireless Security [nome que fica  bem abaixo de Security], podemos fazer configurações de segurança, começando por escolher o Security Mode cujo escolhido foi o WPA2 Personal, após isso devemos escolher a senha (Passphrase), cuja escolhida foi adm123456.  

Após isso devemos rolar até o fim da página e clicar em Save Settings, para salvar as nossas configurações. 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/2564b209-8bb7-4131-a425-64be6767309c)

Finalizado a configuração do router wifi

#### Configurando o access point 
Como outro sinal wireless foi escolhido um access point, o motivo da escolha é por estudo nessa simulação.

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/8ae56c82-6f13-4ce0-8474-9f23d780875d)

Na aba Config, escolhemos na interface a Port 1, lá fazemos as configurações wireless.
Começamos definindo o nome da rede SSID, nesse caso RedeAccessPoint.
Escolhemos a forma de autenticação, nesse caso o WPA2-PSK.
Por fim a senha, PSK Pass Phrase, cuja escolhida foi adm654321. 

Somente isso, podemos fechar a janela. 

#### Conectando os pcs 

O laptop não conecta automaticamente via wifi pois ele não possui uma placa wifi, é necessário fazer alteração no notebook.

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/a9c7c008-7bc4-4b34-945b-ccf708ace90b)

Na parte Physical, desligamos o dispositivo 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/979c2852-b529-4cf7-956b-a75c57bc78a1)

Retiramos o módulo segurando e arrastando para a área de módulos

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/8ffe6e07-b1e2-4121-a88f-fda696eb429f)

Escolhemos o WPC300N e arrastamos para o espaço vazio do laptop 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/d4bbe91c-02f8-4a1b-a5b1-90d45e90232a)

Após isso religamos o computador. 
Na área de Desktop clicamos em PC Wireless. 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/1c4aa5d2-8ca8-4adc-889e-5dd1a7935baa)

Inicialmente estará desconectado

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/b0987f8e-cc28-4a56-9784-b91f8702f28a)
 
Clicamos em Connect 
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/8a5753ca-7213-4617-a660-7f3064a51bb7)

A tabela estará vazia, devemos esperar até que as redes apareçam 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/faddec0a-6cb8-4ff6-b12e-f98097ab6f55)

Estes computadores serão conectados no access point, nomeamos a rede como RedeAccessPoint, clicamos nesse nome da tabela e no botão Connect 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/c2cb7ba7-4fa7-476d-b003-3b4c21781d5e)

Inserimos a senha do wifi e clicamos em Connect 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/0e6ea08d-6413-4b16-a51f-94ad1a902052)

Um detalhe para observar é que o access point não possui serviço DHCP, então devemos colocar as configurações manuais. 

Fechamos o PC Wireless e voltamos para o desktop, agora clicamos em ip configuration  

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/243cb9f3-0873-49b1-bcb3-ae726edebacb)

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/837592a4-7afe-462c-9234-aeac0cfbaf05)

Nele devemos adicionar a configuração da rede, a rede está com o endereço 128.16.4.0 

o ip desta máquina será 128.16.4.2, máscara 255.255.255.0, gateway 128.16.4.1 e DNS 1.1.1.1

Feito isso podemos fechar. 

Para configurar no router Wifi, devemos seguir o mesmo procedimento para a conexão no wifi 

dekstop -> PC wireless ->  connect -> escolher a rede -> colocar a senha -> conectar 

a única diferença é na configuração de endereçamento 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/daf2117e-145b-470d-8e88-508f2205673f)

Nesse caso basta selecionar o DHCP na aba config, o router wifi já foi configurado mais acima para esse serviço. 

## Conectando a rede matriz com a filial 

Para essa conexão foi usado um router

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/0ca77525-0cd3-407c-9ed8-37529df02d33)


O roteador é responsável por conectar todas as redes. 

Ele foi modificado com duas portas seriais 

A conexão entre roteadores foi feita pelas portas seriais com o cabo Serial DCE.

### Configuração dos roteadores 
Os roteadores são do tipo ISR4331

O roteador que conecta as rede wireless foi nomeado como Router3, modificado com duas portas seriais, uma está sendo usada para conectar com o roteador que interliga os dois prédios, as outras são portas gigabitEthernet e possuem o gateway das redes. 

Foi configurado da seguinte forma: 
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/127fe8a6-e8b0-422c-82ee-3903063b03cf)

A porta 0/0/0 possui o gateway da rede 128.16.2.0, a rede externa do router wifi.

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/97e021cd-1d82-4133-b297-fd96b86610cd)

Na porta 0/0/1 ele possuí o gateway da rede 128.16.4.0, a rede do access point. 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/3039c9fa-f1dc-4963-9408-6e490ff7d1d4)

A porta serial 0/1/0 possui o ip da rede entre roteadores, nesse caso a rede 192.168.2.0, com o ip 192.168.2.2

O Router2 conecta os dois prédios. 

Ele foi configurado da seguinte forma:
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/74c161e8-3237-4d6d-8da5-52a368c80e54)

a porta 0/0/0 possui o gateway da rede 10.14.2.0 

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/77284edd-e1aa-4b8f-af9e-fdf741d135c8)

Na porta serial 0/1/1 ele possui o ip da rede com o router3 (o router anterior) com o ip 192.168.2.1

![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/a5407ad5-0908-4772-bb8e-ee4f6dd67b80)

Na porta serial 0/1/0 ele possui o ip da rede com o router1 (citado e configurado na página anterior), sendo este o ip 128.16.0.1

### Configurando rotas 

Agora é necessário configurar rotas em todos os roteadores, até mesmo os da rede matriz, para que assim toda a rede possa ser conectada. 

Vamos mapear todos os endereços de rede. 
A máscara é padrão 255.255.255.0 

#### Tabela de redes

Matriz A - 10.14.1.0 
Matriz B - 128.16.1.0
Matriz C - 192.168.1.0 
Filial A - 10.14.2.0 
Filial B routerWifi wan - 128.16.2.0
Filial B routerWifi lan - 128.16.3.0
Filial B accessPoint - 128.16.4.0

#### Rota Matriz B e C - Filial A - Filial B 

[Rota estática matriz B e C - Filial A]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/08134112-9903-49c3-b63c-e8e8bd84cc14)

Devemos lembrar do ip do next Hop, que nesse caso é o router1, como ip 10.14.0.150

[Rota estática Matriz B e C - Filial B routerWifi wan]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/549e7c68-412a-46af-a31a-125cc5c9efea)

[Rota estática Matriz B e C - Filial B routerWifi lan]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/89c040cc-788f-4bce-9da7-7c21a34bc769)

[Rota estática Matriz B e C - Filial B access point]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/99ca4e5e-d638-43b7-b294-3706b580aa7e)

#### Rota Matriz A - Filial A - Filial B 

O next hop é o router2, com ip 128.16.0.1

[Rota estática Matriz A - Filial A]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/8231a75b-f2f8-4cf7-92f5-95a531ceb109)

[Rota estática Matriz A - Filial B routerWifi wan]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/e122d7c1-bf2a-4361-949a-9343a841d041)

[Rota estática Matriz A - Filial B routerWifi lan]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/1cc722cd-4bf0-42f2-a22a-2cf608d5c929)

[Rota estática Matriz A - Filial B access point]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/82b08f89-51f6-4a64-91f5-62e4b665b2a6)


#### Rota entre redes 
O router2 conecta a rede filial A, entretanto ele mantém conexão com as rede anteriores e as seguintes, sendo um roteador intermediador entre toda a rede.

O next hop é o router3, com ip 192.168.2.2 

[Roteador de ligação - Filial B routerwifi wan]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/da20df64-a03a-42cc-8435-17726b0a21cb)

[Roteador de ligação - Filial B routerwifi lan]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/4213421a-b30f-432e-8b45-7ef2912fa4a6)

[Roteador de ligação - Filial B access point]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/d69d2ddf-c703-44ae-9340-aff3583f151d)

#### Rota Filial A  - Matriz A - B - C 

[Rota estática Filial A - Matriz A]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/d567b3b1-9317-4b4a-a8ed-0e5c685767b0)

[Rota estática Filial A  - Matriz B]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/279e006b-6f7e-4b18-a1f9-2dd7c9b8f18c)

[Rota estática Filial A  - Matriz C]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/498ea4d2-381a-45bb-9d2e-99cf294d2c6b)

#### Rota filial B - Matriz A - B - C

[Rota estática filial B - matriz A]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/9fd43d31-aa27-463f-8961-46488ba6b900)

[Rota estática filial B - matriz B]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/53df3dc5-a52f-4dcc-ab55-2aa50674ec0b)

[Rota estática filial B - matriz C]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/b1bd8f61-ef95-47cb-b334-2d3426c8de2f)


## Testes
Realizaremos o teste via ping e pacotes 

Escolhemos uma máquina, na aba desktop clicamos em Command Prompt 

[Abrindo o prompt de comando]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/f9224e14-6505-4333-ad8f-a4eb519d845d)


### Testes dentro da rede
Realizaremos o teste dentro da rede 

#### Teste rede filial classe A

[Teste da rede filial de classe A]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/08b1665c-9e0a-4e12-b6f6-38f81ae23252)

Os pacotes de foram enviados e recebidos na rede validando que o procedimento DHCP do servidor distribuiu corretamente os ip's. 

#### Teste rede filial classe B routerWifi 

[Teste rede filial classe B routerWifi]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/68a81bb0-6466-4432-8c6a-8487b70e5a35)

Podemos ver que o ping funcionou, exceto no de número 103, isso se dá pois não existe o dispositivo 103, lembrando que o wifi usa o serviço DHCP e os ip's podem não ser contínuos. Com essa exceção, vemos que os dispositivos receberam e retornaram pacotes, até mesmo o ping no roteador obteve resposta, mostrando que a rede está comunicando entre si. 

#### Teste rede filial classe B access point

[Teste rede filial classe B access point]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/809cba45-fcd8-44c1-ab9e-d72847be0456)

A poucos dispositivos conectados nesta rede, o ping foi realizado entre o dispositivo e até com o roteador, ambos tiveram resposta de recebimento de pacotes. 

### Testes entre redes 

#### Rede filial B access point 
[Teste da eede filial B access point com outras redes da filial]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/5ae52bc6-0e02-420b-b9c0-4722e6ab4d19)

Podemos perceber que ele envia e recebe pacotes da rede 10.14.2.0. 
Percebemos que os pacotes são perdidos quando enviados para a rede lan do router Wifi.

#### Rede filial B router wifi
[Teste da rede filial B router wifi com outras rede da filial]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/073cdf0e-0281-4475-84fb-afb48b8015c5)

Percebemos que há envio e recebimento de pacotes da rede 128.16.3.0 para as outras da filial. 

#### Rede filial A 

[Teste da rede filial A com outras rede da filial]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/58b646d6-a732-48d7-a366-65396a03c3b0)

Podemos perceber que houve envio e recebimento de pacote, exceto para a rede do router wifi, assim como ocorreu antes. 

#### Caso router wifi 

O router wifi apresenta uma característica singular, ele não consegue recebe comunicação externa, somente enviar. 
Como foi dito, o wifi ele cria duas redes (uma wan e uma lan), para que a comunicação aconteça com vindo da wan para a lan o roteador deve faze NAT (network address Translation), sem o NAT o ip externo não é traduzido e a comunicação não ocorre, os pacotes se perdem, este é o caso aqui, os roteadores não fazem NAT nativamente, portanto não recebem pacotes vindos de fora. 

Por conta dessa limitação foi escolhido o access point para a rede da outra sala, ele mantém a característica wifi mas não utiliza de duas redes recebendo a comunicação direto do roteador que se responsabiliza por comunicar os ip's. 

### Testes com a rede matriz

#### Teste rede matriz A para filial 
[Teste rede matriz A para filial]
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/f880c561-a5fa-4516-b141-aeda91f46505)

#### Teste rede matriz B para filial 
[Teste rede matriz B para filial]
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/d5640fe7-c3a3-4919-85ed-5866495cbba0)

#### Teste rede matriz C para filial 
[Teste rede matriz C para filial]
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/29c27259-c72b-4c43-9d8a-c56c046480f4)

Podemos ver que está tendo envio e recebimento de pacotes, exceto para o caso do router wifi que já foi explicado, demostrando que há conexão e as rotas foram configuradas corretamente. 

#### Teste rede filial A para Matriz 
[Teste rede filial A para Matriz]
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/56292c39-63d0-4f24-9fad-0a200f440abb)

#### Teste rede filial B routerWifi para Matriz 
[Teste rede filial B routerwifi para Matriz]
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/db34f59d-50b0-472b-9bc1-e43f9866d707)

#### Teste rede filial B access point para Matriz 
[Teste rede filial B access point para Matriz]
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/8568ab19-1b5d-45c2-a550-56e7317385c6)

Podemos ver que a conexão está funcionando. 

### Teste no modo simulação 

#### Rede Matriz A para Filial 

https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/d94c499a-39ea-4aab-9c13-a7b0e96accfe

Os pacotes cumpriram com o esperado, por vezes foi necessário refazer o teste por limitações no packet tracer 

#### Rede Matriz B para Filial 

https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/2e0a9a06-9d09-4c74-a6f4-2bdd4beee3cc

Percebemos que não é possivel passar mais de dois pacotes por um hub ao mesmo tempo, isso resultará em perda, com uma troca de dispositivo podemos chegar no resultado esperado para a rede. 

#### Rede Matriz C para Filial 

https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/3019b97b-8c98-42a6-9d82-618e8b5f0d3f

Foi percebido um problema no último pacote, eles se perdiam no roteador, por isso foi checado a rota para a rede filial B routerwifi e foi percebido que está correta, houve uma troca de dispositivo e então as redes se comunicaram. Dispositivo que não transmitiu foi o PC-PT 21 (Mais para frente veremos o que houve)

#### Rede Filial para Matriz A

https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/8e2acf5c-55f1-442c-baa0-0ef4ad65ddc5

Tudo funciona normalmente 

#### Rede Filial para Matriz B

https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/6fd29cd1-69cf-46b1-8b86-87a4cf60a65e

Funcionando corretamente 

#### Rede Filial para Matriz C

https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/dcade154-82c6-4308-9c21-f3da62022ea8

Houve um problema não esperado, novamente com a máquina 21, após abrir para verificar as configurações, percebeu-se que o gateway estava configurado com 192.168.1.10, sendo que o gateway da rede é 192.168.1.1, esse erro (de digitação nesse caso) fica de exemplo para percebemos a importância do gateway, o dispositivo não estava encontrando o caminho para fora da rede e nem mesmo estava recebendo pacote, mas tendo ajustado a rede comunicação funcionou como o esperado. 

# Considerações finais 
Novamente não foi levado em conta requisitos de segurança, o modelo é apenas para teste e aprendizado, não deve ser usado em situações reais. 

A opção do router wifi e do access point foram por razões didáticas, para exemplificação da importância do NAT. 

Erros durante a simulação ficaram para servir de exemplo, mas foram corrigidos. 
 