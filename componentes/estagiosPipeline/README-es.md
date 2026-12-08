[Português](README.md) | Español | [English](README-en.md)

# Etapas del _pipeline_
Este directorio agrupa los cuatro **registros de etapa**, utilizados en los _datapaths_ con _pipeline_ de 5 etapas.

Son los que hacen posible el _pipeline_: como cinco instrucciones diferentes ocupan el circuito al mismo tiempo, cada etapa necesita un "congelador" en su salida. En cada flanco de **bajada** del _clock_, el registro captura los datos y señales de control producidos por una etapa y los mantiene estables durante todo el ciclo siguiente, mientras la etapa anterior ya trabaja en la próxima instrucción.

<br>

## Interfaz
| Registro | Frontera | Qué atraviesa |
| :--- | :---: | :--- |
| [estagioIF_ID](estagioIF_ID/README-es.md) | _Fetch_ &rarr; _Decode_ | Instrucción bruta, `PC` y `PC + 4`. |
| [estagioID_EX](estagioID_EX/README-es.md) | _Decode_ &rarr; _Execute_ | Instrucción, operandos `ld1`/`ld2`, `imm`, `PC`, `PC + 4`, `rd`, `opcode`, `funct3`, `funct7` y todas las señales de control. |
| [estagioEX_MEM](estagioEX_MEM/README-es.md) | _Execute_ &rarr; _Memory_ | Instrucción, resultado de la ALU, `ld2`, `rd`, `PC + 4`, `funct3` y el control de las fases MEM y WB. |
| [estagioMEM_WB](estagioMEM_WB/README-es.md) | _Memory_ &rarr; _Write-Back_ | Instrucción, dato leído de la memoria, resultado de la ALU, `rd`, `PC + 4` y el control de la fase WB. |

<br>

## Funcionamiento
El comportamiento es idéntico en los cuatro, cambiando únicamente **cuántas** y **cuáles** señales son transportadas:

1. Durante el ciclo, las entradas (`*_<etapaAnterior>`) reciben valores combinacionales de la etapa anterior, que pueden oscilar libremente.
2. En el **flanco de bajada de `CLK`**, cada registro interno guarda el valor presente en su entrada.
3. A partir de ahí, las salidas (`*_<etapaSiguiente>`) mantienen ese valor **fijo** durante el ciclo entero, brindando a la siguiente etapa una entrada estable con la cual trabajar.

> [!IMPORTANT]
> El flanco de bajada es **inverso** al del [banco de registros](../bancoRegistradores/) y de la [memoria de datos](../memDados/), que escriben en el flanco de subida. Así, la escritura en el banco ocurre a la **mitad** del ciclo definido por los registros de etapa: como en el libro de Patterson y Hennessy, el registro se escribe en la primera mitad del ciclo y se lee en la segunda. Una instrucción en WB y otra en ID, en el mismo ciclo, ya ven el valor nuevo. Consulte [Flancos de _clock_](../../datapaths/pipeline/README-es.md#flancos-de-clock).

Además de las señales consumidas por el _datapath_, los cuatro registros transportan la **instrucción** de 32 bits (`Instrucao_<etapaAnterior>` &rarr; `Instrucao_<etapaSiguiente>`). Ningún componente la consume después de ID: existe para que se sepa, en cada ciclo, qué instrucción ocupa cada etapa del _pipeline_.

<br>

## Implementación
Cada señal transportada tiene su **propio registro**, con el ancho en bits de la señal correspondiente: 32 bits para datos, 5 bits para `rd`, 3 bits para `funct3`, 1 bit para las señales de control, y así sucesivamente.

Todos los registros de una misma etapa comparten:
-   El pin **`CLK`**.
-   El pin **`Clear`**.
-   El pin **`Enable`**.