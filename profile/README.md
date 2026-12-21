# Insper RISC-V

🌐 [Português](https://github.com/insper-riscv/.github/blob/main/profile/README.md) · [English](https://github.com/insper-riscv/.github/blob/main/profile/README.en.md)

O Insper RISC-V é um SoC RISC-V de 32 bits em VHDL, **modular** e de código aberto, que serve de base para outras CPUs e SoCs. O núcleo é um pipeline em ordem de cinco estágios. O núcleo, as memórias e os periféricos são módulos independentes, cada um no seu repositório, e a [Platform](https://github.com/insper-riscv/Platform) os combina num SoC. Em volta dos módulos ficam as ferramentas, os testes, a certificação e os benchmarks que verificam e medem tudo isso.

O mesmo código VHDL serve para três destinos.

| Destino | O que existe hoje |
| :--- | :--- |
| FPGA | Intel Cyclone V, Cyclone IV E, MAX 10 e Cyclone 10 LP, nas placas Terasic DE0-CV, DE0-Nano, DE0-Nano-SoC, DE2-115, DE10-Lite e DE10-Nano e na Arduino MKR Vidor 4000 |
| ASIC | Projeto sem biblioteca de processo, com ROM de máscara e SRAM como caixas-pretas e conferência estrutural da netlist. A síntese para um processo, o layout e a fabricação ficam com quem usa |
| Simulação | GHDL e cocotb, sem placa |

Para montar a sua, siga a [seção 1](#1-crie-a-sua-própria-cpu-ou-soc). O código do projeto é distribuído sob a Apache 2.0, que permite usar, modificar e vender, inclusive em produto fechado, com as condições da [seção 2](#2-licença-o-que-você-pode-e-o-que-precisa-fazer). Os componentes de terceiros têm licença própria.

**Projeto Capstone** dos cursos de Engenharia de Computação e Ciência da Computação do [Insper](https://www.insper.edu.br), liderado pelo
professor **Rafael Corsi Ferrão** ([@rafaelcorsi](https://github.com/rafaelcorsi),
[rafael.corsi@insper.edu.br](mailto:rafael.corsi@insper.edu.br)), desenvolvido por grupos de alunos a cada semestre. O projeto é financiado pelo
[CTI Renato Archer](https://www.gov.br/cti/pt-br) (Centro de Tecnologia da Informação Renato Archer), instituição de pesquisa do
Ministério da Ciência, Tecnologia e Inovação em Campinas, que é o cliente do Capstone: em parceria com o Insper, o objetivo é
desenvolver um processador nacional e reduzir a dependência do Brasil de tecnologia de semicondutores estrangeira.

Cada repositório cuida de uma coisa. **Comece pelo [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V)**: é o repositório central, com os exemplos das placas, o DOOM, o FreeRTOS, a calibração e os testes de integração sobre o SoC da Platform, que ele fixa como submódulo.

```bash
git clone --recurse-submodules https://github.com/insper-riscv/Insper-RISC-V.git
cd Insper-RISC-V
make all        # paths, verificação de integração, testes e provas formais
```

## 1. Crie a sua própria CPU ou SoC

Um projeto seu parte da base [Platform](https://github.com/insper-riscv/Platform) e dos módulos Common-Components, Core, Memory e
Peripherals. As escolhas ficam num arquivo `platform.yaml`, do qual o [`riscv-tools`](https://github.com/insper-riscv/Tools) gera
o mapa de memória e, num projeto de placa, o topo em VHDL e o projeto do Quartus.

### 1.1. O que você escolhe

| Escolha | Opções |
| :--- | :--- |
| Alvo | Placa de FPGA, simulação (GHDL e cocotb) ou ASIC sem biblioteca de processo, com conferência estrutural da netlist |
| Núcleo | Base RV32I (32 registradores) ou RV32E (16 registradores) e as extensões, descritas no [Core](https://github.com/insper-riscv/Core) |
| Memórias e caches | Tipo, endereço e tamanho de cada memória e o tamanho das caches |
| Periféricos | Os que o alvo e a placa oferecem, entre os do [Peripherals](https://github.com/insper-riscv/Peripherals) |
| Placa | DE0-CV, DE0-Nano, DE0-Nano-SoC, DE2-115, DE10-Lite, DE10-Nano ou Arduino MKR Vidor 4000 |

### 1.2. Pelo terminal

1. Com o Docker instalado, crie o projeto na pasta atual.

```bash
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/w/.home -v "$PWD":/w -w /w \
  ghcr.io/insper-riscv/dev_tools:latest \
  riscv-tools new-project --new "Meu Projeto" --board de0-cv --peripherals clint,plic,leds
```

2. Com o Quartus instalado no computador (o padrão é a versão 25.1std em `/opt/altera_lite`), confira o ambiente e compile. O
   `rt`, criado junto com o projeto, roda o `riscv-tools` dentro da imagem.

```bash
cd meu-projeto
./rt project doctor
./rt project build
./rt project help
```

3. O último comando explica como escrever um programa, compilá-lo e gravá-lo na placa. Para mudar o hardware, edite
   `hardware/src/<família>/<nome>/platform.yaml`.

Sem placa, use `--target simulation` ou `--target asic` no lugar de `--board` e `--peripherals`. Nesses alvos não há
placa para compilar, e os passos seguintes, impressos ao fim da criação, rodam o `riscv-tools` na mesma imagem.

### 1.3. Pelo aplicativo

O [PlatformApp](https://github.com/insper-riscv/PlatformApp), para Linux com Docker, cria e edita o mesmo projeto por uma
interface gráfica.

### 1.4. Além das opções prontas

| Quero | Leia |
| :--- | :--- |
| Acrescentar uma extensão ou uma instrução própria | [Contratos do Core](https://github.com/insper-riscv/Core/tree/main/docs/pt-br/contracts) |
| Levar o projeto para uma placa nova | [Como adicionar uma placa](https://github.com/insper-riscv/Insper-RISC-V/blob/main/docs/pt-br/guide/adicionar-placa.md) |
| Programar em C, C++ ou Rust | [SDK da Platform](https://github.com/insper-riscv/Platform/tree/main/sdk) |

## 2. Licença: o que você pode e o que precisa fazer

O código dos repositórios é distribuído sob a [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0), salvo
as exceções da seção 2.3. Esta seção é um resumo, e o texto que vale é o do `LICENSE` de cada repositório.

### 2.1. O que você pode

| Permissão | Alcance |
| :--- | :--- |
| Usar e modificar | Para qualquer fim, inclusive comercial, sem pagar royalties |
| Distribuir e vender | O original ou o seu derivado, em código-fonte, bitstream, netlist, chip ou programa compilado |
| Fechar o derivado | As suas modificações podem ter outros termos, e a licença não obriga a publicar o código delas |
| Patentes | Cada contribuidor licencia as patentes dele que a contribuição, sozinha ou combinada com o trabalho, necessariamente infringe |

A licença de patente termina para quem mover um processo alegando que o trabalho licenciado infringe uma patente.

### 2.2. O que você precisa fazer ao distribuir

1. Entregar uma cópia da licença Apache 2.0 a quem receber.
2. Marcar de forma visível cada arquivo que você modificou.
3. Manter, no código-fonte do seu derivado, os avisos de copyright, patente, marca e atribuição do original.
4. Reproduzir o conteúdo do arquivo `NOTICE`, quando a parte usada tiver um.
5. Cumprir a licença de cada componente de terceiros que for junto (seção 2.3).

O código é entregue **sem garantia** e os contribuidores não respondem por danos, nos termos das seções 7 e 8 da licença.

### 2.3. O que não é Apache 2.0

| Componente | Onde entra | Licença e efeito |
| :--- | :--- | :--- |
| Dados da placa Arduino MKR Vidor 4000 | [Platform](https://github.com/insper-riscv/Platform/blob/main/boards/mkr-vidor-4000/README.md) | GPL versão 3, que vale para esses dados em um projeto gerado para a placa |
| UART `uart2bus` do OpenCores | [Peripherals](https://github.com/insper-riscv/Peripherals/tree/main/src/UART/serial/vendor/opencores_uart2bus), na UART em pinos | BSD de 2 cláusulas, que pede o aviso dela também junto do que é distribuído em forma binária |
| Motor do DOOM (`doomgeneric`) e os patches sobre ele | [DOOM](https://github.com/insper-riscv/DOOM) | GPL versão 2 ou posterior, que alcança o jogo compilado; o FatFs, baixado na compilação, e as WADs têm licença própria |
| Kernel do FreeRTOS | [FreeRTOS](https://github.com/insper-riscv/FreeRTOS) | MIT |
| Schemas IP-XACT da Accellera | [Tools](https://github.com/insper-riscv/Tools) | Apache 2.0 com um `NOTICE` próprio |
| Imagens e cartão de referência de instruções em `docs/` | [Core](https://github.com/insper-riscv/Core/tree/main/docs/instructions) | Material de referência que pode ter outros titulares; confira a origem antes de redistribuir |
| Quartus, IP e primitivas da Intel (Altera) | Síntese para FPGA e arquivos gerados pelo Quartus | Licença da Intel, que em regra limita o uso a dispositivos Intel |
| GCC, picolibc e as demais ferramentas das imagens | [Infra](https://github.com/insper-riscv/Infra) e os programas que você compila | Cada uma com a sua licença; confira as das bibliotecas ligadas ao seu programa |

Esta tabela não substitui a sua conferência. Antes de distribuir, verifique a licença de tudo o que vai no seu produto.

### 2.4. Nomes e marcas

A licença não dá direito de usar nomes ou marcas do Insper, do CTI Renato Archer ou dos autores, além de citar a origem do
trabalho. **RISC-V é marca registrada da RISC-V International**, e a Apache 2.0 não a licencia. O uso do nome ou do logotipo em
um produto final comercial segue as [regras de marca](https://riscv.org/about/risc-v-branding-guidelines/), que o permitem só
a organizações membros. Projetos acadêmicos e de pesquisa sem fim comercial podem usar os dois, seguindo as mesmas regras.
Os resultados de testes deste projeto não certificam o seu derivado.

O CTI Renato Archer é uma unidade do Ministério da Ciência, Tecnologia e Inovação, por meio do qual o Brasil é membro Premier
da RISC-V International desde 2024. Essa filiação não se estende a quem usa este projeto.

## 3. Os repositórios

### 3.1. Hardware

| Repositório | Responsabilidade | Depende de |
| :--- | :--- | :--- |
| [Common-Components](https://github.com/insper-riscv/Common-Components) | Blocos VHDL reutilizáveis (somador, contador, registradores, decodificador, sincronizador e buffer de três estados) e os pacotes de configuração e de funções | Nada |
| [Core](https://github.com/insper-riscv/Core) | O processador RV32 em VHDL-2008, com um pipeline de cinco estágios e extensões configuráveis, organizado por extensão da ISA | Common-Components |
| [Memory](https://github.com/insper-riscv/Memory) | Memórias de instruções e de dados, memória de boot, controlador de SDRAM, caches e pontes AXI4 | Common-Components |
| [Peripherals](https://github.com/insper-riscv/Peripherals) | Periféricos mapeados em memória para tempo, interrupções, entrada e saída, comunicação, armazenamento, vídeo, áudio, sensores e depuração | Common-Components |
| [Platform](https://github.com/insper-riscv/Platform) | A base de um projeto, com o SoC, o interconector, o boot, os pacotes de placa, as plataformas de teste, o topo de simulação, o runtime e o SDK em C, C++ e Rust | Common-Components, Core, Memory, Peripherals |
| [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V) | O repositório central, com os exemplos das placas, o DOOM, o FreeRTOS, a calibração, os testes de integração e as provas formais do interconector externo | Platform |

### 3.2. Ferramentas, testes e certificação

| Repositório | Responsabilidade | Depende de |
| :--- | :--- | :--- |
| [Infra](https://github.com/insper-riscv/Infra) | As imagens Docker de CI e de desenvolvimento (`ci-vhdl`, `ci-elf`, `ci-act4`, `dev_tools` e `ci-flutter`) e os guias da workstation e dos runners | Nada |
| [Tools](https://github.com/insper-riscv/Tools) | `riscv-tools`, que cria projetos, compila, simula, executa na placa, certifica e verifica os repositórios contra os guias da organização | Infra, ao executar |
| [Tests](https://github.com/insper-riscv/Tests) | Os programas de teste em C e assembly e os fluxos que os executam em simulação e na placa | Insper-RISC-V, FreeRTOS, Tools |
| [Certification](https://github.com/insper-riscv/Certification) | A suíte oficial [riscv-arch-test](https://github.com/riscv/riscv-arch-test) (ACT4) contra o núcleo, em simulação | Insper-RISC-V, Tools |
| [Benchmarks](https://github.com/insper-riscv/Benchmarks) | Medição de desempenho do núcleo em simulação de RTL, com o [Embench IoT](https://github.com/embench/embench-iot) em cada perfil | Platform, Tools |

### 3.3. Aplicações

| Repositório | Responsabilidade | Depende de |
| :--- | :--- | :--- |
| [PlatformApp](https://github.com/insper-riscv/PlatformApp) | Aplicativo Flutter para Linux que cria e edita projetos; quem gera e confere os arquivos é o `riscv-tools` | Tools, na imagem `dev_tools` |
| [DOOM](https://github.com/insper-riscv/DOOM) | Porta do DOOM para o processador, com vídeo VGA e teclado PS/2 na DE0-CV | Insper-RISC-V |
| [FreeRTOS](https://github.com/insper-riscv/FreeRTOS) | Porte do FreeRTOS para o SoC, com threads em C, C++ e Rust | Kernel do FreeRTOS, como submódulo |
| [VSCode](https://github.com/insper-riscv/VSCode) | Extensão do VS Code que compila, simula, depura e roda na FPGA programas em C, C++ e Rust | Platform, Tools |

### 3.4. Como se ligam

```text
Common-Components ◄─ Core, Memory, Peripherals
Common-Components, Core, Memory, Peripherals ◄─ Platform ◄─ Insper-RISC-V ◄─ Tests, Certification, DOOM
Platform ◄─ Benchmarks, VSCode
FreeRTOS ◄─ Tests
Infra (imagens de CI) ◄─ Tools (riscv-tools) ◄─ a integração contínua de todos os repositórios
```

## 4. Os grupos

Cada grupo continuou o trabalho do anterior; o mais recente está primeiro.

| Período | Grupo | O que fez | Onde está |
| :--- | :--- | :--- | :--- |
| 2026.2 | [Artur Alvares Cruz](https://github.com/arturacruz), [Breno Schneider Salles de Oliveira](https://github.com/brnoschsaloli), [Lucas Hix](https://github.com/Peng1104) | A divisão do projeto em repositórios com uma responsabilidade cada, o Tools, a infraestrutura de testes e de CI, a simulação do topo da placa e a certificação | os repositórios desta página |
| 2026.1 | [Henrique Rocha Bomfim](https://github.com/HenriqueRBomfim), [Pedro Carvalho Ribeiro Neto](https://github.com/Ribs2004), [Luiz Felipe Borelli Durand](https://github.com/LuizDurand), [Luka Siqueira Ferreira de Figueiredo](https://github.com/lukafig) | O pipeline de 5 estágios com a extensão M, os testes e os KPIs | [Core](https://github.com/insper-riscv/Core) e [Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V) |
| 2025.2 | [Ilana Chaia Finger](https://github.com/ilacftemp), [Leonardo Merlin Paloschi](https://github.com/leonardopaloschi), [Lucas Fernando De Souza Lima](https://github.com/lucasouzamil), [Pedro Pereira Cecilio Ventura](https://github.com/pedropcventura) | o L2IP (um RV32I), a infraestrutura de desenvolvimento e a de testes, de onde saíram o Infra, o Tools e o Tests | [Infra](https://github.com/insper-riscv/Infra), [Tools](https://github.com/insper-riscv/Tools) e [Tests](https://github.com/insper-riscv/Tests) em sua forma atual |
| 2025.1 | [Pedro Paulo Moreno Camargo](https://github.com/PedroPauloMorenoCamargo), [Pedro Balbo Portella](https://github.com/Vacbo), [Pedro Cliquet do Amaral](https://github.com/pcliquet) e [Caio Bertolani Travain](https://github.com/caiotravain) | o SoC e os periféricos | `old-riscv-SoC` e `old-FOSS-peripherals` |
| 2024.2 | [Eduardo Schneider Monteiro de Barros](https://github.com/Eduardosmb), [Rodrigo Anciães Patelli](https://github.com/RodrigoAnciaes), Victor Luis Gama de Assis e [Arthur Martins de Souza Barreto](https://github.com/Arthur-Barreto) | o estudo "Exploring RISC-V CPU for Aerospace Applications": controle de um motor BLDC (algoritmos Six-Step e FOC) sobre o RISC-V de código aberto NEORV32, para levantar os requisitos de hardware de um CPU aeroespacial | [relatório final](https://pfe.insper.edu.br/arquivos/cti_renato_archer/projeto230/alineaqa/RELATRIO_FINAL.pdf) |
| 2024.1 | [Luciano Felix](https://github.com/FelixLuciano), [Tiago Vitorino Seixas](https://github.com/TiagoSeixas2103), [Giancarlo Vanoni Ruggiero](https://github.com/gianvr) | o primeiro core e a documentação | `old-core` e `old-docs` |

## 5. Onde está cada coisa

| Quero | Leia |
| :--- | :--- |
| Entender o pipeline | [`docs/pt-br/pipeline/ARCHITECTURE.md` do Core](https://github.com/insper-riscv/Core/blob/main/docs/pt-br/pipeline/ARCHITECTURE.md) |
| Acrescentar uma extensão da ISA, a interface de barramento e de memória | [`docs/pt-br/contracts/` do Core](https://github.com/insper-riscv/Core/tree/main/docs/pt-br/contracts) |
| Ver as plataformas, o mapa de memória, o boot e como um programa roda na placa | [`docs/` do Insper-RISC-V](https://github.com/insper-riscv/Insper-RISC-V/tree/main/docs) |
| Escrever um teste e rodá-lo | [`docs/` do Tools](https://github.com/insper-riscv/Tools/tree/main/docs) e o [README do Tests](https://github.com/insper-riscv/Tests) |
| Saber para onde o projeto vai | [Roadmap](https://github.com/insper-riscv/Roadmap) |
| Montar uma workstation e o runner do CI | [Infra](https://github.com/insper-riscv/Infra) |
| Contribuir, com as regras por linguagem (Python, VHDL, C, C++, Rust, Bash, Dockerfile, Markdown, Dart e Flutter) | [guias de contribuição](https://github.com/insper-riscv/.github/tree/main/contributing) |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../LICENSE).
