[Português](README.md) | Español | [English](README-en.md)

# Unidad de Detección de Riesgos con Reenvío (ucConflitos)

![Circuito de ucConflitos](ucConflitos_imagem.png)

La unidad de detección de riesgos (`ucConflitos`) trabaja con la [unidad de reenvío](../ucEncaminhamento/README.md) en [`pipelineEncaminhamentoBolhas`](../../../datapaths/pipelineEncaminhamentoBolhas/README-es.md). Detiene el pipeline solo cuando el reenvío no puede entregar un operando a tiempo. También genera los controles de descarte y redirección de saltos.

Deriva de [`hazard_detection_unit`](../hazard_detection_unit/README-es.md), utilizada en [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README-es.md). Ese procesador carece de reenvío y se detiene ante toda dependencia válida con EX o MEM. Aquí solo tres casos requieren pausa. Las ecuaciones de salida para saltos se mantienen.

<br>

## Interfaz

| Pin | Dirección | Ancho | Descripción |
| :--- | :---: | :---: | :--- |
| `read_rs1` | Entrada | 1 bit | La instrucción en ID lee realmente `rs1`; procede de [`control_unit_bubble`](../../ucPrincipal/control_unit_bubble.circ). |
| `read_rs2` | Entrada | 1 bit | La instrucción en ID lee realmente `rs2`. |
| `rd_EX` | Entrada | 5 bits | Registro de destino de la instrucción en EX. |
| `RegWrite_EX` | Entrada | 1 bit | La instrucción en EX escribe en el banco. |
| `rd_MEM` | Entrada | 5 bits | Registro de destino de la instrucción en MEM. |
| `MemRead_MEM` | Entrada | 1 bit | La instrucción en MEM es una lectura de memoria; sustituye a `RegWrite_MEM` de la unidad original. |
| `rs1_ID` | Entrada | 5 bits | Primer registro fuente de la instrucción en ID. |
| `rs2_ID` | Entrada | 5 bits | Segundo registro fuente de la instrucción en ID. |
| `Jalr_EX` | Entrada | 1 bit | La instrucción en EX es `jalr`; la ULA calcula su destino en este ciclo. |
| `MemRead_EX` | Entrada | 1 bit | La instrucción en EX es una lectura de memoria; entrada adicional. |
| `PCSrc_ID` | Entrada | 1 bit | ID solicita redirigir a `PC_ID + imm_ID` por salto condicional tomado o `jal`. |
| `opcode_ID` | Entrada | 7 bits | Opcode de ID; `1100011` identifica un salto condicional; entrada adicional. |
| `Stall` | Salida | 1 bit | Solicita mantener PC e IF/ID e insertar una burbuja en ID/EX. |
| `Redirect_ID` | Salida | 1 bit | Selecciona `PC_ID + imm_ID` como siguiente PC. |
| `Flush_IF` | Salida | 1 bit | Sustituye por un `nop` la instrucción que entra en IF/ID. |
| `Bubble_ID` | Salida | 1 bit | Sustituye por una burbuja los datos y controles que entran en ID/EX, mediante `Clear` de [`estagioID_EX_bolha`](../../estagiosPipeline/estagioID_EX_bolha/README.md). |

El símbolo mantiene el título original, *Hazard Detection Unit*, y una separación de 20 unidades entre puertos para reemplazar el bloque en el datapath. El puerto `RW_MEM` pasa a ser `MemRead_MEM`; las entradas adicionales `MemRead_EX` y `opcode_ID` aumentan la altura en 40 unidades, y `PCSrc_ID` se desplaza debajo de `MemRead_EX`. Las salidas conservan sus posiciones.

<br>

## Funcionamiento

### Cuándo se detiene el pipeline

```text
usesEX  = (rd_EX != 0)  AND ((read_rs1 AND rs1_ID = rd_EX)  OR (read_rs2 AND rs2_ID = rd_EX))
usesMEM = (rd_MEM != 0) AND ((read_rs1 AND rs1_ID = rd_MEM) OR (read_rs2 AND rs2_ID = rd_MEM))
Branch_ID = (opcode_ID = 1100011)

Stall = (usesEX AND MemRead_EX)
     OR (usesEX AND RegWrite_EX AND Branch_ID)
     OR (usesMEM AND MemRead_MEM AND Branch_ID)
```

