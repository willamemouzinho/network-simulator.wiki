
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
A topologia da rede foi modelada seguindo o padrão estrela, onde os switches e os access points desempenharam o papel de pontos centralizadores para cada grupo de classes. Os PCs foram organizados e interligados via cabo direto enquanto os notebooks utilizaram o Wi-Fi, conforme decidido pelo proprietário da empresa EHNOIS.

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/topologia-pj2.png" alt="Topologia da segunda parte do projeto" width="600px">

Os computadores (PC) na rede de classe A foram configurados para a rede 10.10.20.0/24, com os IPs de 10.10.20.3 a 10.10.20.17:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/pc-pj2.png" alt="Configuração de IP de um computador classe A" width="426px">

Para os notebooks, de classe B, duas redes foram criadas: 172.16.20.0/24 e 172.16.30.0/24. Veja um exemplo de configuração de IP em cada uma das redes:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/notebook-sala1-pj2.png" alt="Configuração de IP de um notebook classe B" width="426px">

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/notebook-sala2-pj2.png" alt="Configuração de IP de um notebook classe B" width="426px">

A fim de interconectar as três redes, usou-se um roteador, designado para operar como gateway. Cada rede se conecta a uma porta específica no roteador, seguindo a configuração a seguir:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p1-pj2.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p2-pj2.png" alt="Configuração interna de IP do roteador da empresa width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-p3-pj2.png" alt="Configuração interna de IP do roteador da empresa" width="426px">
</div>

### Conectando a filial à Internet e ao Prédio Principal da Empresa
A interligação da filial com o meio externo ocorreu através da configuração de IP entre ela e o provedor de internet. Portanto a placa de rede conectada ao provedor ficou assim:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots//roteador-p4-pj2.png" alt="Configuração externa de IP do roteador da filial" width="426px">

E na placa de rede roteador do provedor conectada a filial:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots//roteador-provedor-pj2.png" alt="Configuração externa de IP do roteador da filial" width="426px">

Como a rede do prédio principal da empresa EHNOIS, o provedor e o servidor da Google já estão configurados é preciso apenas adicionar essas rotas ao roteador da filial e atualizar as rotas nos roteadores do provedor e do prédio principal para eles conseguirem se comunicarem com a filial.

No roteador da filial:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots//roteador-p4-pj2.png" alt="Configuração externa de IP do roteador da filial" width="426px">

E no roteador do provedor:

<div>
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-internet1.png" alt="Configuração de IP do roteador do provedor" width="426px">
  <img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/roteador-internet2.png" alt="Configuração das rotas estáticas" width="426px">
</div>


Todavia, apenas os endereços não não suficientes para que a rede da empresa acesse o servidor web. Para isso é necessário adicionar as rotas da rede do servidor no roteador da empresa EHNOIS, e vice-versa. Assim, temos no roteador da empresa EHNOIS:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rotas-pj1.png" alt="Configuração das rotas estáticas no roteador da empresa" width="426px">

E no roteador do provedor:

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/rotas-internet-pj1.png" alt="Configuração das rotas estáticas no roteador do provedor" width="426px">


### Conectando a filial ao primeiro prédio à Internet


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

<img src="https://github.com/willamemouzinho/network-simulator/blob/main/screenshots/acesso-internet-pj2.png" alt="" width="426px">

## Resultados e Conclusões
Os resultados obtidos nos testes indicam que a configuração dos dois prédios e a comunicação entre elas estão adequados. A ausência de perda de pacotes e os tempos de ida e volta consistentemente baixos sugerem uma implementação eficiente das configurações de roteamento e interconexão entre as redes.

Este cenário de diferentes redes operando sem problemas reforça a eficácia da simulação e configuração realizadas, proporcionando uma experiência prática valiosa. 
