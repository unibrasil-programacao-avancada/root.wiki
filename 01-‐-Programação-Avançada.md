# Por que estudar?

- Os programas já não são rápidos suficientes?

- As máquinas não são rápidas suficientes?

## Requisitos Sempre Mudando

[[images/super-mario.png]]

***

- **ONDE COMPRAR UM PROCESSADOR SINGLE-CORE?**

[[images/weather-prediction.png]]

## Evolução do Intel Xeon

[[images/intel-xeon.png]]

## Por que Programação Paralela?

- Dois dos principais motivos para utilizar programação paralela são:

    - **Reduzir o tempo** necessário para solucionar um problema.

    - **Resolver problemas mais complexos** e de maior dimensão.

- Outros motivos são:

    - Utilizar recursos computacionais subaproveitados.  

    - Ultrapassar limitações de memória quando a memória disponível em um único computador é insuficiente para a resolução do problema.
  
    - Ultrapassar os limites físicos que, atualmente, começam a restringir a possibilidade de construção de computadores sequenciais cada vez mais rápidos.  

# Paralelismo no Mundo Real

## Como Fazer?

- Você pode enviar emails/mensagens aos amigos e pedir ajuda

    - Mais amigos, mais tempo para para eles chegarem / se acomodarem

- Você pode criar uma lista de tarefas (pool)

    - Tarefas curtas ou longas?

- Quando um amigo ficar à toa, pegue uma nova tarefa da lista

    - Muitos amigos olhando e riscando a lista?

- Você pode ajudar na tarefa ou então ficar apenas gerenciando

    - Precisa gerenciar algo mais?

## O que é necessário?

- Definir ...

    - O que é uma tarefa

    - Atividades por tarefa (granularidade)

    - Protocolo de trabalho (divisão de tarefas)

    - Como retirar uma tarefa da lista

    - Onde colocar o resultado final

    - Como reportar eventualidades

    - Existe ordenação/sincronia entre as tarefas?

    - Existe dependência/conflito de recursos?

# Como Expressar Paralelismo?

## Inventar uma Nova Linguagem

- Não faremos isso neste curso!

- É legar, mas vale a dor?

    - Quem usará?

    - Quem vai migrar os códigos legados?

## Adaptar Linguagens Existentes

- 5 Maneiras

    - Criar um **hardware** para extrair paralelismo

    - Deixar o **compilador** fazer o trabalho sujo

        - Paralelização automática

        - Criar anotações no código sequencial

    - Usar os recursos do **sistema operacional**

        - Com memória compartilhada - threads

        - Com memória distribuída - SPMD (*Single Program Multiple Data*)

    - Usar a **estrutura de dados** para definir o paralelismo

    - Criar uma **abstração de alto nível** - Objetos, funções aplicáveis, etc.

        - Exemplo: [Streams Paralelas](https://www.oracle.com/br/technical-resources/articles/java/working-with-parallel-streams1.html) em Java