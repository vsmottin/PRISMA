[Português](README.md) | [Español](README-es.md) | English

# Single-Cycle Datapath

![Single-cycle circuit](monociclo_imagem.png)

The [`main.circ` circuit](main.circ) implements a **single-cycle** RISC-V processor: fetch, decode, execute, memory access, and write-back belong to the same instruction during a cycle. There are no intermediate pipeline registers, forwarding, or bubble insertion. This is the basis of the versions in [`datapaths/`](../README-en.md).

<br>

## Interface and components

The main circuit exposes no input or output pins. Interaction takes place through the clock, memories, and Logisim probes. Main data paths are 32 bits wide; register addresses are 5 bits wide.

| Block | Role in the circuit |
| :--- | :--- |
| `PC` register, adders, and multiplexers | Store the instruction address and select the next address. |
| [Instruction memory](../../componentes/memInstrucoes/README.md) | Supplies the instruction addressed by PC. |
| [Decoder](../../componentes/decodificador/README-en.md) | Extracts `opcode`, `rd`, `rs1`, `rs2`, `funct3`, `funct7` and reconstructs the immediate. |
| [Main control unit](../../componentes/ucPrincipal/README-en.md) | Generates write, memory, operand, and next-PC controls. |
| [Register file](../../componentes/bancoRegistradores/README-en.md) | Reads two operands and receives the result for `rd`; `x0` remains zero. |
| [ALU control](../../componentes/ucULA/README-en.md) and [ALU](../../componentes/ULA/README-en.md) | Select and perform arithmetic, logic, shifts, and comparisons. |
| [Branch control](../../componentes/ucDesvio/README-en.md) | Interprets the comparison result to generate `BranchSrc`. |
| [Address control](../../componentes/ucEnderecamento/README.md) and [data memory](../../componentes/memDados/README.md) | Handle addresses, access size, byte selection, and read extension. |
| [Cycle counter](../../componentes/contadorCiclos/README-en.md) | Counts rising clock edges while `Stop = 0`. |

Some linked component manuals are currently available only in Portuguese.

<br>

## Operation

### Fetch and decode

PC addresses the instruction ROM. An adder produces `PC + 4` in parallel. The decoder extracts instruction fields and produces a 32-bit immediate; the register file reads `rs1` and `rs2` combinationally. The main control unit decodes the `opcode`.

### Execution and memory

The first ALU operand is the value of `rs1`, PC for `auipc`, or zero for `lui`. The second is `rs2` or the immediate, according to `ALUSrcB`. The `ucULA` combines `ALUOp`, `opcode`, `funct3`, and `funct7` to produce `ALUControl`, `subSeletor`, and `sraiSeletor`.

For loads and stores, the ALU calculates `rs1 + imm`. Address control uses `funct3`, the address, and `MemWrite` to generate byte enables, access size, offset, and unsigned-read selection. Memory receives the value of `rs2` for stores; reads return data already extended to 32 bits.

### Write-back

`MemToReg` selects the ALU result or memory data. Then `Jump` selects `PC + 4` as the return address for `jal` or `jalr`. The final result reaches the register file write input; `RegWrite` enables the write to `rd`.

### Next PC

| Situation | Selected address |
| :--- | :--- |
| Sequential execution or branch not taken | `PC + 4`. |
| Taken conditional branch or `jal` | `PC + imm`. |
| `jalr` | ALU result (`rs1 + imm`); the `Jalr` multiplexer has priority. |

For conditional branches, the main ALU compares the operands. The `ucDesvio` interprets `funct3` and the `Zero` output; main control combines `BranchSrc` with the instruction class to generate `PCSrc`.

> [!NOTE]
> This circuit's `jalr` path uses the ALU output directly, without an explicit mask to clear bit 0. Use aligned targets in test programs.

<br>

## Clock and stopping

The PC register uses the **rising edge**, as do the register file, data memory, and counter. Combinational paths must settle between edges. This differs from pipeline stage registers, which capture on the falling edge.

Control asserts `Stop` when the `opcode` belongs to no recognized class. For example, a word of `0xFFFFFFFF` or a zero-filled ROM location stops execution. In the parent circuit, AND gates generate `CLK AND NOT Stop` for PC, data memory, and the counter. The register file clock remains connected to `CLK`; `Stop` is not a global reset.

<br>

## Running and checking a program

1. From the repository root, run `java -jar logisim-evolution-4.1.0-all.jar` and open `datapaths/monociclo/main.circ`.
2. Enter instruction memory and load a program image, such as [`fatorial.txt`](../../codigos/fatorial/fatorial.txt) or [`soma_vetor.txt`](../../codigos/soma_vetor/soma_vetor.txt). See their manuals for data-memory preparation and expected results.
3. Reset the simulation to start with PC and registers in their initial state; prepare data memory as required by the program.
4. Advance the clock manually and watch PC, instruction, operands, ALU result, register writes, and counter. Enable automatic ticks afterwards if desired.
5. When `Stop` is reached, compare registers and memory against the results in the program manual.

No `nop`s are required between dependent instructions in this single-cycle processor. Programs containing manual pipeline bubbles also run, but each `nop` costs one cycle.

<br>

## Implementation

The circuit imports functional blocks as libraries through relative paths under `../../componentes/`. 32-bit adders calculate the sequential address and PC-relative target. Multiplexers select operands, write-back data, and next PC; tunnels distribute named signals. State resides in PC, the register file, data memory, and the counter. Preserve the directory structure to keep library references valid.
