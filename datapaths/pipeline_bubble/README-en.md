[Português](README.md) | [Español](README-es.md) | English

# Datapath - Pipeline with automatic bubbles

![Pipeline datapath with automatic bubbles](pipeline_bubble_image.png)

This **RISC-V** processor divides execution into five stages. While one instruction performs a calculation, another can read registers and a third can be fetched from memory.

If an instruction needs a result that has not been written yet, the circuit waits automatically. It also uses static branch prediction to choose which instruction to fetch before the comparison result is known.

This version has no _forwarding_: results must reach the register file before another instruction can use them.

<br>

## The path of an instruction

| Stage | What it does | Main components |
| :---: | :--- | :--- |
| **IF - Fetch** | Reads the instruction and chooses the next address. | PC, instruction memory and branch predictor. |
| **ID - Decode** | Identifies the operation, reads operands and checks branches and dependencies. | Decoder, register file and control units. |
| **EX - Execute** | Performs the instruction's calculation or computes an address. | ALU and its input selectors. |
| **MEM - Memory** | Reads or writes data when the instruction requires it. | Data memory and addressing control. |
| **WB - Write-back** | Writes the result to the destination register. | Result-selection MUXes and register file. |

The **`IF/ID`, `ID/EX`, `EX/MEM` and `MEM/WB`** registers sit between the stages. They hold each instruction's data and controls for the next stage.

### IF: fetch and predict

The **PC** points to the instruction that [instruction memory](../../componentes/memInstrucoes/) should provide. An adder calculates `PC + 4`, the next sequential address. If the [static predictor](../../componentes/pipelineComponentes/static_branch_predictor/README-en.md) predicts a branch taken, another adder calculates its target: `PC + Imm_B`.

The `IF/ID` register holds the instruction, its PC and its `PC + 4`.

### ID: understand the instruction and check the data

The [decoder](../../componentes/decodificador/) identifies the instruction fields and assembles its immediate. The [register file](../../componentes/bancoRegistradores/) provides the operands, and the [control unit](../../componentes/ucPrincipal/control_unit_bubble.circ) determines how to execute the operation.

The [hazard detection unit](../../componentes/pipelineComponentes/hazard_detection_unit/README-en.md) checks whether the instruction must wait for data. For branches, the [mini-ALU `idULA`](../../componentes/pipelineComponentes/idULA/) and [branch control](../../componentes/ucDesvio/) evaluate the actual condition.

### EX: calculate

The [ALU](../../componentes/ULA/) performs calculations, logical operations and memory address calculations, as directed by [ALU control](../../componentes/ucULA/). Its MUXes select registers, the immediate, the PC for `auipc` or zero for `lui`.

For `jalr`, it calculates `rs1 + immediate`. The circuit clears the least significant bit before using the result as the target.

### MEM: access data

[Data memory](../../componentes/memDados/) uses the address calculated in EX. An instruction such as `lw` reads a value; one such as `sw` writes the data from `rs2`.

[Addressing control](../../componentes/ucEnderecamento/) supports accesses of 1, 2 or 4 bytes and selects sign extension for reads.

### WB: store the result

The `MemToReg` MUX selects between the ALU result and the data read from memory. For `jal` and `jalr`, the `Jump` MUX selects **the instruction's own PC + 4**, which becomes the return address.

`RegWrite` enables writing this value to the destination register.

<br>

## Why insert bubbles?

Consider these instructions:

```asm
addi x1, x0, 5
add  x2, x1, x1
```

The `add` needs the new value of `x1`, but the `addi` has not written it yet. Without forwarding, the circuit holds the `add` in ID and waits.

During the wait:

1. **PC and `IF/ID` remain frozen**, preserving the instructions in IF and ID.
2. The [`ID/EX`](../../componentes/estagiosPipeline/ID_EX_stage_bubble/README-en.md) register receives a **bubble**: controls that do not write registers, write memory or trigger jumps.
3. Older instructions keep advancing through EX, MEM and WB.

In this example, **two bubbles** are inserted. When the `addi` reaches WB and writes `x1`, the `add` can advance with the correct operands. The same happens when a _load_ is immediately followed by an instruction that uses its result.

The unit considers only registers that are actually read (`read_rs1` and `read_rs2`) and ignores writes to `x0`. This avoids unnecessary stalls.

<br>

## How are branches predicted and corrected?

The predictor uses the **BTFNT** rule:

- **Backward branch:** predicts taken, as commonly happens in loop iterations.
- **Forward branch:** predicts that execution will continue at `PC + 4`.

**IF makes the prediction; ID checks whether it was correct.** In ID, an AND gate combines the immediate's sign with the conditional-branch indicator to reconstruct the prediction. The XOR gate compares this prediction with the control unit's actual decision.

If the prediction is correct, the fetched instruction is kept. If it is wrong, the circuit corrects the PC and replaces the wrong-path instruction with a `nop`.

For example, when exiting a loop, a backward branch may have been predicted taken. If the condition is false, the processor discards the instruction fetched at the target and returns to **that branch's PC + 4**, available as `PCplus4_ID`.

| Situation | What happens |
| :--- | :--- |
| Correct prediction | Keeps the fetched instruction, with **no control bubble**. |
| Incorrect prediction | Corrects the PC and discards IF: **1 bubble**. |
| Branch waiting for an operand | Waits in ID; prediction does not remove the data dependency. |
| `jal` in ID | Redirects to `PC_ID + immediate` and discards IF: **1 bubble**. |
| `jalr` in EX | Uses the target calculated by the ALU and discards IF and ID: **2 bubbles**. |

The control bubbles in the table can add to data stalls. This predictor does not predict `jal` or `jalr`.

### What selects the next PC?

The three MUXes to the left of PC work in sequence:

1. The first selects ID's correct address: `PCplus4_ID` or the target calculated by the ID adder. Its selector is `PCSrc_ID`, from the control unit.
2. The second applies this address when `Redirect_ID = 1`. Otherwise, it keeps the address predicted in IF.
3. The third gives priority to the `jalr` in EX, because it is older than the instructions in ID and IF.

The XOR output feeds the hazard unit's pin named `PCSrc_ID`. **At this pin, it is a redirection request**, accepted only when there is no `Stall` and no `jalr` in EX. This path also handles `jal`.

<br>

## Stall and flush signals

| Signal | Purpose |
| :--- | :--- |
| `Stall` | Holds PC and `IF/ID` while an operand is unavailable. |
| `Redirect_ID` | Allows the PC correction or ID's `jal` jump. |
| `Flush_IF` | Replaces the instruction entering `IF/ID` with `0x00000013` (`nop`). |
| `Bubble_ID` | Places neutral controls in `ID/EX`. |

**Stalling preserves an instruction to execute later; flushing discards a wrong-path instruction.** During a stall, older instructions keep advancing. A `jalr` in EX can allow PC to update even during `Stall`.

<br>

## Clock and program termination

PC and the pipeline registers capture values on the **falling edge**. The register file and data memory write on the **rising edge**. This lets WB write a result before ID captures it in the same cycle.

The control unit activates `Stop` when it encounters an unrecognized `opcode`, as in the `0xFFFFFFFF` marker. This stops PC updates, memory writes and the cycle counter.
