# Contribution Guide: Rust

🌐 [Português](../pt-br/rust.md) · [English](../en/rust.md)

This guide defines the mandatory rules for all Rust code in the repositories of the organization. The style is the Rust community default, with no adjustments, and the **Origin** column says which source each rule comes from.

## 1. Origin of the Rules

| Source | What it defines here | Reference |
| :--- | :--- | :--- |
| Rust Style Guide | Code formatting, which `rustfmt` implements as the default style | [doc.rust-lang.org/nightly/style-guide](https://doc.rust-lang.org/nightly/style-guide/) |
| Rust API Guidelines (RFC 430) | Naming and the structure of the documentation | [rust-lang.github.io/api-guidelines](https://rust-lang.github.io/api-guidelines/naming.html) |
| Clippy | Static analysis, with the lint groups that are on by default | [doc.rust-lang.org/clippy](https://doc.rust-lang.org/clippy/) |
| RustSec and cargo-deny | Vulnerabilities, licenses and the origin of the dependencies | [rustsec.org](https://rustsec.org/) and [embarkstudios.github.io/cargo-deny](https://embarkstudios.github.io/cargo-deny/) |
| Project | Organization rules that the sources above do not define | This guide |

## 2. Formatting

The style is the `rustfmt` default, with no `rustfmt.toml` that changes it.

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Indentation | 4 spaces per level; tabs forbidden | Rust Style Guide |
| Line width | At most 100 characters | Rust Style Guide |
| Trailing comma | On every comma-separated list that continues on the next line | Rust Style Guide |
| Formatter | `cargo fmt` with no options; no deviation from the default | Rust Style Guide |

## 3. Naming

Identifiers in English and comments in Portuguese.

| Element | Convention | Origin |
| :--- | :--- | :--- |
| Modules, functions, methods and local variables | `snake_case` | Rust API Guidelines |
| Types, traits and `enum` variants | `UpperCamelCase` | Rust API Guidelines |
| Constants and `static` | `SCREAMING_SNAKE_CASE` | Rust API Guidelines |
| Lifetimes | Short lowercase letters (`'a`, `'src`) | Rust API Guidelines |
| Language | Identifiers in English | Project |

## 4. Documentation

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Documentation comment | `///` on every public item; `//!` only for module or crate documentation | Rust Style Guide |
| Sections | `# Errors` for the error conditions, `# Panics` for the panics and `# Safety` on every `unsafe` function, with the invariants the caller upholds | Rust API Guidelines |
| Examples | Use `?`, never `unwrap` | Rust API Guidelines |
| Language | Comments and documentation in Portuguese | Project |

## 5. Safety and Tooling

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Edition | `edition = "2024"` in `Cargo.toml`, with `rust-version` declared | Project |
| Compiler | `stable` channel in `rust-toolchain.toml` (`channel = "stable"`), the same as the organization images; the version is not pinned | Project |
| Warnings | `cargo clippy` with `-D warnings`; no warning is accepted | Clippy and Project |
| `unsafe` | Forbidden by default (`#![forbid(unsafe_code)]`); where unavoidable, it lives in its own module, each block with a `// SAFETY:` comment that explains the invariant | Project |
| `unwrap` and `expect` | Outside tests, failure is handled with `Result` and `?`; `expect` only where the condition is an invariant of the program, with the message saying which | Project |
| Dependencies | `Cargo.lock` versioned in binaries; `cargo audit` and `cargo deny check` without failures | RustSec, cargo-deny and Project |
| Tests | `cargo test`; every new behavior comes with a test | Project |
| Suppressions | `#[allow(...)]` is forbidden; the root cause is fixed | Project |

## 6. Verification

```bash
cargo fmt --check                          # Formatting
cargo clippy --all-targets -- -D warnings  # Static analysis
cargo test                                 # Tests
cargo audit                                # Vulnerabilities in the dependencies
cargo deny check                           # Licenses and forbidden dependencies
```

## 7. Configuration Files

The reference files are in the `contributing/referencias/rust/` folder of the `insper-riscv/.github` repository.

| File | Tool | Content |
| :--- | :--- | :--- |
| `rustfmt.toml` | rustfmt | Only the 2024 edition, because the style is the default |
| `clippy.toml` | Clippy | The default limits; the level of the warnings comes from `-D warnings` |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
