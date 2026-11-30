[Português](README.md) | Español | [English](README-en.md)

# Unidad de control de la ALU

![Circuito de la Unidad de Control de la ALU](ucULA_imagem.png)

La Unidad de Control de la ALU (`ucULA`) es el componente encargado de determinar la operación exacta que la Unidad Lógica y Aritmética (ALU) debe ejecutar. Para ello, decodifica y combina la señal de control general `ALUOp` (proporcionada por la unidad de control principal) con los campos `opcode`, `funct3` y `funct7` de la instrucción.

Después de la reorganización de la ALU en **orden de `funct3`**, el trabajo de `ucULA` se volvió más simple: para las instrucciones lógico-aritméticas simplemente **pasa el `funct3`** como `ALUControl`. En compensación, pasó a producir **tres salidas** en lugar de una — además del `ALUControl` de 3 bits, genera los dos bits de desempate que la ALU usa en los grupos ambiguos: `subSeletor` (`add`/`sub`) y `sraiSeletor` (`srl`/`sra`).

<br>

## Interfaz

| Pin | Dirección | Ancho | Descripción |
| :--- | :---: | :---: | :--- |
| `opcode` | Entrada | 7 bits | Código de operación de la instrucción, usado para distinguir el formato Tipo R del Tipo I. |
| `funct7` | Entrada | 7 bits | Campo de la instrucción usado para diferenciar variaciones de operaciones con el mismo `funct3`. |
| `funct3` | Entrada | 3 bits | Campo de la instrucción que actúa como selector primario de la operación. |
| `ALUOp` | Entrada | 2 bits | Categoría general de la instrucción (`00` para memoria, `01` para saltos, `10` para lógico-aritméticas). |
| `ALUControl` | Salida | 3 bits | Código de selección enviado a la ALU, en la misma codificación de `funct3`. |
| `subSeletor` | Salida | 1 bit | Elige resta en lugar de suma dentro del grupo `ALUControl = 000`. |
| `sraiSeletor` | Salida | 1 bit | Elige desplazamiento aritmético en lugar de lógico dentro del grupo `ALUControl = 101`. |

<br>

## Tabla de mapeo de operaciones

La siguiente tabla indica cómo `ucULA` decodifica sus entradas para generar las señales de salida:

| Categoría de la Instrucción | ALUOp | funct3 | opcode (bit 5) | funct7 (bit 5) | ALUControl | subSeletor | sraiSeletor | Operación de la ALU |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Memoria** (`lw`/`sw`) | `00` | `X` | `X` | `X` | `000` | `0` | `X` | Suma (`add`) |
| **Salto** (`beq`/`bne`) | `01` | `000` / `001` | `X` | `X` | `000` | `1` | `X` | Resta (`sub`) |
| **Salto** (`blt`/`bge`) | `01` | `100` / `101` | `X` | `X` | `010` | `X` | `X` | Comparación con signo (`slt`) |
| **Salto** (`bltu`/`bgeu`) | `01` | `110` / `111` | `X` | `X` | `011` | `X` | `X` | Comparación sin signo (`sltu`) |
| **Lógico-aritmética** (`add`/`addi`) | `10` | `000` | `X` | `0` | `000` | `0` | `X` | Suma (`add`) |
| **Lógico-aritmética** (`sub`) | `10` | `000` | `1` (Tipo R) | `1` | `000` | `1` | `X` | Resta (`sub`) |
| **Lógico-aritmética** (`sll`/`slli`) | `10` | `001` | `X` | `X` | `001` | `X` | `X` | Desplazamiento a la izquierda (`sll`) |
| **Lógico-aritmética** (`slt`/`slti`) | `10` | `010` | `X` | `X` | `010` | `X` | `X` | Menor que con signo (`slt`) |
| **Lógico-aritmética** (`sltu`/`sltiu`) | `10` | `011` | `X` | `X` | `011` | `X` | `X` | Menor que sin signo (`sltu`) |
| **Lógico-aritmética** (`xor`/`xori`) | `10` | `100` | `X` | `X` | `100` | `X` | `X` | XOR bit a bit (`xor`) |
| **Lógico-aritmética** (`srl`/`srli`) | `10` | `101` | `X` | `0` | `101` | `X` | `0` | Desplazamiento lógico a la derecha (`srl`) |
| **Lógico-aritmética** (`sra`/`srai`) | `10` | `101` | `X` | `1` | `101` | `X` | `1` | Desplazamiento aritmético a la derecha (`sra`) |
| **Lógico-aritmética** (`or`/`ori`) | `10` | `110` | `X` | `X` | `110` | `X` | `X` | OR bit a bit (`or`) |
| **Lógico-aritmética** (`and`/`andi`) | `10` | `111` | `X` | `X` | `111` | `X` | `X` | AND bit a bit (`and`) |

