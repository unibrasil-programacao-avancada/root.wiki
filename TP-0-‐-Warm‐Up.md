# Equipes

| Trabalho      | Time     |
| :---        |    :----   |         
| 01 - A Tecla ENTER do Sr. King  | Ana Sitoni, Lucas Ramalho, Diego Rosar | 
| 02 - Aritmética com Morse | Bernardo Rodrigues, Brayan da Silva, João Wotekoski | 
| 03 - Competição | Henrique Bicudo, João Godoy |
| 04 - Dígitos Diferentes | Enzo Salles, Rafael Dulcio, Gustavo de Lima |
| 05 - Fatorial | Nicolas Lovato, Gustavo da Silva, Alessandro Sydorak |
| 06 - Jogo de Estratégia | Otávio Mello, Henrique da Rocha, Marcos de Souza |
| 07 - Máquina de Verificação Automatizada | Lucas da Silva, Thiago Silva, Eduardo de Oliveira | 
| 08 - Ring Camarada | Luiz de Oliveira, Mateus Regnel |
| 09 - Teleférico | Lucas Caron, Leonardo Lemes |
| 10 - Altura Mínima | Douglas Haber, leoalvesunibrasil@gmail.com, lenkiuleo@gmail.com, Guitof66@gmail.com |
| 11 - Férias Cansativas | |
| 12 - Torres de 2 | |

# Instruções

## Entrega: 23h59 de 31/03/25

**Atenção:** Nenhum _commit_ feito após o prazo limite será considerado.

**Apresentação:** 15 minutos para cada trabalho. Podem ser usados quaisquer recursos audiovisuais.

## Pontuação

A qualidade do código e da solução implementada serão avaliados seguindo os critérios:
- Variáveis com nomes intuitivos [+]
- Modularização [+]
- Indentação [-]
- Replicação de código [-]
- Iterações ou fluxos desnecessários [-]
- Casos de teste com sucesso [+]
- Compilação sem _warnings_ [+]

A nota final comporá até **4,0 pontos do bimestre**.

## Documentação

Toda a documentação da solução implementada deverá ser feita no próprio repositório do trabalho. Podem ser utilizados tanto a `Wiki` como o arquivo `README` do repositório. Itens obrigatórios que **devem** compor a documentação:
- **Problema:** Replicar a descrição do desafio a partir do repositório de disciplina. Fazer quaisquer alterações consideradas pertinentes.
- **Modelagem do problema:** Detalhar variáveis, funções/procedimentos e estruturas utilizados.
- **Solução:** Detalhar algoritmo e/ou estruturas utilizados. 
- **Execução:** Detalhar como compilar e executar o código.
- **Desempenho:** Apresentar o número de instâncias de testes com sucesso e com falha.

Itens opcionais que **podem** compor a documentação:
- **Recursos auxiliares:** Detalhar bibliotecas, parâmetros de compilação, etc. utilizados para auxíliar a construção da solução.
- **Referências:** Artigos, livros, links, etc. utilizados em apoio ao desenvolvimento do trabalho.
- **Git:** Detalhar recursos mais avançados utilizados, como verificação de _commits_, _branches_, etc.

## Roteiro de Preparação

