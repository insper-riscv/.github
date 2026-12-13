# Insper RISC-V

🌐 [Português](https://github.com/insper-riscv/.github/blob/main/profile/README.md) · [English](https://github.com/insper-riscv/.github/blob/main/profile/README.en.md)

**Projeto Capstone** dos cursos de Engenharia de Computação e Ciência da Computação do [Insper](https://www.insper.edu.br), liderado pelo
professor **Rafael Corsi Ferrão** ([@rafaelcorsi](https://github.com/rafaelcorsi),
[rafael.corsi@insper.edu.br](mailto:rafael.corsi@insper.edu.br)), desenvolvido por grupos de alunos a cada semestre. O projeto é financiado pelo
[CTI Renato Archer](https://www.gov.br/cti/pt-br) (Centro de Tecnologia da Informação Renato Archer), instituição de pesquisa do
Ministério da Ciência, Tecnologia e Inovação em Campinas, que é o cliente do Capstone: em parceria com o Insper, o objetivo é
desenvolver um processador nacional e reduzir a dependência do Brasil de tecnologia de semicondutores estrangeira.

O resultado é um SoC RISC-V de 32 bits em VHDL, projetado para ser **modular**. O núcleo é um pipeline em ordem de cinco estágios, e ele, as memórias e os periféricos são módulos independentes, cada um no seu repositório, que o Insper-RISC-V combina em plataformas de simulação e de placa. As placas suportadas são a Terasic DE0-CV, DE0-Nano, DE0-Nano-SoC, DE2-115, DE10-Lite e DE10-Nano e a Arduino MKR Vidor 4000. Em volta dos módulos ficam as ferramentas, os testes e a certificação que verificam tudo isso.

Cada repositório cuida de uma coisa. **Comece pelo [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V)**: ele é o topo do projeto, fixa uma versão dos módulos de hardware e roda tudo junto.

```bash
git clone --recurse-submodules https://github.com/insper-riscv/Insper-RISC-V.git
cd Insper-RISC-V
make all        # paths, verificação de integração, testes e provas formais
```

## 1. Os repositórios

### 1.1. Hardware

| Repositório | Responsabilidade | Depende de |
| :--- | :--- | :--- |
| [Common-Components](https://github.com/insper-riscv/Common-Components) | Blocos VHDL reutilizáveis (flip-flop, registradores, decodificadores, buffers e funções utilitárias) | Nada |
| [Core](https://github.com/insper-riscv/Core) | O processador RV32 em VHDL-2008, com um pipeline de cinco estágios e extensões configuráveis, organizado por extensão da ISA | Common-Components |
| [Memory](https://github.com/insper-riscv/Memory) | ROM, RAM, controlador de SDRAM, caches e pontes AXI4 | Core |
| [Peripherals](https://github.com/insper-riscv/Peripherals) | GPIO, TIMER, UART, UART sobre JTAG e display de sete segmentos, mapeados em memória | Common-Components |
| [Platform](https://github.com/insper-riscv/Platform) | A base comum de um projeto: o SoC, o interconector, o boot, os pacotes de placa e o topo de simulação modular | Common-Components, Core, Memory, Peripherals |
| [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V) | O topo: liga os cinco módulos acima nas plataformas de simulação e de placa e guarda o projeto do Quartus, o runtime, o mapa de memória e a integração contínua conjunta | Os cinco anteriores |

### 1.2. Ferramentas, testes e certificação

| Repositório | Responsabilidade | Depende de |
| :--- | :--- | :--- |
| [Infra](https://github.com/insper-riscv/Infra) | As imagens Docker de CI e de desenvolvimento (GHDL, Yosys, GCC RISC-V com picolibc, Spike, Sail, Rust, GTKWave e `uv`) e os guias da workstation e dos runners | Nada |
| [Tools](https://github.com/insper-riscv/Tools) | `riscv-tools`: compila, simula, executa na placa, certifica e verifica os repositórios contra os guias da organização | Infra, ao executar |
| [Tests](https://github.com/insper-riscv/Tests) | Os programas de teste (`asm/`, `c/`), os goldens e os fluxos que os executam em simulação e na placa | Insper-RISC-V, Tools |
| [Certification](https://github.com/insper-riscv/Certification) | A suíte oficial [riscv-arch-test](https://github.com/riscv/riscv-arch-test) (ACT4) contra o núcleo, em simulação | Insper-RISC-V, Tools |

### 1.3. Aplicações

| Repositório | Responsabilidade | Depende de |
| :--- | :--- | :--- |
| [PlatformApp](https://github.com/insper-riscv/PlatformApp) | Aplicativo Flutter para Linux que cria e edita projetos; quem gera e confere os arquivos é o `riscv-tools` | Tools, na imagem `dev_tools` |
| [DOOM](https://github.com/insper-riscv/DOOM) | Porta do DOOM para o processador, com vídeo VGA e teclado PS/2 na DE0-CV | Insper-RISC-V |
| [FreeRTOS](https://github.com/insper-riscv/FreeRTOS) | Porte do FreeRTOS para o SoC, com um programa de duas tarefas e um temporizador de software | Insper-RISC-V |
| [VSCode](https://github.com/insper-riscv/VSCode) | Extensão do VS Code e guia de instalação para programar em C e Rust no processador sobre a FPGA | Insper-RISC-V |

### 1.4. Como se ligam

```
Common-Components ◄─ Core ◄─ Memory
Common-Components ◄─ Peripherals
Common-Components, Core, Memory, Peripherals ◄─ Platform ◄─ Insper-RISC-V ◄─ Tests, Certification, DOOM, FreeRTOS, VSCode
Infra (imagens de CI) ◄─ Tools (riscv-tools) ◄─ a integração contínua de todos os repositórios
```

## 2. Os grupos

Cada grupo continuou o trabalho do anterior; o mais recente está primeiro.

| Período | Grupo | O que fez | Onde está |
| :--- | :--- | :--- | :--- |
| 2026.2 | [Artur Alvares Cruz](https://github.com/arturacruz), [Breno Schneider Salles de Oliveira](https://github.com/brnoschsaloli), [Lucas Hix](https://github.com/Peng1104) | A divisão do projeto em repositórios com uma responsabilidade cada, o Tools, a infraestrutura de testes e de CI, a simulação do topo da placa e a certificação | os repositórios desta página |
| 2026.1 | [Henrique Rocha Bomfim](https://github.com/HenriqueRBomfim), [Pedro Carvalho Ribeiro Neto](https://github.com/Ribs2004), [Luiz Felipe Borelli Durand](https://github.com/LuizDurand), [Luka Siqueira Ferreira de Figueiredo](https://github.com/lukafig) | O pipeline de 5 estágios com a extensão M, os testes e os KPIs | [Core](https://github.com/insper-riscv/Core) e [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V) |
| 2025.2 | [Ilana Chaia Finger](https://github.com/ilacftemp), [Leonardo Merlin Paloschi](https://github.com/leonardopaloschi), [Lucas Fernando De Souza Lima](https://github.com/lucasouzamil), [Pedro Pereira Cecilio Ventura](https://github.com/pedropcventura) | o L2IP (um RV32I), a infraestrutura de desenvolvimento e a de testes, de onde saíram o Infra, o Tools e o Tests | [Infra](https://github.com/insper-riscv/Infra), [Tools](https://github.com/insper-riscv/Tools) e [Tests](https://github.com/insper-riscv/Tests) em sua forma atual |
| 2025.1 | [Pedro Paulo Moreno Camargo](https://github.com/PedroPauloMorenoCamargo), [Pedro Balbo Portella](https://github.com/Vacbo), [Pedro Cliquet do Amaral](https://github.com/pcliquet) e [Caio Bertolani Travain](https://github.com/caiotravain) | o SoC e os periféricos | `old-riscv-SoC` e `old-FOSS-peripherals` (seção 4) |
| 2024.2 | [Eduardo Schneider Monteiro de Barros](https://github.com/Eduardosmb), [Rodrigo Anciães Patelli](https://github.com/RodrigoAnciaes), Victor Luis Gama de Assis e [Arthur Martins de Souza Barreto](https://github.com/Arthur-Barreto) | o estudo "Exploring RISC-V CPU for Aerospace Applications": controle de um motor BLDC (algoritmos Six-Step e FOC) sobre o RISC-V de código aberto NEORV32, para levantar os requisitos de hardware de um CPU aeroespacial | [relatório final](https://pfe.insper.edu.br/arquivos/cti_renato_archer/projeto230/alineaqa/RELATRIO_FINAL.pdf) |
| 2024.1 | [Luciano Felix](https://github.com/FelixLuciano), [Tiago Vitorino Seixas](https://github.com/TiagoSeixas2103), [Giancarlo Vanoni Ruggiero](https://github.com/gianvr) | o primeiro core e a documentação | `old-core` e `old-docs` (seção 4) |

## 3. Onde está cada coisa

| Quero | Leia |
| :--- | :--- |
| Entender o pipeline | [`docs/pt-br/pipeline/ARCHITECTURE.md` do Core](https://github.com/insper-riscv/Core/blob/main/docs/pt-br/pipeline/ARCHITECTURE.md) |
| Acrescentar uma extensão da ISA, a interface de barramento e de memória | [`docs/pt-br/contracts/` do Core](https://github.com/insper-riscv/Core/tree/main/docs/pt-br/contracts) |
| Ver as plataformas, o mapa de memória, o boot e como um programa roda na placa | [`docs/` do Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V/tree/main/docs) |
| Escrever um teste e rodá-lo | [`docs/` do Tools](https://github.com/insper-riscv/Tools/tree/main/docs) e o [README do Tests](https://github.com/insper-riscv/Tests) |
| Montar uma workstation e o runner do CI | [Infra](https://github.com/insper-riscv/Infra) |
| Contribuir, com as regras por linguagem (Python, VHDL, C, C++, Rust, Bash, Dockerfile, Markdown, Dart e Flutter) | [guias de contribuição](https://github.com/insper-riscv/.github/tree/main/contributing) |

## 4. Repositórios anteriores

`old-core`, `old-docs`, `old-FOSS-peripherals`, `old-riscv-SoC` e `development-infrastructure` estão arquivados. Eles são anteriores à estrutura acima e não fazem parte dela.

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../LICENSE).
