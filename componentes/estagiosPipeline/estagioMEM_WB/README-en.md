[Português](README.md) | [Español](README-es.md) | English

# MEM/WB stage register

The **estagioMEM_WB** is the register positioned between the Memory Access stage (MEM - _Memory_) and the Register Write stage (WB - _Write-Back_).

**Main function:**
On the falling edge of the _clock_, it captures the data read from data memory, the ALU result, the destination register address (`rd`), and `PC+4` (_link_ value of `jal`/`jalr`). It also propagates the control signals consumed exclusively in _Write-Back_ (`RegWrite`, `MemToReg`, `Jump`), which decide whether — and which value — will be written back to the register bank.

It also propagates the raw instruction (`Instrucao_MEM` &rarr; `Instrucao_WB`), used only to identify which instruction is in the WB stage.