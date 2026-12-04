[Português](README.md) | Español | [English](README-en.md)

# Predictor estático de bifurcaciones

![Circuito del predictor estático](static_branch_predictor_image.png)

Este componente ayuda al procesador a elegir qué instrucción buscar antes de conocer el resultado de una bifurcación condicional. Utiliza la regla **BTFNT** (*backward taken, forward not taken*):

- **Bifurcación hacia atrás:** predice que el procesador seguirá la bifurcación hasta su destino. Es habitual en las iteraciones de un bucle.
- **Bifurcación hacia delante:** predice que el procesador continuará con la siguiente instrucción (`PC + 4`).

## Interfaz

| Pin | Dirección | Ancho | Descripción |
| :--- | :---: | :---: | :--- |
| `Instruction` | Entrada | 32 bits | Instrucción que se está buscando en la etapa IF. |
| `PredTaken` | Salida | 1 bit | `1`: predice la bifurcación como tomada; `0`: predice continuar en `PC + 4`. |
| `Imm_B` | Salida | 32 bits | Distancia hasta el destino de la bifurcación. |

<br>

## Funcionamiento

El componente reconoce una bifurcación condicional por el `opcode = 1100011` y consulta el **bit 31 de la instrucción**, que contiene el signo del inmediato. Si este bit es `1`, la distancia es negativa: el destino está hacia atrás y `PredTaken` toma el valor `1`. En los demás casos, toma el valor `0`.

Por ejemplo, una bifurcación con un inmediato de **−8** se predice como tomada. El sumador del _datapath_ utiliza `Imm_B` para calcular el destino: `PC + (−8)`.

**La predicción puede ser incorrecta.** La etapa ID sigue comparando los operandos para decidir si debe tomarse la bifurcación y, si es necesario, corrige el PC. El componente no predice los saltos `jal` y `jalr`.

<br>

## Implementación

- **Predicción:** los distribuidores y las puertas AND identifican la bifurcación condicional y comprueban el bit de signo.
- **Inmediato:** un distribuidor reúne los bits del formato B, incluido un cero en el bit 0. El `extensorSinal_13` amplía el valor de 13 a 32 bits, conservando su signo. La salida ya está en bytes y no necesita otro desplazamiento.
