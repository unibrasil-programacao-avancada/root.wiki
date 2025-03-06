# Programação Sequencial

- Considerado **programação sequencial** quando este é visto como uma série de instruções sequenciais que devem ser executadas num único processador.

[[images/programacao-sequencial.png]]

# Arquitetura de von Neumann

- **Memória Principal** (*Main memory*): Consiste em uma coleção de localizações, cada uma capaz de armazenar <ins>instruções e dados</ins>. Cada localização consiste em um endereço, que é usado para acessar a <ins>localização e o conteúdo da localização</ins> — as instruções ou dados armazenados na localização.

- **Central Processing Unit** (CPU): É dividida em uma <ins>unidade de controle</ins> (*Control*) e uma <ins>unidade lógica e aritmética (*ALU*).

    - **Unidade de Controle:** Responsável por decidir quais instruções de um programa devem ser executadas.

    - **ALU:** Responsável por executar as instruções reais.

    - **Registers** (Registradores): Memória de acesso muito rápido e volátil da CPU. Armazena informações sobre o estado de um programa em execução.

    - **Contador de Programa** (*Program Counter*): Registrador especial pertencente à <ins>Unidade de Controle</ins> responsável por armazenar o endereço da próxima instrução a ser executada.

[[images/von-neumann.png]]