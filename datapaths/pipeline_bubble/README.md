Português | [Español](README-es.md) | [English](README-en.md)

# Datapath - Pipeline com bolhas automáticas

![Datapath do pipeline com bolhas automáticas](pipeline_bubble_image.png)

Este processador **RISC-V** divide a execução em cinco estágios. Enquanto uma instrução faz um cálculo, outra pode ler registradores e uma terceira pode ser buscada na memória.

Se uma instrução precisa de um resultado que ainda não foi gravado, o circuito espera automaticamente. Ele também usa predição estática de desvios para escolher qual instrução buscar antes de conhecer o resultado da comparação.

Esta versão não possui _forwarding_ (encaminhamento): os resultados precisam chegar ao banco de registradores antes de serem usados por outra instrução.

<br>

## O caminho de uma instrução

| Estágio | O que faz | Principais componentes |
| :---: | :--- | :--- |
| **IF - Busca** | Lê a instrução e escolhe o próximo endereço. | PC, memória de instruções e preditor de desvios. |
| **ID - Decodificação** | Identifica a operação, lê os operandos e verifica desvios e dependências. | Decodificador, banco de registradores e unidades de controle. |
| **EX - Execução** | Faz o cálculo da instrução ou de um endereço. | ULA e seus seletores de entrada. |
| **MEM - Memória** | Lê ou grava dados, quando a instrução pede. | Memória de dados e controle de endereçamento. |
| **WB - Escrita do resultado** | Grava o resultado no registrador de destino. | MUXes de seleção do resultado e banco de registradores. |

Entre os estágios ficam os registradores **`IF/ID`, `ID/EX`, `EX/MEM` e `MEM/WB`**. Eles guardam os dados e controles de cada instrução para o estágio seguinte.

### IF: buscar e prever

O **PC** aponta a instrução que a [memória de instruções](../../componentes/memInstrucoes/) deve entregar. Um somador calcula `PC + 4`, o próximo endereço em sequência. Se o [preditor estático](../../componentes/pipelineComponentes/static_branch_predictor/README.md) prever um desvio como tomado, outro somador calcula seu destino: `PC + Imm_B`.

O registrador `IF/ID` guarda a instrução, seu PC e seu `PC + 4`.

### ID: entender a instrução e conferir os dados

O [decodificador](../../componentes/decodificador/) identifica os campos da instrução e monta seu imediato. O [banco de registradores](../../componentes/bancoRegistradores/) fornece os operandos, e a [unidade de controle](../../componentes/ucPrincipal/control_unit_bubble.circ) define como executar a operação.

A [unidade de conflitos](../../componentes/pipelineComponentes/hazard_detection_unit/README.md) verifica se é preciso esperar por dados. Para desvios, a [mini-ULA `idULA`](../../componentes/pipelineComponentes/idULA/) e o [controle de desvio](../../componentes/ucDesvio/) conferem a condição real.

### EX: calcular

A [ULA](../../componentes/ULA/) faz cálculos, operações lógicas e endereços de memória, conforme o [controle da ULA](../../componentes/ucULA/). Seus MUXes escolhem registradores, imediato, PC para `auipc` ou zero para `lui`.

Para `jalr`, calcula `rs1 + imediato`. O circuito zera o bit menos significativo antes de usar o resultado como destino.

### MEM: acessar os dados

A [memória de dados](../../componentes/memDados/) usa o endereço calculado em EX. Uma instrução como `lw` lê um valor, uma como `sw` grava o dado vindo de `rs2`.

O [controle de endereçamento](../../componentes/ucEnderecamento/) permite acessos de 1, 2 ou 4 bytes e seleciona a extensão de sinal nas leituras.

### WB: guardar o resultado

O MUX `MemToReg` escolhe entre o resultado da ULA e o dado lido da memória. Para `jal` e `jalr`, o MUX `Jump` escolhe o **PC + 4 da própria instrução**, que será o endereço de retorno.

`RegWrite` habilita a gravação desse valor no registrador de destino.

<br>

## Por que inserir bolhas?

Considere estas instruções:

```asm
addi x1, x0, 5
add  x2, x1, x1
```

A `add` precisa do novo valor de `x1`, mas a `addi` ainda não o gravou. Como não há encaminhamento, o circuito mantém a `add` em ID e espera.

Durante a espera:

