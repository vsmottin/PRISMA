[Português](README.md) | [Español](README-es.md) | English

# Hazard Detection Unit without Forwarding

![Circuit hazard_detection_unit](hazard_detection_unit_imagem.png)

The `hazard_detection_unit` is the combinational dependency and flush controller used by [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README-en.md). Since this processor has no forwarding, an instruction in ID waits whenever an instruction in EX or MEM will write an operand it reads.

[Logisim circuit](hazard_detection_unit.circ). For the forwarding version, see [`ucConflitos`](../ucConflitos/README-en.md).

<br>

## Interface

| Pin | Direction | Width | Description |
| :--- | :---: | :---: | :--- |
| `read_rs1` | Input | 1 bit | The instruction in ID reads its first source register. |
| `read_rs2` | Input | 1 bit | The instruction in ID reads its second source register. |
| `rs1_ID` | Input | 5 bits | First source register in ID. |
| `rs2_ID` | Input | 5 bits | Second source register in ID. |
| `rd_EX` | Input | 5 bits | Destination register in EX. |
| `RegWrite_EX` | Input | 1 bit | The instruction in EX writes the register file. |
| `rd_MEM` | Input | 5 bits | Destination register in MEM. |
| `RegWrite_MEM` | Input | 1 bit | The instruction in MEM writes the register file. |
| `Jalr_EX` | Input | 1 bit | A `jalr` is in EX; the ALU supplies its target. |
| `PCSrc_ID` | Input | 1 bit | Taken branch or `jal` request in ID. |
| `Stall` | Output | 1 bit | Pending dependency: freezes PC and IF/ID in the datapath. |
| `Redirect_ID` | Output | 1 bit | Allows the redirection requested by ID. |
| `Flush_IF` | Output | 1 bit | Discards the instruction fetched in IF. |
| `Bubble_ID` | Output | 1 bit | Inserts a bubble into ID/EX. |

<br>

## Operation

The `read_rs1` and `read_rs2` signals prevent false hazards involving fields the instruction does not read. A destination of `x0` never creates a dependency. The logic compares each valid ID source against both destinations:

```text
usesEX  = (rd_EX != 0)  AND ((read_rs1 AND rs1_ID = rd_EX)  OR (read_rs2 AND rs2_ID = rd_EX))
usesMEM = (rd_MEM != 0) AND ((read_rs1 AND rs1_ID = rd_MEM) OR (read_rs2 AND rs2_ID = rd_MEM))
Stall = (usesEX AND RegWrite_EX) OR (usesMEM AND RegWrite_MEM)

Redirect_ID = PCSrc_ID AND NOT Stall AND NOT Jalr_EX
Flush_IF    = Redirect_ID OR Jalr_EX
Bubble_ID   = Stall OR Jalr_EX
```

During a stall, the parent circuit holds PC and IF/ID while allowing later stages to advance. `Bubble_ID` connects to `Clear` on [`ID_EX_stage_bubble`](../../estagiosPipeline/ID_EX_stage_bubble/README-en.md), preventing the held instruction from executing repeatedly.

For example, `addi x1, x0, 5` followed by `add x2, x1, x1` requires **two bubbles**: the `add` waits while its producer passes through EX and MEM. In WB, the rising-edge write allows the updated value to be read before ID/EX captures it on the falling edge. This unit does not compare against WB.

A taken branch or `jal` in ID discards IF, costing one control bubble. A `jalr` in EX discards IF and ID, costing two control bubbles. `Jalr_EX` blocks `Redirect_ID` and forces both flushes. The parent circuit implements `jalr` priority over a `Stall` freeze through its enable logic; `Stall` itself may remain `1`.

<br>

## Implementation

The circuit uses six 5-bit comparators: four compare sources and destinations, and two check unsigned `rd > 0`. AND gates qualify matches with read and write signals, and OR gates combine dependencies. A three-input AND generates `Redirect_ID`; two OR gates generate the flush signals. Tunnels distribute sources and read signals. There are no registers or clock input.
