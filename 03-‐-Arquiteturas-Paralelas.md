# Programação Paralela

- Considerado programação paralela quando este é visto como um <ins>conjunto de partes</ins> que podem ser <ins>resolvidas concorrentemente</ins>.

- Cada parte é igualmente constituída por uma série de <ins>instruções sequenciais</ins>, mas que no seu conjunto podem ser <ins>executadas simultaneamente</ins>.

[[images/programacao-paralela.png]]

# Processos

[[images/estrutura-processo.png]]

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

# Threads

[[images/process-threads.png]]

- **Threading** fornece um mecanismo para programadores dividirem seus programas em tarefas mais ou menos independentes com a propriedade de que
quando um thread é bloqueada, outra thread pode ser executado. 

- Na maioria dos sistemas é possível alternar entre threads muito mais rápido do que é possível alternar entre processos. 

    - Isso ocorre porque threads são "mais leves" do que processos.

- Threads são contidas em processos, então elas podem usar o mesmo executável, e elas geralmente compartilham a mesma memória e os mesmos dispositivos de E/S. 

    - Na verdade, duas threads pertencentes a um processo podem compartilhar a maioria dos recursos do processo. 

    - As duas exceções mais importantes são que elas precisarão de um registro de seus próprios contadores de programa e precisarão de suas próprias pilhas de chamadas para que possam executar independentemente uma da outra.

- Se um processo é a **thread mestre** de execução e as threads são iniciadas e interrompidas pelo processo, então podemos imaginar o processo e suas threads subsidiárias como linhas:

    - Quando uma thread é iniciada, ela bifurca o processo (**fork**); 

    - Quando uma thread termina, ele se junta ao processo (**join**).

# Sistemas MIMD

[[images/flynn-mimd.png]]

- **Sistemas de múltiplas instruções, múltiplos dados** ou MIMD (_Multiple Instruction, Multiple Data_) suportam múltiplos fluxos de instruções simultâneas operando em múltiplos fluxos de dados. Assim, sistemas MIMD

- Tipicamente consistem em uma coleção de unidades de processamento ou núcleos (**cores**) totalmente independentes, cada um dos quais tem sua própria unidade de controle e sua própria ALU.

- Existem dois tipos principais de sistemas MIMD:

    - Sistemas de Memória Compartilhada

    - Sistemas de Memória Distribuída

## Memória Compartilhada

[[images/shared-memory-system.png]]

- Em um sistema de memória compartilhada uma coleção de **processadores autônomos** é conectada a um sistema de memória por meio de uma rede de interconexão, e cada processador pode acessar cada posição de memória. 

- Em um sistema de memória compartilhada, os processadores geralmente se **comunicam implicitamente acessando estruturas de dados compartilhadas**.

- Os sistemas de memória compartilhada mais amplamente disponíveis usam um ou mais **processadores multicore**.

    - Um processador multicore tem **várias CPUs ou núcleos em um único chip**. 

    - Normalmente, os núcleos têm **caches privados de nível 1**, enquanto outros caches podem ou não ser compartilhados entre os núcleos.

### Multicore UMA

[[images/uma-multicore-system.png]]

- Sistemas de Acesso Uniforme à Memória - **Uniform Memory Access**.

- Em sistemas de memória compartilhada com múltiplos processadores multicore, a interconexão pode conectar **todos os processadores diretamente à memória principal**.

- Neste tipo de sistema, o **tempo para acessar todas as posições de memória será o mesmo** para todos os núcleos.

### Multicore NUMA

[[images/numa-multicore-system.png]]

- Sistemas de Acesso Não-Uniforme à Memória - **Nonuniform Memory Access**.

- Cada processador pode ter uma **conexão direta com um bloco de memória principal**, e os processadores podem acessar os blocos de memória principal uns dos outros por meio de hardware especial integrado aos processadores.

- Neste tipo de sistema, **uma posição de memória ao qual um núcleo está diretamente conectado pode ser acessado mais rapidamente** do que um local de memória que deve ser acessado por meio de outro chip.

## Memória Distribuída

[[images/distributed-memory-system.png]]

- Em um sistema de memória distribuída, cada processador é pareado com sua **própria memória privada**, e os pares processador-memória se comunicam por
uma rede de interconexão. 

- Em sistemas de memória distribuída, os processadores geralmente se **comunicam explicitamente enviando mensagens** ou usando funções especiais que
fornecem acesso à memória de outro processador.

# [Hardware Paralelo](https://github.com/unibrasil-programacao-avancada/root/wiki/files/arquiteturas_paralelas.pdf)

# [Fundamentos e Terminologias](https://github.com/unibrasil-programacao-avancada/root/wiki/files/fundamentos.pdf)