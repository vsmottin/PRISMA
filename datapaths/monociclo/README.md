Português | [Español](README-es.md) | [English](README-en.md)

# Caminho de Dados Monociclo

![Circuito do monociclo](monociclo_imagem.png)

O [circuito `main.circ`](main.circ) implementa um processador RISC-V de **ciclo único**: busca, decodificação, execução, acesso à memória e escrita do resultado pertencem à mesma instrução durante o ciclo. Não há registradores intermediários de pipeline, encaminhamento nem inserção de bolhas. Esta é a base das versões em [`datapaths/`](../README.md).

<br>

## Interface e componentes

O circuito principal não expõe pinos de entrada ou saída. A interação é feita pelo relógio, pelas memórias e pelas sondas do Logisim. Os caminhos de dados principais têm 32 bits; os endereços dos registradores têm 5 bits.

| Bloco | Papel no circuito |
| :--- | :--- |
| Registrador `PC`, somadores e multiplexadores | Guardam o endereço da instrução e escolhem o próximo endereço. |
| [Memória de instruções](../../componentes/memInstrucoes/README.md) | Entrega a instrução apontada pelo PC. |
| [Decodificador](../../componentes/decodificador/README.md) | Separa `opcode`, `rd`, `rs1`, `rs2`, `funct3`, `funct7` e reconstrói o imediato. |
| [Controle principal](../../componentes/ucPrincipal/README.md) | Gera os controles de escrita, memória, operandos e próximo PC. |
| [Banco de registradores](../../componentes/bancoRegistradores/README.md) | Lê dois operandos e recebe o resultado destinado a `rd`; `x0` permanece zero. |
| [Controle da ULA](../../componentes/ucULA/README.md) e [ULA](../../componentes/ULA/README.md) | Selecionam e executam aritmética, lógica, deslocamentos e comparações. |
| [Controle de desvio](../../componentes/ucDesvio/README.md) | Interpreta o resultado da comparação para gerar `BranchSrc`. |
| [Controle de endereçamento](../../componentes/ucEnderecamento/README.md) e [memória de dados](../../componentes/memDados/README.md) | Tratam endereço, tamanho, seleção de bytes e extensão das leituras. |
| [Contador de ciclos](../../componentes/contadorCiclos/README.md) | Conta as subidas do relógio enquanto `Stop = 0`. |

<br>

## Funcionamento

### Busca e decodificação

O `PC` endereça a ROM de instruções. Em paralelo, um somador produz `PC + 4`. O decodificador separa os campos da instrução e produz o imediato de 32 bits; o banco lê `rs1` e `rs2` de forma combinacional. O controle principal decodifica o `opcode`.

### Execução e memória

O primeiro operando da ULA é o valor de `rs1`, o PC para `auipc`, ou zero para `lui`. O segundo é o valor de `rs2` ou o imediato, conforme `ALUSrcB`. A `ucULA` combina `ALUOp`, `opcode`, `funct3` e `funct7` para produzir `ALUControl`, `subSeletor` e `sraiSeletor`.

Para `load` e `store`, a ULA calcula `rs1 + imm`. A unidade de endereçamento usa `funct3`, o endereço e `MemWrite` para gerar as habilitações de byte, o tamanho, o deslocamento e a seleção de leitura sem sinal. A memória recebe o valor de `rs2` nas escritas; nas leituras entrega o dado já estendido para 32 bits.

### Escrita do resultado

`MemToReg` escolhe entre o resultado da ULA e o dado da memória. Depois, `Jump` seleciona `PC + 4` para o retorno de `jal` ou `jalr`. O resultado final chega à entrada de escrita do banco; `RegWrite` habilita a gravação em `rd`.

### Próximo PC

| Situação | Endereço selecionado |
| :--- | :--- |
| Execução sequencial ou desvio não tomado | `PC + 4`. |
| Desvio condicional tomado ou `jal` | `PC + imm`. |
| `jalr` | Resultado da ULA (`rs1 + imm`); o multiplexador `Jalr` tem prioridade. |

Nos desvios condicionais, a própria ULA compara os operandos. A `ucDesvio` interpreta `funct3` e a saída `Zero`; o controle principal combina `BranchSrc` com a classe da instrução para gerar `PCSrc`.

> [!NOTE]
> O caminho de `jalr` neste circuito usa diretamente a saída da ULA, sem uma máscara explícita para limpar o bit 0. Use destinos alinhados nos programas de teste.

<br>

## Relógio e parada

O registrador do PC usa a **borda de subida**, assim como o banco de registradores, a memória de dados e o contador. Durante o intervalo entre bordas, os caminhos combinacionais devem se estabilizar. Isso difere dos registradores de estágio dos pipelines, que capturam na descida.

O controle ativa `Stop` quando o `opcode` não pertence a nenhuma classe reconhecida. Por exemplo, uma palavra `0xFFFFFFFF` ou uma posição zerada da ROM produz parada. No circuito superior, portas AND geram `CLK AND NOT Stop` para o PC, a memória de dados e o contador. O relógio do banco de registradores continua ligado a `CLK`; `Stop` não é um reset geral.

<br>

## Como executar e conferir

1. Na raiz do repositório, execute `java -jar logisim-evolution-4.1.0-all.jar` e abra `datapaths/monociclo/main.circ`.
2. Entre na memória de instruções e carregue a imagem de um programa, por exemplo [`fatorial.txt`](../../codigos/fatorial/fatorial.txt) ou [`soma_vetor.txt`](../../codigos/soma_vetor/soma_vetor.txt). Consulte os respectivos manuais para a preparação da memória de dados e os resultados esperados.
3. Reinicie a simulação para começar com o PC e os registradores no estado inicial; prepare a memória de dados conforme o programa.
4. Avance o relógio manualmente e acompanhe PC, instrução, operandos, resultado da ULA, escrita no banco e contador. Depois, habilite os pulsos automáticos se desejar.
5. Ao atingir `Stop`, compare os registradores e a memória com o resultado descrito no manual do programa.

Não são necessários `nop`s entre instruções dependentes neste monociclo. Os programas com bolhas manuais para pipeline também podem ser executados, mas cada `nop` consome um ciclo.

<br>

## Implementação

O circuito importa os blocos funcionais como bibliotecas por caminhos relativos em `../../componentes/`. Somadores de 32 bits calculam o endereço sequencial e o alvo relativo ao PC. Multiplexadores escolhem operandos, dado de escrita e próximo PC; túneis distribuem os sinais nomeados. O estado fica no PC, no banco, na memória de dados e no contador. Preserve a estrutura de diretórios para manter válidas as referências das bibliotecas.
