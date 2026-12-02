Português | [Español](README-es.md) | [English](README-en.md)

# Registrador de Estágio ID/EX com Bolha (sem Encaminhamento)

![Circuito ID_EX_stage_bubble](ID_EX_stage_bubble_imagem.png)

O `ID_EX_stage_bubble` guarda os dados e controles entre a decodificação (ID) e a execução (EX) no [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README.md). Sua entrada `Clear` seleciona valores neutros para inserir uma bolha enquanto o ID espera um operando ou é descartado por um `jalr`.

[Circuito no Logisim](ID_EX_stage_bubble.circ). O nome interno do subcircuito é **`ID_EX_stage`**. A versão com os números dos registradores fonte para encaminhamento é o [`estagioID_EX_bolha`](../estagioID_EX_bolha/README.md).

<br>

## Interface

| Pino | Direção | Largura | Descrição |
| :--- | :---: | :---: | :--- |
| `CLK` | Entrada | 1 bit | Relógio; captura na borda de descida. |
| `Enable` | Entrada | 1 bit | Habilita a captura dos registradores internos. |
| `Clear` | Entrada | 1 bit | Seleciona uma bolha para a próxima captura habilitada. |
| `PC_ID` / `PC_EX` | Entrada / Saída | 32 bits | Endereço da instrução. |
| `PCplus4_ID` / `PCplus4_EX` | Entrada / Saída | 32 bits | Endereço sequencial e retorno de saltos. |
| `opcode_ID` / `opcode_EX` | Entrada / Saída | 7 bits | Código de operação. |
| `ld1_ID` / `ld1_EX` | Entrada / Saída | 32 bits | Valor lido do primeiro registrador fonte. |
| `ld2_ID` / `ld2_EX` | Entrada / Saída | 32 bits | Valor lido do segundo registrador fonte; também é o dado de store. |
| `rd_ID` / `rd_EX` | Entrada / Saída | 5 bits | Número do registrador de destino. |
| `f3_ID` / `f3_EX` | Entrada / Saída | 3 bits | Campo funct3. |
| `f7_ID` / `f7_EX` | Entrada / Saída | 7 bits | Campo funct7. |
| `imm_ID` / `imm_EX` | Entrada / Saída | 32 bits | Imediato já reconstruído e estendido. |
| `RegWrite_ID` / `RegWrite_EX` | Entrada / Saída | 1 bit | Habilita a escrita no banco. |
| `ALUSrcB_ID` / `ALUSrcB_EX` | Entrada / Saída | 1 bit | Seleciona imediato como segundo operando da ULA. |
| `Jump_ID` / `Jump_EX` | Entrada / Saída | 1 bit | Seleciona PC + 4 para escrita de retorno. |
| `ALUOp_ID` / `ALUOp_EX` | Entrada / Saída | 2 bits | Categoria de operação da ULA. |
| `Auipc_ID` / `Auipc_EX` | Entrada / Saída | 1 bit | Seleciona PC como primeiro operando. |
| `Jalr_ID` / `Jalr_EX` | Entrada / Saída | 1 bit | Identifica jalr para o redirecionamento no EX. |
| `Lui_ID` / `Lui_EX` | Entrada / Saída | 1 bit | Seleciona zero como primeiro operando. |
| `MemToReg_ID` / `MemToReg_EX` | Entrada / Saída | 1 bit | Seleciona o dado da memória para escrita no banco. |
| `MemRead_ID` / `MemRead_EX` | Entrada / Saída | 1 bit | Habilita leitura da memória. |
| `MemWrite_ID` / `MemWrite_EX` | Entrada / Saída | 1 bit | Habilita escrita da memória. |

<br>

## Funcionamento

Os pares da tabela representam uma entrada `*_ID` e sua saída registrada `*_EX`; os nomes `f3` e `f7` são os rótulos reais dos pinos.

| `Enable` | `Clear` | Na borda de descida de `CLK` |
| :---: | :---: | :--- |
| `0` | `X` | Mantém todas as saídas. |
| `1` | `0` | Captura os dados e controles recebidos do ID. |
| `1` | `1` | Captura uma bolha: `opcode_EX = 0x13`; todas as outras saídas vão a zero. |

`Clear` controla multiplexadores na entrada dos registradores: **não é uma limpeza assíncrona** e não supera `Enable = 0`. Sem borda de descida, as saídas mantêm seus valores.

No datapath, `Enable` fica em `1` e `Clear` recebe `Bubble_ID` da [`hazard_detection_unit`](../../pipelineComponentes/hazard_detection_unit/README.md). Durante uma pausa, IF/ID fica congelado, mas ID/EX recebe a bolha; assim, as instruções anteriores continuam avançando. Com `RegWrite`, `MemWrite` e `Jalr` zerados, a bolha não altera o estado arquitetural nem redireciona o PC.

<br>

## Implementação

Há 19 registradores, cada um precedido por um multiplexador de duas entradas: sinal do ID ou constante de bolha. Todos compartilham `CLK`, `Enable` e `Clear` por túneis. Os registradores têm disparo na borda de descida. A constante do opcode é `0x13`; todas as demais são zero.
