Português | [Español](README-es.md) | [English](README-en.md)

# Preditor estático de desvios

![Circuito do preditor estático](static_branch_predictor_image.png)

Este componente ajuda o processador a escolher qual instrução buscar antes de saber o resultado de um desvio condicional. Ele usa a regra **BTFNT** (*backward taken, forward not taken*):

- **Desvio para trás:** prevê que o processador seguirá para o destino do desvio. É comum em repetições de um laço.
- **Desvio para frente:** prevê que o processador continuará na próxima instrução (`PC + 4`).

## Interface

| Pino | Direção | Largura | Descrição |
| :--- | :---: | :---: | :--- |
| `Instruction` | Entrada | 32 bits | Instrução que está sendo buscada no estágio IF. |
| `PredTaken` | Saída | 1 bit | `1`: prevê o desvio como tomado, `0`: prevê seguir para `PC + 4`. |
| `Imm_B` | Saída | 32 bits | Distância até o destino do desvio. |

<br>

## Funcionamento

O componente reconhece um desvio condicional pelo `opcode = 1100011` e consulta o **bit 31 da instrução**, que contém o sinal do imediato. Se esse bit for `1`, a distância é negativa: o destino fica para trás e `PredTaken` recebe `1`. Nos demais casos, recebe `0`.

Por exemplo, um desvio com imediato **−8** é previsto como tomado. O somador do _datapath_ usa `Imm_B` para calcular o destino: `PC + (−8)`.

**A previsão pode estar errada.** O estágio ID ainda compara os operandos para decidir se o desvio deve acontecer e, se necessário, corrige o PC. O componente não prevê os saltos `jal` e `jalr`.

<br>

## Implementação

- **Previsão:** distribuidores e portas AND identificam o desvio condicional e verificam o bit de sinal.
- **Imediato:** um distribuidor reúne os bits do formato B, incluindo o bit 0 em zero. O `extensorSinal_13` amplia o valor de 13 para 32 bits, preservando seu sinal. A saída já está em bytes e não precisa de outro deslocamento.
