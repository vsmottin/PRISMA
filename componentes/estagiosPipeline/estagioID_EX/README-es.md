[Português](README.md) | Español | [English](README-en.md)

# Registro de Etapa ID/EX

El **estagioID_EX** se sitúa en el límite entre la etapa de decodificación (ID - _Instruction Decode_) y la etapa de ejecución (EX - _Execute_).

**Función principal:**
Recibe de forma combinacional todos los datos necesarios (valores de `rs1` y `rs2` leídos del banco de registros, valores inmediatos extendidos y el valor del `PC`), junto con las señales de control generadas por `ucPrincipal`. En el flanco descendente del _clock_, almacena todas estas señales y las proporciona de forma sincronizada a la ALU y a los componentes de la etapa EX.

También propaga la instrucción sin procesar (`Instrucao_ID` &rarr; `Instrucao_EX`), utilizada únicamente para identificar qué instrucción se encuentra en la etapa EX.

Además, propaga los **números** de los registros leídos (`rs1_ID` &rarr; `rs1_EX` y `rs2_ID` &rarr; `rs2_EX`), de 5 bits cada uno. Estos alimentan las entradas `rs1`/`rs2` de la [Unidad de Reenvío](../../pipelineComponentes/ucEncaminhamento/) en la etapa EX, que los compara con el `rd` de las instrucciones en MEM y WB. En el [pipeline simple](../../../datapaths/pipeline/), que no tiene reenvío, estas entradas quedan desconectadas.