1. Criar o repositório da equipe seguindo o formato abaixo. 
As pastas de testes estão disponíveis no diretório [warmup](https://github.com/Engenharia-de-Software-UniBrasil/programacao-avancada/tree/main/warmup) 

`202501-<NOME DA PASTA DE TESTES DO TRABALHO SEM OS DOIS DÍGITOS IDENTIFICADORES>`

**Exemplo:** Nome do repositório da equipe responsável pelo desafio **01 - A Tecla ENTER do Sr. King**:

`202501-tecla-king` 

2. Clonar o repositório criado para o trabalho da equipe.

**Exemplo:** Clonagem do repositório da equipe responsável pelo desafio **01 - A Tecla ENTER do Sr. King**:

`git clone <URL DO REPOSITORIO>`

3. Clonar o repositório da disciplina: 

`git clone https://github.com/Engenharia-de-Software-UniBrasil/programacao-avancada.git` 

4. No diretório onde o repositório da disciplina foi clonado, manter apenas as seguintes pastas e arquivos:
- Pasta de testes específica do trabalho 
    - Exemplo: `01-tecla-king` para a equipe responsávelo pelo desafio **01 - A Tecla ENTER do Sr. King**
- Pasta `include`
- Pasta `solver`
- Arquivo `warmup.c`
- Pasta `.vscode`
- Arquivo `warmup.cbp`

**Atenção:** Todas as demais pastas e arquivos devem ser removidas do diretório `warmup` do repositório clonado.

5. Copiar a pasta `warmup` do repositório da disciplina para a pasta do repositório do trabalho da equipe
 
6. Enviar o conteúdo do repositório local do trabalho da equipe para o repositório remoto.
- `cd <REPOSITÓRIO LOCAL DO TRABALHO>`
- `git add . `
- `git commit -m "Primeiro commit"`
- `git push`

# 01 - A Tecla ENTER do Sr. King

O renomado autor Stephen King estava dando entrada nas notas de seus alunos de literatura em um site on-line que calcula a média geral. Quando ele terminou, ele percebeu que sua tecla ENTER estava quebrada. Então, em vez de entrar
com as notas de um aluno em cada linha separada, ele entrou em uma única linha, sem qualquer separação. Dado que o Sr. King não tem as habilidades para corrigir sua tecla ENTER imediatamente, ele precisa de você para calcular a
média das notas de cada aluno a partir da entrada não-separada.

Cada nota é um inteiro entre 1 e 10. Todas as notas foram escritas na base 10 sem
zeros à esquerda. Por exemplo, se as notas do aluno do Sr. King fossem 3, 10, 1 e 10, elas seriam
entrou como "310110".

- **Entrada:** A entrada consiste em uma única linha que contém uma string S não-vazia de no máximo 100 dígitos de base 10.
Existe uma única maneira de particionar S em uma lista de substrings, de forma que cada substring represente inteiros entre 1 e 10 na base 10 sem zeros à esquerda.

- **Saída:** Retorne um número racional representando a média das notas do aluno cuja notas o Sr. King entrou como S. O resultado deve ser retornado como um número decimal com exatamente dois dígitos após o ponto, arredondado se necessário.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/return-king-samples.png)

# 02 - Aritmética com Morse

O código Morse é um método usado para transmitir mensagens de texto como uma série de pontos "." e traços "-". Por exemplo, a letra "A" é representada por ".-" e a letra "B" por "-...". Este código foi usado por vários anos no exército e em aplicações civis, mas você o usará para fazer contas. 

Com isso em mente, atribuímos valores a pontos e traços e, para economizar espaço, usamos dois caracteres adicionais. A tabela a seguir mostra os quatro caracteres permitidos e seus valores.

<table>
<tr><td>Caracter</td><td>Valor</td></tr>
<tr><td>.</td><td>1</td></tr>
<tr><td>-</td><td>5</td></tr>
<tr><td>:</td><td>2</td></tr>
<tr><td>=</td><td>10</td></tr>
</table>

Um número Morse é uma sequência que contém apenas os quatro caracteres acima; seu valor é a soma do
valores atribuídos a cada caractere individual. Como exemplo, o valor de "=.-.." é 10 + 1 + 5 + 1 + 1 = 18. Observe que cada número Morse representa um valor único, mas existem valores que podem ser representado com vários números Morse. Por exemplo, existem três números Morse com o valor 3: "... ", ".:" e ":.".

Bem, os números estão prontos. Para formar expressões, também precisamos de operadores. Consideramos dois operadores aritméticos: "+" representa adição, enquanto "*" representa multiplicação. Uma expressão Morse é uma sequência de strings que intercalam números e operadores Morse, que começam e terminam com um número Morse e contém pelo menos um operador. Expressões Morse podem ser avaliadas substituindo cada número Morse por seu valor e, em seguida, avaliando a expressão matemática obtida usando o operadores de precedência e associatividade comuns. Por exemplo, o valor da expressão Morse "=.-.. + ... * :." é 18 + 3 x 3 = 18 + (3 x 3) = 27. Dada uma expressão Morse, imprima seu valor.

