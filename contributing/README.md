# Guias de Contribuição

🌐 [Português](README.md) · [English](README.en.md)

Estes guias definem as regras obrigatórias de código por linguagem para todos os repositórios da organização. O `CONTRIBUTING.md` de cada repositório aponta para os guias das linguagens que ele usa e acrescenta as regras que são só dele.

## 1. Guias por Linguagem

| Linguagem | Português | English |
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

## 2. Regras Comuns

| Regra | Especificação |
| :--- | :--- |
| Idioma | Identificadores em inglês; comentários e documentação em português, com versão em inglês espelhada nos `README`, `CONTRIBUTING` e `AUTHORS` |
| Supressões | Etiquetas que silenciam uma ferramenta (`noqa`, `type: ignore`, `nosec`, `NOLINT`, `allow`, `shellcheck disable`, `hadolint ignore`) são proibidas; a causa raiz é corrigida |
| Segredos | Nunca no código, em `.env` versionado, em camada de imagem ou na linha de comando |
| Verificação | Toda alteração passa pelos comandos do guia da linguagem e pelos do `CONTRIBUTING.md` do repositório antes do pull request |

## 3. Arquivos de Configuração

O arquivo de configuração padrão de cada linguagem está em `referencias/<linguagem>/`, ao lado dos guias (`pt-br/` e `en/`). Um repositório usa esse arquivo, e só mantém uma cópia própria quando acrescenta algo que é dele. C e C++ dividem a pasta `c-cpp/`, porque usam o mesmo `.clang-format` e o mesmo `.clang-tidy`.

| Pasta | Arquivos |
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

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../LICENSE).
