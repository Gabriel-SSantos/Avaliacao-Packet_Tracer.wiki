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
Para a rede classe A, optou-se pela faixa 10.14.1.0/24
![Configuração Ip classe A](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/ec826cc6-94f4-4471-a0d2-01bafb1ff31e)

Sendo este computador de exemplo a rede foi configurada com 

ip - 10.14.1.3 
mascara de rede - 255.255.255.0
gateway - 10.14.1.1
DNS - 1.1.1.1 

Os ip's disponíveis estão na faixa entre 10.14.1.2 - 10.14.1.254  
Sendo o 10.14.1.1 escolhido para o roteador e o 255 para broadcast. 
 
![Rede classe A](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/93df8e14-e957-40d6-9e1f-8a133d84886e)

Para a conexão foi usada um Hub-PT com 6 portas, um 2960-24TT Switch com 24 portas Fastethernet e um ISR4331 Router para conectar com as outras redes. 

![Rede Classe C](https://github.com/Gabriel-SSantos/Avaliacao-Packet_Tracer/assets/97918580/56108b58-a56b-463b-bb44-631b1569ab3e)



### Configuração dos Roteadores

# Testes
## Testes entre a mesma rede
## Teste entre redes diferentes 

# Considerações dessa primeira parte
  A proposta era somente apresentar conexão, o modelo criado e simulado não leva em consideração questões de layout ou segurança, portanto funciona como teste e exemplificação da conexão entre redes, mas para um modelo real a rede deve possuir mais robustez, segurança e um design apropriado.  
