# Programação Sequencial

- Considerado **programação sequencial** quando este é visto como uma série de instruções sequenciais que devem ser executadas num único processador.

[[images/programacao-sequencial.png]]

# Arquitetura [de von Neumann](https://doi.org/10.1590/S0103-40141996000100017)

- **Memória Principal** (*Main memory*): Consiste em uma coleção de localizações, cada uma capaz de armazenar <ins>instruções e dados</ins>. Cada localização consiste em um endereço, que é usado para acessar a <ins>localização e o conteúdo da localização</ins> — as instruções ou dados armazenados na localização.

- **Central Processing Unit** (CPU): É dividida em uma <ins>unidade de controle</ins> (*Control*) e uma <ins>unidade lógica e aritmética (*ALU*).

    - **Unidade de Controle:** Responsável por decidir quais instruções de um programa devem ser executadas.

    - **ALU:** Responsável por executar as instruções reais.

    - **Registers** (Registradores): Memória de acesso muito rápido e volátil da CPU. Armazena informações sobre o estado de um programa em execução.

    - **Contador de Programa** (*Program Counter*): Registrador especial pertencente à <ins>Unidade de Controle</ins> responsável por armazenar o endereço da próxima instrução a ser executada.

[[images/von-neumann.png]]

# Execução Sequencial

- Instruções e dados são transferidos entre a CPU e a memória por meio de uma **interconexão** ou **barramento**.

    - Consiste em uma coleção de fios paralelos e algum hardware controlando o acesso aos fios. 

- Uma máquina de von Neumann executa <ins>uma única instrução por vez</ins>, e cada instrução opera em apenas <ins>um bloco (algumas peças) de dados</ins>.

- **Leitura da Memória** (*fetch/read*): Dados ou instruções são transferidos da memória para a CPU.

- **Escrita na Memória** (*store/write*): Dados são transferidos da CPU para a memória.

# Taxonomia de Flynn

- Na computação paralela, a **taxonomia de Flynn** é frequentemente usada para classificar arquiteturas de computadores. Ela classifica um sistema de acordo com o número de **fluxos de instruções** e o número de **fluxos de dados** que ele pode gerenciar simultaneamente.

- Um sistema von Neumann clássico é, portanto, um fluxo de instruções único, fluxo de dados único ou sistema 

    - **SISD - Single Instruction Stream, Single Data Stream**

    - Executa uma única instrução por vez e pode buscar ou armazenar um item de dados por vez.

[[images/taxonomia-flynn.png]]

- Máquinas SIMD e MISD não serão consideradas neste curso.

- Máquinas **MIMD - Multiple Instruction Stream, Multiple Data Stream** serão consideradas nas próximas aulas.

# Gargalo de von Neumann

- A separação da memória e da CPU é frequentemente chamada de **gargalo de von Neumann**, já que a interconexão determina a taxa na qual instruções e dados podem ser acessados. 

    - A quantidade potencialmente vasta de dados e instruções necessárias para executar um programa é efetivamente isolada da CPU. 

    - Em 2010, as CPUs eram capazes de executar instruções mais de <ins>cem vezes mais rápido</ins> do que podiam buscar itens da memória principal.

[[images/gargalo-von-neumann.png]]

# Modificações do Modelo von Neumann

- Desde que os primeiros computadores digitais eletrônicos foram desenvolvidos na década de 1940, cientistas da computação e engenheiros da computação fizeram muitas <ins>melhorias na arquitetura básica de von Neumann</ins>. 

- Muitas visam <ins>reduzir o problema do gargalo de von Neumann</ins>, mas muitas também visam simplesmente tornar <ins>CPUs mais rápidas</ins>. 

- Veremos três dessas melhorias: 

    - **Cache**

    - **Memória virtual** 

    - <ins>Paralelismo de baixo nível</ins> (nas próximas aulas).

## [Cache](https://github.com/unibrasil-programacao-avancada/root/wiki/files/memorias_cache.pdf)

[[images/youtube.png]] [O que é a Memória Cache?](https://www.youtube.com/watch?v=yi0FhRqDJfo)

## Memória Virtual

[[images/youtube.png]] [Memória Virtual - Hardware e Software](https://www.youtube.com/watch?v=WWRSxe0Ta_c)
