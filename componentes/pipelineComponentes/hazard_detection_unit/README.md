Português | [Español](README-es.md) | [English](README-en.md)

# Unidade de Detecção de Conflitos sem Encaminhamento

![Circuito hazard_detection_unit](hazard_detection_unit_imagem.png)

A `hazard_detection_unit` é a unidade combinacional de detecção de dependências e controle de descartes do [`pipeline_bubble`](../../../datapaths/pipeline_bubble/README.md). Como esse processador não tem encaminhamento, a instrução em ID espera enquanto um operando que ela lê será escrito por uma instrução em EX ou MEM.

[Circuito no Logisim](hazard_detection_unit.circ). Para a versão com encaminhamento, consulte a [`ucConflitos`](../ucConflitos/README.md).

<br>

## Interface

| Pino | Direção | Largura | Descrição |
| :--- | :---: | :---: | :--- |
| `read_rs1` | Entrada | 1 bit | A instrução no ID lê o primeiro registrador fonte. |
| `read_rs2` | Entrada | 1 bit | A instrução no ID lê o segundo registrador fonte. |
| `rs1_ID` | Entrada | 5 bits | Primeiro registrador fonte no ID. |
| `rs2_ID` | Entrada | 5 bits | Segundo registrador fonte no ID. |
| `rd_EX` | Entrada | 5 bits | Registrador de destino no EX. |
| `RegWrite_EX` | Entrada | 1 bit | A instrução no EX escreve no banco. |
| `rd_MEM` | Entrada | 5 bits | Registrador de destino no MEM. |
| `RegWrite_MEM` | Entrada | 1 bit | A instrução no MEM escreve no banco. |
| `Jalr_EX` | Entrada | 1 bit | Há um `jalr` no EX; seu alvo vem da ULA. |
| `PCSrc_ID` | Entrada | 1 bit | Pedido de desvio tomado ou `jal` no ID. |
| `Stall` | Saída | 1 bit | Dependência pendente: congela PC e IF/ID no datapath. |
| `Redirect_ID` | Saída | 1 bit | Autoriza o redirecionamento solicitado pelo ID. |
| `Flush_IF` | Saída | 1 bit | Descarta a instrução buscada no IF. |
| `Bubble_ID` | Saída | 1 bit | Insere uma bolha no ID/EX. |

<br>

## Funcionamento

Os sinais `read_rs1` e `read_rs2` evitam conflitos falsos com campos que a instrução não lê. Um destino `x0` nunca gera dependência. A lógica compara cada fonte válida do ID com os dois destinos:

```text
usesEX  = (rd_EX != 0)  AND ((read_rs1 AND rs1_ID = rd_EX)  OR (read_rs2 AND rs2_ID = rd_EX))
usesMEM = (rd_MEM != 0) AND ((read_rs1 AND rs1_ID = rd_MEM) OR (read_rs2 AND rs2_ID = rd_MEM))
Stall = (usesEX AND RegWrite_EX) OR (usesMEM AND RegWrite_MEM)

Redirect_ID = PCSrc_ID AND NOT Stall AND NOT Jalr_EX
Flush_IF    = Redirect_ID OR Jalr_EX
Bubble_ID   = Stall OR Jalr_EX
```

Durante uma pausa, o circuito superior mantém PC e IF/ID, mas deixa os estágios seguintes avançarem. `Bubble_ID` liga-se ao `Clear` do [`ID_EX_stage_bubble`](../../estagiosPipeline/ID_EX_stage_bubble/README.md), impedindo que a instrução retida seja executada repetidamente.

Por exemplo, `addi x1, x0, 5` seguida de `add x2, x1, x1` exige **duas bolhas**: a `add` espera a produtora passar por EX e MEM. Em WB, a escrita na subida do relógio permite a leitura antes da captura do ID/EX na descida. Não há comparação com WB nesta unidade.

Um desvio tomado ou `jal` no ID descarta IF, com uma bolha de controle. Um `jalr` no EX descarta IF e ID, com duas bolhas de controle. `Jalr_EX` bloqueia `Redirect_ID` e força ambos os descartes. A prioridade do `jalr` sobre o congelamento por `Stall` é implementada pelas habilitações no circuito superior; `Stall` pode continuar em `1`.

<br>

## Implementação

O circuito usa seis comparadores de 5 bits: quatro comparam fontes e destinos e dois verificam `rd > 0` sem sinal. Portas AND qualificam as coincidências com os sinais de leitura e escrita, e portas OR reúnem as dependências. Uma AND de três entradas gera `Redirect_ID`; duas OR geram os descartes. Túneis distribuem as fontes e os sinais de leitura. Não há registradores nem entrada de relógio.
