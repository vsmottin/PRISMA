[Português](README.md) | [Español](README-es.md) | English

# ID/EX Pipeline Register with Bubble Insertion (without Forwarding)

![Circuit ID_EX_stage_bubble](ID_EX_stage_bubble_imagem.png)

The `ID_EX_stage_bubble` stores data and control signals between decode (ID) and execute (EX) in [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README-en.md). Its `Clear` input selects neutral values to insert a bubble while ID waits for an operand or is flushed by a `jalr`.

[Logisim circuit](ID_EX_stage_bubble.circ). The internal subcircuit name is **`ID_EX_stage`**. The version carrying source register numbers for forwarding is [`estagioID_EX_bolha`](../estagioID_EX_bolha/README.md), documented in Portuguese.

<br>

## Interface

| Pin | Direction | Width | Description |
| :--- | :---: | :---: | :--- |
| `CLK` | Input | 1 bit | Clock; captures on the falling edge. |
| `Enable` | Input | 1 bit | Enables capture in the internal registers. |
| `Clear` | Input | 1 bit | Selects a bubble for the next enabled capture. |
| `PC_ID` / `PC_EX` | Input / Output | 32 bits | Instruction address. |
| `PCplus4_ID` / `PCplus4_EX` | Input / Output | 32 bits | Sequential address and jump return address. |
| `opcode_ID` / `opcode_EX` | Input / Output | 7 bits | Operation code. |
| `ld1_ID` / `ld1_EX` | Input / Output | 32 bits | Value read from the first source register. |
| `ld2_ID` / `ld2_EX` | Input / Output | 32 bits | Value read from the second source register; also the store data. |
| `rd_ID` / `rd_EX` | Input / Output | 5 bits | Destination register number. |
| `f3_ID` / `f3_EX` | Input / Output | 3 bits | funct3 field. |
| `f7_ID` / `f7_EX` | Input / Output | 7 bits | funct7 field. |
| `imm_ID` / `imm_EX` | Input / Output | 32 bits | Reconstructed and extended immediate. |
| `RegWrite_ID` / `RegWrite_EX` | Input / Output | 1 bit | Enables register file writes. |
| `ALUSrcB_ID` / `ALUSrcB_EX` | Input / Output | 1 bit | Selects an immediate as the second ALU operand. |
| `Jump_ID` / `Jump_EX` | Input / Output | 1 bit | Selects PC + 4 for the return-address write. |
| `ALUOp_ID` / `ALUOp_EX` | Input / Output | 2 bits | ALU operation category. |
| `Auipc_ID` / `Auipc_EX` | Input / Output | 1 bit | Selects PC as the first operand. |
| `Jalr_ID` / `Jalr_EX` | Input / Output | 1 bit | Identifies jalr for redirection in EX. |
| `Lui_ID` / `Lui_EX` | Input / Output | 1 bit | Selects zero as the first operand. |
| `MemToReg_ID` / `MemToReg_EX` | Input / Output | 1 bit | Selects memory data for register write-back. |
| `MemRead_ID` / `MemRead_EX` | Input / Output | 1 bit | Enables memory reads. |
| `MemWrite_ID` / `MemWrite_EX` | Input / Output | 1 bit | Enables memory writes. |

<br>

## Operation

Each pair in the table represents a `*_ID` input and its registered `*_EX` output; `f3` and `f7` are the actual pin labels.

| `Enable` | `Clear` | On the falling edge of `CLK` |
| :---: | :---: | :--- |
| `0` | `X` | Holds all outputs. |
| `1` | `0` | Captures data and controls received from ID. |
| `1` | `1` | Captures a bubble: `opcode_EX = 0x13`; all other outputs become zero. |

`Clear` controls multiplexers at the register inputs: **it is not an asynchronous reset** and does not override `Enable = 0`. Without a falling edge, outputs retain their values.

In the datapath, `Enable` is tied to `1` and `Clear` receives `Bubble_ID` from [`hazard_detection_unit`](../../pipelineComponentes/hazard_detection_unit/README-en.md). During a stall, IF/ID is held but ID/EX receives a bubble, allowing older instructions to advance. With `RegWrite`, `MemWrite`, and `Jalr` cleared, the bubble neither changes architectural state nor redirects PC.

<br>

## Implementation

There are 19 registers, each preceded by a two-input multiplexer selecting the ID signal or a bubble constant. All share `CLK`, `Enable`, and `Clear` through tunnels. Registers trigger on the falling edge. The opcode constant is `0x13`; all others are zero.
