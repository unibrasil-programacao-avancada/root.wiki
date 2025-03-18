# EP1 - Explorando a Cache

## Objetivos

1. Implementar na linguagem C as duas funções para soma dos valores de uma matriz disponíveis no último slide da seção sobre [Caches](https://github.com/unibrasil-programacao-avancada/root/wiki/files/memorias_cache.pdf).

2. Testar as implementações para tamanhos de matrizes que
    1. Caibam dentro da memória cache da máquina usada
    2. Extrapolem o tamanho da memória cache disponível

3. Plotar um gráfico _Tamanho da Matriz X Tempo de Execução_ comparando as curvas geradas para as duas funções. 

4. Analisar o limiar relativo ao tamanho das matrizes a partir do qual o desempenho de uma das funções supera a outra.

## Entrega

- O exercício prático é **individual**.

- Data limite: **21/03/25 até às 23h59**

- Crie um repositório **privado** na organização `unibrasil-programacao-avancada` do GitHub seguindo a nomenclatura:
    - `exercicios-praticos-<NUMERO DE MATRÍCULA>`

- O arquivo com o código fonte deve ter o nome `ep1_cache.c`.

## Documentação

Toda a documentação deve ser feita no arquivo `README.MD` do repositório criado.

1. Nome completo.

2. Tamanho da memória cache (L1, L2 e L3) da máquina usada para testes.

3. Gráfico _Tamanho da Matriz X Tempo de Execução_

4. Análise dos valores a partir do qual uma função supera a outra em desempenho.