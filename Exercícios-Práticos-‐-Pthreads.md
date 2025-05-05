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

# EP 6 - Soma de Elementos de um Vetor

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