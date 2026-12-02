[Português](README.md) | Español | [English](README-en.md)

# Registro de Etapa ID/EX con Inserción de Burbujas (sin Reenvío)

![Circuito ID_EX_stage_bubble](ID_EX_stage_bubble_imagem.png)

El `ID_EX_stage_bubble` almacena datos y controles entre decodificación (ID) y ejecución (EX) en [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README-es.md). Su entrada `Clear` selecciona valores neutros para insertar una burbuja mientras ID espera un operando o se descarta por un `jalr`.

[Circuito en Logisim](ID_EX_stage_bubble.circ). El nombre interno del subcircuito es **`ID_EX_stage`**. La versión que transporta los números de los registros fuente para reenvío es [`estagioID_EX_bolha`](../estagioID_EX_bolha/README.md), documentada en portugués.

<br>

## Interfaz

| Pin | Dirección | Ancho | Descripción |
| :--- | :---: | :---: | :--- |
| `CLK` | Entrada | 1 bit | Reloj; captura en el flanco descendente. |
| `Enable` | Entrada | 1 bit | Habilita la captura en los registros internos. |
| `Clear` | Entrada | 1 bit | Selecciona una burbuja para la próxima captura habilitada. |
| `PC_ID` / `PC_EX` | Entrada / Salida | 32 bits | Dirección de la instrucción. |
| `PCplus4_ID` / `PCplus4_EX` | Entrada / Salida | 32 bits | Dirección secuencial y de retorno de los saltos. |
| `opcode_ID` / `opcode_EX` | Entrada / Salida | 7 bits | Código de operación. |
| `ld1_ID` / `ld1_EX` | Entrada / Salida | 32 bits | Valor leído del primer registro fuente. |
| `ld2_ID` / `ld2_EX` | Entrada / Salida | 32 bits | Valor leído del segundo registro fuente; también es el dato de store. |
| `rd_ID` / `rd_EX` | Entrada / Salida | 5 bits | Número del registro de destino. |
| `f3_ID` / `f3_EX` | Entrada / Salida | 3 bits | Campo funct3. |
| `f7_ID` / `f7_EX` | Entrada / Salida | 7 bits | Campo funct7. |
| `imm_ID` / `imm_EX` | Entrada / Salida | 32 bits | Inmediato reconstruido y extendido. |
| `RegWrite_ID` / `RegWrite_EX` | Entrada / Salida | 1 bit | Habilita la escritura en el banco. |
| `ALUSrcB_ID` / `ALUSrcB_EX` | Entrada / Salida | 1 bit | Selecciona el inmediato como segundo operando de la ULA. |
| `Jump_ID` / `Jump_EX` | Entrada / Salida | 1 bit | Selecciona PC + 4 para escribir la dirección de retorno. |
| `ALUOp_ID` / `ALUOp_EX` | Entrada / Salida | 2 bits | Categoría de operación de la ULA. |
| `Auipc_ID` / `Auipc_EX` | Entrada / Salida | 1 bit | Selecciona PC como primer operando. |
| `Jalr_ID` / `Jalr_EX` | Entrada / Salida | 1 bit | Identifica jalr para la redirección en EX. |
| `Lui_ID` / `Lui_EX` | Entrada / Salida | 1 bit | Selecciona cero como primer operando. |
| `MemToReg_ID` / `MemToReg_EX` | Entrada / Salida | 1 bit | Selecciona el dato de memoria para escribir en el banco. |
| `MemRead_ID` / `MemRead_EX` | Entrada / Salida | 1 bit | Habilita la lectura de memoria. |
| `MemWrite_ID` / `MemWrite_EX` | Entrada / Salida | 1 bit | Habilita la escritura de memoria. |

<br>

## Funcionamiento

Los pares de la tabla representan una entrada `*_ID` y su salida registrada `*_EX`; `f3` y `f7` son los rótulos reales de los pines.

| `Enable` | `Clear` | En el flanco descendente de `CLK` |
| :---: | :---: | :--- |
| `0` | `X` | Mantiene todas las salidas. |
| `1` | `0` | Captura los datos y controles recibidos de ID. |
| `1` | `1` | Captura una burbuja: `opcode_EX = 0x13`; las demás salidas pasan a cero. |

`Clear` controla multiplexores en las entradas de los registros: **no es un reinicio asíncrono** y no tiene prioridad sobre `Enable = 0`. Sin flanco descendente, las salidas mantienen sus valores.

En el datapath, `Enable` está conectado a `1` y `Clear` recibe `Bubble_ID` de [`hazard_detection_unit`](../../pipelineComponentes/hazard_detection_unit/README-es.md). Durante una pausa, IF/ID queda congelado e ID/EX recibe una burbuja, permitiendo avanzar a las instrucciones anteriores. Con `RegWrite`, `MemWrite` y `Jalr` a cero, la burbuja no modifica el estado arquitectónico ni redirige el PC.

<br>

## Implementación

Hay 19 registros, cada uno precedido por un multiplexor de dos entradas: señal de ID o constante de burbuja. Todos comparten `CLK`, `Enable` y `Clear` mediante túneles. Los registros capturan en el flanco descendente. La constante del opcode es `0x13`; todas las demás son cero.
