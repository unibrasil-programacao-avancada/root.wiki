# 01 - Concurso
Considere a realização de um concurso para seleção de candidatos para v novas vagas de uma empresa. O concurso consistiu de uma prova e até 200 inscrições eram aceitas para sua realização. A identificação de cada candidato inscrito foi feita exclusivamente pelo seu número de inscrição (valor inteiro positivo). As notas obtidas pelos candidatos (de 0 a 10) foram representadas por números reais. Considerando essas informações, ajude os organizadores do concurso a calcular o resultado final. Desta forma, o seu programa deve:

1. Ler pelo teclado o número total de inscrições n (n≤ 200) e o número de vagas v (v≤100).
2. Conter a função preencheDados, que leia pelo teclado as informações de cada uma das n inscrições, com o número de inscrição de cada aluno e a sua respectiva nota obtida na prova. Além disso, essa função deve armazenar essas informações respectivamente em dois vetores de nomes: inscritos, formado por números inteiros e notas, formado por números reais.
3. Conter a função classificatoria, que calcule e imprima o número total de candidatos classificados e a média das notas obtidas. A média deve ser impressa com duas casas decimais. Considere que a prova é eliminatória  e a nota de corte é 7,0 (sete). 
4. Conter a função ranking, que imprima na tela a lista dos números de inscrição dos v(no máximo) candidatos classificados, ordenada pelo valor da nota.
5. Se o número de candidatos classificados for menor do que v, então imprima o número de vagas ociosas.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 4 10 | 3 8.50 |
| 2341 8.9 | 2543 9.50 |
| 2543 9.5 | 2341 8.90 |
| 2544 5.7 | 2548 7.10 |
| 2548 7.1 | Numero de vagas ociosas: 7 |

# 02 - Contador de Vogais

Implemente um programa que leia caracteres da entrada padrão (um por vez) até encontrar um ponto ('.'). Seu programa deve informar o total de ocorrências de vogais no texto e para cada uma delas, o número e a frequência de ocorrências no texto. A frequência consiste na razão entre o total de ocorrências da vogal e o total de caracteres digitados. Antes do cálculo da frequência de cada vogal, seu programa deve converteras letras maiúsculas do texto, se existirem, em minúsculas. Considere que qualquer texto é terminado por um ponto e não usa acentos. O valor do total de vogais e o número de ocorrências para cada vogal, devem ser exibidos como inteiros e os valores das frequências, como valores reais com 2 casas decimais. A saída do seu programa deve seguir exatamente o padrão ilustrado no exemplo de saída aseguir.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| Os 4 modulos do curso de programacao, com duracao de 3 meses cada um, termina em dezembro. | Total de ocorrencias: 31<br>(a, 8, 0.09) (e, 8, 0.09) (i, 1, 0.01) (o, 10, 0.11) (u, 4, 0.04) |

# 03 - Dias entre Datas

Faça um programa que calcule o número total de dias entre duas datas dadas. As dadas informadas são valores inteiros que representam respectivamente dia, mês e ano. Se o ano é bissexto, ele tem um total de 366 dias. Um ano é bissexto quando ele é divisível por 4. No entanto, quando ele termina por dois zeros será bissexto se for divisível por 400. Considere que as datas informadas são válidas, ou seja, a entrada sempre respeitará os valores possíveis para dia, mês e ano.

- **Entrada:** 6 números inteiros positivos indicando dia, mês e ano da data inicial e final informadas.

- **Saída:** o total de dias entre as duas datas.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 4 4 2015 7 5 2018 | 1129 |
| 30 1 2010 24 4 2019 | 3371 |
| 2 3 2016 24 3 2016 | 22 |

