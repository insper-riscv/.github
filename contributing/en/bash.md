# Contribution Guide: Bash

🌐 [Português](../pt-br/bash.md) · [English](../en/bash.md)

This guide defines the mandatory rules for every Bash script (`.sh`) in the repositories of the organization. The style is the Google Shell Style Guide, with the Bash strict mode added, and the **Origin** column says which source each rule comes from.

## 1. Origin of the Rules

| Source | What it defines here | Reference |
| :--- | :--- | :--- |
| Google Shell Style Guide | Language, formatting, naming, structure and comments | [google.github.io/styleguide/shellguide.html](https://google.github.io/styleguide/shellguide.html) |
| ShellCheck | Static analysis, which the Google guide recommends for every script | [shellcheck.net](https://www.shellcheck.net/) |
| shfmt | Formatter, with the `-i 2 -ci -bn` option that its manual says resembles the Google style | [github.com/mvdan/sh](https://github.com/mvdan/sh) |
| Project | Organization rules that the sources above do not define | This guide |

## 2. Language and Structure

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Interpreter | Bash only; the first line is `#!/bin/bash`; `sh` is not used | Google |
| Options | `set -euo pipefail` right after the header, with `set` and not on the `#!` line, so that `bash script.sh` behaves the same | Project |
| Extension | `.sh` or none on executables; libraries have `.sh` and are not executable | Google |
| `main` function | Every script with more than one function has a `main` function, and the last line of the file calls it | Google |
| Constants | In capital letters with underscores, declared at the top of the file, with `readonly` or `export` | Google |
| Functions and variables | `snake_case`, with parentheses in the function declaration | Google |
| Quotes | Every variable, command substitution and text with a space or metacharacter is quoted; `"$@"` instead of `$*` | Google |
| Tests | `[[ ... ]]` instead of `[ ... ]` and `test`; `(( ... ))` for numbers | Google |
| Errors | The return value is checked, and error messages go to stderr | Google |
| Size | A script of more than 100 lines is rewritten in a structured language (Python, run with `uv run`) | Google and Project |
| Secrets | Never in the script or on the command line; passed by environment variable or by a file with restricted permissions | Project |
| Python | Calling `python` and `pip` directly is forbidden; `uv run` is used | Project |

## 3. Formatting

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Indentation | 2 spaces; tabs forbidden | Google |
| Line width | At most 80 characters | Google |
| Formatter | `shfmt -i 2 -ci -bn` | shfmt |

## 4. Comments

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| File header | Every file opens with a comment that says what it does | Google |
| Function header | Description, globals, arguments, outputs and return value, on every function that is not both obvious and short | Google |
| Pending items | `TODO(user)` with the name of who answers for it | Google |
| Language | Comments in Portuguese | Project |

Bash has no type signature or docstring, so the local comment covers the function contract. The project decision lives in a `.md` file.

| Kind of information | Where it goes | Origin |
| :--- | :--- | :--- |
| What a function does, what a complex block produces, the expected format of the arguments | Comment in the `.sh`, local to the function | Project |
| Architecture decision, discarded alternative, the why of a choice that crosses more than one script | The project `.md` file, with a cross-reference in the script comment | Project |
| The why that only matters to understand one specific function | Short local comment | Project |

Every change that alters an already documented decision updates the `.md` in the same commit.

## 5. Verification

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Static analysis | `shellcheck` with no warnings | Google and ShellCheck |
| Formatting | `shfmt` with no differences | shfmt |
| Suppressions | `# shellcheck disable=` is forbidden; the root cause is fixed | Project |

```bash
shellcheck script.sh            # Static analysis
shfmt -i 2 -ci -bn -d script.sh # Formatting
```

## 6. Configuration Files

The reference files are in the `contributing/referencias/bash/` folder of the `insper-riscv/.github` repository.

| File | Tool | Content |
| :--- | :--- | :--- |
| `.shellcheckrc` | ShellCheck | Every script is Bash |
| `.editorconfig` | shfmt | Two spaces, indented `case` and operator at the start of the line, the same as `shfmt -i 2 -ci -bn` |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
