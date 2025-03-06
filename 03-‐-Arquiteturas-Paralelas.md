# Programação Paralela

- Considerado programação paralela quando este é visto como um <ins>conjunto de partes</ins> que podem ser <ins>resolvidas concorrentemente</ins>.

- Cada parte é igualmente constituída por uma série de <ins>instruções sequenciais</ins>, mas que no seu conjunto podem ser <ins>executadas simultaneamente</ins>.

[[images/programacao-paralela.png]]

# Estrutura de Processos

[[images/estrutura-processo.png]]

***

- Quando um usuário executa um programa, o sistema operacional cria um processo — **uma instância de um programa** que está sendo executado. 

- Um processo é composto de: 

    - O programa executável em linguagem de máquina. 

    - Um bloco de memória que inclui 

        - o código executável

        - Uma pilha (**Stack**) de chamadas que mantém o controle das funções ativas. 

        - Um **heap**  e alguns outros locais de memória. 

    - Descritores de recursos que o sistema operacional alocou para o processo — por exemplo, descritores de arquivo. 

    - Informações de segurança — por exemplo, informações especificando quais recursos de hardware e
software o processo pode acessar. 

    - Informações sobre o estado do processo, como se o processo está pronto para executar ou está aguardando algum recurso, o conteúdo dos registradores e informações sobre a memória do processo.