# Contribution Guides

🌐 [Português](README.md) · [English](README.en.md)

These guides define the mandatory code rules per language for all repositories of the organization. The `CONTRIBUTING.md` of each repository points to the guides of the languages it uses and adds the rules that are specific to it.

## 1. Guides per Language

| Language | Português | English |
| :--- | :--- | :--- |
| Python | [python.md](pt-br/python.md) | [python.md](en/python.md) |
| VHDL | [vhdl.md](pt-br/vhdl.md) | [vhdl.md](en/vhdl.md) |
| C | [c.md](pt-br/c.md) | [c.md](en/c.md) |
| C++ | [cpp.md](pt-br/cpp.md) | [cpp.md](en/cpp.md) |
| Rust | [rust.md](pt-br/rust.md) | [rust.md](en/rust.md) |
| Bash | [bash.md](pt-br/bash.md) | [bash.md](en/bash.md) |
| Dockerfile | [dockerfile.md](pt-br/dockerfile.md) | [dockerfile.md](en/dockerfile.md) |
| Markdown | [markdown.md](pt-br/markdown.md) | [markdown.md](en/markdown.md) |
| Dart | [dart.md](pt-br/dart.md) | [dart.md](en/dart.md) |
| Flutter | [flutter.md](pt-br/flutter.md) | [flutter.md](en/flutter.md) |

## 2. Common Rules

| Rule | Specification |
| :--- | :--- |
| Language | Identifiers in English; comments and documentation in Portuguese, with a mirrored English version in the `README`, `CONTRIBUTING` and `AUTHORS` files |
| Suppressions | Tags that silence a tool (`noqa`, `type: ignore`, `nosec`, `NOLINT`, `allow`, `shellcheck disable`, `hadolint ignore`) are forbidden; the root cause is fixed |
| Secrets | Never in code, in a versioned `.env`, in an image layer or on the command line |
| Verification | Every change passes the commands of the language guide and those of the repository `CONTRIBUTING.md` before the pull request |

## 3. Configuration Files

The default configuration file of each language is in `referencias/<language>/`, next to the guides (`pt-br/` and `en/`). A repository uses that file, and only keeps a copy of its own when it adds something that is its own. C and C++ share the `c-cpp/` folder, because they use the same `.clang-format` and the same `.clang-tidy`.

| Folder | Files |
| :--- | :--- |
| `referencias/python/` | `ruff.toml`, `pycodestyle.cfg`, `.pydocstyle`, `pylint.toml`, `pyrightconfig.json`, `pyrefly.toml`, `complexipy.toml` |
| `referencias/vhdl/` | `vsg.yaml`, `vsg-board.yaml` |
| `referencias/c-cpp/` | `.clang-format`, `.clang-tidy` |
| `referencias/rust/` | `rustfmt.toml`, `clippy.toml` |
| `referencias/bash/` | `.shellcheckrc`, `.editorconfig` |
| `referencias/dockerfile/` | `.hadolint.yaml` |
| `referencias/markdown/` | `markdown.yaml` |
| `referencias/dart/` | `analysis_options.yaml` |
| `referencias/flutter/` | `analysis_options.yaml` |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../LICENSE).