1. **PC e `IF/ID` ficam parados**, preservando as instruções em IF e ID.
2. O registrador [`ID/EX`](../../componentes/estagiosPipeline/ID_EX_stage_bubble/README.md) recebe uma **bolha**: controles que não escrevem registradores, não gravam memória e não provocam saltos.
3. As instruções mais antigas continuam passando por EX, MEM e WB.

Neste exemplo, são inseridas **duas bolhas**. Quando a `addi` chega a WB e grava `x1`, a `add` pode avançar com os operandos corretos. O mesmo ocorre com um _load_ seguido imediatamente por uma instrução que usa seu resultado.

A unidade considera apenas os registradores realmente lidos (`read_rs1` e `read_rs2`) e ignora escritas em `x0`. Isso evita pausas desnecessárias.

<br>

## Como os desvios são previstos e corrigidos?

O preditor usa a regra **BTFNT**:

- **Desvio para trás:** prevê que será tomado, como costuma acontecer nas repetições de um laço.
- **Desvio para frente:** prevê que a execução seguirá em `PC + 4`.

**IF faz a previsão, ID verifica se ela estava certa.** Em ID, uma AND combina o sinal do imediato com a indicação de desvio condicional para reconstruir a previsão. A XOR compara essa previsão com a decisão real da unidade de controle.

Se a previsão estiver correta, a instrução buscada é mantida. Se estiver errada, o circuito corrige o PC e substitui a instrução do caminho errado por um `nop`.

Por exemplo, na saída de um laço, um desvio para trás pode ter sido previsto como tomado. Se a condição for falsa, o processador descarta a instrução buscada no destino e volta ao **PC + 4 daquele desvio**, disponível como `PCplus4_ID`.

| Situação | O que acontece |
| :--- | :--- |
| Previsão correta | Mantém a instrução buscada, **sem bolha de controle**. |
| Previsão incorreta | Corrige o PC e descarta IF: **1 bolha**. |
| Desvio esperando um operando | Aguarda em ID, a predição não elimina a dependência de dados. |
| `jal` em ID | Redireciona para `PC_ID + imediato` e descarta IF: **1 bolha**. |
| `jalr` em EX | Usa o destino calculado pela ULA e descarta IF e ID: **2 bolhas**. |

As bolhas de controle da tabela podem se somar às esperas por dados. `jal` e `jalr` não são previstos por este preditor.

### Quem escolhe o próximo PC?

Os três MUXes à esquerda do PC trabalham em sequência:

1. O primeiro escolhe o endereço correto de ID: `PCplus4_ID` ou o destino calculado pelo somador de ID. O seletor é `PCSrc_ID`, vindo da unidade de controle.
2. O segundo aplica esse endereço quando `Redirect_ID = 1`. Caso contrário, mantém o endereço previsto em IF.
3. O terceiro dá prioridade ao `jalr` que está em EX, pois ele é mais antigo que as instruções em ID e IF.

A saída da XOR entra no pino chamado `PCSrc_ID` da unidade de conflitos. **Nesse pino, ela é um pedido de redirecionamento**, aceito apenas quando não há `Stall` nem `jalr` em EX. Esse caminho também atende a `jal`.

<br>

## Sinais de pausa e descarte

| Sinal | Para que serve |
| :--- | :--- |
| `Stall` | Mantém PC e `IF/ID` parados enquanto falta um operando. |
| `Redirect_ID` | Autoriza a correção do PC ou o salto `jal` de ID. |
| `Flush_IF` | Troca a instrução que entraria em `IF/ID` por `0x00000013` (`nop`). |
| `Bubble_ID` | Coloca controles neutros em `ID/EX`. |

**Pausar preserva uma instrução para executá-la depois, descartar elimina uma instrução do caminho errado.** Durante uma pausa, as instruções mais antigas continuam avançando. Um `jalr` em EX pode liberar a atualização do PC mesmo durante `Stall`.

<br>

## Clock e fim do programa

O PC e os registradores de estágio capturam valores na **borda de descida**. O banco de registradores e a memória de dados escrevem na **borda de subida**. Assim, WB pode gravar um resultado antes de ID capturá-lo no mesmo ciclo.

A unidade de controle ativa `Stop` ao encontrar um `opcode` não reconhecido, como no marcador `0xFFFFFFFF`. Isso interrompe a atualização do PC, as escritas na memória e o contador de ciclos.