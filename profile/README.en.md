# Insper RISC-V

🌐 [Português](https://github.com/insper-riscv/.github/blob/main/profile/README.md) · [English](https://github.com/insper-riscv/.github/blob/main/profile/README.en.md)

Insper RISC-V is a 32-bit RISC-V SoC in VHDL, **modular** and open source, that serves as a base for other CPUs and SoCs. The core is a five-stage in-order pipeline. The core, the memories and the peripherals are independent modules, each in its own repository, and [Platform](https://github.com/insper-riscv/Platform) combines them into a SoC. Around the modules are the tools, tests, certification and benchmarks that verify and measure all of it.

The same VHDL code serves three targets.

| Target | What exists today |
| :--- | :--- |
| FPGA | Intel Cyclone V, Cyclone IV E, MAX 10 and Cyclone 10 LP, on the Terasic DE0-CV, DE0-Nano, DE0-Nano-SoC, DE2-115, DE10-Lite and DE10-Nano boards and on the Arduino MKR Vidor 4000 |
| ASIC | Project without a process library, with mask ROM and SRAM as black boxes and a structural check of the netlist. Synthesis for a process, layout and fabrication are up to the user |
| Simulation | GHDL and cocotb, without a board |

To assemble yours, follow [section 1](#1-build-your-own-cpu-or-soc). The project code is distributed under Apache 2.0, which allows using, modifying and selling it, including in a closed product, under the conditions in [section 2](#2-license-what-you-can-do-and-what-you-must-do). Third-party components have their own licenses.

**Capstone project** of the Computer Engineering and Computer Science programs at [Insper](https://www.insper.edu.br), led by
professor **Rafael Corsi Ferrão** ([@rafaelcorsi](https://github.com/rafaelcorsi),
[rafael.corsi@insper.edu.br](mailto:rafael.corsi@insper.edu.br)), built by a new group of students each semester. The project is funded by
[CTI Renato Archer](https://www.gov.br/cti/pt-br) (Centro de Tecnologia da Informação Renato Archer), a research institution of
the Brazilian Ministry of Science, Technology and Innovation in Campinas, the client of the Capstone: in partnership with Insper, the
goal is to develop a national processor and reduce Brazil's dependence on foreign semiconductor technology.

Each repository has one responsibility. **Start at [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V)**: it is the central repository, with the board examples, DOOM, FreeRTOS, the calibration and the integration tests over the Platform SoC, which it pins as a submodule.

```bash
git clone --recurse-submodules https://github.com/insper-riscv/Insper-RISC-V.git
cd Insper-RISC-V
make all        # paths, integration check, tests and formal proofs
```

## 1. Build your own CPU or SoC

A project of yours starts from the [Platform](https://github.com/insper-riscv/Platform) base and the Common-Components, Core,
Memory and Peripherals modules. The choices live in a `platform.yaml` file, from which
[`riscv-tools`](https://github.com/insper-riscv/Tools) generates the memory map and, in a board project, the VHDL top and the
Quartus project.

### 1.1. What you choose

| Choice | Options |
| :--- | :--- |
| Target | FPGA board, simulation (GHDL and cocotb) or ASIC without a process library, with a structural check of the netlist |
| Core | RV32I (32 registers) or RV32E (16 registers) base and the extensions, described in [Core](https://github.com/insper-riscv/Core) |
| Memories and caches | Type, address and size of each memory and the size of the caches |
| Peripherals | The ones the target and the board offer, among those of [Peripherals](https://github.com/insper-riscv/Peripherals) |
| Board | DE0-CV, DE0-Nano, DE0-Nano-SoC, DE2-115, DE10-Lite, DE10-Nano or Arduino MKR Vidor 4000 |

### 1.2. From the terminal

1. With Docker installed, create the project in the current folder.

```bash
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/w/.home -v "$PWD":/w -w /w \
  ghcr.io/insper-riscv/dev_tools:latest \
  riscv-tools new-project --new "My Project" --board de0-cv --peripherals clint,plic,leds --lang en
```

2. With Quartus installed on the computer (the default is version 25.1std in `/opt/altera_lite`), check the environment and build.
   The `rt` script, created with the project, runs `riscv-tools` inside the image.

```bash
cd my-project
./rt project doctor
./rt project build
./rt project help --lang en
```

3. The last command explains how to write a program, compile it and load it on the board. To change the hardware, edit
   `hardware/src/<family>/<name>/platform.yaml`.

Without a board, use `--target simulation` or `--target asic` instead of `--board` and `--peripherals`. These targets have no
board to build for, and the next steps, printed at the end of the creation, run `riscv-tools` in the same image.

### 1.3. From the application

[PlatformApp](https://github.com/insper-riscv/PlatformApp), for Linux with Docker, creates and edits the same project through a
graphical interface, which is in Portuguese.

### 1.4. Beyond the ready options

| I want to | Read |
| :--- | :--- |
| Add an extension or an instruction of my own | [Core contracts](https://github.com/insper-riscv/Core/tree/main/docs/en/contracts) |
| Take the project to a new board | [How to add a board](https://github.com/insper-riscv/Insper-RISC-V/blob/main/docs/en/guide/adicionar-placa.md) |
| Program in C, C++ or Rust | [Platform SDK](https://github.com/insper-riscv/Platform/tree/main/sdk) |

## 2. License: what you can do and what you must do

The code of the repositories is distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0),
with the exceptions of section 2.3. This section is a summary, and the text that applies is the `LICENSE` of each repository.

### 2.1. What you can do

| Permission | Reach |
| :--- | :--- |
| Use and modify | For any purpose, commercial included, without royalties |
| Distribute and sell | The original or your derivative, as source code, bitstream, netlist, chip or compiled program |
| Close the derivative | Your modifications may have other terms, and the license does not require publishing their code |
| Patents | Each contributor licenses their patents that their contribution, alone or combined with the work, necessarily infringes |

The patent license ends for anyone who files a lawsuit alleging that the licensed work infringes a patent.

### 2.2. What you must do when distributing

1. Give a copy of the Apache 2.0 license to whoever receives it.
2. Mark prominently each file you modified.
3. Keep, in the source of your derivative, the copyright, patent, trademark and attribution notices of the original.
4. Reproduce the content of the `NOTICE` file, when the part you use has one.
5. Comply with the license of each third-party component that goes along (section 2.3).

The code is provided **without warranty** and contributors are not liable for damages, under sections 7 and 8 of the license.

### 2.3. What is not Apache 2.0

| Component | Where it enters | License and effect |
| :--- | :--- | :--- |
| Arduino MKR Vidor 4000 board data | [Platform](https://github.com/insper-riscv/Platform/blob/main/boards/mkr-vidor-4000/README.en.md) | GPL version 3, which applies to this data in a project generated for the board |
| OpenCores `uart2bus` UART | [Peripherals](https://github.com/insper-riscv/Peripherals/tree/main/src/UART/serial/vendor/opencores_uart2bus), in the pin UART | 2-clause BSD, which requires its notice also along with what is distributed in binary form |
| DOOM engine (`doomgeneric`) and the patches over it | [DOOM](https://github.com/insper-riscv/DOOM) | GPL version 2 or later, which reaches the compiled game; FatFs, downloaded at build time, and the WADs have their own license |
| FreeRTOS kernel | [FreeRTOS](https://github.com/insper-riscv/FreeRTOS) | MIT |
| Accellera IP-XACT schemas | [Tools](https://github.com/insper-riscv/Tools) | Apache 2.0 with a `NOTICE` of its own |
| Instruction images and reference card in `docs/` | [Core](https://github.com/insper-riscv/Core/tree/main/docs/instructions) | Reference material that may have other owners; check the origin before redistributing |
| Intel (Altera) Quartus, IP and primitives | FPGA synthesis and files generated by Quartus | Intel license, which as a rule limits use to Intel devices |
| GCC, picolibc and the other tools of the images | [Infra](https://github.com/insper-riscv/Infra) and the programs you compile | Each with its own license; check those of the libraries linked into your program |

This table does not replace your own check. Before distributing, verify the license of everything that goes into your product.

### 2.4. Names and trademarks

The license does not grant the right to use names or trademarks of Insper, of CTI Renato Archer or of the authors, beyond stating
the origin of the work. **RISC-V is a registered trademark of RISC-V International**, and Apache 2.0 does not license it. Using the
name or the logo on a commercial end product follows the [branding rules](https://riscv.org/about/risc-v-branding-guidelines/),
which allow it only to member organizations. Non-commercial academic and research projects may use both, following the same rules.
The test results of this project do not certify your derivative.

CTI Renato Archer is a unit of the Ministry of Science, Technology and Innovation, through which Brazil has been a Premier
member of RISC-V International since 2024. That membership does not extend to those who use this project.

## 3. The repositories

### 3.1. Hardware

| Repository | Responsibility | Depends on |
| :--- | :--- | :--- |
| [Common-Components](https://github.com/insper-riscv/Common-Components) | Reusable VHDL blocks (adder, counter, registers, decoder, synchronizer and tri-state buffer) and the configuration and utility packages | Nothing |
| [Core](https://github.com/insper-riscv/Core) | The RV32 processor in VHDL-2008, with a five-stage pipeline and configurable extensions, organized by ISA extension | Common-Components |
| [Memory](https://github.com/insper-riscv/Memory) | Instruction and data memories, boot memory, SDRAM controller, caches and AXI4 bridges | Common-Components |
| [Peripherals](https://github.com/insper-riscv/Peripherals) | Memory-mapped peripherals for timing, interrupts, input and output, communication, storage, video, audio, sensors and debug | Common-Components |
| [Platform](https://github.com/insper-riscv/Platform) | The base of a project, with the SoC, the interconnect, the boot, the board packages, the test platforms, the simulation top, the runtime and the SDK in C, C++ and Rust | Common-Components, Core, Memory, Peripherals |
| [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V) | The central repository, with the board examples, DOOM, FreeRTOS, the calibration, the integration tests and the formal proofs of the external interconnect | Platform |

### 3.2. Tools, tests and certification

| Repository | Responsibility | Depends on |
| :--- | :--- | :--- |
| [Infra](https://github.com/insper-riscv/Infra) | The CI and development Docker images (`ci-vhdl`, `ci-elf`, `ci-act4`, `dev_tools` and `ci-flutter`) and the workstation and runner guides | Nothing |
| [Tools](https://github.com/insper-riscv/Tools) | `riscv-tools`, which creates projects, compiles, simulates, runs on the board, certifies and checks the repositories against the organization guides | Infra, at run time |
| [Tests](https://github.com/insper-riscv/Tests) | The test programs in C and assembly and the flows that run them in simulation and on the board | Insper-RISC-V, FreeRTOS, Tools |
| [Certification](https://github.com/insper-riscv/Certification) | The official [riscv-arch-test](https://github.com/riscv/riscv-arch-test) suite (ACT4) against the core, in simulation | Insper-RISC-V, Tools |
| [Benchmarks](https://github.com/insper-riscv/Benchmarks) | Performance measurement of the core in RTL simulation, with [Embench IoT](https://github.com/embench/embench-iot) on each profile | Platform, Tools |

### 3.3. Applications

| Repository | Responsibility | Depends on |
| :--- | :--- | :--- |
| [PlatformApp](https://github.com/insper-riscv/PlatformApp) | Flutter app for Linux that creates and edits projects; `riscv-tools` generates and checks the files | Tools, in the `dev_tools` image |
| [DOOM](https://github.com/insper-riscv/DOOM) | A DOOM port for the processor, with VGA video and PS/2 keyboard on the DE0-CV | Insper-RISC-V |
| [FreeRTOS](https://github.com/insper-riscv/FreeRTOS) | A FreeRTOS port for the SoC, with threads in C, C++ and Rust | FreeRTOS kernel, as a submodule |
| [VSCode](https://github.com/insper-riscv/VSCode) | VS Code extension that compiles, simulates, debugs and runs C, C++ and Rust programs on the FPGA | Platform, Tools |

### 3.4. How they connect

```text
Common-Components ◄─ Core, Memory, Peripherals
Common-Components, Core, Memory, Peripherals ◄─ Platform ◄─ Insper-RISC-V ◄─ Tests, Certification, DOOM
Platform ◄─ Benchmarks, VSCode
FreeRTOS ◄─ Tests
Infra (CI images) ◄─ Tools (riscv-tools) ◄─ the continuous integration of every repository
```

## 4. The groups

Each group continued the work of the previous one; the most recent comes first.

| Period | Group | What it did | Where it is |
| :--- | :--- | :--- | :--- |
| 2026.2 | [Artur Alvares Cruz](https://github.com/arturacruz), [Breno Schneider Salles de Oliveira](https://github.com/brnoschsaloli), [Lucas Hix](https://github.com/Peng1104) | Splitting the project into repositories with one responsibility each, Tools, the test and CI infrastructure, the simulation of the board top and the certification | the repositories on this page |
| 2026.1 | [Henrique Rocha Bomfim](https://github.com/HenriqueRBomfim), [Pedro Carvalho Ribeiro Neto](https://github.com/Ribs2004), [Luiz Felipe Borelli Durand](https://github.com/LuizDurand), [Luka Siqueira Ferreira de Figueiredo](https://github.com/lukafig) | The 5-stage pipeline with the M extension, the tests and the KPIs | [Core](https://github.com/insper-riscv/Core) and [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V) |
| 2025.2 | [Ilana Chaia Finger](https://github.com/ilacftemp), [Leonardo Merlin Paloschi](https://github.com/leonardopaloschi), [Lucas Fernando De Souza Lima](https://github.com/lucasouzamil), [Pedro Pereira Cecilio Ventura](https://github.com/pedropcventura) | the L2IP (an RV32I), the development and test infrastructure, from which Infra, Tools and Tests came | [Infra](https://github.com/insper-riscv/Infra), [Tools](https://github.com/insper-riscv/Tools) and [Tests](https://github.com/insper-riscv/Tests) in their current form |
| 2025.1 | [Pedro Paulo Moreno Camargo](https://github.com/PedroPauloMorenoCamargo), [Pedro Balbo Portella](https://github.com/Vacbo), [Pedro Cliquet do Amaral](https://github.com/pcliquet) and [Caio Bertolani Travain](https://github.com/caiotravain) | the SoC and the peripherals | `old-riscv-SoC` and `old-FOSS-peripherals` |
| 2024.2 | [Eduardo Schneider Monteiro de Barros](https://github.com/Eduardosmb), [Rodrigo Anciães Patelli](https://github.com/RodrigoAnciaes), Victor Luis Gama de Assis and [Arthur Martins de Souza Barreto](https://github.com/Arthur-Barreto) | the study "Exploring RISC-V CPU for Aerospace Applications": control of a BLDC motor (Six-Step and FOC algorithms) on the open-source RISC-V NEORV32, to survey the hardware requirements of an aerospace CPU | [final report](https://pfe.insper.edu.br/arquivos/cti_renato_archer/projeto230/alineaqa/RELATRIO_FINAL.pdf) |
| 2024.1 | [Luciano Felix](https://github.com/FelixLuciano), [Tiago Vitorino Seixas](https://github.com/TiagoSeixas2103), [Giancarlo Vanoni Ruggiero](https://github.com/gianvr) | the first core and the documentation | `old-core` and `old-docs` |

## 5. Where to find things

| I want to | Read |
| :--- | :--- |
| Understand the pipeline | [`docs/en/pipeline/ARCHITECTURE.md` of Core](https://github.com/insper-riscv/Core/blob/main/docs/en/pipeline/ARCHITECTURE.md) |
| Add an ISA extension, the bus and memory interface | [`docs/en/contracts/` of Core](https://github.com/insper-riscv/Core/tree/main/docs/en/contracts) |
| See the platforms, the memory map, the boot and how a program runs on the board | [`docs/` of Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V/tree/main/docs) |
| Write a test and run it | [`docs/` of Tools](https://github.com/insper-riscv/Tools/tree/main/docs) and the [Tests README](https://github.com/insper-riscv/Tests) |
| Know where the project is going | [Roadmap](https://github.com/insper-riscv/Roadmap) |
| Set up a workstation and the CI runner | [Infra](https://github.com/insper-riscv/Infra) |
| Contribute, with the rules per language (Python, VHDL, C, C++, Rust, Bash, Dockerfile, Markdown, Dart and Flutter) | [contribution guides](https://github.com/insper-riscv/.github/tree/main/contributing) |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../LICENSE).
