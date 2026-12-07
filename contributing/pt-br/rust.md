# Guia de Contribuição: Rust

🌐 [Português](../pt-br/rust.md) · [English](../en/rust.md)

Este guia define as regras obrigatórias para todo código Rust dos repositórios da organização. O estilo é o padrão da comunidade Rust, sem ajustes, e a coluna **Origem** diz de qual fonte cada regra vem.

## 1. Origem das Regras

| Fonte | O que define aqui | Referência |
| :--- | :--- | :--- |
| Rust Style Guide | Formatação do código, que o `rustfmt` implementa como estilo padrão | [doc.rust-lang.org/nightly/style-guide](https://doc.rust-lang.org/nightly/style-guide/) |
| Rust API Guidelines (RFC 430) | Nomenclatura e estrutura da documentação | [rust-lang.github.io/api-guidelines](https://rust-lang.github.io/api-guidelines/naming.html) |
| Clippy | Análise estática, com os grupos de lints que vêm ligados por padrão | [doc.rust-lang.org/clippy](https://doc.rust-lang.org/clippy/) |
| RustSec e cargo-deny | Vulnerabilidades, licenças e origem das dependências | [rustsec.org](https://rustsec.org/) e [embarkstudios.github.io/cargo-deny](https://embarkstudios.github.io/cargo-deny/) |
| Projeto | Regras da organização que as fontes acima não definem | Este guia |

## 2. Formatação

O estilo é o padrão do `rustfmt`, sem `rustfmt.toml` que o altere.

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Indentação | 4 espaços por nível; tabulações proibidas | Rust Style Guide |
| Largura de linha | Máximo de 100 caracteres | Rust Style Guide |
| Vírgula final | Em toda lista separada por vírgulas que continua na linha seguinte | Rust Style Guide |
| Formatador | `cargo fmt` sem opções; nenhuma divergência do padrão | Rust Style Guide |

## 3. Nomenclatura

Identificadores em inglês e comentários em português.

| Elemento | Convenção | Origem |
| :--- | :--- | :--- |
| Módulos, funções, métodos e variáveis locais | `snake_case` | Rust API Guidelines |
| Tipos, traits e variantes de `enum` | `UpperCamelCase` | Rust API Guidelines |
| Constantes e `static` | `SCREAMING_SNAKE_CASE` | Rust API Guidelines |
| Tempos de vida | Letras minúsculas curtas (`'a`, `'src`) | Rust API Guidelines |
| Idioma | Identificadores em inglês | Projeto |

## 4. Documentação

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Comentário de documentação | `///` em todo item público; `//!` só para a documentação de módulo ou de crate | Rust Style Guide |
| Seções | `# Errors` para as condições de erro, `# Panics` para os pânicos e `# Safety` em toda função `unsafe`, com os invariantes que o chamador mantém | Rust API Guidelines |
| Exemplos | Usam `?`, nunca `unwrap` | Rust API Guidelines |
| Idioma | Comentários e documentação em português | Projeto |

## 5. Segurança e Ferramentas

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Edição | `edition = "2024"` no `Cargo.toml`, com `rust-version` declarada | Projeto |
| Compilador | Canal `stable` em `rust-toolchain.toml` (`channel = "stable"`), o mesmo das imagens da organização; a versão não é fixada | Projeto |
| Avisos | `cargo clippy` com `-D warnings`; nenhum aviso é aceito | Clippy e Projeto |
| `unsafe` | Proibido por padrão (`#![forbid(unsafe_code)]`); onde for inevitável, fica num módulo próprio, cada bloco com um comentário `// SAFETY:` que explique o invariante | Projeto |
| `unwrap` e `expect` | Fora de testes, a falha é tratada com `Result` e `?`; `expect` só onde a condição é um invariante do programa, com a mensagem dizendo qual | Projeto |
| Dependências | `Cargo.lock` versionado em binários; `cargo audit` e `cargo deny check` sem falhas | RustSec, cargo-deny e Projeto |
| Testes | `cargo test`; todo comportamento novo acompanha um teste | Projeto |
| Supressões | `#[allow(...)]` é proibido; a causa raiz é corrigida | Projeto |

## 6. Verificação

```bash
cargo fmt --check                          # Formatação
cargo clippy --all-targets -- -D warnings  # Análise estática
cargo test                                 # Testes
cargo audit                                # Vulnerabilidades nas dependências
cargo deny check                           # Licenças e dependências proibidas
```

## 7. Arquivos de Configuração

Os arquivos de referência estão na pasta `contributing/referencias/rust/` do repositório `insper-riscv/.github`.

| Arquivo | Ferramenta | Conteúdo |
| :--- | :--- | :--- |
| `rustfmt.toml` | rustfmt | Só a edição 2024, porque o estilo é o padrão |
| `clippy.toml` | Clippy | Os limites padrão; o nível dos avisos vem de `-D warnings` |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
