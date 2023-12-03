<table>
  <tbody>
    <tr>
      <td rowspan="5"><img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/logo-ifma.png" alt="Logo do IFMA" width=""></td>
      <td>Instituto Federal de Educação, Ciência e Tecnologia do Maranhão</td>
    </tr>
    <tr>
      <td>Disciplina: Redes de Computadores I</td>
    </tr>
    <tr>
      <td>Professor: <a href="https://github.com/agenteph">Paulo Henrique Barbosa</a></td>
    </tr>
    <tr>
      <td>Turma: BCC-VI</td>
    </tr>
    <tr>
      <td>Aluno: Willame Mouzinho</td>
    </tr>
  </tbody>
</table>

## Introdução
Este Wiki documenta o projeto de simulação de rede realizado como parte da disciplina de Redes de Computadores I do curso de Ciência da Computação. O projeto, conduzido pelo aluno Willame Mouzinho sob a orientação do professor Paulo Henrique, tem como objetivo proporcionar uma experiência prática na configuração e gerenciamento de uma rede de computadores. Utilizando o software Packet Tracer, terei a oportunidade de aplicar os conceitos aprendidos na disciplina de Redes de Computadores I.

# Parte 1
## Entendendo o Problema
Na Empresa EHNOS, o proprietário quer que todos os computadores da empresa estejam conectados em rede com internet. Diante de problema, contratou você que é o responsável por tecnologia para organizar e montar toda a rede!

O proprietário disse em uma conversa com você que são 25 computadores. E ele pergunta a você o que é preciso para que ele possa montar toda a rede e também confirmou que quer todo o desenho (layout) de como vai ficar toda a estrutura e ele também quer uma rede rápida para transferir muitos arquivos.

Tome nota:

* A rede deverá ter endereços LAN das três classes:
* * Rede 1: 10 computadores com IP de classe A;
* * Rede 2: 10 computadores com IP de classe B;
* * Rede 3: 5 computadores com IP de classe C.
* Interligar a rede com 2 Hubs e 3 Switches.

## Requisitos da Rede
* 25 PCs Windows com uma placa de rede para conexão Gigabit Ethernet (PT-HOST-NM-1CGE). 
* 3 Switches com no mínimo 10 portas para conexão Gigabit Ethernet (PT-SWITCH-NM-1CGE).
* 2 Hubs com no mínimo 4 portas para conexão Gigabit Ethernet (PT-REPEATER-NM-1CGE).
* 1 Roteador com no mínimo três placas de rede para conexão Gigabit Ethernet (PT-ROUTER-NM-1CGE) e uma placa para conexão fibra óptica (PT-ROUTER-NM-1FFE).

Observe que todos os dispositivos na rede foram selecionados ou modificados para trabalharem no padrão Gigabit Ethernet, pois desejamos uma comunicação veloz.

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/equipamentos-pj1.jpg" alt="Equipamentos necessário para a primeira parte do projeto" width="600px">

<img src="" alt="" width="">

## Configuração dos Dispositivos
A topologia da rede foi baseada no modelo estrela em que os switches funcionaram como ponto centralizador de cada grupo de classe. Os equipamentos foram organizados e interligados via cabo direto.

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/topologia-pj1.jpg" alt="Topologia da primeira parte do projeto" width="600px">

Os computadores na rede de classe A foram configurados para a rede 10.10.10.0/24, com os IPs de 10.10.10.2 a 10.10.10.11:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-rede1-pj1.png" alt="Configuração de IP de um computador classe A" width="426px">

Na rede de classe B, 172.16.10.0/24 foi a identificação selecionada, com os IPs variando de 172.16.10.2 a 172.16.10.11:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-rede2-pj1.png" alt="Configuração de IP de um computador classe B" width="426px">

Já os computadores na rede de classe C foram configurados para a rede 192.168.10.0/24, com os IPs de 192.168.10.2 a 192.168.10.6:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-rede3-pj1.png" alt="Configuração de IP de um computador classe C" width="426px">

Para conectar as três redes foi utilizado um roteador, o qual vai funcionar como o gateway. Cada rede se conecta ao roteador em uma porta, de acordo com a seguinte configuração:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p1-pj1.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p2-pj1.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p3-pj1.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
</div>

### Simulação de Acesso à Internet
A fim de simular o acesso a Internet, um provedor de Internet e um servidor web foram adicionados ao projeto. Esse provedor foi representado por um roteador que se comunica com o roteador da empresa EHNOIS por meio de fibra óptica. O servidor web foi conectado ao roteador do provedor e vai servir para hospedar o site da Google. Logo, quando um PC da empresa EHNOIS acessar a URL www.google.com pelo Web Browser do Packet Tracer ele vai conseguir visualizar o HTML da Google.

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/topologia-final-pj1.jpg" alt="Conexão da empresa com o provedor" width="100%">

