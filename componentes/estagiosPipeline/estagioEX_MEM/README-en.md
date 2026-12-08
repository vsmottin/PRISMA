[Português](README.md) | [Español](README-es.md) | English

# EX/MEM stage register

The **estagioEX_MEM** is the register positioned between the Execution stage (EX - _Execute_) and the Memory Access stage (MEM - _Memory_).

**Main function:**
On the falling edge of the _clock_, it captures the result produced by the ALU, the value of `rs2` (used as data for _store_ instructions), the destination register address (`rd`), `PC+4` (_link_ value of `jal`/`jalr`), and `funct3` (consumed in the MEM stage by the addressing logic to define the access size — _byte_, _half_, or _word_). Along with this data, it propagates the control signals that will still be consumed: those for the MEM stage itself (`MemRead`, `MemWrite`) and those passed along to _Write-Back_ (`RegWrite`, `MemToReg`, `Jump`). The signals resolved in EX (`ALUSrcB`, `ALUOp`, `Auipc`, `Lui`, `Jalr`, `BranchSrc`) do **not** pass through this register.

It also propagates the raw instruction (`Instrucao_EX` &rarr; `Instrucao_MEM`), used only to identify which instruction is in the MEM stage.