- **Entrada:** A primeira linha contém um número inteiro N (1 <= N <= 4) representando o número de operadores no expressão Morse. A segunda linha contém 2N + 1 strings não-vazias representando a expressão Morse. A linha intercala números e operadores Morse, sendo a primeira e a última string correspondente a números Morse. Cada número Morse tem no máximo 7 caracteres, onde cada caractere é ".", "-", ":" ou "=". Cada operador é "+" ou "*".

- **Saída:** Retorne um número inteiro representando o valor da expressão Morse.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/morse-samples.png)

# 03 - Competição

Bob e Alice estão participando de um concurso de programação em equipe. O concurso tem N problemas que deve ser resolvido em ordem. Naturalmente, existem alguns problemas que eles não podem resolver, nesse caso
eles podem pular o problema. Também pode haver problemas que somente Bob ou Alice podem resolver.

Eles querem resolver todos os problemas possíveis trocando o mínimo de tempo possível quem está no
computador programando a solução.

Dado o número de problemas e os problemas que Bob e Alice são capazes de resolver, calcule o menor número de trocas
entre o uso do computador. Qualquer um (tanto Bob como Alice) pode ser o primeiro a usar o computador.

- **Entrada:** A primeira linha contém três números inteiros N (1 <= N <= 10^9), A (1 <= A <= min (N; 5 * 10^4)) e B
(1 <= B <= min (N; 5 10^4)). A próxima linha contém números inteiros únicos que indicam os problemas que Alice pode
resolver. A linha a seguir contém B inteiros únicos, indicando os problemas que Bob pode resolver. O primeiro
problema é indicado pelo número 1, o segundo pelo número 2, o N-ésimo por N e assim por diante.


- **Saída:** O programa deve retornar um número inteiro representando o número mínimo de trocas de uso do computador.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/competicao-samples.png)

# 04 - Dígitos Diferentes

Os habitantes da Nlogônia são muito supersticiosos. Uma de suas crenças é que os números das casas de rua que têm um dígito repetido trazem azar para os moradores. Portanto, eles nunca viveriam em uma casa que tem um número de rua como 838 ou 1004.

A Rainha da Nlogônia ordenou a construção de uma nova avenida à beira-mar e quer atribuir às novas casas apenas números sem dígitos repetidos, para evitar desconforto entre os moradores. Você foi nomeado por Sua Majestade para escrever um programa que, dado dois inteiros N e M, determina o número máximo de casas que podem receber números de rua entre N e M, inclusive, que não não tem dígitos repetidos.

- **Entrada:** A entrada consiste em uma única linha que contém dois inteiros N e M, conforme descrito acima (1 <= N <= M <= 5000).

- **Saída:** Retorne um inteiro representando o número de números de casas de rua entre N e M, inclusive, sem dígitos repetidos.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/different-digits-sample.png)

# 05 - Fatorial

O fatorial de um núumero inteiro positivo N, denotado por N!, é definido como o produto dos inteiros positivos menores do que ou iguais a N. Por exemplo 4! = 4 x 3 x 2 x 1 = 24.

Dado um inteiro positivo N, você deve escrever um programa para determinar o menor número k tal que N = a1! + a2! + ... + ak!, onde cada ai, para 1 <= i <= k, é um núumero inteiro positivo.

Por exemplo, para N = 10 a resposta é 3, pois é possível escrever N como a soma de três núumeros fatoriais: 10 = 3! + 2! + 2!. Para N = 25 a resposta é 2, pois é possível escrever N como a soma de dois núumeros fatoriais: 25 = 4! + 1!.

- **Entrada:** A entrada consiste de uma única linha que contém um inteiro N (1 <= N = 100000).

