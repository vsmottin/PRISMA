[Português](README.md) | Español | [English](README-en.md)

# Registro de etapa MEM/WB

El **estagioMEM_WB** es el registro posicionado entre la etapa de Acceso a Memoria (MEM - _Memory_) y la etapa de Escritura en Registro (WB - _Write-Back_).

**Función principal:**
En el flanco de bajada del _clock_, captura el dato leído de la memoria de datos, el resultado de la ALU, la dirección del registro de destino (`rd`) y `PC+4` (valor de _link_ de `jal`/`jalr`). Propaga también las señales de control consumidas exclusivamente en _Write-Back_ (`RegWrite`, `MemToReg`, `Jump`), que deciden si — y qué valor — será escrito de vuelta en el banco de registros.

También propaga la instrucción bruta (`Instrucao_MEM` &rarr; `Instrucao_WB`), utilizada únicamente para identificar qué instrucción está en la etapa WB.