> `X` indica que el valor del bit correspondiente no interfiere en el resultado de esa instrucción. El **bit 5 de `opcode`** vale `1` en instrucciones Tipo R y `0` en instrucciones Tipo I, siendo la clave para separar `sub` de `addi`.

<br>

## Funcionamiento

### 1. La salida `ALUControl`

Un multiplexor final de 4 entradas, con `ALUOp` como selector, elige entre tres fuentes:

| `ALUOp` | Categoría | Fuente de `ALUControl` |
| :---: | :--- | :--- |
| `00` | `lw` / `sw` (y demás instrucciones sin uso aritmético de `funct3`) | Constante `000` — la ALU suma base + inmediato. |
| `01` | Saltos condicionales (Tipo B) | Árbol de decodificación de saltos (abajo). |
| `10` | Tipo R / Tipo I | El **`funct3` de la instrucción**, pasado directamente. |
| `11` | — | Entrada no utilizada; `ucPrincipal` nunca emite este valor. |

Para `ALUOp = 10` no hay decodificación alguna: como el multiplexor de la ALU está en orden de `funct3`, el campo va directo hacia la salida. Toda la diferenciación fina (`add`/`sub`, `srl`/`sra`) migró hacia los dos selectores auxiliares.

<br>

### 2. El árbol de saltos (`ALUOp = 01`)

Los saltos aún necesitan ser traducidos, porque el `funct3` de un `beq` (`000`) no coincide con la operación que la ALU debe hacer. Dos multiplexores en cascada, controlados por bits aislados de `funct3`, resuelven los tres casos:

-   **`funct3[2] = 0`** → `beq` / `bne` → `ALUControl = 000` (suma/resta, con `subSeletor` forzado en `1`).
-   **`funct3[2] = 1` y `funct3[1] = 0`** → `blt` / `bge` → `ALUControl = 010` (menor que con signo).
-   **`funct3[2] = 1` y `funct3[1] = 1`** → `bltu` / `bgeu` → `ALUControl = 011` (menor que sin signo).

El bit `funct3[0]`, que distingue la forma "igual/diferente" de cada par (`beq` × `bne`, `blt` × `bge`, …), no se usa aquí: esa decisión pertenece a [`ucDesvio`](../ucDesvio/README-es.md), que interpreta la bandera `sZero` producida por la ALU.

<br>

### 3. La salida `sraiSeletor`

Es el **bit 5 de `funct7`** (bit 30 de la instrucción), conectado directamente a la salida. Solo tiene efecto cuando `ALUControl = 101`, y en ese caso vale `0` para `srl`/`srli` (`funct7 = 0000000`) y `1` para `sra`/`srai` (`funct7 = 0100000`). Como `srli` y `srai` son Tipo I, el campo corresponde a `imm[11:5]` — pero RISC-V reserva justamente ese bit para diferenciar los dos desplazamientos, por lo que la lectura directa es segura.

<br>

### 4. La salida `subSeletor` y la diferenciación entre `addi` y `sub`

La salida está formada por una compuerta OR entre dos términos:

```
subSeletor = (ALUOp[1] AND opcode[5] AND funct7[5])  OR  (ALUOp == 01)
```

