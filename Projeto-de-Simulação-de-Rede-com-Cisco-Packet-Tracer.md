![Logo do IFMA](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/logo-ifma.png)

Instituto Federal de Educação, Ciência e Tecnologia do Maranhão

Disciplina: Redes de Computadores I

Professor: Paulo Henrique

Turma: BCC-VI

Aluno: Willame Mouzinho


## Introdução
Este Wiki documenta o projeto de simulação de rede realizado como parte da disciplina de Redes de Computadores I do curso de Ciência da Computação. O projeto, conduzido pelo aluno Willame Mouzinho sob a orientação do professor Paulo Henrique, tem como objetivo proporcionar uma experiência prática na configuração e gerenciamento de uma rede de computadores. Utilizando o software Packet Tracer, os participantes terão a oportunidade de aplicar os conceitos aprendidos na disciplina de Redes de Computadores.

# Etapa 1
## Entendendo o Problema
Na Empresa EHNOS, o proprietário quer que todos os computadores da empresa estejam conectados em rede com internet. Diante de problema, contratou você que é o responsável por tecnologia para organizar e montar toda a rede!

O proprietário disse em uma conversa com você que são 25 computadores. E ele pergunta a você o que é preciso para que ele possa montar toda a rede e também confirmou que quer todo o desenho (layout) de como vai ficar toda a estrutura e ele também quer uma rede rápida para transferir muitos arquivos.

Tome nota:

a) A rede deverá ter endereços LAN das três classes: Rede 1 – 10 computadores, Classe A; Rede 2 – 10 computadores, Classe B; Rede 3 – 5 computadores, Classe C.

b) Interligar a rede com 2 Hubs e 3 Switches.

c) Realizar os testes de Ping entre todos os computadores e descrever os resultados (Resposta ou Tempo Esgotado).

d) Entre em modo simulação, realize os testes de Ping entre todos os computadores e descreva os resultados.

## Requisitos da Rede
* 25 PCs com placa x
* 3 Switches
* 2 Hubs
* 1 Roteador

![Equipamentos necessário para o primeiro projeto](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/equipamentos-pj1.jpg)

### Configuração de Dispositivos
Os computadores na rede de classe A foram configurados para a rede 10.10.10.0/24, com os IPs de 10.10.10.2 a 10.10.10.11:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-rede1-pj1.png)

Os computadores na rede de classe B foram configurados para a rede 172.16.10.0/24, com os IPs de 172.16.10.2 a 172.16.10.11:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-rede2-pj1.png)

Os computadores na rede de classe C foram configurados para a rede 192.168.10.0/24, com os IPs de 192.168.10.2 a 192.168.10.6:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-rede3-pj1.png)

Para conectar as três redes foi utilizado um roteador, o qual vai funcionar como o gateway. Cada rede se conecta ao roteador em uma porta, seguinto a seguinte configuração:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p1-pj1.png)

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p2-pj1.png)

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p3-pj1.png)


### Simulação de Acesso à Internet
![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots//roteador-p4-pj1.png)
![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-internet1.png)
![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-internet2.png)
![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/servidor-google.png)

## Testes e Validação
Métodos utilizados para testar e validar a funcionalidade da rede.
Solução de problemas comuns.
![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/test-ping1.png)
![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/test-ping2.png)
![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/test-ping3.png)

## Resultados e Conclusões
Apresentação dos resultados obtidos durante a simulação.
Conclusões sobre os desafios enfrentados e lições aprendidas.




**Anexos**

[Aequivo do Cisco Packet Tracer](https://github.com/willamemouzinho/network-simulator/blob/main/projeto01.pkt)