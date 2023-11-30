![Logo do IFMA](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/logo-ifma.png)

Instituto Federal de Educação, Ciência e Tecnologia do Maranhão

Disciplina: Redes de Computadores I

Professor: [Paulo Henrique](https://github.com/agenteph)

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
A topologia da rede foi baseada no modelo estrela em que os switches funcionaram como ponto centralizador de cada grupo de classe. Os equipamentos foram organizados e interligados via cabo direto.

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/topologia-pj1.jpg)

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
A fim de simular o acesso a Internet um provedor de Internet e um servidor web foram adicionados ao projeto. Esse provedor está representado por um roteador que se cominica com o roteador da empresa EHNOIS por meio de fibra óptica. O servidor web foi conectado ao roteador do provedor e vai servir para hospedar o site da google. Logo, quando um PC da empresa EHNOIS acessar a url www.google.com pelo Web Browser do Packet Tracer ele vai conseguir visualizar o html da Google.

A comunicação entre a empresa, servidor web e o provedor foi configurada da seguinte forma. No roteador da empresa:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots//roteador-p4-pj1.png)

E no roteador do provedor:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-internet1.png)

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-internet2.png)

Referente ao servidor web a configuração foi:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/servidor-google.png)

Todavia, apenas os endereços não não suficientes para que a empresa acesse o servidor web. Para isso é necessário adicionar as rotas da rede do servidor no roteador da empresa EHNOIS e vice-versa. Assim, tem-se:

No roteador da empresa EHNOIS:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rotas-pj1.png)

No roteador do provedor:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rotas-internet-pj1.png)

## Testes e Validação
O famoso comando ping foi utilizado para testar a comunicação entre os computadores da rede assim como o modo de simulação do próprio Packet Tracer. A realização desses testes deu-se utilizando a máquina 10.10.10.1 para hosts de classe A, B e C. Os resultados desses teste são mostrados abaixo:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/test-ping1.png)

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/test-ping2.png)

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/test-ping3.png)

![Teste no modo simulação do Packet Tracer](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rede1-pj1.gif)

![Teste no modo simulação do Packet Tracer](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rede2-pj1.gif)

![Teste no modo simulação do Packet Tracer](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rede3-pj1.gif)

Demonstrando o acesso de um computador da empresa ao servidor web:

![Configuração](https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/internet-pj1.png)

## Resultados e Conclusões

Os resultados dos testes de ping demonstram uma rede robusta e eficiente, sem perda de pacotes em nenhuma das instâncias. O tempo de ida e volta médio permaneceu baixo, indicando uma comunicação rápida e estável entre os dispositivos.

O desempenho consistente observado em todos os testes valida a configuração adequada da topologia da rede e a correta implementação dos endereços IP e configurações de roteamento.

# Etapa 2
## Entendendo o Problema
Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede está funcionando perfeitamente! A empresa cresceu tanto que agora tem FILIAIS! E NOVAMENTE o proprietário quer contar com você para ampliar a rede!!!

A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para você que quer uma nova rede no segundo prédio com novamente 25 computadores.

Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja, você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com roteadores sem fio.

Tome nota:

a) Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores WiFi.

b) Dos 20 computadores, 15 são computadores e 5 são por Wifi (notebooks).

c) Dos 20 computadores, 15 com IP Classe A, e 5 com WiFi classe B.

d) Realizar os testes de Ping entre todos os novos computadores e descrever os resultados (Resposta ou Tempo Esgotado).

e) Entre em modo simulação, realize os testes de Ping entre todos os novos computadores e descreva os resultados.


## Resultados e Conclusões
Apresentação dos resultados obtidos durante a simulação.
Conclusões sobre os desafios enfrentados e lições aprendidas.




**Anexos**

[Aequivo do Cisco Packet Tracer](https://github.com/willamemouzinho/network-simulator/blob/main/projeto01.pkt)