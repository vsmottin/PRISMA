[Português](README.md) | Español | [English](README-en.md)

# Datapath - Pipeline con burbujas automáticas

![Datapath del pipeline con burbujas automáticas](pipeline_bubble_image.png)

Este procesador **RISC-V** divide la ejecución en cinco etapas. Mientras una instrucción realiza un cálculo, otra puede leer registros y una tercera puede buscarse en la memoria.

Si una instrucción necesita un resultado que todavía no se ha escrito, el circuito espera automáticamente. También utiliza predicción estática de bifurcaciones para elegir qué instrucción buscar antes de conocer el resultado de la comparación.

Esta versión no tiene _forwarding_ (reenvío): los resultados deben llegar al banco de registros antes de que otra instrucción pueda utilizarlos.

<br>

## El recorrido de una instrucción

| Etapa | Qué hace | Componentes principales |
| :---: | :--- | :--- |
| **IF - Búsqueda** | Lee la instrucción y elige la siguiente dirección. | PC, memoria de instrucciones y predictor de bifurcaciones. |
| **ID - Decodificación** | Identifica la operación, lee los operandos y comprueba bifurcaciones y dependencias. | Decodificador, banco de registros y unidades de control. |
| **EX - Ejecución** | Realiza el cálculo de la instrucción o calcula una dirección. | ALU y sus selectores de entrada. |
| **MEM - Memoria** | Lee o escribe datos cuando lo requiere la instrucción. | Memoria de datos y control de direccionamiento. |
| **WB - Escritura del resultado** | Escribe el resultado en el registro de destino. | MUXes de selección del resultado y banco de registros. |

Entre las etapas se encuentran los registros **`IF/ID`, `ID/EX`, `EX/MEM` y `MEM/WB`**. Guardan los datos y controles de cada instrucción para la siguiente etapa.

### IF: buscar y predecir

El **PC** apunta a la instrucción que debe entregar la [memoria de instrucciones](../../componentes/memInstrucoes/). Un sumador calcula `PC + 4`, la siguiente dirección secuencial. Si el [predictor estático](../../componentes/pipelineComponentes/static_branch_predictor/README-es.md) predice una bifurcación como tomada, otro sumador calcula su destino: `PC + Imm_B`.

El registro `IF/ID` guarda la instrucción, su PC y su `PC + 4`.

### ID: entender la instrucción y comprobar los datos

El [decodificador](../../componentes/decodificador/) identifica los campos de la instrucción y reconstruye su inmediato. El [banco de registros](../../componentes/bancoRegistradores/) proporciona los operandos, y la [unidad de control](../../componentes/ucPrincipal/control_unit_bubble.circ) determina cómo ejecutar la operación.

La [unidad de detección de riesgos](../../componentes/pipelineComponentes/hazard_detection_unit/README-es.md) comprueba si es necesario esperar por los datos. Para las bifurcaciones, la [mini-ALU `idULA`](../../componentes/pipelineComponentes/idULA/) y el [control de bifurcaciones](../../componentes/ucDesvio/) evalúan la condición real.

### EX: calcular

La [ALU](../../componentes/ULA/) realiza cálculos, operaciones lógicas y cálculos de direcciones de memoria según el [control de la ALU](../../componentes/ucULA/). Sus MUXes seleccionan registros, el inmediato, el PC para `auipc` o cero para `lui`.

Para `jalr`, calcula `rs1 + inmediato`. El circuito pone a cero el bit menos significativo antes de usar el resultado como destino.

### MEM: acceder a los datos

La [memoria de datos](../../componentes/memDados/) utiliza la dirección calculada en EX. Una instrucción como `lw` lee un valor; una como `sw` escribe el dato procedente de `rs2`.

El [control de direccionamiento](../../componentes/ucEnderecamento/) permite accesos de 1, 2 o 4 bytes y selecciona la extensión de signo en las lecturas.

### WB: guardar el resultado

El MUX `MemToReg` elige entre el resultado de la ALU y el dato leído de la memoria. Para `jal` y `jalr`, el MUX `Jump` elige el **PC + 4 de la propia instrucción**, que será la dirección de retorno.

`RegWrite` habilita la escritura de ese valor en el registro de destino.

<br>

## ¿Por qué insertar burbujas?

Considere estas instrucciones:

```asm
addi x1, x0, 5
add  x2, x1, x1
```

La `add` necesita el nuevo valor de `x1`, pero la `addi` todavía no lo ha escrito. Como no hay reenvío, el circuito mantiene la `add` en ID y espera.

Durante la espera:

1. **PC e `IF/ID` permanecen congelados**, conservando las instrucciones de IF e ID.
2. El registro [`ID/EX`](../../componentes/estagiosPipeline/ID_EX_stage_bubble/README-es.md) recibe una **burbuja**: controles que no escriben registros, no escriben memoria ni provocan saltos.
3. Las instrucciones más antiguas siguen avanzando por EX, MEM y WB.

En este ejemplo se insertan **dos burbujas**. Cuando la `addi` llega a WB y escribe `x1`, la `add` puede avanzar con los operandos correctos. Lo mismo ocurre con un _load_ seguido inmediatamente por una instrucción que utiliza su resultado.

La unidad solo considera los registros que realmente se leen (`read_rs1` y `read_rs2`) e ignora las escrituras en `x0`. Esto evita esperas innecesarias.

<br>

## ¿Cómo se predicen y corrigen las bifurcaciones?

El predictor utiliza la regla **BTFNT**:

- **Bifurcación hacia atrás:** predice que será tomada, como suele ocurrir en las iteraciones de un bucle.
- **Bifurcación hacia delante:** predice que la ejecución continuará en `PC + 4`.

**IF hace la predicción; ID comprueba si era correcta.** En ID, una puerta AND combina el signo del inmediato con la indicación de bifurcación condicional para reconstruir la predicción. La XOR compara esa predicción con la decisión real de la unidad de control.

Si la predicción es correcta, se conserva la instrucción buscada. Si es incorrecta, el circuito corrige el PC y sustituye la instrucción del camino equivocado por un `nop`.

Por ejemplo, al salir de un bucle, una bifurcación hacia atrás puede haberse predicho como tomada. Si la condición es falsa, el procesador descarta la instrucción buscada en el destino y vuelve al **PC + 4 de esa bifurcación**, disponible como `PCplus4_ID`.

| Situación | Qué ocurre |
| :--- | :--- |
| Predicción correcta | Conserva la instrucción buscada, **sin burbuja de control**. |
| Predicción incorrecta | Corrige el PC y descarta IF: **1 burbuja**. |
| Bifurcación esperando un operando | Espera en ID; la predicción no elimina la dependencia de datos. |
| `jal` en ID | Redirige a `PC_ID + inmediato` y descarta IF: **1 burbuja**. |
| `jalr` en EX | Utiliza el destino calculado por la ALU y descarta IF e ID: **2 burbujas**. |

Las burbujas de control de la tabla pueden sumarse a las esperas por datos. Este predictor no predice `jal` ni `jalr`.

### ¿Quién elige el siguiente PC?

Los tres MUXes a la izquierda del PC trabajan en secuencia:

1. El primero elige la dirección correcta de ID: `PCplus4_ID` o el destino calculado por el sumador de ID. El selector es `PCSrc_ID`, procedente de la unidad de control.
2. El segundo aplica esa dirección cuando `Redirect_ID = 1`. En caso contrario, mantiene la dirección predicha en IF.
3. El tercero da prioridad al `jalr` que está en EX, porque es más antiguo que las instrucciones de ID e IF.

La salida de la XOR entra en el pin llamado `PCSrc_ID` de la unidad de riesgos. **En este pin, es una solicitud de redirección**, aceptada únicamente cuando no hay `Stall` ni `jalr` en EX. Este camino también atiende a `jal`.

<br>

## Señales de pausa y descarte

| Señal | Para qué sirve |
| :--- | :--- |
| `Stall` | Mantiene PC e `IF/ID` congelados mientras falta un operando. |
| `Redirect_ID` | Autoriza la corrección del PC o el salto `jal` de ID. |
| `Flush_IF` | Sustituye la instrucción que entraría en `IF/ID` por `0x00000013` (`nop`). |
| `Bubble_ID` | Coloca controles neutros en `ID/EX`. |

**Pausar conserva una instrucción para ejecutarla después; descartar elimina una instrucción del camino equivocado.** Durante una pausa, las instrucciones más antiguas siguen avanzando. Un `jalr` en EX puede permitir que el PC se actualice incluso durante `Stall`.

<br>

## Reloj y fin del programa

El PC y los registros de etapa capturan valores en el **flanco de bajada**. El banco de registros y la memoria de datos escriben en el **flanco de subida**. Así, WB puede escribir un resultado antes de que ID lo capture en el mismo ciclo.

La unidad de control activa `Stop` al encontrar un `opcode` no reconocido, como en el marcador `0xFFFFFFFF`. Esto detiene la actualización del PC, las escrituras en memoria y el contador de ciclos.
