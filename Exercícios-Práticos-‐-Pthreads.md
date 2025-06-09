# EP 5 - Repositórios e Threads ID

## Preparação

1. Faça o clone do projeto [root](https://github.com/unibrasil-programacao-avancada/root)
2. Copie a pasta `pthreads` para o repositório dedicado aos exercícios práticos da disciplina (formato `exercicios-praticos-<RA>`) 
3. Execute os comandos:

    1. `git add .`
    2. `git commit -m "Criacao do diretorios de praticas pthreads"`
    3. `git push`

## Instruções

No arquivo `threads_id.c`, escreva um código que crie 8 threads. Cada thread deverá imprimir no console o seu identificador único (ID).

## Entrega

O código implementado deverá ser entregue (`commit` e `push`) até às 20h do dia 29/04. Na sequência, os script de verificação será executado e a entrega confirmada.

# EP 6 - Soma Entradas Vetor

## Preparação

1. Execute os passos de Preparação do EP 5 caso não tenham sido realizados.

## Instruções

1. Crie o arquivo `sum_entries.c` dentro da pasta `pthreads`.
2. No arquivo criado, escreva um programa usando pthreads que cria 8 threads e utiliza essas threads para somar todas as posições de um vetor com $2^{27}$ elementos. Inicie cada posição do vetor com valor 1.

## Entrega

O código implementado deverá ser entregue (`commit` e `push`) até às 21h do dia 05/05. Na sequência, os script de verificação será executado e a entrega confirmada.

# EP 7 - Soma Vetorial

## Preparação

1. Execute os passos de Preparação do EP 5 caso não tenham sido realizados.

## Instruções

1. Crie o arquivo `sum_vectors.c` dentro da pasta `pthreads`.
2. No arquivo criado, escreva um programa usando pthreads que cria 8 threads e utiliza essas threads para fazer a soma vetorial `R[0..N] = A[0..N] + B[0..N]`. Todos os vetores devem ter $2^{27}$ elementos e os vetores `A`e `B` devem ser iniciados com `A[i] = B[i] = i`.

## Entrega

O código implementado deverá ser entregue (`commit` e `push`) até às 21h do dia 12/05. Na sequência, os script de verificação será executado e a entrega confirmada.

# EP 8 - Reversão de Matriz

## Preparação

1. Execute os passos de Preparação do EP 5 caso não tenham sido realizados.

## Instruções

1. Crie o arquivo `matrix_reverse.c` dentro da pasta `pthreads`.
2. No arquivo criado, escreva um programa que inverta os valores das linhas de uma matriz 3x3 de  números inteiros e imprima a matriz resultante na tela. A inversão de cada linha da matriz  deve ser realizada em paralelo por threads. 

Por exemplo, para a seguinte matriz:  
1 2 3  
4 5 6  
7 8 9  

O programa deve gerar a seguinte matriz resultante:  
3 2 1  
6 5 4  
9 8 7

## Entrega

O código implementado deverá ser entregue (`commit` e `push`) até às 21h do dia 19/05. Na sequência, os script de verificação será executado e a entrega confirmada.

# EP9  - Busca Sequencial

## Preparação

1. Execute os passos de Preparação do EP 5 caso não tenham sido realizados.

## Instruções

1. Crie o arquivo `sequential_search.c` dentro da pasta `pthreads`.
2. No arquivo `sequential_search.c` crie duas funções: `void serial_sequential_search()` e `void parallel_sequential_search(int num_threads)`.
3. No arquivo `main.c` faça as chamadas das duas funções criadas.
4. No arquivo `sequential_search.c`criado, escreva um programa usando pthreads que cria 8 threads e utiliza essas threads para buscar um valor no vetor com $2^{27}$ elementos. Inicie cada posição do vetor com valor $i + 1$. Testar para valor existente e não existente no vetor. A função `void serial_sequential_search()` deve implementar uma busca serial no vetor. A função `void parallel_sequential_search(int num_threads)` deve implementar a busca paralela no vetor.

## Entrega

O código implementado deverá ser entregue (`commit` e `push`) até às 21h do dia 26/05. Na sequência, os script de verificação será executado e a entrega confirmada.

# EP10  - Max Min

## Preparação

1. Execute os passos de Preparação do EP 5 caso não tenham sido realizados.

## Instruções

1. Crie o arquivo `max_min.c` dentro da pasta `pthreads`.
2. No arquivo `max_min.c` crie duas funções: `void serial_max_min()` e `void parallel_max_min(int num_threads)`.
3. No arquivo `main.c` faça as chamadas das duas funções criadas.
4. No arquivo `max_min.c`criado, escreva um programa usando pthreads que cria 8 threads e utiliza essas threads para buscar os valores máximo e mínimo de um vetor com $2^{27}$ elementos. Inicie cada posição do vetor com um valor randômico entre 0 e 1000. A função `void serial_max_min()` deve implementar uma busca serial no vetor. A função `void parallel_max_min(int num_threads)` deve implementar a busca paralela no vetor.

## Entrega

O código implementado deverá ser entregue (`commit` e `push`) até às 21h do dia 02/06. Na sequência, os script de verificação será executado e a entrega confirmada.

# EP11  - Mutex Entradas Vetor

## Preparação

1. Execute os passos de Preparação do EP 5 caso não tenham sido realizados.

## Instruções

1. Crie o arquivo `mutex_sum_entries.c` dentro da pasta `pthreads`.
2. No arquivo `mutex_sum_entries.c` crie uma função: `void parallel_mutex_sum_entries(int num_threads)`.
3. No arquivo `main.c` crie uma função análoga à do EP 6 chamada `void serial_mutex_sum_vector_entries()`. Ela deve somar as entradas do vetor preenchido com números inteiros aleatórios entre 0 e 1000.
4. No arquivo `mutex_sum_entries.c`criado, escreva um programa usando pthreads que cria 8 threads e utiliza essas threads para somar todas as posições de um vetor com $2^{27}$ elementos. Inicie cada posição do vetor com um valor randômico entre 0 e 1000. A função `void mutex_sum_entries(int num_threads)` deve implementar a busca paralela no vetor e deve **obrigatoriamente** utilizar `mutex` para agregação das somas parciais de cada thread.

## Entrega

O código implementado deverá ser entregue (`commit` e `push`) até às 21h do dia 09/06. Na sequência, os script de verificação será executado e a entrega confirmada.

# EP12  - Mutex Min Max

## Preparação

1. Execute os passos de Preparação do EP 5 caso não tenham sido realizados.

## Instruções

1. Crie o arquivo `mutex_min_max.c` dentro da pasta `pthreads`.
2. No arquivo `mutex_min_max.c` crie uma função: `void parallel_mutex_min_max(int num_threads)`.
3. No arquivo `main.c` crie uma função análoga à do EP 10 chamada `void serial_mutex_min_max()`. Ela deve encontrar os valores máximo e mínimode um  vetor preenchido com números inteiros aleatórios entre 0 e 1000.
4. No arquivo `mutex_min_max.c`criado, escreva um programa usando pthreads que cria 8 threads e utiliza essas threads para encontrar os valores máximo e mínimo de um vetor com $2^{27}$ elementos preenchido com números inteiros aleatórios entre 0 e 1000. A função `void parallel_mutex_min_max(int num_threads)` deve implementar a busca paralela no vetor e deve **obrigatoriamente** utilizar `mutex` para a identificação dos valores máximo e mínimo de cada thread.

## Entrega

O código implementado deverá ser entregue (`commit` e `push`) até às 21h do dia 16/06. Na sequência, os script de verificação será executado e a entrega confirmada.