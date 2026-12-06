# Guia de Contribuição: Python

🌐 [Português](../pt-br/python.md) · [English](../en/python.md)

Este guia define as regras obrigatórias para todo código Python dos repositórios da organização. As regras específicas de cada repositório ficam no `CONTRIBUTING.md` dele. Cada regra traz a coluna **Origem**, que diz de qual norma ela vem, para que o estilo possa ser conferido na fonte.

## 1. Origem das Regras

O estilo do código vem de quatro PEPs (Python Enhancement Proposals) e de uma convenção de docstrings.

| Fonte | O que define aqui | Referência |
| :--- | :--- | :--- |
| PEP 8 | Estilo do código (indentação, largura de linha, nomes, imports, espaços, comparações, comentários) | [peps.python.org/pep-0008](https://peps.python.org/pep-0008) |
| PEP 257 | Forma das docstrings (delimitador, resumo, linha em branco, aspas de fechamento) | [peps.python.org/pep-0257](https://peps.python.org/pep-0257) |
| PEP 484 | Anotações de tipo em funções e variáveis, conferidas em modo estrito pelo Pyright e pelo Pyrefly | [peps.python.org/pep-0484](https://peps.python.org/pep-0484) |
| PEP 723 | Metadados inline (`# /// script`) de scripts avulsos executados com `uv run` | [peps.python.org/pep-0723](https://peps.python.org/pep-0723) |
| NumPy | Conteúdo das docstrings (seções `Parameters`, `Returns`, `Raises`, `Examples`) e a docstring na classe em vez do `__init__` | [numpydoc.readthedocs.io](https://numpydoc.readthedocs.io/en/latest/format.html) |
| Projeto | Regras da organização que as fontes acima não definem, como o idioma dos comentários, a proibição de imports relativos e os limites das ferramentas | Este guia |

## 2. Estilo de Código

O `ruff` verifica o PEP 8 (regras `E`, `W` e `N`), com os limites configurados no `pyproject.toml`.

> **Desvio do PEP 8:** o PEP 8 pede comentários em inglês, e a organização os escreve em **português**. As demais recomendações do PEP 8 sobre comentários se mantêm, ou seja, frases completas, sempre atualizadas e sem repetir o que o código já diz. Identificadores continuam em inglês.

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Indentação | 4 espaços por nível; tabulações proibidas | PEP 8 |
| Codificação | UTF-8, sem declaração de encoding no arquivo | PEP 8 |
| Largura de linha | Máximo de 79 caracteres para código e 72 para docstrings e comentários | PEP 8 |
| Nomenclatura | `snake_case` para funções, métodos, variáveis e módulos; `PascalCase` para classes; `UPPER_SNAKE_CASE` para constantes; prefixo `_` para nomes internos | PEP 8 |
| Imports | No topo do arquivo, um por linha, em três grupos separados por linha em branco (biblioteca padrão, terceiros, projeto), cada grupo em ordem alfabética; `import *` proibido | PEP 8 |
| Imports relativos | Proibidos; só imports absolutos | Projeto |
| Linhas em branco | Duas entre definições de nível de módulo; uma entre métodos | PEP 8 |
| Espaços | Um espaço ao redor de operadores e após vírgulas; nenhum espaço antes do `(` de uma chamada, dentro de colchetes ou ao final da linha | PEP 8 |
| Comparações | `is` e `is not` para `None`; `if seq:` em vez de `if len(seq):`; nunca `== True` ou `== False` | PEP 8 |
| Exceções | `except` sempre com a exceção específica; `except:` sem tipo proibido | PEP 8 |
| Comentários | Em frases completas com inicial maiúscula, em linha própria ou após dois espaços no fim do código, iniciados por `# `; explicam o porquê e não repetem o que o código faz | PEP 8 |
| Idioma | Identificadores em inglês; comentários em português | Projeto |

## 3. Docstrings

O `ruff` verifica a forma pelo PEP 257 e o conteúdo pela convenção NumPy (`convention = "numpy"`, regra `D`).

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Escopo | Todo módulo, classe, função e método públicos tem docstring | PEP 257 |
| Delimitador | Aspas triplas duplas (`"""`), inclusive em docstrings de uma linha | PEP 257 |
| Resumo | Primeira linha na mesma linha das aspas de abertura, no modo imperativo, terminada em ponto | PEP 257 |
| Docstring de uma linha | Aspas de fechamento na mesma linha, sem linha em branco antes ou depois do texto | PEP 257 |
| Docstring de várias linhas | Resumo, linha em branco, descrição detalhada; aspas de fechamento sozinhas na última linha | PEP 257 |
| Classes | Docstring na classe e não no `__init__`; linha em branco após a docstring | NumPy |
| Seções | `Parameters`, `Returns`, `Raises` e `Examples`, com o tipo repetindo a anotação | NumPy |
| Idioma | Português | Projeto |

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

## 4. Tipos e Scripts

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Anotações | Anotações completas em parâmetros, retornos e atributos | PEP 484 |
| Verificação de tipos | Pyright e Pyrefly, ambos em modo `strict`, configurados no `pyproject.toml` | PEP 484 e Projeto |
| Scripts avulsos | Metadados inline (`# /// script`) com `requires-python` e `dependencies`, executados com `uv run`; projetos de vários arquivos usam `pyproject.toml` | PEP 723 |

## 5. Ferramentas e Processo

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Execução | Sempre `uv` (`uv add`, `uv sync`, `uv run`, `uvx`); `python`, `python3`, `pip`, `pip install` e `python -m pip` são proibidos | Projeto |
| Testes | `pytest`; todo comportamento novo acompanha um teste | Projeto |
| Estilo e qualidade | `ruff` para lint e formatação; `pylint` com nota mínima 10; `deptry` para dependências declaradas e usadas | Projeto |
| Complexidade e duplicação | `complexipy` com máximo de 10 por função, configurado no `pyproject.toml`; `codeclone` para código duplicado | Projeto |
| Segurança | `semgrep` para análise estática; `uv audit` para vulnerabilidades nas dependências | Projeto |
| Supressões | `# noqa`, `# type: ignore` e `# nosec` são proibidos; a causa raiz é corrigida | Projeto |

## 6. Verificação

Toda alteração passa sem erros por estes comandos antes do pull request. O `CONTRIBUTING.md` de cada repositório lista os comandos exatos que o CI dele roda.

```bash
uv run ruff check .                  # Análise estática e estilo
uv run ruff format . --check         # Formatação
uvx pycodestyle --max-line-length=79 --max-doc-length=72 --ignore=E203,W503 src tests  # PEP 8
uvx pydocstyle --convention=numpy src tests  # Docstrings, convenção NumPy
uv run pylint .                      # Nota mínima 10
uv run pyright                       # Tipos em modo estrito
uvx pyrefly check                    # Segundo verificador de tipos em modo estrito
uv run deptry .                      # Dependências declaradas e usadas
uvx complexipy .                     # Complexidade cognitiva máxima de 10 por função
uvx codeclone . --fail-on-new        # Código duplicado novo
uvx semgrep scan --config p/python --error .  # Análise de segurança
uv audit                             # Vulnerabilidades nas dependências
uv run pytest                        # Suíte de testes
```

## 7. Arquivos de Configuração

Os arquivos de referência estão na pasta `contributing/referencias/python/` do repositório `insper-riscv/.github`, e cada repositório só acrescenta o que é dele (caminhos e exceções por arquivo).

| Arquivo | Ferramenta | Como usar |
| :--- | :--- | :--- |
| `ruff.toml` | Ruff | `ruff check --config ruff.toml` e `ruff format --config ruff.toml` |
| `pycodestyle.cfg` | pycodestyle | `pycodestyle --config=pycodestyle.cfg` |
| `.pydocstyle` | pydocstyle | `pydocstyle --config=.pydocstyle` |
| `pylint.toml` | Pylint | `pylint --rcfile=pylint.toml` |
| `pyrightconfig.json` | Pyright | `pyright -p pyrightconfig.json` |
| `pyrefly.toml` | Pyrefly | `pyrefly check --config pyrefly.toml` |
| `complexipy.toml` | complexipy | `complexipy --config complexipy.toml` |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
