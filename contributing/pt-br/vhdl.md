# Guia de Contribuição: VHDL

🌐 [Português](../pt-br/vhdl.md) · [English](../en/vhdl.md)

Este guia define as regras obrigatórias para todo código VHDL dos repositórios da organização. O estilo é conferido pelo VSG com a configuração do módulo `vhdl_style` do repositório Tools.

## 1. Norma da Linguagem e Síntese

Todo código de hardware é escrito e validado sob a norma **IEEE 1076-2008 (VHDL-2008)**, compilado no GHDL com `--std=08` e sintetizado no Quartus Prime.

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Norma da linguagem | VHDL-2008 (`--std=08`) em todos os arquivos `.vhd` | IEEE 1076-2008 |
| Pacotes IEEE permitidos | Apenas `ieee.std_logic_1164.all` e `ieee.numeric_std.all` | Projeto |
| Pacotes proibidos | `std_logic_arith`, `std_logic_unsigned` e `std_logic_signed` | Projeto |
| Instanciação | Instanciação direta de entidade (`inst_nome : entity work.nome_da_entidade`), sem declaração `component`; a exceção é a lista de primitivas de fabricante do `vendor_primitives.yaml` do Tools | Projeto |
| Mapeamento de portas | Sempre por nome (`i_porta => sinal`), com sinais intermediários para expressões e fatias dinâmicas, porque o GHDL exige expressões globalmente estáticas nos formais e atuais | Projeto |
| Latches | Todo sinal atribuído em processo combinacional ou atribuição condicional recebe valor padrão explícito em todos os ramos (`else` ou `when others =>`) | Projeto |
| Asserts de configuração | Toda faixa de generic tem um `assert ... severity failure` no topo da entidade, com a mensagem trazendo o nome do generic e a causa | Projeto |

