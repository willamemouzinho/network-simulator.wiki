
# Parte 2

## Entendendo o Problema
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
A topologia da rede foi modelada seguindo o padrão estrela, onde os switches e os access points desempenharam o papel de pontos centralizadores para cada grupo de classes. Os PCs foram organizados e interligados via cabo direto enquanto os notebooks utilizaram o Wi-Fi conforme decidido pelo proprietário da empresa EHNOIS.

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/topologia-pj2.png" alt="Topologia da segunda parte do projeto" width="600px">

Os computadores (PC) na rede de classe A foram configurados para a rede 10.10.20.0/24, com os IPs de 10.10.20.3 a 10.10.20.17:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-pj2.png" alt="Configuração de IP de um computador classe A" width="426px">

Para os notebooks, de classe B, duas redes 172.16.10.0/24 foi a identificação selecionada, com os IPs variando de 172.16.10.2 a 172.16.10.11:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-rede2-pj1.png" alt="Configuração de IP de um computador classe B" width="426px">

Já os computadores na rede de classe C foram configurados para a rede 192.168.10.0/24, com os IPs de 192.168.10.2 a 192.168.10.6:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-rede3-pj1.png" alt="Configuração de IP de um computador classe C" width="426px">

Para conectar as três redes foi utilizado um roteador, o qual vai funcionar como o gateway. Cada rede se conecta ao roteador em uma porta, de acordo com a seguinte configuração:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p1-pj1.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p2-pj1.png" alt="Configuração interna de IP do roteador da empresa width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p3-pj1.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
</div>

### Simulação de Acesso à Internet
A fim de simular o acesso a Internet, um provedor de Internet e um servidor web foram adicionados ao projeto. Esse provedor foi representado por um roteador que se comunica com o roteador da empresa EHNOIS por meio de fibra óptica. O servidor web foi conectado ao roteador do provedor e vai servir para hospedar o site da Google. Logo, quando um PC da empresa EHNOIS acessar a URL www.google.com pelo Web Browser do Packet Tracer ele vai conseguir visualizar o HTML da Google.

Para a realização desse cenário, a comunicação entre a empresa, servidor web e o provedor foi configurada da seguinte forma. No roteador da empresa:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots//roteador-p4-pj1.png" alt="Configuração externa de IP do roteador da empresa" width="426px">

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
O famoso comando ping foi utilizado para testar a comunicação entre os computadores da rede assim como o modo de simulação do próprio Packet Tracer. A realização desses testes deu-se utilizando a máquina 10.10.10.1 para hosts de classe A, B e C. Os resultados desses teste são mostrados abaixo:

<div style="display: flex; align-items: flex-start;">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/test-ping1.png" alt="Teste usando o comando ping" width="400px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/test-ping2.png" alt="Teste usando o comando ping" width="400px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/test-ping3.png" alt="Teste usando o comando ping" width="400px">
</div>

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rede1-pj1.gif" alt="Teste no modo simulação do Packet Tracer" width="">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rede2-pj1.gif" alt="Teste no modo simulação do Packet Tracer" width="">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rede3-pj1.gif" alt="Teste no modo simulação do Packet Tracer" width="">
</div>

Demonstrando o acesso de um computador da empresa ao servidor web da Google:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/internet-pj1.png" alt="" width="426px">

## Resultados e Conclusões

Os resultados dos testes de ping demonstram uma rede robusta e eficiente, sem perda de pacotes em nenhuma das instâncias. O tempo de ida e volta médio permaneceu baixo, indicando uma comunicação rápida e estável entre os dispositivos.

O desempenho consistente observado em todos os testes valida a configuração adequada da topologia da rede e a correta implementação dos endereços IP e configurações de roteamento.