Para a realização desse cenário, a comunicação entre a empresa, servidor web e o provedor foi configurada da seguinte forma. No roteador da empresa:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p4-pj1.png" alt="Configuração externa de IP do roteador da empresa" width="426px">

E no roteador do provedor:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-internet1.png" alt="Configuração de IP do roteador do provedor" width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-internet2.png" alt="Configuração das rotas estáticas" width="426px">
</div>

Referente ao servidor da Google, a identificação foi:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/servidor-google.png" alt="Configuração de IP do servidor da Google" width="426px">

Todavia, apenas os endereços não não suficientes para que a rede da empresa acesse o servidor web. Para isso é necessário adicionar as rotas da rede do servidor no roteador da empresa EHNOIS, e vice-versa. Assim, temos no roteador da empresa EHNOIS:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rotas-pj1.png" alt="Configuração das rotas estáticas no roteador da empresa" width="426px">

E no roteador do provedor:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rotas-internet-pj1.png" alt="Configuração das rotas estáticas no roteador do provedor" width="426px">

## Testes e Validação
O famoso comando ping foi utilizado para testar a comunicação entre os computadores da rede assim como o modo de simulação do próprio Packet Tracer. A realização desses testes deu-se utilizando a máquina 10.10.10.2 (PC 1 do prédio 1) para hosts de classe A, B e C. Os resultados desses teste são mostrados abaixo:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/teste-ping1-pj1.png" alt="Teste usando o comando ping" width="400px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/teste-ping2-pj1.png" alt="Teste usando o comando ping" width="400px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/teste-ping3-pj1.png" alt="Teste usando o comando ping" width="400px">
</div>

No modo simulação do Packet Tracer:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/simulador1-pj1.gif" alt="Teste no modo simulação do Packet Tracer" width="">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/simulador2-pj1.gif" alt="Teste no modo simulação do Packet Tracer" width="">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/simulador3-pj1.gif" alt="Teste no modo simulação do Packet Tracer" width="">
</div>

Demonstrando o acesso de um computador da empresa ao servidor web da Google:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/acesso-internet-pj1.png" alt="" width="426px">

## Resultados e Conclusões

Os resultados dos testes de ping demonstram uma rede robusta e eficiente, sem perda de pacotes em nenhuma das instâncias. O tempo de ida e volta médio permaneceu baixo, indicando uma comunicação rápida e estável entre os dispositivos.

O desempenho consistente observado em todos os testes valida a configuração adequada da topologia da rede e a correta implementação dos endereços IP e configurações de roteamento.

### Anexos

