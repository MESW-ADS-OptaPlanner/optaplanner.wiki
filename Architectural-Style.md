# Estilo Arquitetural

O principal estilo arquitectural no qual esta aplicação se enquadra é "Pipes and Filters". A melhor forma de justificar é refutando o porquê de não terem sido escolhidos os outros estilos existentes.

# Refutando outros estilos

## Data-Centered

Começando pelas arquiteturas denominadas por "Data-Centered". Este tipo de estilo pressupõe que os dados são armazenados para depois serem usados mais tarde, no **_OptaPlanner_** esse armazenamento ocorre em _runtime_ sendo depois descartado.

## Call and Return

O **_OptaPlanner_** processa dados retorno um _output_, internamente pode ser considerado _Object Oriented_ porque foi desenvolvido em JAVA. Ou seja, devido à um limitação tecnológica.
_**Main Program/Subroutines**_ não é só existe um rotina principal que é a resolução do problema escolhido.
**_Layer_** não é, devido ao simples facto de não ter modelo nem base de dados. Logo tem apenas um layer, que é constituído pelas heurísticas e pelos parsers.

## Independent Components

Neste grupos de estilos pode se enquadrar em _**Event System**_ apenas devido ao facto de possuir um interface UI, que funciona baseada em eventos, mais uma vez não é esse o objetivo principal da aplicação.

## Virtual Machines

Neste grupo existem _**Rule-Based System**_ e _**Interperter**_. Rule Base System não é, porque não é um sistema baseado em regras. _**Interpeter**_ pode ser considerado, para isso interpretar a seguinte imagem.

![Interpeter](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Interpeter.png) 

TBD - Dúvidas
Os inputs correspondem às configurações sobre o algoritmo. A "Data" corresponde a cada score do sistema. O programa a ser interpretado corresponde ao ficheiro XML ou JSON que contem os dados do problema a ser resolvido. O "Internal state" está responsavel por indicar quando é que um melhor "score" ´w atingido. E o "Interpretaton Engine" é que faz os calculos do Score. Os parametros de entrada do novo score são os resultados do antigo score.


## Data Flow

Sem dúvida este é grupo de estilos no qual se enquadra melhor, existe um input que é processado gerando um output. Input é problema o output é o solução.
Aqui pode ser considerado _**Batch Sequential**_ ou _**Pipes and Filters**_. Batch Sequential não pode ser, porque o software permite ser interrompido gerando um output (menos valioso) e também precisa de testar as várias heurísticas logo necessita de voltar atrás para tentar encontrar o melhor resultado. Concluindo, é o estilo é **_Pipes and Filters_**.

# Outros Sub-Estilos
* Object-Oriented (limitação tecnológica JAVA)
* Repository (em _run-time_)
* Event System (presença de uma interface gráfica)
* Interpeter (sendo esta mais notória, podendo até ser confundida com o estilo principal)