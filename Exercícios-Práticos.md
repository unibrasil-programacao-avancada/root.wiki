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

# EP 2 - Envio de Mensagens MPI

## Objetivos

1. Praticar o modo padrão de troca de mensagens via MPI.

## Entrega

O exercício prático é **individual**.

Data limite: **28/03/25 até às 23h59**.

## Roteiro

1. Implemente, na linguagem C, o código disponível na página 24 dos [slides sobre MPI](https://github.com/unibrasil-programacao-avancada/root/wiki/files/mpi.pdf).

2. Modifique o código para:
    - Fazer o processo de `rank 0` sincronizar a recepção das mensagens enviadas pelos demais processos. Use a função `MPI_Probe`.
    - Fazer o processo de `rank 0` obter o número de elementos recebidos em cada mensagem enviada pelos demais processos. Use a função `MPI_Get_count`.
    - Fazer o processo de `rank 0` imprimir a quantidade de elementos enviados pelos demais processos.

3. O arquivo com o código fonte deve ser nomeado como `ep2_mpi_alive.c`.

4. O código deve ser enviado para o repositório privado criado no exercício prático 1.

5. Adicione uma nova seção ao arquivo `README.MD` para descrever o funcionamento do código implementado e das funções MPI utilizadas.

# EP 3 - Mensagens em Buffer  MPI

## Objetivos

1. Praticar o uso de buffer no envio de mensagens via MPI.

## Entrega

O exercício prático é **individual**.

Data limite: **07/04/25 até às 23h59**.

## Roteiro

1. Implemente, na linguagem C, o código disponível na página 30 dos [slides sobre MPI](https://github.com/unibrasil-programacao-avancada/root/wiki/files/mpi.pdf).

2. Modifique o código para:
    - Cada processo imprima a mensagem "Argh!" quando encontrar o seu próprio `rank` na etapa de recepção das mensagens.

3. Responda as seguintes questões:
    - Nas etapas de envio e recepção, quais variáveis exibem localidade temporal?
    - Qual o tamanho mínimo de cache (bytes) para que as etapas de envio de mensagem possam explorar tanto a localidade temporal quanto a espacial? Assuma que cada caracter ocupe apenas 1 byte na memória.
    - Qual o modelo de arquitetura de memória, compartilhada ou distribuída, é utilizado neste código para programação paralela? Justifique.

4. O arquivo com o código fonte deve ser nomeado como `ep3_mpi_greetings.c`.

5. O código deve ser enviado para o repositório privado criado no exercício prático 1.

6. Adicione uma nova seção ao arquivo `README.md` para descrever o funcionamento do código implementado e das funções MPI utilizadas.

# EP 4 - Tipos Derivados em  MPI

## Objetivos

1. Praticar o uso de tipos derivados em MPI. O foco será no tipo `vector`.

## Entrega

O exercício prático é **individual**.

Data limite: **07/04/25 até às 23h59**.

## Roteiro

1. Usando a linguagem C, complete a implementação do código disponível na página 54 dos [slides sobre MPI](https://github.com/unibrasil-programacao-avancada/root/wiki/files/mpi.pdf).

2. Funcionamento do código:
    - Criar uma matriz de tamanho 2 x 2 (pelo menos).
    - Um processo de `rank 0` deverá fazer 2 envios, cada um para uma coluna diferente da matriz.
    - O processo receptor deverá imprimir o seu próprio `rank` e as colunas recebidas. 

3. O arquivo com o código fonte deve ser nomeado como `ep4_mpi_vector.c`.

4. O código deve ser enviado para o repositório privado criado no exercício prático 1.

5. Adicione uma nova seção ao arquivo `README.md` para descrever o funcionamento do código implementado e das funções MPI utilizadas.