[Arquivo do Projeto - Parte 1](https://github.com/willamemouzinho/network-simulator/blob/main/projeto-rede-parte1.pkt)


***


# Parte 2

## Ampliando a Empresa
Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede está funcionando perfeitamente! A empresa cresceu tanto que agora tem filiais! E novamente o proprietário quer contar com você para ampliar a rede!!!

A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para você que quer uma nova rede no segundo prédio com novamente 25 computadores.

Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja, você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com roteadores sem fio.

Tome nota:

* Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores Wi-Fi.
* Dos 20 computadores, 15 são computadores e 5 são por Wi-Fi (notebooks).
* Dos 20 computadores, 15 com IP classe A e 5 com WiFi de IP classe B.

## Requisitos da Rede
* 15 PCs Windows com uma placa de rede para conexão Gigabit Ethernet (PT-HOST-NM-1CGE). 
* 5 notebooks Windows com uma placa de rede sem fio (Wi-Fi). 
* 1 Switch com no mínimo 17 portas para conexão Gigabit Ethernet (PT-SWITCH-NM-1CGE).
* 2 Access Point com uma porta para conexão Gigabit Ethernet (PT-REPEATER-NM-1CGE).
* 1 Roteador com no mínimo três placas de rede para conexão Gigabit Ethernet (PT-ROUTER-NM-1CGE) e uma placa para conexão fibra óptica (PT-ROUTER-NM-1FFE).

Observe novamente que todos os dispositivos na rede foram selecionados ou modificados para trabalharem no padrão Gigabit Ethernet.

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/equipamentos-pj2.png" alt="Equipamentos necessário para a segunda parte do projeto" width="600px">

## Configuração dos Dispositivos
A topologia da rede foi modelada seguindo o padrão estrela, onde os switches e os access points desempenharam o papel de pontos centralizadores para cada grupo de classes. Os PCs foram organizados e interligados via cabo direto enquanto os notebooks utilizaram o Wi-Fi, conforme decidido pelo proprietário da empresa EHNOIS.

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/topologia-predio2-pj2.png" alt="Topologia da segunda parte do projeto" width="600px">

Os computadores (PC) na rede de classe A foram configurados para a rede 10.10.20.0/24, com os IPs de 10.10.20.3 a 10.10.20.17:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-pj2.png" alt="Configuração de IP de um computador classe A" width="426px">

Para os notebooks, de classe B, duas redes foram criadas: 172.16.20.0/24 para a sala 1 e a rede 172.16.30.0/24 para a sla 2. Veja um exemplo de configuração de IP em cada uma das redes:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/notebook-sala1-pj2.png" alt="Configuração de IP de um notebook classe B" width="426px">

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/notebook-sala2-pj2.png" alt="Configuração de IP de um notebook classe B" width="426px">

A autenticação dos notebooks nessas redes deu-se pela configuração dos access points, sendo um access point destinado para cada sala de reunião. Na sala 1, a configuração foi:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/wifi-sala1-pj2.png" alt="Configuração de IP de um notebook classe B" width="426px">

Já na sala 2, temos:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/wifi-sala2-pj2.png" alt="Configuração de IP de um notebook classe B" width="426px">

A fim de interconectar as três redes, usou-se um roteador, designado para operar como gateway. Cada rede se conecta a uma porta específica no roteador, seguindo a configuração a seguir:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p1-pj2.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p2-pj2.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p3-pj2.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
</div>

### Conectando a filial à Internet e ao Prédio Principal da Empresa
A interligação da filial com o meio externo ocorreu através da configuração de IP entre ela e o provedor de internet. Portanto a placa de rede conectada ao provedor ficou assim:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots//roteador-p4-pj2.png" alt="Configuração externa de IP do roteador da filial" width="426px">

E na placa de rede roteador do provedor conectada a filial:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots//roteador-provedor-pj2.png" alt="Configuração externa de IP do roteador da filial" width="426px">

Como a rede do prédio principal da empresa EHNOIS, o provedor e o servidor da Google já estão configurados é preciso apenas adicionar essas rotas ao roteador da filial e atualizar as rotas nos roteadores do provedor e do prédio principal para eles conseguirem se comunicarem com a filial. Assim, temos no roteador da da filial:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rotas-predio2-pj2.png" alt="Configuração das rotas estáticas no roteador da filial" width="426px">

No roteador do provedor, atualizamos para:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rotas-internet-pj2.png" alt="Configuração das rotas estáticas no roteador do provedor" width="426px">

E no roteador do prédio principal também:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rotas-predio1-pj2.png" alt="Configuração das rotas estáticas no roteador do prédio principal" width="426px">

## Testes e Validação
Assim como na primeira parte deste projeto o comando ping foi utilizado para testar a comunicação entre os computadores assim como o modo de simulação do próprio Packet Tracer. A realização desses testes deu-se utilizando a máquina 10.10.20.3 (PC 1 do Prédio 2) para hosts dentro da filial e no prédio principal. Os resultados desses teste são mostrados abaixo:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/teste-ping1-pj2.png" alt="Teste usando o comando ping" width="400px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/teste-ping2-pj2.png" alt="Teste usando o comando ping" width="400px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/teste-ping3-pj2.png" alt="Teste usando o comando ping" width="400px">
</div>

No modo de simulação:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/simulador1-pj2.gif" alt="Teste no modo simulação do Packet Tracer" width="">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/simulador2-pj2.gif" alt="Teste no modo simulação do Packet Tracer" width="">
</div>

Testando o acesso de um computador da sala 2 da filial ao servidor web da Google:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/acesso-internet-pj2.png" alt="Teste de acesso a URL www.google.com pelo web browser de uma máquina" width="426px">

## Resultados e Conclusões
Os resultados obtidos nos testes indicam que a configuração dos dois prédios e a comunicação entre elas estão adequados. A ausência de perda de pacotes e os tempos de ida e volta consistentemente baixos sugerem uma implementação eficiente das configurações de roteamento e interconexão entre as redes.

Este cenário de diferentes redes operando sem problemas reforça a eficácia da simulação e configuração realizadas, proporcionando uma experiência prática valiosa. 

Veja abaixo a estrutura final deste projeto.

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/topologia-final-pj2.png" alt="Topologia final do projeto" width="100%">

### Anexos

[Arquivo do Projeto - Parte 2](https://github.com/willamemouzinho/network-simulator/blob/main/projeto-rede-parte2.pkt)