- **Saída:** Seu programa deve retornar um inteiro representando a menor quantidade de núumeros fatoriais cuja soma é igual ao valor de N.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/fatorial-samples.png)

# 06 - Jogo de Estratégia

Um jogo de estratégia, com J jogadores, é jogado em volta de uma mesa. O primeiro a jogar é o jogador 1, o segundo a jogar é o jogador 2 e assim por diante. Uma vez completada uma rodada, novamente o jogador 1 faz sua jogada e a ordem dos jogadores se repete novamente. A cada jogada, um jogador garante uma certa quantidade de Pontos de Vitória. A 
pontuação de cada jogador consiste na soma dos Pontos de Vitória de cada uma das suas jogadas.

Dado o número de jogadores, o número de rodadas e uma lista representando os Pontos de Vitória na ordem em que foram obtidos, você deve determinar qual é o jogador vencedor. Caso mais de um jogador obtenha a pontuação máxima, o jogador com pontuação máxima que tiver jogado por último é o vencedor.

- **Entrada:** A entrada consiste de duas linhas. A primeira linha contém dois inteiros J e R, o número de jogadores e de rodadas respectivamente (1 <= J;R <= 500). A segunda linha contém J X R inteiros, correspondentes aos Pontos de Vitória em cada uma das jogadas feitas, na ordem em que aconteceram.

Os Pontos de Vitória obtidos em cada jogada serão sempre inteiros entre 0 e 100, inclusive.

- **Saída:** Seu programa deve retornar um inteiro correspondente ao jogador vencedor.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/jogo-estrategia-samples.png)

# 07 - Máquina de Verificação Automatizada

A Internet Computer Parts Company (ICPC) é uma loja on-line que vende peças de computadores. Pares de conectores elétricos estão entre as partes mais populares que a ICPC vende. No entanto, são também uma das peças que são devolvidas com maior frequência por clientes insatisfeitos, pois devido a erros na embalagem, conectores incompatíveis são enviados para os clientes. Um conector é composto por cinco pontos de conexão, rotulados de 1 a 5. 

Cada ponto de conexão de um conector pode ser um plugue ou uma tomada. Dizemos que dois conectores são compatíveis se, para cada rótulo, um ponto de conexão é um plugue e o outro ponto de conexão é uma tomada (em outras palavras, dois conectores são compatíveis se, para cada ponto de conexão com a mesma etiqueta, um plugue e uma tomada se encaixam).

A figura abaixo mostra exemplos de dois conectores compatíveis e dois conectores que não são compatíveis.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/automated-machine-problem.png)

ICPC está introduzindo uma Máquina de Verificação Automatizada (ACM) de última geração, com um verificador óptico, que verificará se os dois conectores empacotados para um cliente são de fato compatíveis. O hardware complexo e dispendioso do ACM está pronto, mas eles precisam de sua ajuda para concluir o software. Dadas as descrições de um par de conectores, sua tarefa é determinar se os conectores são compatíveis.

- **Entrada:**
A primeira linha contém cinco inteiros Xi (0 ≤ Xi ≤ 1 para i = 1,2, ..., 5), representando os pontos de conexão do primeiro conector. A segunda linha contém cinco inteiros Yi (0 ≤ Yi ≤ 1 para i = 1,2, ..., 5), representando os pontos de conexão do segundo conector. Na entrada, um 0 representa uma saída e um 1 representa um plugue

- **Saída:** Retorne uma String representando se os conectores são compatíveis ou não. Se forem compatíveis, retorne a letra maiúscula “Y”; caso contrário, retorne a letra maiúscula “N”.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/automated-machine-sample.png)

# 08 - Ring Camarada

Box é um esporte realmente violento. Para compensar, existe um código de conduta para manter a honra e o companheirismo em alto nível no ringue. Uma das regras mais conhecidas deste código de conduta é evitar bater no oponente abaixo da cintura ou acima do pescoço.

