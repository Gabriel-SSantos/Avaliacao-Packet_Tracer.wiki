Aluno: Gabriel da Silva Santos
Disciplina: Redes de Computadores
Instituição: Instituto Federal de Educação, Ciência e Tecnologia do Maranhão 
Professor: Paulo Henrique

Avaliação Packet Tracer

# Introdução
  Concluído a disciplina de redes de computadores, foi passada como avaliação montar uma rede simulada no programa Cisco Packet Tracer. A primeira parte da atividade consiste em montar uma rede com 25 computadores, configurar os Ip's sendo 10 deles classe A, 10 clase B e 5 classe C, as redes deverão ser ligadas utilizando 2 hub's e 3 switch's (modelos de uso livre), após a conexão, a rede deve ser testada pelo ping e ela toda deve estar se comunicando. Na simulação realizada, foi utilizado, além dos hub's e switch's, dois roteadores, os resultados atingiram o esperado para essa primeira parte. 

# Montando a Rede Matriz 
[Rede Matriz Completa]![Rede  Matriz completa](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/42099a93-f289-4919-b92e-ab77727bdffc)

## Processo de Montagem e configuração 
Aqui irão alguns detalhes do processo de montagem e configuração das redes 

### Configuração dos ip's
#### Classe A
Para a rede classe A, foi escolhido a faixa de rede 10.14.1.0/24
*** 
[Configuração Ip classe A] ![imagem](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/ec826cc6-94f4-4471-a0d2-01bafb1ff31e)

Sendo este computador de exemplo a rede foi configurada com 

ip - 10.14.1.3 

mascara de rede - 255.255.255.0

gateway - 10.14.1.1

DNS - 1.1.1.1 

Os ip's disponíveis estão na faixa entre 10.14.1.2 - 10.14.1.254  
Sendo o 10.14.1.1 escolhido para o roteador e o 255 para broadcast. 
 
[Topologia da rede de classe A]
![Rede classe A](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/93df8e14-e957-40d6-9e1f-8a133d84886e)

Para a conexão foi usada um Hub-PT com 6 portas, um 2960-24TT Switch com 24 portas Fastethernet e um ISR4331 Router para conectar com as outras redes. 

[Configuração do gateway para a rede classe A]![Configurando o roteador](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/ec8fc6c5-db32-4073-8c56-dbbaf4eb56c9)

Na porta (gigabitEthernet 0/0/0) do roteador é adicionado o gateway da rede. 

#### Classe B
Para a rede classe B, foi escolhido a faixa de rede 128.16.1.0/24
![Configurando Ip classe B](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/1f64bbf5-abc8-4313-b2c2-55001c0f6538)

Sendo este computador de exemplo a rede foi configurada com 

ip - 128.16.1.2

mascara de rede - 255.255.255.0

gateway - 128.16.1.1

DNS - 1.1.1.1 

Os ip's disponíveis estão na faixa entre 128.16.1.2 - 128.16.1.254  
Sendo o 128.16.1.1 escolhido para o roteador e o 255 para broadcast. 

[Topologia da rede de classe B]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/6dcd96cd-e791-4bc6-9a55-d70a660ccff9)

Para a conexão foi usada um Hub-PT com 6 portas, um 2960-24TT Switch com 24 portas Fastethernet e um ISR4331 Router para conectar com as outras redes, assim como a rede classe A. 

[Configuração do gateway para a rede classe B]![imagem](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/485e7b79-ca85-4cae-832e-c1680ef77d14)

Na porta (gigabitEthernet 0/0/1) do roteador é adicionado o gateway da rede. 

#### Classe C
Para a rede classe C, foi escolhido a faixa de rede 192.168.1.0/24
[Configurando Ip classe C]![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/b173fc35-f875-439c-b2fa-6af3f03fe1dc)

Sendo este computador de exemplo a rede foi configurada com 

ip - 192.168.1.4

mascara de rede - 255.255.255.0

gateway - 192.168.1.1

DNS - 1.1.1.1 

Os ip's disponíveis estão na faixa entre 192.126.1.2 - 192.168.1.254  
Sendo o 128.16.1.1 escolhido para o roteador e o 255 para broadcast. 

[Topologia da rede de classe C]
![image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/e7f53906-c6f7-417c-9d98-16989d2ee82b)

Para a conexão foi usada um Hub-PT com 6 portas e um ISR4331 Router, sendo este o mesmo router usado na rede de classe B. 

[Configuração do gateway para a rede classe C]!
[image](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/ffe43ab1-89bb-485c-90f5-da4ad32a89a7)

Na porta (gigabitEthernet 0/0/0) do roteador é adicionado o gateway da rede. 

### Configuração dos Roteadores



# Testes
## Testes entre a mesma rede
## Teste entre redes diferentes 

# Considerações dessa primeira parte
  A proposta era somente apresentar conexão, o modelo criado e simulado não leva em consideração questões de layout ou segurança, portanto funciona como teste e exemplificação da conexão entre redes, mas para um modelo real a rede deve possuir mais robustez, segurança e um design apropriado.  
