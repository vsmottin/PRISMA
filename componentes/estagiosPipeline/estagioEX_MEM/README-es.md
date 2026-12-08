[Português](README.md) | Español | [English](README-en.md)

# Registro de etapa EX/MEM

El **estagioEX_MEM** es el registro posicionado entre la etapa de Ejecución (EX - _Execute_) y la etapa de Acceso a Memoria (MEM - _Memory_).

**Función principal:**
En el flanco de bajada del _clock_, captura el resultado producido por la ALU, el valor de `rs2` (usado como dato de las instrucciones de _store_), la dirección del registro de destino (`rd`), `PC+4` (valor de _link_ de `jal`/`jalr`) y `funct3` (consumido en la fase MEM por la lógica de direccionamiento para definir el tamaño del acceso — _byte_, _half_ o _word_). Junto con estos datos, propaga las señales de control que aún serán consumidas: las de la propia fase MEM (`MemRead`, `MemWrite`) y las que continúan hasta el _Write-Back_ (`RegWrite`, `MemToReg`, `Jump`). Las señales resueltas en EX (`ALUSrcB`, `ALUOp`, `Auipc`, `Lui`, `Jalr`, `BranchSrc`) **no** atraviesan este registro.

También propaga la instrucción bruta (`Instrucao_EX` &rarr; `Instrucao_MEM`), utilizada únicamente para identificar qué instrucción está en la etapa MEM.