[Português](README.md) | [Español](README-es.md) | English

# _Pipeline_ stages
This directory groups the four **stage registers**, used in the 5-stage _pipeline_ _datapaths_.

They are what make the _pipeline_ possible: since five different instructions occupy the circuit at the same time, each stage needs a "freezer" at its output. On every **falling** edge of the _clock_, the register captures the data and control signals produced by one stage and keeps them stable throughout the entire next cycle, while the previous stage is already working on the next instruction.

<br>

## Interface
| Register | Boundary | What passes through |
| :--- | :---: | :--- |
| [estagioIF_ID](estagioIF_ID/README-en.md) | _Fetch_ &rarr; _Decode_ | Raw instruction, `PC`, and `PC + 4`. |
| [estagioID_EX](estagioID_EX/README-en.md) | _Decode_ &rarr; _Execute_ | Instruction, operands `ld1`/`ld2`, `imm`, `PC`, `PC + 4`, `rd`, `opcode`, `funct3`, `funct7`, and all control signals. |
| [estagioEX_MEM](estagioEX_MEM/README-en.md) | _Execute_ &rarr; _Memory_ | Instruction, ALU result, `ld2`, `rd`, `PC + 4`, `funct3`, and the MEM and WB stage control signals. |
| [estagioMEM_WB](estagioMEM_WB/README-en.md) | _Memory_ &rarr; _Write-Back_ | Instruction, data read from memory, ALU result, `rd`, `PC + 4`, and the WB stage control signals. |

<br>

## Operation
The behavior is identical across all four, changing only **how many** and **which** signals are carried:

1. During the cycle, the inputs (`*_<previousStage>`) receive combinational values from the previous stage, which can oscillate freely.
2. On the **falling edge of `CLK`**, each internal register stores the value present at its input.
3. From that point on, the outputs (`*_<nextStage>`) hold that value **fixed** for the entire cycle, giving the next stage a stable input to work with.

> [!IMPORTANT]
> The falling edge is the **inverse** of the [register bank](../bancoRegistradores/) and [data memory](../memDados/), which write on the rising edge. Thus, writing to the bank happens in the **middle** of the cycle defined by the stage registers: just as in Patterson and Hennessy's textbook, the register is written in the first half of the cycle and read in the second. An instruction in WB and another in ID, in the same cycle, already see the new value. See [Clock edges](../../datapaths/pipeline/README-en.md#clock-edges).

In addition to the signals consumed by the _datapath_, all four registers carry the 32-bit **instruction** (`Instrucao_<previousStage>` &rarr; `Instrucao_<nextStage>`). No component consumes it after ID: it exists so that it is possible to tell, on each cycle, which instruction occupies each stage of the _pipeline_.

<br>

## Implementation
Each carried signal has its **own register**, with the bit width of the corresponding signal: 32 bits for data, 5 bits for `rd`, 3 bits for `funct3`, 1 bit for control signals, and so on.

All registers in the same stage share:
-   The **`CLK`** pin.
-   The **`Clear`** pin.
-   The **`Enable`** pin.