# 04 - Diferença de Textos
Elabore um programa que leia do teclado dois textos quaisquer de até 100 caracteres. Os textos digitados, com tamanhos n e m, (n,m ≤ 100), devem terminar com um caracter de quebra de linha ('\n') cada um.  Se o primeiro texto digitado ocorrer completamente no segundo, ele deve ser suprimido do segundo. Se houver mais de uma ocorrência do primeiro texto no segundo, apenas a primeira deve ser removida. Caso nenhuma ocorrência seja identificada, o segundo texto permanece o mesmo. Considere os textos sem acentuação.

- **Entrada:**  Sua entrada deverá conter dois textos de tamanhos n e m, terminados pelo caracter de quebra de linha ('\n'). 

- **Saída:** A impressão do segundo texto fornecido como entrada, com a primeira ocorrência do primeiro texto suprimida, se ela existir. Caso contrário, imprimir o texto tal como foi fornecido pela entrada.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| ana<br>banana| bna |
| segunda prova<br>segunda avaliacao de programacao. | segunda avaliacao de programacao. |

# 05 - Distância de Hamming

O problema da distância de Hamming (criada por Richard Hamming) consiste em encontrar o número de posições em que duas sequências de bits de mesmo tamanho diferem. Considere ao invés de sequências de bits, dois números inteiros
positivos de exatamente 5 algarismos cada. Faça um programa que calcule a distância de Hamming entre esses dois números, indicando o número de algarismos que diferem em suas posições correspondentes. O seu programa deve ler os dois números
como entrada e pedir novos números até que eles sejam positivos e possuam exatamente 5 algarismos. Dados os dois números de 5 algarismos cada, o seu programa deve imprimir a distância de Hamming entre eles.

- **Entrada:** 2 números inteiros positivos e exatamente com 5 algarismos cada.

- **Saída:** A distância de Hamming entre eles.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 23872 33862 | Distancia de Hamming entre 23872 e 33862: 2 |
| 40 20<br>22222 22221 | Distancia de Hamming entre 22222 e 22221: 1 |
| -1111 11111<br>11111 55555 | Distancia de Hamming entre 11111 e 55555: 5 |

# 06 - Fatores Primos

Desenvolva um programa que, dado umnúmero inteiro, imprima seus fatores primos com seus respectivos expoentes.

- **Entrada:** Sua entrada deverá conter um valor inteiro n. 

- **Saída:** Sua saída deverá conter todos os fatores primos de n,  e seus respectivos expoentes, não nulos. Cada linha da sua saída deve conter o fator e o seu respectivo expoente.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 10 | 2 1<br>5 1 |
| 80 | 2 4<br>5 1 |

# 07 - Iluminação Pública

A companhia de energia elétrica de uma cidade faz relatórios periódicos para monitorar a qualidade da iluminação pública das ruas. Mais do que registrar o total de lâmpadas queimadas de uma rua, o interesse é identificar se há lâmpadas queimadas em sequência, afetando de forma mais dramática a iluminação. Periodicamente a companhia monitora a situação das lâmpadas dos postes de cada rua, registrando uma sequencia de caracteres de tamanho igual ao número de postes da rua. A sequencia possui apenas os caracteres 'L' (indicando que a lâmpada está ok) e 'D' (indicando que ela está queimada). Seu programa deve ler os caracteres 'L' ou 'D', que representam a situação de um poste, da entrada padrão (um por vez) enquanto existirem postes para serem representados. Além disso, deve identificar as sequências de lâmpadas queimadas, indicando os tamanhos delas. Informe também o tamanho da sequencia de entrada e da
maior sequencia de lâmpadas queimadas encontrada.

- **Entrada:** sequencia de caracteres 'L' e 'D'.

- **Saída:** tamanho dos blocos de lâmpadas queimadas encontrados. Na linha seguinte, informar o tamanho da sequencia de entrada e o valor do maior bloco de lâmpadas queimadas encontrado.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| LDLDDDLDDLDDDDDDDLDL | 1 3 2 7 1<br>20 7 |
| LDLDDDLDDLDDDDDDDDLDDDDLDDLLLLLDDDDDDLLL | 1 3 2 8 4 2 6<br>40 8 |
| LDDLLLLLLLLLLDDDLLLLLLLLLLLLLLLLLLDLDLDLLLL | 2 3 1 1 1<br>43 3 |

