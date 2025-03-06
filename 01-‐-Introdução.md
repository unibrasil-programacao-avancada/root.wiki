# Por que estudar Programação Avançada?

- Os programas já não são rápidos suficientes?

- As máquinas não são rápidas suficientes?

*** 

## Requisitos Sempre Mudando

[[images/super-mario.png]]

***

- **ONDE COMPRAR UM PROCESSADOR SINGLE-CORE?**

[[images/weather-prediction.png]]

## Evolução do [Intel Xeon](https://www.intel.com.br/content/www/br/pt/products/details/processors/xeon.html)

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

## Criar um Hardware 

- Criar um **hardware** para extrair paralelismo

    - O paralelismo já é extraído das instruções (*Instruction Level Paralellismo*)

    - ILP impacta diretamente na complexidade do hardware

    - ILP possui um limite devido as dependências de dados

    - Criação automática de threads é uma ideia divertida ...

        - ... Mas quem sabe fazer isso? (de forma eficiente?)

- **Solução:** Vamos prover ao processador as diversas threads e deixá-lo se preocupar em extrair o máximo de desempenho dentro das threads (paralelismo de instruções).

## Usar o Compilador

- Deixar o **compilador** fazer o trabalho sujo

    - Paralelização automática

    - Realmente é difícil de ser implementada (com bom desempenho) 
     
- **Solução:** Vamos anotar o código sequencial para ajudar o compilador a extrair o paralelismo

    - [OpenMP](https://www.openmp.org/)

    - [Cilk](https://cilk.mit.edu/programming/)

    - [CUDA](https://developer.nvidia.com/cuda-zone)

    - [Charm](https://charmplusplus.org/)

- **Limitação:** Funciona apenas para memória compartilhada


## Estender Linguagens Sequenciais

- Biblioteca de Threads

    - Define, cria e sincroniza threads.

    - Exemplo: pthreads

- Biblioteca de Passagem de Mensagem (SPMD)

    - Fork de processos, abertura de sockets.

    - Provê certa qualidade de garantia de serviço ...

    - Exemplo: *Message Passing Interface* (MPI)

## Paralelismo de Dados

- Quebrar manualmente os dados em diversos segmentos

- Definir estruturas de dados (vetores, árvores, etc.)

- Decidir qual CPU irá guardar cada parte da estrutura

- Executar a computação em “paralelo” sob cada fatia distribuída

- Recombinar as respostas

- **Limitação:** Problemas que tenham comunicações 