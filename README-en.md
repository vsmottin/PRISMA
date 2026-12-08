[Português](README.md) | [Español](README-es.md) | English

# [PRISMA Project](https://vsmottin.github.io/PRISMA/)
![Logisim_Evolution](https://img.shields.io/badge/Logisim_Evolution-006039) ![RISC-V](https://img.shields.io/badge/RISC--V-2C2C2C)

The PRISMA Project (Interactive RISC-V Processor for Architecture Simulation and Modeling) was created for the purpose of implementing datapath versions for the **RISC-V** architecture in **Logisim Evolution**.

The project is built modularly: each functional block (ALU, register file, control units, etc.) has its own directory inside [`componentes/`](componentes/) (Portuguese for *components*), containing the `.circ` file, a circuit schematic, and a `README-en.md` documenting its interface, operation, and implementation. Built on top of these blocks, the complete circuits in [`datapaths/`](datapaths/) import them as libraries.

## Structure

```
risc-v/
├── datapaths/                        # Processors
│   ├── monociclo/                    # Single-cycle
│   ├── pipeline/                     # 5 stages
│   ├── pipeline_bubble/              # 5 stages with automatic bubbles
│   └── pipelineEncaminhamento/       # 5 stages with forwarding
│
├── componentes/                      # One directory per functional block
│   └── <componente>/
│       ├── <componente>.circ         # Component circuit
│       └── README-en.md              # Manual: interface, operation, and implementation
│
├── codigos/                          # Machine code programs for testing
├── CONVENTIONS.md                    # Assembly rules and circuit documentation
├── LICENSE.md                        # License for use, copying, modification, and distribution
├── logisim-evolution-4.1.0-all.jar   # Recommended Logisim Evolution version
└── RISCV_CARD.pdf                    # RISC-V ISA reference card
```

## Datapaths
Each datapath has its own manual detailing its stages, components used, and signal path.

| Datapath | Description |
| :--- | :--- |
| [monociclo](datapaths/monociclo/README-en.md) | Each instruction is fetched, executed, and completed in a **single** clock cycle. This is the simplest version and serves as the baseline for the pipeline. |
| [pipeline](datapaths/pipeline/README-en.md) | Execution is divided across **5 simultaneous stages**. |
| [pipeline_bubble](datapaths/pipeline_bubble/README-en.md) | **5 stages** with dependency detection and automatic bubbles, without forwarding. |
| [pipelineEncaminhamento](datapaths/pipelineEncaminhamento/README-en.md) | Pipeline with **forwarding** for data hazards. |

### Components
Each component also has its own manual covering its interface, operation, and implementation.

| Component | Function |
| :--- | :--- |
| [ULA](componentes/ULA/README-en.md) | Arithmetic Logic Unit (ALU). |
| [ucULA](componentes/ucULA/README-en.md) | ALU control unit (selects the operation). |
| [ucPrincipal](componentes/ucPrincipal/README-en.md) | Main control unit (generates control signals). |
| [ucDesvio](componentes/ucDesvio/README-en.md) | Branch control unit. |
| [ucEnderecamento](componentes/ucEnderecamento/README-en.md) | Addressing control unit. |
| [bancoRegistradores](componentes/bancoRegistradores/README-en.md) | Register bank / Register file. |
| [contadorCiclos](componentes/contadorCiclos/README-en.md) | Program Counter (PC) cycle counter. |
| [decodificador](componentes/decodificador/README-en.md) | Instruction decoder. |
| [extensores](componentes/extensores/README-en.md) | Sign and zero extenders. |
| [memInstrucoes](componentes/memInstrucoes/README-en.md) | Instruction memory. |
| [memDados](componentes/memDados/README-en.md) | Data memory. |
| [zero](componentes/zero/README-en.md) | ALU zero flag. |
| [estagiosPipeline](componentes/estagiosPipeline/README-en.md) | The four pipeline stage registers (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`). |
| [idULA](componentes/pipelineComponentes/idULA/README-en.md) | Dedicated mini-ALU for branch resolution in the decode stage. |
| [ucEncaminhamento](componentes/pipelineComponentes/ucEncaminhamento/README-en.md) | Pipeline forwarding unit. |

## Conventions
Circuit construction and documentation standards—such as **naming conventions**, **pin placement**, **tunnel usage and naming**, and **README standards**—are gathered in **[`CONVENTIONS.md`](CONVENTIONS.md)**.

## Video tutorial
> **Note:** The video tutorial below is currently available in Portuguese only.

[![PRISMA Project tutorial - Getting Started](https://img.youtube.com/vi/2wUBxHrwu9g/0.jpg)](https://www.youtube.com/watch?v=2wUBxHrwu9g)

## Execution
The Logisim Evolution `.jar` is included in the project root. Make sure you have **Java (JRE/JDK)** installed. Open the terminal in the root directory and run:

```bash
java -jar logisim-evolution-4.1.0-all.jar
```

### Inside Logisim

1. With Logisim open, click on **`File` &rarr; `Open...`**.
2. Select the `main.circ` circuit of the desired datapath.
3. If not already selected, choose the **Poke** tool (change values within circuit, hand icon) at the top left (`Ctrl-1`).
4. To test the processor, load a program into memory:
   - Click on the **Memória de Instruções** component (Instruction Memory), near the PC.
   - When a pink circle appears around the component, double-click the **Magnifying Glass** displayed over it.
   - Right-click on the **`ROM`** memory inside the instruction memory.
   - Select **`Load Image...`**.
   - Choose one of the test files from the [`codigos/`](codigos/) directory and close the window.
   - Alternatively, you can select **`Edit Contents...`** and enter your own machine code.
5. Activate the **Clock** or simulation (**`Simulate` &rarr; `Simulation Enabled`**, `Alt+E`) to trace instruction execution across the datapath.

> [!NOTE]
> Test files in [`codigos/`](codigos/) prefixed with `teste_pipeline_` already include the bubbles (`nop`) required by the simple pipeline, which does not have forwarding or hazard detection. Since `nop` is a valid instruction, these same files also run on the single-cycle processor and on the pipeline with forwarding, merely consuming extra cycles.

This project is licensed under the MIT License – see the LICENSE file for details.