Dadas as alturas da cintura e pescoço de um adversário, e as alturas de um conjunto de socos, calcular quantos desses golpes são justos de acordo com a regra acima.

- **Entrada:** A primeira linha contém três inteiros W, N e P, representando respectivamente a altura da cintura
do adversário, a altura do pescoço e o número de socos lançados (1 <= W <= N 200 e 1 <= P <= 100). A segunda linha contém P inteiros H1; H2; ... Hp (1 <= H<sub>i</sub> <= 200 para i = 1; 2;...; P) indicando as alturas dos socos. Todas as alturas são dadas em centímetros.

- **Saída:** Retorne um inteiro representando o número de golpes que são justos, de acordo com o Código de conduta.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/fellowship-ring-sample.png)

# 09 - Teleférico

A turma da faculdade vai fazer uma excursão na serra e todos os alunos e monitores vão tomar um teleférico para subir 
até o pico de uma montanha. A cabine do teleférico pode levar C pessoas no máximo, contando alunos e monitores, durante uma viagem até o pico. Por questão de segurança, deve haver pelo menos um monitor dentro da cabine junto com os alunos. Por exemplo, se cabem C = 10 pessoas na cabine e a turma tem A = 20 alunos, os alunos poderiam fazer três viagens: a
primeira com 8 alunos e um monitor; a segunda com 6 alunos e um monitor; e a terceira com 6 alunos e um monitor.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/teleferico-problem.png)

Dados como entrada a capacidade C da cabine e o número total A de alunos, você deve escrever um programa para calcular o número máximo de viagens do teleférico.

- **Entrada:** A primeira linha da entrada contém um inteiro C, representando a capacidade da cabine (2 <= C <= 100). A segunda linha da entrada contém um inteiro A, representando o número total de alunos na turma (1 <= A <= 1000).

- **Saída:** Seu programa retornar um número inteiro representando o número máximo de viagens do teleférico para levar todos os alunos até o pico da montanha.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/teleferico-samples.png)

# 10 - Altura Mínima

Carlitos é um entusiasta de aventuras com um amor insaciável por parques de diversões. Apesar da sua paixão vibrante, Carlitos enfrenta um desafio único: a sua estatura limitada. Enquanto planeja ansiosamente sua aventura de fim de semana, ele percebe que suas limitações verticais podem atrapalhar sua experiência no parque de diversões. Não se trata apenas de escolher um parque; trata-se de encontrar um onde ele possa aproveitar a emoção dos brinquedos.

Imagine o caleidoscópio de cores, as risadas jubilosas e a adrenalina dos passeios. Carlitos sempre foi atraído pela energia dos parques de diversões. Com o fim de semana se aproximando, ele se debruça sobre os folhetos do parque, estudando os requisitos de altura de cada passeio. O objetivo dele é maximizar sua diversão, e é aí que você entra. 

Sua tarefa é ajudar Carlitos a determinar o número de passeios que ele pode desfrutar em um parque específico. Considerando sua altura e os requisitos mínimos de altura de cada passeio, orienteo a aproveitar ao máximo sua aventura no parque de diversões.

- **Entrada:** Aprimeira linha contém dois n´úmeros inteiros, N e H (1 ≤ N ≤ 6 e 90 ≤ H ≤ 200), que representam a quantidade de brinquedos em um parque e a altura de Carlitos em centímetros, respectivamente. Na segunda linha da entrada, serão fornecidas as alturas mínimas A1,...,AN (90 ≤ Ai ≤ 200) de cada um dos brinquedos do parque. 

- **Saída:** Seu programa deve imprimir uma única linha contendo a quantidade de brinquedos nos quais Carlitos pode ir, ou seja, a quantidade de brinquedos para os quais a altura de Carlitos é pelo menos tão grande quanto a altura mínima necessária.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 1 100<br>100 | 1 |
| 6 120<br>200 90 100 123 120 169 | 3 |


# 11 - Férias Cansativas

William está planejando suas próximas férias. Um tema recorrente em todas as suas férias é a necessidade de lidar com o cansaço. Alguns dias ele nem aproveita muito, pois depois de várias atividades o cansaço começa a ser maior do que ele consegue suportar.