# 08 - Intercalação de Pares e Ímpares

Elabore um programa que leia do teclado n números inteiros positivos, n ≤ 50, com qualquer número de pares (p) e ímpares (i), p + i = n. Reorganize a sequência de números lidos de maneira que os números pares e ímpares sejam impressos intercaladamente, respeitando a sequência de entrada. Se sobrarem números de um dos conjuntos (pares ou ímpares), imprimí-los ao final da intercalação.

- **Entrada:** n  valores inteiros positivos, n ≤ 50.

- **Saída:** os n valores pares e ímpares intercalados.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 9<br>2 6 15 21 47 50 53 55 60 | 2 15 6 21 50 47 60 53 55 |
| 15<br>2 6 6 21 8 25 53 55 75 8 89 23 2 45 52 | 2 21 6 25 6 53 8 55 8 75 2 89 52 23 45 |

# 09 - Intervalos Ímpares

Considere um intervalo aberto de números inteiros, de limites _n_ e _m_. Faça um programa para apresentar, para cada número par contido no intervalo, a lista de números ímpares maiores que ele, que também estejam contidos no intervalo. Desta forma o programa deve imprimir um valor par por linha, seguido da lista de números ímpares maiores que ele e ao final, a soma desses valores. Se não há números pares no intervalo, nada deve ser impresso. E se, para um dado número par, a lista de ímpares for vazia, imprimir apenas o número par. Abaixo de todas as linhas, imprimir a soma total de
todos os números ímpares encontrados no intervalo. O formato de impressão dos números deve considerar a existência de pelo menos 2 algarismos.

- **Entrada:** Sua entrada deverá conter dois valores _n_ e _m_ correspondentes aos extremos do
intervalo. Considere que n e m formem um intervalo aberto, ou seja, _n_ e _m_ não precisam
ser avaliados. Considere também que n sempre seja menor que _m_.

- **Saída:** Uma sequencia de _p_ linhas, correspondentes aos _p_ números pares encontrados no intervalo aberto. Em cada linha, imprimir o número par seguido de uma seta, seguido da sequencia de números ímpares pertencentes ao intervalos e maiores que o número par. Ao final da linha imprimir o símbolo ':' e depois, a soma dos valores ímpares daquela linha,
tudo separado por espaços em branco. A última linha deve conter a soma de todos os valores ímpares do intervalo.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 2 10 | 4 --> 5 7 9 : 21<br>6 --> 7 9 : 16<br>8 --> 9 : 9<br>46 |
| 10 22 | 12 --> 13 15 17 19 21 : 85<br>14 --> 15 17 19 21 : 72<br>16 --> 17 19 21 : 57<br>18 --> 19 21 : 40<br>20 --> 21 : 21<br>275 |
| 10 15 | 12 --> 13 : 13<br>14 --><br>13 |

# 10 - Jogo de Adivinhação

Faça um programa para simular um jogo de adivinhação para n participantes. Neste jogo, duas constantes inteiras e distintas entre 0 e 100 devem ser fixadas como coringas. Defina os coringas como constantes no seu programa. Cada participante fornece continuamente números inteiros e distintos, no mesmo intervalo, até que se acerte o valor dos dois coringas(em   qualquer   ordem)   ou   que   atinja   o   número   máximo   de   tentativas permitido. O valor máximo permitido para o número de tentativas deve ser fornecido pelo teclado. O vencedor é aquele que acertar os valores dos coringas com menor número de tentativas. Desconsidere empate. O seu programa deve imprimir o número do jogador vencedor (1, 2, ... ou n) e o seu respectivo número de tentativas, além do percentual de jogadores (valor real com 2 casas decimais) que não conseguiram adivinhar os coringas no máximo de tentativas permitido. Use o comando **do-while** no seu programa. No exemplo a seguir, os valores considerados para os coringas foram 15 e 37. A saída do seu programa deve seguir exatamente o padrão ilustrado no exemplo de saída.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| Forneça o numero de participantes: 3<br>Forneça o numero maximo de tentativas: 2 | Jogador 1:<br>Forneça dois valores inteiros entre 0 e 100: 56 87<br>Forneça dois valores inteiros entre 0 e 100: 4 68<br>Jogador 2:<br>Forneça dois valores inteiros entre 0 e 100: 37 15<br>Jogador 3<br>Forneça dois valores inteiros entre 0 e 100: 5 9<br>Forneça dois valores inteiros entre 0 e 100: 15 37<br><br>Vencedor: Jogador 2 (numero de tentativas: 1)<br>Percentual de jogadores que não acertaram em nenhuma das tentativas: 0.33 |

