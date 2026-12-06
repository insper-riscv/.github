# Contribution Guide: Python

🌐 [Português](../pt-br/python.md) · [English](../en/python.md)

This guide defines the mandatory rules for all Python code in the repositories of the organization. The rules specific to each repository live in its `CONTRIBUTING.md`. Each rule carries an **Origin** column that says which standard it comes from, so the style can be checked at the source.

## 1. Origin of the Rules

The code style comes from four PEPs (Python Enhancement Proposals) and one docstring convention.

| Source | What it defines here | Reference |
| :--- | :--- | :--- |
| PEP 8 | Code style (indentation, line width, names, imports, whitespace, comparisons, comments) | [peps.python.org/pep-0008](https://peps.python.org/pep-0008) |
| PEP 257 | Form of docstrings (delimiter, summary, blank line, closing quotes) | [peps.python.org/pep-0257](https://peps.python.org/pep-0257) |
| PEP 484 | Type annotations on functions and variables, checked in strict mode by Pyright and Pyrefly | [peps.python.org/pep-0484](https://peps.python.org/pep-0484) |
| PEP 723 | Inline metadata (`# /// script`) for standalone scripts run with `uv run` | [peps.python.org/pep-0723](https://peps.python.org/pep-0723) |
| NumPy | Docstring content (the `Parameters`, `Returns`, `Raises` and `Examples` sections) and the docstring on the class instead of `__init__` | [numpydoc.readthedocs.io](https://numpydoc.readthedocs.io/en/latest/format.html) |
| Project | Organization rules that the sources above do not define, such as the comment language, the ban on relative imports and the tool limits | This guide |

## 2. Code Style

`ruff` checks PEP 8 (rules `E`, `W` and `N`), with the limits configured in `pyproject.toml`.

> **Deviation from PEP 8:** PEP 8 asks for comments in English, and the organization writes them in **Portuguese**. The other PEP 8 recommendations on comments still hold, meaning complete sentences, always up to date and never repeating what the code already says. Identifiers stay in English.

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Indentation | 4 spaces per level; tabs forbidden | PEP 8 |
| Encoding | UTF-8, with no encoding declaration in the file | PEP 8 |
| Line width | At most 79 characters for code and 72 for docstrings and comments | PEP 8 |
| Naming | `snake_case` for functions, methods, variables and modules; `PascalCase` for classes; `UPPER_SNAKE_CASE` for constants; `_` prefix for internal names | PEP 8 |
| Imports | At the top of the file, one per line, in three groups separated by a blank line (standard library, third party, project), each group in alphabetical order; `import *` forbidden | PEP 8 |
| Relative imports | Forbidden; absolute imports only | Project |
| Blank lines | Two between module-level definitions; one between methods | PEP 8 |
| Whitespace | One space around operators and after commas; no space before the `(` of a call, inside brackets or at the end of a line | PEP 8 |
| Comparisons | `is` and `is not` for `None`; `if seq:` instead of `if len(seq):`; never `== True` or `== False` | PEP 8 |
| Exceptions | `except` always with the specific exception; a bare `except:` is forbidden | PEP 8 |
| Comments | Complete sentences starting with a capital letter, on their own line or after two spaces at the end of the code, starting with `# `; they explain the why and do not repeat what the code does | PEP 8 |
| Language | Identifiers in English; comments in Portuguese | Project |

## 3. Docstrings

`ruff` checks the form by PEP 257 and the content by the NumPy convention (`convention = "numpy"`, rule `D`).

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Scope | Every public module, class, function and method has a docstring | PEP 257 |
| Delimiter | Triple double quotes (`"""`), including one-line docstrings | PEP 257 |
| Summary | First line on the same line as the opening quotes, in the imperative mood, ending with a period | PEP 257 |
| One-line docstring | Closing quotes on the same line, with no blank line before or after the text | PEP 257 |
| Multi-line docstring | Summary, blank line, detailed description; closing quotes alone on the last line | PEP 257 |
| Classes | Docstring on the class and not on `__init__`; blank line after the docstring | NumPy |
| Sections | `Parameters`, `Returns`, `Raises` and `Examples`, with the type repeating the annotation | NumPy |
| Language | Portuguese | Project |

```python
def fetch_user(user_id: str, include_roles: bool = False) -> User:
    """Busca um usuário pelo identificador.

    Parameters
    ----------
    user_id : str
        Identificador único do usuário.
    include_roles : bool, optional
        Inclui a lista de papéis na resposta, por padrão False.

    Returns
    -------
    User
        Dados do usuário.
    """
```

## 4. Types and Scripts

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Annotations | Complete annotations on parameters, returns and attributes | PEP 484 |
| Type checking | Pyright and Pyrefly, both in `strict` mode, configured in `pyproject.toml` | PEP 484 and Project |
| Standalone scripts | Inline metadata (`# /// script`) with `requires-python` and `dependencies`, run with `uv run`; multi-file projects use `pyproject.toml` | PEP 723 |

## 5. Tooling and Process

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Execution | Always `uv` (`uv add`, `uv sync`, `uv run`, `uvx`); `python`, `python3`, `pip`, `pip install` and `python -m pip` are forbidden | Project |
| Tests | `pytest`; every new behavior comes with a test | Project |
| Style and quality | `ruff` for lint and formatting; `pylint` with a minimum score of 10; `deptry` for declared and used dependencies | Project |
| Complexity and duplication | `complexipy` with a maximum of 10 per function, configured in `pyproject.toml`; `codeclone` for duplicated code | Project |
| Security | `semgrep` for static analysis; `uv audit` for vulnerabilities in the dependencies | Project |
| Suppressions | `# noqa`, `# type: ignore` and `# nosec` are forbidden; the root cause is fixed | Project |

## 6. Verification

Every change passes these commands without errors before the pull request. The `CONTRIBUTING.md` of each repository lists the exact commands its CI runs.

```bash
uv run ruff check .                  # Static analysis and style
uv run ruff format . --check         # Formatting
uvx pycodestyle --max-line-length=79 --max-doc-length=72 --ignore=E203,W503 src tests  # PEP 8
uvx pydocstyle --convention=numpy src tests  # Docstrings, NumPy convention
uv run pylint .                      # Minimum score of 10
uv run pyright                       # Strict type checking
uvx pyrefly check                    # Second strict type checker
uv run deptry .                      # Declared and used dependencies
uvx complexipy .                     # Cognitive complexity of at most 10 per function
uvx codeclone . --fail-on-new        # New duplicated code
uvx semgrep scan --config p/python --error .  # Security analysis
uv audit                             # Vulnerabilities in the dependencies
uv run pytest                        # Test suite
```

## 7. Configuration Files

The reference files are in the `contributing/referencias/python/` folder of the `insper-riscv/.github` repository, and each repository only adds what is its own (paths and per-file exceptions).

| File | Tool | How to use |
| :--- | :--- | :--- |
| `ruff.toml` | Ruff | `ruff check --config ruff.toml` and `ruff format --config ruff.toml` |
| `pycodestyle.cfg` | pycodestyle | `pycodestyle --config=pycodestyle.cfg` |
| `.pydocstyle` | pydocstyle | `pydocstyle --config=.pydocstyle` |
| `pylint.toml` | Pylint | `pylint --rcfile=pylint.toml` |
| `pyrightconfig.json` | Pyright | `pyright -p pyrightconfig.json` |
| `pyrefly.toml` | Pyrefly | `pyrefly check --config pyrefly.toml` |
| `complexipy.toml` | complexipy | `complexipy --config complexipy.toml` |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
