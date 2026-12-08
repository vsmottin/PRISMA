[Português](README.md) | Español | [English](README-en.md)

# Unidad de control principal

![Circuito de la Unidad de Control Principal](ucPrincipal_imagem.png)

La Unidad de Control Principal es el "cerebro" del procesador: a partir del campo `opcode` (7 bits) de la instrucción, identifica de qué tipo de instrucción se trata y activa las **señales de control** que coordinan todos los demás componentes del *datapath* (banco de registros, ALU, memoria de datos, multiplexores y lógica de salto). También recibe la señal `BranchSrc` (condición de salto evaluada externamente) para decidir si un *branch* debe tomarse.

Al ser puramente combinacional, no depende del reloj: en cuanto el `opcode` se estabiliza, todas las señales de control correspondientes a esa instrucción se generan simultáneamente.

<br>

## Interfaz

| Pin | Dirección | Ancho | Descripción |
| :--- | :---: | :---: | :--- |
| `opcode` | Entrada | 7 bits | Campo `[6:0]` de la instrucción, que identifica su formato y categoría. |
| `BranchSrc` | Entrada | 1 bit | Condición de salto (proveniente de la unidad de salto): indica si el *branch* debe tomarse. |
| `RegWrite` | Salida | 1 bit | Habilita la escritura en el banco de registros. |
| `ALUSrcB` | Salida | 1 bit | Selecciona el segundo operando de la ALU (`0` = registro `rs2`, `1` = inmediato). |
| `ALUOp` | Salida | 2 bits | Categoría de la operación enviada a `ucULA` (`00` memoria, `01` salto, `10` lógico-aritmética). |
| `MemRead` | Salida | 1 bit | Habilita la lectura de la memoria de datos. |
| `MemWrite` | Salida | 1 bit | Habilita la escritura en la memoria de datos. |
| `MemToReg` | Salida | 1 bit | Selecciona el origen del dato escrito en el registro (`0` = ALU, `1` = memoria). |
| `PCSrc` | Salida | 1 bit | Selecciona el origen del próximo PC (activo en salto condicional tomado o salto incondicional). |
| `Jump` | Salida | 1 bit | Indica un salto incondicional (`jal`/`jalr`). |
| `S_Jalr` | Salida | 1 bit | Selecciona el comportamiento específico de `jalr`. |
| `Auipc_uc` | Salida | 1 bit | Control específico de la instrucción `auipc`. |
| `Lui_uc` | Salida | 1 bit | Control específico de la instrucción `lui`. |
| `Stop` | Salida | 1 bit | Señaliza la parada del procesador (opcode inválido / fin del programa). |

<br>

## Tabla de decodificación del `opcode`

Cada categoría de instrucción es reconocida por un patrón único de `opcode`:

| Señal interna | Opcode | Categoría / Ejemplos |
| :--- | :---: | :--- |
| `Rtype` | `0110011` | Lógico-aritméticas registro-registro (`add`, `sub`, `and`, `or`…). |
| `Itype` | `0010011` | Lógico-aritméticas con inmediato (`addi`, `ori`, `slli`…). |
| `Load` | `0000011` | Lectura de memoria (`lw`, `lh`, `lb`, `lhu`, `lbu`). |
| `Stype` | `0100011` | Escritura en memoria (`sw`, `sh`, `sb`). |
| `Btype` | `1100011` | Saltos condicionales (`beq`, `bne`, `blt`…). |
| `Jal` | `1101111` | Salto incondicional relativo (`jal`). |
| `Jalr` | `1100111` | Salto incondicional indirecto (`jalr`). |
| `Lui` | `0110111` | Cargar inmediato superior (`lui`). |
| `Auipc` | `0010111` | Sumar inmediato superior al PC (`auipc`). |
| `E` | `1110011` | Instrucciones de sistema (`ecall`/`ebreak`). |

<br>

## Funcionamiento

El circuito opera en dos etapas combinacionales:

### 1. Decodificación del `opcode`
El `opcode` de 7 bits se distribuye hacia un conjunto de compuertas `AND` (con inversores en las posiciones adecuadas), una para cada categoría de la tabla anterior. La compuerta correspondiente al patrón recibido produce `1`, generando una señal interna (`Rtype`, `Itype`, `Load`, etc.) que identifica la instrucción actual.

<br>

### 2. Generación de las señales de control
Cada señal de salida está formada por una compuerta `OR` que combina los tipos de instrucción que necesitan activarla. Las principales agrupaciones son:
-   **`RegWrite`** — activa para todas las instrucciones que escriben en un registro: `Rtype`, `Itype`, `Load`, `Jal`, `Jalr`, `Lui` y `Auipc`.
-   **`ALUSrcB`** — activa cuando el segundo operando proviene de un inmediato: `Itype`, `Load`, `Stype`, `Jalr`, `Lui` y `Auipc`.
-   **`ALUOp`** — formada por dos bits: `Rtype`/`Itype` seleccionan `10` (lógico-aritmética) y `Btype` selecciona `01` (salto); para `Load`/`Stype` permanece en `00` (suma de dirección).
-   **`MemRead`** y **`MemToReg`** — activas únicamente para `Load`.
-   **`MemWrite`** — activa únicamente para `Stype`.
-   **`PCSrc`** — activa cuando el próximo PC no es secuencial: ya sea en un **salto** (`Jal`/`Jalr`), o en un **branch tomado**. Para el branch, una compuerta `AND` combina `Btype` con la entrada `BranchSrc`, de modo que el salto solo altera el PC cuando la condición evaluada externamente es verdadera.
-   **`Jump`** = `Jal` O `Jalr`; **`S_Jalr`** = `Jalr`.
-   **`Auipc_uc`** y **`Lui_uc`** — activas exclusivamente para `Auipc` y `Lui`, respectivamente.

> [!NOTE]
> La señal **`Stop`** es generada por una compuerta `NOR` de 10 entradas — una para cada categoría de instrucción reconocida. Su salida solo pasa a `1` cuando **ninguna** de las categorías se cumple, es decir, cuando el `opcode` es inválido (por ejemplo, al leer una posición en cero de la memoria después del fin del programa), señalizando que el procesador debe detenerse.

<br>

## Implementación

El circuito está construido a partir de los siguientes bloques de Logisim:

- **Distribuidores (*splitters*):** segmentan el `opcode` de 7 bits para alimentar la lógica de decodificación y recombinan los bits de `ALUOp`.
- **Compuertas AND (decodificadores):** una por categoría, con entradas negadas según el patrón, generando las señales internas de cada tipo de instrucción.
- **Compuertas OR:** combinan las señales de categoría para producir cada señal de control de salida (`RegWrite`, `ALUSrcB`, `Jump`, `PCSrc`, etc.).
- **Compuerta AND (branch tomado):** combina `Btype` con la entrada `BranchSrc` para condicionar `PCSrc`.
- **Compuerta NOR:** reúne las 10 categorías para generar la señal `Stop` ante la ausencia de una instrucción válida.w