Desta vez, William teve uma ideia. Ele vai estimar o impacto de cada uma das atividades de turismo em sua disposição. Ele notou que algumas das atividades de férias, como esportes e caminhadas, são cansativas, consumindo sua disposição, enquanto outras atividades, como peças de teatro e musicais, são revigorantes, recuperando sua disposição.

Mais precisamente, William começa com D unidades de disposição e separa suas atividades em dois grupos: C atividades cansativas e R atividades revigorantes. Cada atividade cansativa requer uma certa quantidade de disposição e, portanto, consome tal quantidade, quando realizada. Cada atividade revigorante lhe fornece uma certa quantidade de disposição, quando realizada. Além disso, ele ordena as atividades de cada um dos grupos segundo suas preferências, pois há atividades que ele está mais ansioso para realizar. Note que atividades dos dois conjuntos podem ser intercaladas, mas William nunca fará uma atividade de um grupo sem ter feito todas as anteriores, pois isto violaria suas preferências.

Ao longo de suas férias, ao decidir qual atividade realizar em seguida, ele escolherá a primeira atividade cansativa ainda não realizada, se tiver disposição suficiente para fazê-la. Caso contrário, ele realizará a próxima atividade revigorante ainda não realizada, se ainda houver, recuperando uma certa quantidade de disposição. Naturalmente, caso não haja mais atividades cansativas remanescentes em algum momento, ele poderá simplesmente realizar todas as atividades revigorantes restantes.

Agora, tendo em vista este processo, ele pediu sua ajuda para determinar quantas atividades (incluindo cansativas e revigorantes) ele conseguirá realizar.

- **Entrada:** A primeira linha da entrada contém 3 inteiros, D, C e R, indicando respectivamente a quantidade de disposição inicial, o número de atividades cansativas e o número de atividades revigorantes (1 ≤ D ≤ 105, 1 ≤ C ≤104 e1 ≤R≤104). Cada uma das C linhas seguintes contém um inteiro C<sub>i</sub> (1 ≤ C<sub>i</sub> ≤ 105 para 1 ≤ i ≤ C), indicando o consumo de disposição para uma atividade cansativa, em ordem de preferência. Finalmente, cada uma das R linhas seguintes contém um inteiro R<sub>i</sub> (1 ≤ R<sub>i</sub> ≤ 105 para 1 ≤ i ≤ R), indicando o retorno de disposição para uma atividade revigorante, em ordem de preferência. 

- **Saída:** Imprima uma única linha contendo um único inteiro, o número total de atividades (incluindo cansativas e revigorantes) que William conseguirá realizar.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 40 3 3<br>30<br>20<br>10<br>5<br>5<br>5 | 5 |
| 40 2 2<br>60<br>80<br>5<br>10 | 2 |
| 100 3 1<br>60<br>60<br>50<br>10 | 2 |

# 12 - Torres de 2

Uma torre de 2 de altura H é uma expressão matemática da forma

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/torre2-desc.png)

com o número dois aparecendo exatamente H vezes. O valor de uma torre de 2 é o valor da expressão correspondente. Por exemplo, o valor da torre de 2 de altura 1 é 2, o valor da torre de 2 de altura 2 é 2^2 = 4 e o valor da torre de 2 de altura 4 é 

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/torre2-instance.png)

O valor da torre de 2 de altura 5 é, portanto, 2^65536 e não há espaço suficiente nesta página para apresentar o valor total.

Dado que os valores de torres de 2 podem crescer muito, queremos saber se você pode nos ajudar a encontrar o restante desses valores quando dividido por 3.

- **Entrada:** A entrada consiste em uma única linha que contém um número inteiro H representando a altura da torre de 2 que queremos considerar (1 <= H <= 10^100).

- **Saída:** Retorne um número inteiro representando o restante da divisão do valor da torre de 2 de altura H por 3.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/torre2-samples.png)

