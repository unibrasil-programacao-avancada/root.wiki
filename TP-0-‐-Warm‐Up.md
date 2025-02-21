# Warm-Up

# Concurso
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

# Contador de Vogais

Implemente um programa que leia caracteres da entrada padrão (um por vez) até encontrar um ponto ('.'). Seu programa deve informar o total de ocorrências de vogais no texto e para cada uma delas, o número e a frequência de ocorrências no texto. A frequência consiste na razão entre o total de ocorrências da vogal e o total de caracteres digitados. Antes do cálculo da frequência de cada vogal, seu programa deve converteras letras maiúsculas do texto, se existirem, em minúsculas. Considere que qualquer texto é terminado por um ponto e não usa acentos. O valor do total de vogais e o número de ocorrências para cada vogal, devem ser exibidos como inteiros e os valores das frequências, como valores reais com 2 casas decimais. A saída do seu programa deve seguir exatamente o padrão ilustrado no exemplo de saída aseguir.

| Exemplo de entrada | Exemplo de Saída |
| ----- | --------|
| Os 4 modulos do curso de programacao, com duracao de 3 meses cada um, termina em dezembro. | Total de ocorrencias: 31<br>(a, 8, 0.09) (e, 8, 0.09) (i, 1, 0.01) (o, 10, 0.11) (u, 4, 0.04) |