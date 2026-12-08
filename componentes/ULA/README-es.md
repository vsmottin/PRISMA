[Português](README.md) | Español | [English](README-en.md)

# Unidad lógica y aritmética (ALU)

![Circuito de la ALU](ULA_imagem.png)

La Unidad Lógica y Aritmética (`ULA`) es el componente que ejecuta las operaciones aritméticas y lógicas del procesador. En cada ciclo recibe dos operandos de 32 bits (`A` y `B`) y un código de control (`ALUControl`), que selecciona qué operación se realizará, produciendo el resultado en `Result` y la bandera `sZero`.

`ALUControl` tiene **3 bits y es el propio `funct3`** de la instrucción: el multiplexor de salida de la ALU está organizado exactamente en el orden de los `funct3` del bloque `OP`/`OP-IMM` de RISC-V (`000` = `add`/`sub`, `001` = `sll`, `010` = `slt`, …, `111` = `and`). Como `funct3` por sí solo no distingue los dos pares ambiguos de la ISA (`add`/`sub` y `srl`/`sra`), la ALU recibe dos entradas auxiliares de 1 bit — **`subSeletor`** y **`sraiSeletor`** — que desempatan cada uno de esos grupos.

Se utiliza para tres finalidades principales:
-   **Operaciones lógico-aritméticas** de las instrucciones Tipo R y Tipo I (`add`, `sub`, `and`, `or`, `xor`, desplazamientos y comparaciones).
-   **Cálculo de dirección** de las instrucciones de memoria (`lw`/`sw`), sumando la base al valor inmediato.
-   **Evaluación de las condiciones de salto** (`beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu`), en conjunto con la bandera `sZero` y la unidad de salto (`ucDesvio`).

<br>

## Interfaz

| Pin | Dirección | Ancho | Descripción |
| :--- | :---: | :---: | :--- |
| `A` | Entrada | 32 bits | Primer operando (generalmente `rs1`). |
| `B` | Entrada | 32 bits | Segundo operando (`rs2` o valor inmediato). |
| `ALUControl` | Entrada | 3 bits | Código que selecciona la operación ejecutada — corresponde a `funct3` (ver tabla). |
| `subSeletor` | Entrada | 1 bit | Desempata el grupo `000`: `0` = suma (`add`), `1` = resta (`sub`). |
| `sraiSeletor` | Entrada | 1 bit | Desempata el grupo `101`: `0` = desplazamiento lógico (`srl`), `1` = desplazamiento aritmético (`sra`). |
| `Result` | Salida | 32 bits | Resultado de la operación seleccionada. |
| `sZero` | Salida | 1 bit | Indicador de resultado nulo (`1` cuando `Result == 0`). |

Las tres señales de control (`ALUControl`, `subSeletor` y `sraiSeletor`) son generadas por el controlador [`ucULA`](../ucULA/README-es.md), a partir de `ALUOp` (proveniente de la unidad de control principal) y de los campos `opcode`, `funct3` y `funct7` de la instrucción.

<br>

## Tabla de operaciones (`ALUControl`)

| `ALUControl` (`funct3`) | Selector auxiliar | Operación | Instrucciones |
| :---: | :---: | :--- | :--- |
| `000` | `subSeletor = 0` | Suma (`A + B`) | `add`, `addi`, y dirección de `lw`/`sw` |
| `000` | `subSeletor = 1` | Resta (`A - B`) | `sub`, y `beq`/`bne` (vía `sZero`) |
| `001` | — | Desplazamiento a la izquierda | `sll`, `slli` |
| `010` | — | Menor que con signo | `slt`, `slti`, `blt`, `bge` |
| `011` | — | Menor que sin signo | `sltu`, `sltiu`, `bltu`, `bgeu` |
| `100` | — | XOR lógico | `xor`, `xori` |
| `101` | `sraiSeletor = 0` | Desplazamiento lógico a la derecha | `srl`, `srli` |
| `101` | `sraiSeletor = 1` | Desplazamiento aritmético a la derecha | `sra`, `srai` |
| `110` | — | OR lógico | `or`, `ori` |
| `111` | — | AND lógico | `and`, `andi` |

> [!NOTE]
> Como el selector es el propio `funct3`, **todos los ocho códigos posibles están en uso** y el multiplexor de salida no tiene entradas ociosas. Ya no existe ningún código "sin usar" en la ALU — algo que ocurría en el formato anterior de 4 bits.

<br>

## Funcionamiento

La ALU es **puramente combinacional**: calcula **todas** las operaciones en paralelo y, al final, un **multiplexor de 8 entradas** elige qué resultado sale en `Result`, utilizando `ALUControl` (3 bits) como selector.

Antes de ese multiplexor final existen dos **multiplexores de desempate**, de 2 entradas cada uno, que resuelven los pares ambiguos de `funct3` antes de que el resultado llegue a la entrada correspondiente del mux principal:

-   Entrada `000` ← mux entre **sumador** y **restador**, seleccionado por `subSeletor`.
-   Entrada `101` ← mux entre **desplazador lógico a la derecha** y **desplazador aritmético a la derecha**, seleccionado por `sraiSeletor`.

### 1. Cantidad de desplazamiento
Los tres desplazadores no utilizan `B` entero: un distribuidor extrae los **5 bits menos significativos de `B`** (`B[4:0]`, señal interna `Shift`), conforme exige RISC-V de 32 bits. Así, un desplazamiento de `33` posiciones equivale a un desplazamiento de `1`.

### 2. Apoyo a los saltos (*branches*)
La ALU no decide el salto por sí sola, pero proporciona las comparaciones que usa `ucDesvio`:
-   `beq`/`bne` utilizan la **resta** (`000` con `subSeletor = 1`): si `A - B == 0`, entonces `A == B`, y la bandera `sZero` señaliza la igualdad.
-   `blt`/`bge` utilizan el **menor que con signo** (`010`).
-   `bltu`/`bgeu` utilizan el **menor que sin signo** (`011`).

<br>

## Implementación

Internamente, cada operación posee un bloque dedicado, y la salida de todos ellos converge hacia el multiplexor final:

-   **Sumador (`Adder`)** y **restador (`Subtractor`)** — calculan `A + B` y `A - B`; un mux de 2 entradas controlado por `subSeletor` entrega uno de los dos a la entrada `000`.
-   **Compuertas lógicas** — `XOR` (`100`), `OR` (`110`) y `AND` (`111`), bit a bit.
-   **Desplazadores (`Shifter`)** — tres unidades: a la izquierda (`001`), a la derecha lógico y a la derecha aritmético; las dos últimas pasan por el mux controlado por `sraiSeletor` antes de alimentar la entrada `101`.
-   **Comparadores (`Comparator`)** — dos en total: uno con signo (`010`) y uno sin signo (`011`), ambos usando la salida *menor que*. Cada comparador pasa por un **extensor de signo**, que transforma el resultado de 1 bit en 32 bits antes de entrar al mux.

La bandera **`sZero`** es producida por el subcomponente **`zero`**, que verifica si todos los 32 bits de `Result` están en nivel bajo. Es justamente esto lo que permite a las instrucciones `beq`/`bne` decidir la igualdad a partir de la resta.