# 11 - Máximo Divisor Comum

Obter o MDC (Máximo Divisor Comum) entre dois números inteiros.

- **Entrada:** Dois inteiros n e m (sendo n SEMPRE maior que m).

- **Saída:** Como saída, seu programa deverá exibir os números informados e o mdc entre eles, separados por espaço em branco.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 25 5 | 25 5 5 |
| 432 42 | 432 42 6 |
| 53 7 | 53 7 1 |

# 12 - Desvio

Na cidade de Nlogonia, o prefeito finalmente vai cumprir sua promessa de campanha e irá repavimentar alguns trechos de ruas. Contudo, enquanto um trecho estiver sendo repavimentado, os carros n˜ao poder˜ao us´ a-lo e portanto um desvio deve ser utilizado. 

Cada trecho de rua conecta duas esquinas na cidade, tem comprimento positivo e pode ser percorrido em ambas as direções. 

Um desvio é um caminho alternativo que pode servir como um substituto temporário para o trecho de rua em obras. Mais especificamente, se o trecho que conecta as esquinas U e V estiver interditado, o desvio deve ser uma sequência de trechos de ruas que começa em U, termina em V , e não usa o trecho que conecta U diretamente com V. O objetivo é encontrar o desvio mais curto para cada trecho, de forma a minimizar o impacto enquanto as obras estiverem sendo feitas. 

Como Integrante do Centro de Pavimentação e Carros, você deve ajudar o prefeito a calcular qual é o comprimento do desvio mais curto, para cada trecho.

- **Entrada:** A primeira linha contém dois inteiros, N e M (1 ≤ N ≤ 300), que representam, respectivamente, o número de esquinas e o número de trechos de ruas. Cada uma das M linhas seguintes contém três inteiros: U, V , e L (1 ≤ U ≤ N, 1 ≤ V ≤ N, U= V, 1 ≤ L ≤ 106), que representam um trecho de mão dupla de comprimento L que liga as esquinas U e V. Nenhum trecho de rua é representado mais de uma vez.

- **Saída:** Imprima M linhas, onde cada linha contém um inteiro. O i-ésimo inteiro deve ser o comprimento do desvio mais curto para o i-ésimo trecho, ou-1 se não for possível fazer um desvio. A ordem dos trechos na saída deve ser a mesma ordem fornecida na entrada.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 4 5<br>1 2 4<br>1 3 8<br>2 3 4<br>4 1 2<br>3 4 3 | 9<br>5<br>9<br>11<br>10 |
| 2 1<br>1 2 1 | -1 |

# 13 - Altura Mínima

Carlitos é um entusiasta de aventuras com um amor insaciável por parques de diversões. Apesar da sua paixão vibrante, Carlitos enfrenta um desafio único: a sua estatura limitada. Enquanto planeja ansiosamente sua aventura de fim de semana, ele percebe que suas limitações verticais podem atrapalhar sua experiência no parque de diversões. Não se trata apenas de escolher um parque; trata-se de encontrar um onde ele possa aproveitar a emoção dos brinquedos.

