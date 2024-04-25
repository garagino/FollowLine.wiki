# Como o Robô segue a linha?

O nosso robô já tem estrutura, motores, sensores, e microcontroladores, mas sem uma sistema que faça um o robô reconhecer a linha e corrigir seu trajéto de a cordo com ela ele nunca vai conseguir seguir a linha. Para isso usamos um sistema de controle, o PID. Mas o que é um sistema de controle?

Os sistemas de controle são projetados para regular o comportamento de sistemas dinâmicos, seja abrindo e fechando válvulas, ajustando velocidades de motores, ou qualquer outra ação necessária para atingir um objetivo específico. A escolha do tipo de sistema de controle e do controlador depende das características do sistema a ser controlado e dos requisitos de desempenho.
Um sistema mantem um Controle de variáveis, tais como:
* Temperatura
* Velocidade
* Posição
* Pressão

Os sistemas de controle são utilizados em diversas áreas, como na indústria automotiva, aviação, robótica, automação residencial, entre outros.

Existem 2 tipos de sistemas de controle: Os de malha aberta, e Os de malha fechada.

* Sistemas de Controle de Malha Aberta:
  * O controle de malha aberta é um tipo de controle que não utiliza feedback para ajustar a saída do sistema.
  * As ações de controle são baseadas apenas na entrada e não há correção com base na saída do sistema.
  * Exemplos incluem interruptores simples e sistemas de controle de tráfego semafórico.
 
![Follow Line (3)](https://github.com/garagino/FollowLine/assets/43974512/78a0b4af-c715-42b5-89d4-285438f5f531)


* Sistemas de Controle de Malha Fechada:
  * São sistemas onde a saída é controlada com base no feedback do sistema.
  * O feedback é comparado com a referência desejada para determinar a ação de controle necessária.
  * Exemplos incluem sistemas de controle de temperatura, posicionamento de robôs e sistemas de controle de velocidade de veículos.

![Follow Line (4)](https://github.com/garagino/FollowLine/assets/43974512/292e0eb8-bf6f-452f-92ef-207313b5f96b)


***


# Como Nós Usamos o Sistema de controle?



> Agradecimento especial ao [@joaosgotti](https://github.com/joaosgotti) por ter dado uma aula sobre sistemas de controle para o nosso Time