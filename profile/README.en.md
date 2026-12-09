# Insper RISC-V

🌐 [Português](https://github.com/insper-riscv/.github/blob/main/profile/README.md) · [English](https://github.com/insper-riscv/.github/blob/main/profile/README.en.md)

**Capstone project** of the Computer Engineering and Computer Science programs at [Insper](https://www.insper.edu.br), led by
professor **Rafael Corsi Ferrão** ([@rafaelcorsi](https://github.com/rafaelcorsi),
[rafael.corsi@insper.edu.br](mailto:rafael.corsi@insper.edu.br)), built by a new group of students each semester. The project is funded by
[CTI Renato Archer](https://www.gov.br/cti/pt-br) (Centro de Tecnologia da Informação Renato Archer), a research institution of
the Brazilian Ministry of Science, Technology and Innovation in Campinas, the client of the Capstone: in partnership with Insper, the
goal is to develop a national processor and reduce Brazil's dependence on foreign semiconductor technology.

The result is a 32-bit RISC-V SoC in VHDL, designed to be **modular**. The core is a five-stage in-order pipeline, and it, the memories and the peripherals are independent modules, each in its own repository, that Insper-RISC-V combines into simulation and board platforms. The supported boards are the Terasic DE0-CV, DE0-Nano, DE0-Nano-SoC, DE2-115, DE10-Lite and DE10-Nano and the Arduino MKR Vidor 4000. Around the modules are the tools, tests and certification that verify all of it.

Each repository has one responsibility. **Start at [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V)**: it is the top of the project, pins a version of the hardware modules and runs everything together.

```bash
git clone --recurse-submodules https://github.com/insper-riscv/Insper-RISC-V.git
cd Insper-RISC-V
make all        # paths, integration check, tests and formal proofs
```

## 1. The repositories

### 1.1. Hardware

| Repository | Responsibility | Depends on |
| :--- | :--- | :--- |
| [Common-Components](https://github.com/insper-riscv/Common-Components) | Reusable VHDL blocks (flip-flop, registers, decoders, buffers and utility functions) | Nothing |
| [Core](https://github.com/insper-riscv/Core) | The RV32 processor in VHDL-2008, with a five-stage pipeline and configurable extensions, organized by ISA extension | Common-Components |
| [Memory](https://github.com/insper-riscv/Memory) | ROM, RAM, SDRAM controller, caches and AXI4 bridges | Core |
| [Peripherals](https://github.com/insper-riscv/Peripherals) | Memory-mapped GPIO, TIMER, UART, UART over JTAG and seven-segment display | Common-Components |
| [Platform](https://github.com/insper-riscv/Platform) | The common base of a project: the SoC, the interconnect, the boot, the board packages and the modular simulation top | Common-Components, Core, Memory, Peripherals |
| [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V) | The top: connects the five modules above in the simulation and board platforms and keeps the Quartus project, the runtime, the memory map and the joint continuous integration | The five above |

### 1.2. Tools, tests and certification

| Repository | Responsibility | Depends on |
| :--- | :--- | :--- |
| [Infra](https://github.com/insper-riscv/Infra) | The CI and development Docker images (GHDL, Yosys, RISC-V GCC with picolibc, Spike, Sail, Rust, GTKWave and `uv`) and the workstation and runner guides | Nothing |
| [Tools](https://github.com/insper-riscv/Tools) | `riscv-tools`: compiles, simulates, runs on the board, certifies and checks the repositories against the organization guides | Infra, at run time |
| [Tests](https://github.com/insper-riscv/Tests) | The test programs (`asm/`, `c/`), the goldens and the flows that run them in simulation and on the board | Insper-RISC-V, Tools |
| [Certification](https://github.com/insper-riscv/Certification) | The official [riscv-arch-test](https://github.com/riscv/riscv-arch-test) suite (ACT4) against the core, in simulation | Insper-RISC-V, Tools |

### 1.3. Applications

| Repository | Responsibility | Depends on |
| :--- | :--- | :--- |
| [PlatformApp](https://github.com/insper-riscv/PlatformApp) | Flutter app for Linux that creates and edits projects; `riscv-tools` generates and checks the files | Tools, in the `dev_tools` image |
| [DOOM](https://github.com/insper-riscv/DOOM) | A DOOM port for the processor, with VGA video and PS/2 keyboard on the DE0-CV | Insper-RISC-V |
| [FreeRTOS](https://github.com/insper-riscv/FreeRTOS) | A FreeRTOS port for the SoC, with a two-task program and a software timer | Insper-RISC-V |
| [VSCode](https://github.com/insper-riscv/VSCode) | VS Code extension and installation guide for programming in C and Rust on the processor over the FPGA | Insper-RISC-V |

### 1.4. How they connect

```
Common-Components ◄─ Core ◄─ Memory
Common-Components ◄─ Peripherals
Common-Components, Core, Memory, Peripherals ◄─ Platform ◄─ Insper-RISC-V ◄─ Tests, Certification, DOOM, FreeRTOS, VSCode
Infra (CI images) ◄─ Tools (riscv-tools) ◄─ the continuous integration of every repository
```

## 2. The groups

Each group continued the work of the previous one; the most recent comes first.

| Period | Group | What it did | Where it is |
| :--- | :--- | :--- | :--- |
| 2026.2 | [Artur Alvares Cruz](https://github.com/arturacruz), [Breno Schneider Salles de Oliveira](https://github.com/brnoschsaloli), [Lucas Hix](https://github.com/Peng1104) | Splitting the project into repositories with one responsibility each, Tools, the test and CI infrastructure, the simulation of the board top and the certification | the repositories on this page |
| 2026.1 | [Henrique Rocha Bomfim](https://github.com/HenriqueRBomfim), [Pedro Carvalho Ribeiro Neto](https://github.com/Ribs2004), [Luiz Felipe Borelli Durand](https://github.com/LuizDurand), [Luka Siqueira Ferreira de Figueiredo](https://github.com/lukafig) | The 5-stage pipeline with the M extension, the tests and the KPIs | [Core](https://github.com/insper-riscv/Core) and [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V) |
| 2025.2 | [Ilana Chaia Finger](https://github.com/ilacftemp), [Leonardo Merlin Paloschi](https://github.com/leonardopaloschi), [Lucas Fernando De Souza Lima](https://github.com/lucasouzamil), [Pedro Pereira Cecilio Ventura](https://github.com/pedropcventura) | the L2IP (an RV32I), the development and test infrastructure, from which Infra, Tools and Tests came | [Infra](https://github.com/insper-riscv/Infra), [Tools](https://github.com/insper-riscv/Tools) and [Tests](https://github.com/insper-riscv/Tests) in their current form |
| 2025.1 | [Pedro Paulo Moreno Camargo](https://github.com/PedroPauloMorenoCamargo), [Pedro Balbo Portella](https://github.com/Vacbo), [Pedro Cliquet do Amaral](https://github.com/pcliquet) and [Caio Bertolani Travain](https://github.com/caiotravain) | the SoC and the peripherals | `old-riscv-SoC` and `old-FOSS-peripherals` (section 4) |
| 2024.2 | [Eduardo Schneider Monteiro de Barros](https://github.com/Eduardosmb), [Rodrigo Anciães Patelli](https://github.com/RodrigoAnciaes), Victor Luis Gama de Assis and [Arthur Martins de Souza Barreto](https://github.com/Arthur-Barreto) | the study "Exploring RISC-V CPU for Aerospace Applications": control of a BLDC motor (Six-Step and FOC algorithms) on the open-source RISC-V NEORV32, to survey the hardware requirements of an aerospace CPU | [final report](https://pfe.insper.edu.br/arquivos/cti_renato_archer/projeto230/alineaqa/RELATRIO_FINAL.pdf) |
| 2024.1 | [Luciano Felix](https://github.com/FelixLuciano), [Tiago Vitorino Seixas](https://github.com/TiagoSeixas2103), [Giancarlo Vanoni Ruggiero](https://github.com/gianvr) | the first core and the documentation | `old-core` and `old-docs` (section 4) |

## 3. Where to find things

| I want to | Read |
| :--- | :--- |
| Understand the pipeline | [`docs/en/pipeline/ARCHITECTURE.md` of Core](https://github.com/insper-riscv/Core/blob/main/docs/en/pipeline/ARCHITECTURE.md) |
| Add an ISA extension, the bus and memory interface | [`docs/en/contracts/` of Core](https://github.com/insper-riscv/Core/tree/main/docs/en/contracts) |
| See the platforms, the memory map, the boot and how a program runs on the board | [`docs/` of Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V/tree/main/docs) |
| Write a test and run it | [`docs/` of Tools](https://github.com/insper-riscv/Tools/tree/main/docs) and the [Tests README](https://github.com/insper-riscv/Tests) |
| Set up a workstation and the CI runner | [Infra](https://github.com/insper-riscv/Infra) |
| Contribute, with the rules per language (Python, VHDL, C, C++, Rust, Bash, Dockerfile, Markdown, Dart and Flutter) | [contribution guides](https://github.com/insper-riscv/.github/tree/main/contributing) |

## 4. Earlier repositories

`old-core`, `old-docs`, `old-FOSS-peripherals`, `old-riscv-SoC` and `development-infrastructure` are archived. They predate the structure above and are not part of it.

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../LICENSE).