Imagine o caleidoscópio de cores, as risadas jubilosas e a adrenalina dos passeios. Carlitos sempre foi atraído pela energia dos parques de diversões. Com o fim de semana se aproximando, ele se debruça sobre os folhetos do parque, estudando os requisitos de altura de cada passeio. O objetivo dele é maximizar sua diversão, e é aí que você entra. 

Sua tarefa é ajudar Carlitos a determinar o número de passeios que ele pode desfrutar em um parque específico. Considerando sua altura e os requisitos mínimos de altura de cada passeio, orienteo a aproveitar ao máximo sua aventura no parque de diversões.

- **Entrada:** Aprimeira linha contém dois n´úmeros inteiros, N e H (1 ≤ N ≤ 6 e 90 ≤ H ≤ 200), que representam a quantidade de brinquedos em um parque e a altura de Carlitos em centímetros, respectivamente. Na segunda linha da entrada, serão fornecidas as alturas mínimas A1,...,AN (90 ≤ Ai ≤ 200) de cada um dos brinquedos do parque. 

- **Saída:** Seu programa deve imprimir uma única linha contendo a quantidade de brinquedos nos quais Carlitos pode ir, ou seja, a quantidade de brinquedos para os quais a altura de Carlitos é pelo menos tão grande quanto a altura mínima necessária.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 1 100<br>100 | 1 |
| 6 120<br>200 90 100 123 120 169 | 3 |

# 14 - _k_ pra Mais, _k_ pra Menos

A vida daquele que estuda ciência da computação nem sempre é tão fácil quanto parece. Alguns dias você pode estar implementando um algoritmo revolucionário, mas em outros você acaba relendo o mesmo livro pela décima vez. Mas a todo momento estamos buscando a mesma coisa: otimizar e automatizar tarefas. Neste caso, um professor está precisando da sua ajuda para orientar seus alunos para a próxima prova. Na opinião do professor, não é fácil decidir quanto tempo eles devem passar estudando tópicos teóricos e quanto tempo eles devem passar implementando algoritmos.

Essa não é a primeira vez que o professor leciona essa matéria, então a quantidade de dados disponíveis é tão grande que ele foi capaz de criar dois polinômios para descrever o desempenho final de cada aluno. Se o aluno gastar x unidades do seu tempo estudando teoria, sua nota aumentará em t(x). Se o aluno gastar x unidades do seu tempo implementando algoritmos, sua nota aumentará em p(x). De tal modo que o aluno que gastar a mesma quantidade x de tempo em cada uma das áreas terá a nota total t(x) + p(x).

Acontece que recentemente um dos estudantes vem se destacando de forma imprevisível. E ele não esconde sua técnica de ninguém: “eu estudo muito mais teoria do que prática!”. O professor em questão acha que isso é uma grande mentira e, para confirmar sua suspeita, ele decidiu estimar as notas dos alunos se eles sempre estudassem mais teoria do que prática (ou mais prática do que teoria). Você pode computar o polinômio q(x) = t(x+K)+p(x−K)? Ele será capaz de descrever a nota de todos os alunos se eles mudarem sua estratégia de estudo.

- **Entrada:** A entrada consiste em três linhas. Na primeira, estão dois inteiros: N, representando o grau dos polinômios t e p (1 ≤ N ≤ 105) e K (−105 ≤ K ≤ 105). Já a segunda linha contém os N + 1 coeficientes de t e a terceira linha contém os N + 1 coeficientes de p. Os coeficientes são dados em ordem crescente de grau, com o último coeficiente da linha correspondendo ao termo de grau N, sendo todos não negativos de valor no máximo 106. 

- **Saída:** Seu programa deve escrever N +1 inteiros, os coeficientes do polinômio q(x) em ordem crescente de grau, módulo 998244353.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| 1 2<br>1 2<br>0 1 | 3 3 |
| 2 0<br>1 2 3<br>4 5 6 | 5 7 9 |
| 2 -1<br> 3 3 3<br>1 0 0 | 4 998244350 3 |

# 15 - Férias Cansativas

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
