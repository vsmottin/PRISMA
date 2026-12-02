[Português](README.md) | Español | [English](README-en.md)

# Camino de Datos Monociclo

![Circuito monociclo](monociclo_imagem.png)

El [circuito `main.circ`](main.circ) implementa un procesador RISC-V de **ciclo único**: búsqueda, decodificación, ejecución, acceso a memoria y escritura del resultado pertenecen a la misma instrucción durante el ciclo. No hay registros intermedios de pipeline, reenvío ni inserción de burbujas. Es la base de las versiones de [`datapaths/`](../README-es.md).

<br>

## Interfaz y componentes

El circuito principal no expone pines de entrada o salida. La interacción se realiza mediante el reloj, las memorias y las sondas de Logisim. Los caminos de datos principales tienen 32 bits; las direcciones de los registros tienen 5 bits.

| Bloque | Papel en el circuito |
| :--- | :--- |
| Registro `PC`, sumadores y multiplexores | Guardan la dirección de la instrucción y seleccionan la siguiente. |
| [Memoria de instrucciones](../../componentes/memInstrucoes/README.md) | Entrega la instrucción indicada por PC. |
| [Decodificador](../../componentes/decodificador/README-es.md) | Separa `opcode`, `rd`, `rs1`, `rs2`, `funct3`, `funct7` y reconstruye el inmediato. |
| [Control principal](../../componentes/ucPrincipal/README-es.md) | Genera los controles de escritura, memoria, operandos y siguiente PC. |
| [Banco de registros](../../componentes/bancoRegistradores/README-es.md) | Lee dos operandos y recibe el resultado destinado a `rd`; `x0` permanece a cero. |
| [Control de la ULA](../../componentes/ucULA/README-es.md) y [ULA](../../componentes/ULA/README-es.md) | Seleccionan y ejecutan aritmética, lógica, desplazamientos y comparaciones. |
| [Control de saltos condicionales](../../componentes/ucDesvio/README-es.md) | Interpreta la comparación para generar `BranchSrc`. |
| [Control de direccionamiento](../../componentes/ucEnderecamento/README.md) y [memoria de datos](../../componentes/memDados/README.md) | Tratan dirección, tamaño, selección de bytes y extensión de lecturas. |
| [Contador de ciclos](../../componentes/contadorCiclos/README-es.md) | Cuenta los flancos ascendentes mientras `Stop = 0`. |

Algunos manuales de componentes enlazados están disponibles únicamente en portugués.

<br>

## Funcionamiento

### Búsqueda y decodificación

El PC direcciona la ROM de instrucciones. En paralelo, un sumador produce `PC + 4`. El decodificador separa los campos de la instrucción y produce el inmediato de 32 bits; el banco lee `rs1` y `rs2` de forma combinacional. El control principal decodifica el `opcode`.

### Ejecución y memoria

El primer operando de la ULA es el valor de `rs1`, el PC para `auipc`, o cero para `lui`. El segundo es `rs2` o el inmediato, según `ALUSrcB`. La `ucULA` combina `ALUOp`, `opcode`, `funct3` y `funct7` para producir `ALUControl`, `subSeletor` y `sraiSeletor`.

Para las lecturas y escrituras de memoria, la ULA calcula `rs1 + imm`. El control de direccionamiento usa `funct3`, la dirección y `MemWrite` para generar las habilitaciones de byte, tamaño, desplazamiento y selección de lectura sin signo. La memoria recibe el valor de `rs2` en las escrituras; en las lecturas entrega el dato extendido a 32 bits.

### Escritura del resultado

`MemToReg` elige entre el resultado de la ULA y el dato de memoria. Después, `Jump` selecciona `PC + 4` como retorno de `jal` o `jalr`. El resultado final llega a la entrada de escritura del banco; `RegWrite` habilita la escritura en `rd`.

### Siguiente PC

| Situación | Dirección seleccionada |
| :--- | :--- |
| Ejecución secuencial o salto condicional no tomado | `PC + 4`. |
| Salto condicional tomado o `jal` | `PC + imm`. |
| `jalr` | Resultado de la ULA (`rs1 + imm`); el multiplexor `Jalr` tiene prioridad. |

En los saltos condicionales, la propia ULA compara los operandos. La `ucDesvio` interpreta `funct3` y la salida `Zero`; el control principal combina `BranchSrc` con la clase de instrucción para generar `PCSrc`.

> [!NOTE]
> El camino de `jalr` de este circuito usa directamente la salida de la ULA, sin una máscara explícita para borrar el bit 0. Use destinos alineados en los programas de prueba.

<br>

## Reloj y parada

El registro PC usa el **flanco ascendente**, al igual que el banco de registros, la memoria de datos y el contador. Los caminos combinacionales deben estabilizarse entre flancos. Esto difiere de los registros de etapa de los pipelines, que capturan en el descendente.

El control activa `Stop` cuando el `opcode` no pertenece a ninguna clase reconocida. Por ejemplo, una palabra `0xFFFFFFFF` o una posición de ROM a cero provoca la parada. En el circuito superior, puertas AND generan `CLK AND NOT Stop` para PC, memoria de datos y contador. El reloj del banco sigue conectado a `CLK`; `Stop` no es un reinicio general.

<br>

## Cómo ejecutar y comprobar

1. Desde la raíz del repositorio, ejecute `java -jar logisim-evolution-4.1.0-all.jar` y abra `datapaths/monociclo/main.circ`.
2. Entre en la memoria de instrucciones y cargue una imagen, por ejemplo [`fatorial.txt`](../../codigos/fatorial/fatorial.txt) o [`soma_vetor.txt`](../../codigos/soma_vetor/soma_vetor.txt). Consulte sus manuales para preparar la memoria de datos y conocer los resultados esperados.
3. Reinicie la simulación para empezar con PC y registros en su estado inicial; prepare la memoria de datos según el programa.
4. Avance el reloj manualmente y observe PC, instrucción, operandos, resultado de la ULA, escritura en el banco y contador. Después, active los pulsos automáticos si lo desea.
5. Al alcanzar `Stop`, compare los registros y la memoria con los resultados del manual del programa.

Este monociclo no necesita `nop`s entre instrucciones dependientes. También ejecuta programas con burbujas manuales para pipeline, pero cada `nop` consume un ciclo.

<br>

## Implementación

El circuito importa los bloques funcionales como bibliotecas mediante rutas relativas en `../../componentes/`. Sumadores de 32 bits calculan la dirección secuencial y el destino relativo al PC. Multiplexores eligen operandos, dato de escritura y siguiente PC; los túneles distribuyen las señales con nombre. El estado reside en PC, banco, memoria de datos y contador. Mantenga la estructura de directorios para conservar las referencias de las bibliotecas.