A norma de referência é a [IEEE Std 1076-2008](https://standards.ieee.org/ieee/1076/3666/).

## 2. Nomenclatura

Identificadores em **inglês** e comentários em **português**.

| Elemento | Convenção | Exemplos | Origem |
| :--- | :--- | :--- | :--- |
| Arquivo `.vhd` | `snake_case.vhd`, igual ao nome da entidade ou do pacote | `stage_ex.vhd`, `alu_consts.vhd` | Projeto |
| Entidades, arquiteturas e pacotes | `snake_case` | `stage_ex`, `control_unit`, `rtl` | Projeto |
| Portas de entrada (`in`) | Prefixo `i_` e `snake_case` | `i_clk`, `i_rst`, `i_rs1_val` | VSG (`port_600`, cujo padrão é `i_`, ativada no projeto) |
| Portas de saída (`out`) | Prefixo `o_` e `snake_case` | `o_alu_out`, `o_stall` | VSG (`port_601`, cujo padrão é `o_`, ativada no projeto) |
| Generics | `snake_case` descritivo | `data_width`, `addr_width` | Projeto |
| Constantes | `UPPER_SNAKE_CASE` | `WORD_WIDTH`, `ALU_ADD`, `REG_ZERO` | Projeto, conferido pelo VSG (`constant_004`) |
| Tipos (`type`) | `snake_case` com sufixo `_t` | `word_array_t`, `state_t` | VSG (`type_600`, cujo padrão é `_t`, ativada no projeto) |
| Subtipos (`subtype`) | `snake_case` com sufixo `_st` | `word_st`, `alu_op_st` | VSG (`subtype_600`, cujo padrão é `_st`, ativada no projeto) |
| Sinais e variáveis | `snake_case`, prefixado pelo estágio quando couber | `ex_alu_result`, `id_imm` | Projeto |
| Rótulos de instância | Prefixo `inst_` | `inst_alu`, `inst_reg_file` | VSG (`instantiation_601`, cujo padrão é `inst_`, ativada no projeto) |
| Rótulos de `generate` | Prefixo `gen_` | `gen_has_m`, `gen_lanes` | VSG (`generate_017`, cujo padrão é `gen_`, ativada no projeto) |
| Rótulos de processo | Prefixo `proc_`, repetido em `end process` | `proc_regs`, `proc_next_state` | VSG (`process_036`, cujo padrão é `proc_`, ativada no projeto) |

## 3. Cabeçalho e Docstrings

Todo arquivo `.vhd` começa com um cabeçalho em português descrevendo a responsabilidade arquitetural da entidade ou do pacote, antes das cláusulas `library` e `use`. Nenhuma linha passa de 120 caracteres, nenhum arquivo de 2000 linhas e nenhum processo de 500 linhas.

```vhdl
-- ============================================================================
-- <Título curto do pacote ou entidade>
-- ============================================================================
-- <Descrição em português da função do módulo, das interfaces principais,
--  dos invariantes de ciclo e latência e dos parâmetros.>
-- ============================================================================
```

Cada declaração de `generic`, `port`, `constant`, `subtype`, `type`, `signal`, `alias` e `variable` tem o seu próprio comentário em português na linha imediatamente acima. Um comentário ao final da linha não substitui o da linha acima.

```vhdl
entity mux_2x1 is
    generic(
        -- Largura em bits dos barramentos de entrada e saída
        data_width : natural := 32
    );
    port(
        -- Entrada selecionada quando i_sel vale '0'
        i_d0  : in  std_logic_vector(data_width - 1 downto 0);
        -- Entrada selecionada quando i_sel vale '1'
        i_d1  : in  std_logic_vector(data_width - 1 downto 0);
        -- Bit seletor entre i_d0 ('0') e i_d1 ('1')
        i_sel : in  std_logic;
        -- Saída multiplexada resultante
        o_out : out std_logic_vector(data_width - 1 downto 0)
    );
end entity mux_2x1;
```

## 4. Projeto para Reuso

| # | Regra | Critério de revisão | Origem |
| :--- | :--- | :--- | :--- |
| 1 | Blocos de propósito único, com controle, caminho de dados e interface de protocolo em entidades distintas | Uma entidade com mais de uma função é dividida; um topo estrutural só conecta instâncias | Reuse Methodology Manual |
| 2 | Parametrização por `generic` e constantes de pacote | Nenhum literal mágico na lógica; códigos, endereços e seletores moram em pacotes de constantes, um pacote por domínio | Reuse Methodology Manual |
| 3 | Interfaces intercambiáveis | Trocar a arquitetura de um bloco não muda suas portas nem o comportamento visto de fora | Reuse Methodology Manual |
| 4 | Portas enxutas | Nenhum sinal ou generic "para uso futuro" | Reuse Methodology Manual |
| 5 | Dependência apenas das portas | O nível superior conhece a declaração da entidade e nunca detalhes da arquitetura | Reuse Methodology Manual |
| 6 | Composição com blocos-folha verificados | Não reimplementar com processos redundantes o que um bloco básico ou um sinal já calculado fornece | Reuse Methodology Manual |

## 5. Regras do VSG

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Configuração | O `vsg.yaml` de `contributing/referencias/vhdl/` é a configuração única, e o módulo `vhdl_style` do Tools o lê; toda regra desativada ou alterada tem a justificativa em comentário acima dela | Projeto |
| Regras locais | Uma regra por arquivo, com o identificador `<grupo>_900` e a mensagem em português | Projeto |
| Verificação | `riscv-tools check-vhdl-style` | Projeto |

## 6. Arquivos de Configuração

Os arquivos de referência estão na pasta `contributing/referencias/vhdl/` do repositório `insper-riscv/.github`.

| Arquivo | Para que serve | Como usar |
| :--- | :--- | :--- |
| `vsg.yaml` | Configuração única do VSG para todo código VHDL da organização | `vsg -c vsg.yaml` |
| `vsg-board.yaml` | Camada por cima do `vsg.yaml` para os topos de placa, que desliga as regras de nome | `vsg -c vsg.yaml vsg-board.yaml` |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