| Caso | Por qué no basta el reenvío | Burbujas |
| :--- | :--- | :---: |
| Lectura de memoria en EX e instrucción en ID que usa su resultado | El dato solo está disponible al final de MEM. En el siguiente ciclo puede reenviarse desde MEM/WB a EX. | 1 |
| Instrucción que escribe un registro en EX y salto condicional dependiente en ID | El salto compara en ID mientras la ULA aún calcula el resultado en EX. Un ciclo después, EX/MEM puede reenviar el valor a `idULA`. | 1 |
| Lectura de memoria en MEM y salto condicional dependiente en ID | El dato solo está disponible al final de MEM. Sumada a la pausa anterior en EX, la espera es de dos ciclos; el salto recibe el valor desde MEM/WB. | 2 en total |

Son los casos de lectura seguida de uso y resolución anticipada de saltos tratados por Patterson y Hennessy en las secciones 4.7 (*Data Hazards and Stalls*) y 4.8 (*Control Hazards*): una pausa tras una operación de ULA y dos tras una lectura para un salto dependiente resuelto en ID.

Las demás dependencias válidas se resuelven con reenvío: operaciones de ULA consecutivas, dato y dirección base de una escritura, base de `jalr` y dependencias con una instrucción en MEM que no sea lectura de memoria.

`jalr` no es un salto condicional (`opcode = 1100111`, por lo que `Branch_ID = 0`). Su destino se calcula en EX y solo se aplica a su fuente la regla de lectura seguida de uso.

### Por qué se usan `read_rs1` y `read_rs2`

Comparar únicamente los números de registro puede crear dependencias falsas. `lui`, `auipc` y `jal` no leen estos campos fuente; las lecturas de memoria y la aritmética tipo I no leen `rs2`. El control principal genera las habilitaciones de lectura para evitar pausas por bits de inmediato. Consulte la tabla de clases de [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README-es.md). También se excluye el destino `x0`.

### Saltos condicionales e incondicionales

```text
Redirect_ID = PCSrc_ID AND NOT Stall AND NOT Jalr_EX
Flush_IF    = Redirect_ID OR Jalr_EX
Bubble_ID   = Stall OR Jalr_EX
```

- **Salto condicional tomado o `jal` en ID:** redirige PC y descarta la instrucción buscada: una burbuja de control.
- **Salto condicional esperando un operando:** `Stall` impide la redirección hasta disponer del valor.
- **`jalr` en EX:** selecciona el destino de la ULA y descarta IF e ID: dos burbujas de control. Tiene prioridad sobre la redirección de ID y las pausas; el circuito superior habilita el avance de PC e IF/ID incluso con `Stall = 1`.

<br>

## Implementación

Se conserva la estructura de `hazard_detection_unit`, con otra condición de pausa:

- **Comparaciones EX y MEM:** para cada etapa, dos comparadores de 5 bits comparan las fuentes de ID con `rd`; puertas AND aplican `read_rs1`/`read_rs2`; una OR combina las coincidencias; otra AND aplica `rd > 0` sin signo y produce `usesEX` o `usesMEM`.
- **Salto condicional en ID:** un comparador de 7 bits verifica `opcode_ID` frente a `0x63` y genera el túnel interno `Branch_ID`. Decodificar el opcode cercano evita llevar la salida distante `Branch` del control a través del datapath.
- **Condición EX:** una AND combina `RegWrite_EX` y `Branch_ID`, una OR añade `MemRead_EX`, y el resultado condiciona `usesEX`.
- **Condición MEM:** una AND combina `MemRead_MEM` y `Branch_ID` y condiciona `usesMEM`.
- **Salidas:** una OR combina las condiciones de pausa EX y MEM; una AND de tres entradas genera `Redirect_ID`; dos OR generan `Flush_IF` y `Bubble_ID`.

Los túneles distribuyen `Branch_ID`, los números de las fuentes de ID y sus habilitaciones de lectura. La lógica EX/MEM y las salidas se desplazan para alojar las entradas adicionales.

> [!NOTE]
> El manual portugués existente registra una verificación con 26.736 vectores (`-w ucConflitos`): todas las combinaciones con `x0`–`x2` y opcodes de salto condicional y tipo R, más 6.000 combinaciones aleatorias con los 32 registros y varios opcodes. Es una comprobación del circuito registrada anteriormente.
