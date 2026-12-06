# Guia de Contribuição: Bash

🌐 [Português](../pt-br/bash.md) · [English](../en/bash.md)

Este guia define as regras obrigatórias para todo script Bash (`.sh`) dos repositórios da organização. O estilo é o do Google Shell Style Guide, com o modo estrito do Bash acrescentado, e a coluna **Origem** diz de qual fonte cada regra vem.

## 1. Origem das Regras

| Fonte | O que define aqui | Referência |
| :--- | :--- | :--- |
| Google Shell Style Guide | Linguagem, formatação, nomes, estrutura e comentários | [google.github.io/styleguide/shellguide.html](https://google.github.io/styleguide/shellguide.html) |
| ShellCheck | Análise estática, que o guia do Google recomenda para todo script | [shellcheck.net](https://www.shellcheck.net/) |
| shfmt | Formatador, com a opção `-i 2 -ci -bn` que o manual dele diz se parecer com o estilo do Google | [github.com/mvdan/sh](https://github.com/mvdan/sh) |
| Projeto | Regras da organização que as fontes acima não definem | Este guia |

## 2. Linguagem e Estrutura

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Interpretador | Só Bash; a primeira linha é `#!/bin/bash`; o `sh` não é usado | Google |
| Opções | `set -euo pipefail` logo após o cabeçalho, com `set` e não na linha do `#!`, para que `bash script.sh` funcione igual | Projeto |
| Extensão | `.sh` ou nenhuma em executáveis; bibliotecas têm `.sh` e não são executáveis | Google |
| Função `main` | Todo script com mais de uma função tem uma função `main`, e a última linha do arquivo a chama | Google |
| Constantes | Em letras maiúsculas com sublinhado, declaradas no topo do arquivo, com `readonly` ou `export` | Google |
| Funções e variáveis | `snake_case`, com parênteses na declaração da função | Google |
| Aspas | Toda variável, substituição de comando e texto com espaço ou metacaractere entre aspas; `"$@"` no lugar de `$*` | Google |
| Testes | `[[ ... ]]` no lugar de `[ ... ]` e `test`; `(( ... ))` para números | Google |
| Erros | O valor de retorno é conferido, e as mensagens de erro vão para o stderr | Google |
| Tamanho | Um script com mais de 100 linhas é reescrito numa linguagem estruturada (Python, executado com `uv run`) | Google e Projeto |
| Segredos | Nunca no script nem na linha de comando; passados por variável de ambiente ou por arquivo com permissão restrita | Projeto |
| Python | `python` e `pip` direto são proibidos; usa-se `uv run` | Projeto |

## 3. Formatação

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Indentação | 2 espaços; tabulações proibidas | Google |
| Largura de linha | Máximo de 80 caracteres | Google |
| Formatador | `shfmt -i 2 -ci -bn` | shfmt |

## 4. Comentários

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Cabeçalho do arquivo | Todo arquivo abre com um comentário que diz o que ele faz | Google |
| Cabeçalho de função | Descrição, variáveis globais, argumentos, saídas e valor de retorno, em toda função que não seja ao mesmo tempo óbvia e curta | Google |
| Pendências | `TODO(usuário)` com o nome de quem responde por ela | Google |
| Idioma | Comentários em português | Projeto |

Bash não tem assinatura de tipo nem docstring, então o comentário local cobre o contrato da função. A decisão de projeto fica num arquivo `.md`.

| Tipo de informação | Onde fica | Origem |
| :--- | :--- | :--- |
| O que uma função faz, o que um bloco complexo produz, o formato esperado dos argumentos | Comentário no `.sh`, local à função | Projeto |
| Decisão de arquitetura, alternativa descartada, o porquê de uma escolha que atravessa mais de um script | Arquivo `.md` do projeto, com uma referência cruzada no comentário do script | Projeto |
| O porquê que só importa para entender uma função específica | Comentário curto local | Projeto |

Toda mudança que altera uma decisão já documentada atualiza o `.md` no mesmo commit.

## 5. Verificação

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Análise estática | `shellcheck` sem avisos | Google e ShellCheck |
| Formatação | `shfmt` sem diferenças | shfmt |
| Supressões | `# shellcheck disable=` é proibido; a causa raiz é corrigida | Projeto |

```bash
shellcheck script.sh            # Análise estática
shfmt -i 2 -ci -bn -d script.sh # Formatação
```

## 6. Arquivos de Configuração

Os arquivos de referência estão na pasta `contributing/referencias/bash/` do repositório `insper-riscv/.github`.

| Arquivo | Ferramenta | Conteúdo |
| :--- | :--- | :--- |
| `.shellcheckrc` | ShellCheck | Todo script é Bash |
| `.editorconfig` | shfmt | Dois espaços, `case` indentado e operador no começo da linha, o mesmo que `shfmt -i 2 -ci -bn` |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
