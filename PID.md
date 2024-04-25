# Como o Robô segue a linha?

O nosso robô já tem estrutura, motores, sensores, e microcontroladores, mas sem uma sistema que faça um o robô reconhecer a linha e corrigir seu trajéto de a cordo com ela, ele nunca vai conseguir seguir a linha. Para isso usamos um sistema de controle, o PID. Mas o que é um sistema de controle?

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
  * Exemplo: Um exemplo de controle de malha aberta é um temporizador de cozinha. Ao definir um tempo específico, o temporizador irá desligar após esse período, independentemente da quantidade ou tipo de alimento que está sendo cozido.
  * Exemplos incluem também interruptores simples e sistemas de controle de tráfego semafórico.
 
![Follow Line (3)](https://github.com/garagino/FollowLine/assets/43974512/78a0b4af-c715-42b5-89d4-285438f5f531)


* Sistemas de Controle de Malha Fechada:
  * São sistemas onde a saída é controlada com base no feedback do sistema.
  * O feedback é comparado com a referência desejada para determinar a ação de controle necessária.
  * Exemplo: Um exemplo de controle de malha fechada é o ar condicionado. O termostato mede a temperatura ambiente e ajusta a saída do ar condicionado para manter a temperatura dentro do intervalo desejado.
  * Exemplos também incluem sistemas de controle de posicionamento de robôs e sistemas de controle de velocidade de veículos.
  * O Sistema que usamos é de malha fechada.

![Follow Line (4)](https://github.com/garagino/FollowLine/assets/43974512/292e0eb8-bf6f-452f-92ef-207313b5f96b)


***


# Como Nós Usamos o Sistema de controle?

Existem várias Estratégias de controle, que são os métodos, técnicas ou abordagens utilizadas para fazer o controle propriamente dito. A que usamos é o Controle PID(Proportional–integral–derivative controller), mas antes de explicar como o PID funciona é interessante destacarmos as entradas e saídas que vão participar do Sistema.

![SchemaFolowLine_bb](https://github.com/garagino/FollowLine/assets/43974512/82cf1620-b9f9-428e-9ef4-0a20d0b9c66d)


Dado um esquema antigo como representação, mas a lógica continua a mesma independente das atualizações, existem 2 áreas destacadas, são as entradas e saídas que fazem parte do sistema, no componente marcado como "1" é o sensor que vai ler a linha, e o "2" os motores que movem o robô. O nosso sensor é formado por um array de 8 sensores que lêem de 0 a 2500(sendo 0 branco e 2500 Preto) a biblioteca da pololu que foi feita para esse sensor retorna o valor estimado de onde a linha branca está no sensor. A partir do input continuo(por isso é um sistema de controle de malha fechada) do sensor a velocidade dos motores serão alteradas para manter o robô com a linha no centro do sensor.


> Agradecimento especial ao [@joaosgotti](https://github.com/joaosgotti) por ter dado uma aula sobre sistemas de controle para o nosso Time