-   El **segundo término** fuerza la resta en todos los saltos, para que `beq`/`bne` obtengan `A - B` y puedan usar la bandera `sZero`. Para `blt`/`bltu` es inocuo, porque en esos casos `ALUControl` selecciona un comparador y no el grupo `000`.
-   El **primer término** es el que identifica un `sub` verdadero. Un punto crítico del circuito es la coexistencia de `addi` (Tipo I) y `sub` (Tipo R): ambas comparten `ALUOp = 10` y `funct3 = 000`.
  - **Las instrucciones de Tipo I no poseen el campo `funct7`**. El espacio de la instrucción correspondiente a `funct7` es ocupado por el valor inmediato.
  - Si el procesador ejecuta un `addi` con un inmediato que posee el bit 30 (bit 5 de `funct7`) en nivel alto (`1`), el circuito podría interpretar erróneamente la operación como una resta (`sub`).

Para distinguir las dos instrucciones con seguridad, el circuito recurre a `opcode`, que es el único campo capaz de identificar el tipo de instrucción de forma confiable:

- El bit 5 de `opcode` vale `1` para instrucciones Tipo R (`opcode = 0110011`, como `sub`) y `0` para instrucciones Tipo I (`opcode = 0010011`, como `addi`).
- El bit 5 de `funct7` (bit 30 de la instrucción) vale `1` en `sub` y `0` en `add`.

**¿Por qué usar ambos?** Aunque un `addi` cargue un inmediato cuyo bit 30 esté en `1` (lo que activaría `funct7[5]`), `addi` es Tipo I y por lo tanto tiene `opcode[5] = 0`. Con uno de los operandos del AND en cero, la condición de resta nunca se cumple por error, y la ALU permanece en suma. La condición solo es verdadera para una instrucción `sub` confirmada, que es simultáneamente Tipo R (`opcode[5] = 1`) y posee `funct7[5] = 1`.

**¿Y por qué `ALUOp[1]`?** El par `opcode[5]` + `funct7[5]` por sí solo no basta. Existen instrucciones que también tienen `opcode[5] = 1`, pero que usan la ALU con `ALUOp = 00`, y en ellas el campo `funct7` no es un código de operación — es solo una parte del inmediato:

| Instrucción | `opcode` | El bit 30 valdría `1` cuando… | Qué ocurriría sin `ALUOp[1]` |
| :--- | :---: | :--- | :--- |
| `sw`/`sh`/`sb` | `0100011` | el desplazamiento es negativo o tiene `imm[10] = 1` | dirección calculada como `rs1 - imm` |
| `jalr` | `1100111` | el desplazamiento es negativo o tiene `imm[10] = 1` | destino calculado como `rs1 - imm` |
| `lui` | `0110111` | el inmediato tiene el bit 30 en `1` | el resultado saldría negado |

Como `ALUOp[1]` solo vale `1` en las instrucciones lógico-aritméticas (`ALUOp = 10`), restringe el término exactamente al contexto en el que `funct7` efectivamente lleva un código de operación. Las instrucciones de *load* nunca dependieron de esta protección (`opcode = 0000011`, `opcode[5] = 0`).

<br>

## Implementación

La `ucULA` está construida de forma puramente combinacional mediante los siguientes bloques:

- **Distribuidores (*splitters*):** segmentan `funct3` (para el árbol de saltos), `opcode` y `funct7` (para extraer el bit 5 de cada uno) y `ALUOp` (para el detector de salto).
- **Multiplexores:** dos en cascada para decodificar los saltos y uno final de 4 entradas, seleccionado por `ALUOp`, que define `ALUControl`.
- **Compuertas lógicas:** un `AND` de tres entradas que combina el **bit 1 de `ALUOp`**, el **bit 5 de `opcode`** y el **bit 5 de `funct7`** (detección del `sub` real), un `AND` de dos entradas con la primera negada que detecta `ALUOp = 01`, y un `OR` que reúne ambos términos en `subSeletor`.
- **Constantes:** los valores `000` (memoria y `beq`/`bne`), `010` (`blt`/`bge`) y `011` (`bltu`/`bgeu`), de 3 bits, alimentando las entradas de los multiplexores.