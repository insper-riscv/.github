# Contribution Guide: VHDL

🌐 [Português](../pt-br/vhdl.md) · [English](../en/vhdl.md)

This guide defines the mandatory rules for all VHDL code in the repositories of the organization. The style is checked by VSG with the configuration of the `vhdl_style` module of the Tools repository.

## 1. Language Standard and Synthesis

All hardware code is written and validated under the **IEEE 1076-2008 (VHDL-2008)** standard, compiled in GHDL with `--std=08` and synthesized in Quartus Prime.

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Language standard | VHDL-2008 (`--std=08`) in all `.vhd` files | IEEE 1076-2008 |
| Allowed IEEE packages | Only `ieee.std_logic_1164.all` and `ieee.numeric_std.all` | Project |
| Forbidden packages | `std_logic_arith`, `std_logic_unsigned` and `std_logic_signed` | Project |
| Instantiation | Direct entity instantiation (`inst_name : entity work.entity_name`), without a `component` declaration; the exception is the list of vendor primitives in the `vendor_primitives.yaml` of Tools | Project |
| Port mapping | Always by name (`i_port => signal`), with intermediate signals for expressions and dynamic slices, because GHDL requires globally static expressions in formals and actuals | Project |
| Latches | Every signal assigned in a combinational process or conditional assignment gets an explicit default value in all branches (`else` or `when others =>`) | Project |
| Configuration asserts | Every generic range has an `assert ... severity failure` at the top of the entity, with the message carrying the generic name and the cause | Project |

The reference standard is [IEEE Std 1076-2008](https://standards.ieee.org/ieee/1076/3666/).

## 2. Naming

Identifiers in **English** and comments in **Portuguese**.

| Element | Convention | Examples | Origin |
| :--- | :--- | :--- | :--- |
| `.vhd` file | `snake_case.vhd`, equal to the name of the entity or package | `stage_ex.vhd`, `alu_consts.vhd` | Project |
| Entities, architectures and packages | `snake_case` | `stage_ex`, `control_unit`, `rtl` | Project |
| Input ports (`in`) | `i_` prefix and `snake_case` | `i_clk`, `i_rst`, `i_rs1_val` | VSG (`port_600`, whose default is `i_`, enabled in the project) |
| Output ports (`out`) | `o_` prefix and `snake_case` | `o_alu_out`, `o_stall` | VSG (`port_601`, whose default is `o_`, enabled in the project) |
| Generics | Descriptive `snake_case` | `data_width`, `addr_width` | Project |
| Constants | `UPPER_SNAKE_CASE` | `WORD_WIDTH`, `ALU_ADD`, `REG_ZERO` | Project, checked by VSG (`constant_004`) |
| Types (`type`) | `snake_case` with the `_t` suffix | `word_array_t`, `state_t` | VSG (`type_600`, whose default is `_t`, enabled in the project) |
| Subtypes (`subtype`) | `snake_case` with the `_st` suffix | `word_st`, `alu_op_st` | VSG (`subtype_600`, whose default is `_st`, enabled in the project) |
| Signals and variables | `snake_case`, prefixed by the stage when applicable | `ex_alu_result`, `id_imm` | Project |
| Instance labels | `inst_` prefix | `inst_alu`, `inst_reg_file` | VSG (`instantiation_601`, whose default is `inst_`, enabled in the project) |
| `generate` labels | `gen_` prefix | `gen_has_m`, `gen_lanes` | VSG (`generate_017`, whose default is `gen_`, enabled in the project) |
| Process labels | `proc_` prefix, repeated in `end process` | `proc_regs`, `proc_next_state` | VSG (`process_036`, whose default is `proc_`, enabled in the project) |

## 3. Header and Docstrings

Every `.vhd` file starts with a header in Portuguese describing the architectural responsibility of the entity or package, before the `library` and `use` clauses. No line exceeds 120 characters, no file 2000 lines and no process 500 lines.

```vhdl
-- ============================================================================
-- <Título curto do pacote ou entidade>
-- ============================================================================
-- <Descrição em português da função do módulo, das interfaces principais,
--  dos invariantes de ciclo e latência e dos parâmetros.>
-- ============================================================================
```

Each declaration of `generic`, `port`, `constant`, `subtype`, `type`, `signal`, `alias` and `variable` has its own comment in Portuguese on the line immediately above. A comment at the end of the line does not replace the one on the line above.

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

## 4. Design for Reuse

| # | Rule | Review criterion | Origin |
| :--- | :--- | :--- | :--- |
| 1 | Single-purpose blocks, with control, datapath and protocol interface in distinct entities | An entity with more than one function is split; a structural top only connects instances | Reuse Methodology Manual |
| 2 | Parameterization by `generic` and package constants | No magic literal in the logic; codes, addresses and selectors live in constant packages, one package per domain | Reuse Methodology Manual |
| 3 | Interchangeable interfaces | Swapping the architecture of a block changes neither its ports nor the behavior seen from outside | Reuse Methodology Manual |
| 4 | Lean ports | No signal or generic "for future use" | Reuse Methodology Manual |
| 5 | Dependence only on the ports | The upper level knows the entity declaration and never the details of the architecture | Reuse Methodology Manual |
| 6 | Composition with verified leaf blocks | Do not reimplement with redundant processes what a basic block or an already computed signal provides | Reuse Methodology Manual |

## 5. VSG Rules

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Configuration | The `vsg.yaml` of `contributing/referencias/vhdl/` is the single configuration, and the Tools `vhdl_style` module reads it; every disabled or altered rule has its justification in a comment above it | Project |
| Local rules | One rule per file, with the identifier `<group>_900` and the message in Portuguese | Project |
| Verification | `riscv-tools check-vhdl-style` | Project |

## 6. Configuration Files

The reference files are in the `contributing/referencias/vhdl/` folder of the `insper-riscv/.github` repository.

| File | What it is for | How to use |
| :--- | :--- | :--- |
| `vsg.yaml` | The single VSG configuration for all VHDL code of the organization | `vsg -c vsg.yaml` |
| `vsg-board.yaml` | Layer on top of `vsg.yaml` for the board tops, which turns the name rules off | `vsg -c vsg.yaml vsg-board.yaml` |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
