[Português](README.md) | [Español](README-es.md) | English

# Static branch predictor

![Static branch predictor circuit](static_branch_predictor_image.png)

This component helps the processor choose which instruction to fetch before it knows the outcome of a conditional branch. It uses the **BTFNT** rule (*backward taken, forward not taken*):

- **Backward branch:** predicts that the processor will follow the branch to its target. This is common in loop iterations.
- **Forward branch:** predicts that the processor will continue with the next instruction (`PC + 4`).

## Interface

| Pin | Direction | Width | Description |
| :--- | :---: | :---: | :--- |
| `Instruction` | Input | 32 bits | Instruction being fetched in the IF stage. |
| `PredTaken` | Output | 1 bit | `1`: predicts the branch taken; `0`: predicts continuing at `PC + 4`. |
| `Imm_B` | Output | 32 bits | Distance to the branch target. |

<br>

## Operation

The component recognizes a conditional branch by `opcode = 1100011` and checks **bit 31 of the instruction**, which holds the immediate's sign. If this bit is `1`, the distance is negative: the target is backward, and `PredTaken` becomes `1`. Otherwise, it becomes `0`.

For example, a branch with an immediate of **−8** is predicted taken. The _datapath_ adder uses `Imm_B` to calculate the target: `PC + (−8)`.

**The prediction can be wrong.** The ID stage still compares the operands to decide whether the branch should be taken and corrects the PC if necessary. The component does not predict `jal` or `jalr` jumps.

<br>

## Implementation

- **Prediction:** splitters and AND gates identify the conditional branch and check the sign bit.
- **Immediate:** a splitter assembles the B-format bits, including a zero in bit 0. The `extensorSinal_13` extends the value from 13 to 32 bits while preserving its sign. The output is already in bytes and does not need another shift.
