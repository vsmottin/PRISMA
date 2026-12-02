[Português](README.md) | [Español](README-es.md) | English

# Hazard Detection Unit with Forwarding (ucConflitos)

![ucConflitos circuit](ucConflitos_imagem.png)

The hazard detection unit (`ucConflitos`) works with the [forwarding unit](../ucEncaminhamento/README.md) in [`pipelineEncaminhamentoBolhas`](../../../datapaths/pipelineEncaminhamentoBolhas/README-en.md). It stalls the pipeline only when forwarding cannot supply an operand in time. It also generates flush and redirection controls for branches and jumps.

It derives from [`hazard_detection_unit`](../hazard_detection_unit/README-en.md), used by [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README-en.md). That processor has no forwarding and stalls on every valid dependency with EX or MEM. Here, only three dependency cases require a stall. The branch/jump output equations are unchanged.

<br>

## Interface

| Pin | Direction | Width | Description |
| :--- | :---: | :---: | :--- |
| `read_rs1` | Input | 1 bit | The instruction in ID actually reads `rs1`; supplied by [`control_unit_bubble`](../../ucPrincipal/control_unit_bubble.circ). |
| `read_rs2` | Input | 1 bit | The instruction in ID actually reads `rs2`. |
| `rd_EX` | Input | 5 bits | Destination register of the instruction in EX. |
| `RegWrite_EX` | Input | 1 bit | The instruction in EX writes the register file. |
| `rd_MEM` | Input | 5 bits | Destination register of the instruction in MEM. |
| `MemRead_MEM` | Input | 1 bit | The instruction in MEM is a load; replaces `RegWrite_MEM` of the original unit. |
| `rs1_ID` | Input | 5 bits | First source register of the instruction in ID. |
| `rs2_ID` | Input | 5 bits | Second source register of the instruction in ID. |
| `Jalr_EX` | Input | 1 bit | The instruction in EX is `jalr`; the ALU calculates its target this cycle. |
| `MemRead_EX` | Input | 1 bit | The instruction in EX is a load; additional input. |
| `PCSrc_ID` | Input | 1 bit | ID requests redirection to `PC_ID + imm_ID` for a taken branch or `jal`. |
| `opcode_ID` | Input | 7 bits | ID instruction opcode; `1100011` identifies a conditional branch; additional input. |
| `Stall` | Output | 1 bit | Requests holding PC and IF/ID and inserting an ID/EX bubble. |
| `Redirect_ID` | Output | 1 bit | Selects `PC_ID + imm_ID` as the next PC. |
| `Flush_IF` | Output | 1 bit | Replaces the instruction entering IF/ID with a `nop`. |
| `Bubble_ID` | Output | 1 bit | Replaces data and controls entering ID/EX with a bubble, through `Clear` on [`estagioID_EX_bolha`](../../estagiosPipeline/estagioID_EX_bolha/README.md). |

The symbol retains the original unit's title, *Hazard Detection Unit*, and 20-unit port spacing so it can replace that block in the datapath. The symbol's `RW_MEM` port becomes `MemRead_MEM`; two extra inputs, `MemRead_EX` and `opcode_ID`, increase its height by 40 units, and `PCSrc_ID` moves below `MemRead_EX`. Output positions remain the same.

<br>

## Operation

### When the pipeline stalls

```text
usesEX  = (rd_EX != 0)  AND ((read_rs1 AND rs1_ID = rd_EX)  OR (read_rs2 AND rs2_ID = rd_EX))
usesMEM = (rd_MEM != 0) AND ((read_rs1 AND rs1_ID = rd_MEM) OR (read_rs2 AND rs2_ID = rd_MEM))
Branch_ID = (opcode_ID = 1100011)

Stall = (usesEX AND MemRead_EX)
     OR (usesEX AND RegWrite_EX AND Branch_ID)
     OR (usesMEM AND MemRead_MEM AND Branch_ID)
```

| Case | Why forwarding is insufficient | Bubbles |
| :--- | :--- | :---: |
| Load in EX followed by an instruction in ID using its result | Data becomes available only at the end of MEM. On the next cycle it can be forwarded from MEM/WB to EX. | 1 |
| Register-writing instruction in EX followed by a dependent conditional branch in ID | The branch compares in ID while the ALU is still calculating the result in EX. One cycle later EX/MEM can forward the value to `idULA`. | 1 |
| Load in MEM followed by a dependent conditional branch in ID | Data is available only at the end of MEM. Together with the preceding EX stall, the branch waits two cycles and receives the value from MEM/WB. | 2 total |

These are the load-use stall and early branch-resolution cases discussed by Patterson and Hennessy in sections 4.7 (*Data Hazards and Stalls*) and 4.8 (*Control Hazards*): one stall after an ALU instruction, two after a load for a dependent branch resolved in ID.

Other valid dependencies are handled by forwarding: consecutive ALU operations, store data and base addresses, the base of `jalr`, and dependencies with a non-load instruction in MEM.

`jalr` is not a conditional branch (`opcode = 1100111`, so `Branch_ID = 0`). Its target is calculated in EX and only the load-use stall rule applies to its source.

### Why `read_rs1` and `read_rs2` matter

A bitwise register-number match alone can create false dependencies. `lui`, `auipc`, and `jal` do not read these source fields; loads and I-type arithmetic do not read `rs2`. Main control generates the read qualifiers so immediate bits do not cause unnecessary stalls. See the class table in [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README-en.md). A destination of `x0` is also excluded.

### Branches and jumps

```text
Redirect_ID = PCSrc_ID AND NOT Stall AND NOT Jalr_EX
Flush_IF    = Redirect_ID OR Jalr_EX
Bubble_ID   = Stall OR Jalr_EX
```

- **Taken branch or `jal` in ID:** redirect PC and discard the fetched instruction: one control bubble.
- **Branch waiting for an operand:** `Stall` blocks redirection until the value is available.
- **`jalr` in EX:** select the ALU target and discard IF and ID: two control bubbles. It takes priority over ID redirection and stalls; the parent circuit enables PC and IF/ID to advance even when `Stall = 1`.

<br>

## Implementation

The circuit retains the structure of `hazard_detection_unit` with a different stall condition:

- **EX and MEM comparisons:** for each stage, two 5-bit comparators compare the ID sources against `rd`; AND gates apply `read_rs1`/`read_rs2`; an OR combines the matches; another AND applies unsigned `rd > 0`, producing `usesEX` or `usesMEM`.
- **Branch in ID:** a 7-bit comparator checks `opcode_ID` against `0x63` and produces the internal `Branch_ID` tunnel. Decoding the nearby opcode avoids routing the control unit's distant `Branch` output across the datapath.
- **EX condition:** an AND combines `RegWrite_EX` and `Branch_ID`, an OR adds `MemRead_EX`, and the result qualifies `usesEX`.
- **MEM condition:** an AND combines `MemRead_MEM` and `Branch_ID` and qualifies `usesMEM`.
- **Outputs:** an OR combines the EX and MEM stall terms; a three-input AND generates `Redirect_ID`; two OR gates generate `Flush_IF` and `Bubble_ID`.

Tunnels distribute `Branch_ID`, the ID source numbers, and read qualifiers. The EX/MEM condition logic and output section are shifted to accommodate the additional inputs.

> [!NOTE]
> The existing Portuguese manual records verification with 26,736 test vectors (`-w ucConflitos`): all combinations using `x0`–`x2` with branch and R-type opcodes, plus 6,000 random combinations over all 32 registers and several opcodes. This is a previously recorded circuit check.
