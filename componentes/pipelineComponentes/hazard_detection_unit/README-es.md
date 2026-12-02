[Português](README.md) | Español | [English](README-en.md)

# Unidad de Detección de Riesgos sin Reenvío

![Circuito hazard_detection_unit](hazard_detection_unit_imagem.png)

La `hazard_detection_unit` es la unidad combinacional de detección de dependencias y control de descartes de [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README-es.md). Como este procesador no tiene reenvío, la instrucción en ID espera mientras una instrucción en EX o MEM vaya a escribir un operando que necesita leer.

[Circuito en Logisim](hazard_detection_unit.circ). Para la versión con reenvío, consulte [`ucConflitos`](../ucConflitos/README-es.md).

<br>

## Interfaz

| Pin | Dirección | Ancho | Descripción |
| :--- | :---: | :---: | :--- |
| `read_rs1` | Entrada | 1 bit | La instrucción en ID lee el primer registro fuente. |
| `read_rs2` | Entrada | 1 bit | La instrucción en ID lee el segundo registro fuente. |
| `rs1_ID` | Entrada | 5 bits | Primer registro fuente en ID. |
| `rs2_ID` | Entrada | 5 bits | Segundo registro fuente en ID. |
| `rd_EX` | Entrada | 5 bits | Registro de destino en EX. |
| `RegWrite_EX` | Entrada | 1 bit | La instrucción en EX escribe en el banco. |
| `rd_MEM` | Entrada | 5 bits | Registro de destino en MEM. |
| `RegWrite_MEM` | Entrada | 1 bit | La instrucción en MEM escribe en el banco. |
| `Jalr_EX` | Entrada | 1 bit | Hay un `jalr` en EX; su destino procede de la ULA. |
| `PCSrc_ID` | Entrada | 1 bit | Solicitud de salto condicional tomado o `jal` en ID. |
| `Stall` | Salida | 1 bit | Dependencia pendiente: congela PC e IF/ID en el datapath. |
| `Redirect_ID` | Salida | 1 bit | Autoriza la redirección solicitada por ID. |
| `Flush_IF` | Salida | 1 bit | Descarta la instrucción buscada en IF. |
| `Bubble_ID` | Salida | 1 bit | Inserta una burbuja en ID/EX. |

<br>

## Funcionamiento

Las señales `read_rs1` y `read_rs2` evitan riesgos falsos con campos que la instrucción no lee. Un destino `x0` nunca genera dependencia. La lógica compara cada fuente válida de ID con los dos destinos:

```text
usesEX  = (rd_EX != 0)  AND ((read_rs1 AND rs1_ID = rd_EX)  OR (read_rs2 AND rs2_ID = rd_EX))
usesMEM = (rd_MEM != 0) AND ((read_rs1 AND rs1_ID = rd_MEM) OR (read_rs2 AND rs2_ID = rd_MEM))
Stall = (usesEX AND RegWrite_EX) OR (usesMEM AND RegWrite_MEM)

Redirect_ID = PCSrc_ID AND NOT Stall AND NOT Jalr_EX
Flush_IF    = Redirect_ID OR Jalr_EX
Bubble_ID   = Stall OR Jalr_EX
```

Durante una pausa, el circuito superior mantiene PC e IF/ID y permite avanzar a las etapas posteriores. `Bubble_ID` se conecta a `Clear` de [`ID_EX_stage_bubble`](../../estagiosPipeline/ID_EX_stage_bubble/README-es.md), impidiendo ejecutar repetidamente la instrucción retenida.

Por ejemplo, `addi x1, x0, 5` seguida de `add x2, x1, x1` requiere **dos burbujas**: la `add` espera a que la productora pase por EX y MEM. En WB, la escritura en el flanco ascendente permite leer el valor actualizado antes de capturarlo en ID/EX en el descendente. Esta unidad no compara con WB.

Un salto condicional tomado o `jal` en ID descarta IF, con una burbuja de control. Un `jalr` en EX descarta IF e ID, con dos burbujas de control. `Jalr_EX` bloquea `Redirect_ID` y fuerza ambos descartes. La prioridad de `jalr` sobre la congelación por `Stall` se implementa mediante las habilitaciones del circuito superior; `Stall` puede seguir en `1`.

<br>

## Implementación

El circuito usa seis comparadores de 5 bits: cuatro comparan fuentes y destinos y dos verifican `rd > 0` sin signo. Puertas AND condicionan las coincidencias con las señales de lectura y escritura, y puertas OR reúnen las dependencias. Una AND de tres entradas genera `Redirect_ID`; dos OR generan los descartes. Los túneles distribuyen las fuentes y señales de lectura. No hay registros ni entrada de reloj.
