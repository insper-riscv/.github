# Guia de Contribuição: Markdown

🌐 [Português](../pt-br/markdown.md) · [English](../en/markdown.md)

Este guia define as regras obrigatórias para todo arquivo `.md` dos repositórios da organização (README, CONTRIBUTING, AUTHORS, documentação técnica e guias de uso).

## 1. Origem das Regras

| Fonte | O que define aqui | Referência |
| :--- | :--- | :--- |
| CommonMark e GitHub Flavored Markdown | A sintaxe aceita (títulos, listas, tabelas, blocos de código) | [commonmark.org](https://commonmark.org/) e [github.github.com/gfm](https://github.github.com/gfm/) |
| Projeto | Estrutura, pontuação e conteúdo dos documentos | Este guia |

## 2. Estrutura

| Regra | Especificação |
| :--- | :--- |
| Versões espelhadas | Todo `README`, `CONTRIBUTING` e `AUTHORS` existe em português (`*.md`) e em inglês (`*.en.md`), com o mesmo conteúdo |
| Seletor de idioma | Todo `README` e `CONTRIBUTING` traz no topo `🌐 [Português](...) · [English](...)`, com os links para as duas versões |
| Rodapé | Todo arquivo `.md` encerra com o direito autoral e o link para o `LICENSE` |
| Título | Um único `#` por arquivo, na primeira linha; as seções usam `##` e `###` |
| Seções | Toda seção a partir de `##` é numerada (`## 1.`, `### 1.1.`, `## 2.`), em ordem lógica de leitura, cada uma construindo sobre a anterior |
| Referências cruzadas | Usam o número da seção ("veja a seção 3"), e ao renumerar uma seção, toda referência a ela é revisada |
| Blocos de código | Sempre com a linguagem indicada depois das três crases (` ```bash `) |
| Tabelas | Cabeçalho seguido da linha `| :--- | :--- |`, com a primeira coluna de cada linha descrevendo o item |

## 3. Pontuação

A pontuação reflete a relação lógica entre as partes da frase.

| Sinal | Quando usar |
| :--- | :--- |
| `,` | Mesma oração, com um adendo leve |
| `;` | Duas orações independentes e relacionadas |
| `.` | Quebra real entre ideias distintas |
| `:` | O que vem depois define ou detalha o que veio antes |

| Regra | Especificação |
| :--- | :--- |
| Travessão | Proibido (`—`) em prosa, tabelas e comentários de código; usa-se a pontuação da tabela acima |
| Dois-pontos | No máximo um `:` por frase ou célula de tabela; a regra não vale para código, URL, horário, pares chave-valor em bloco de código e o rótulo em negrito que abre um parágrafo |

## 4. Conteúdo

| Regra | Especificação |
| :--- | :--- |
| Comportamento descrito | O texto descreve a operação realizada. Um nome de função, arquivo ou módulo interno não explica nada por si; a exceção são nomes que são o próprio dado documentado (formatos, campos, comandos que o usuário digita, endpoints) |
| Definições no documento | Todo termo que o documento usa é definido nele, numa seção anterior; um link para outro `.md` serve para "veja também" e nunca para a definição do termo |
| Sem redundância | Uma frase depois de uma tabela, equação ou regra já enunciada traz informação nova e não reformula a anterior |
| Estrutura visual | Fórmula em LaTeX (`$$ ... $$` ou `$ ... $`), itens paralelos em tabela, passos em lista numerada e dado real em bloco de código, em vez de prosa corrida |
| Sem contagem | Nenhum texto afirma "este é um de N documentos"; usa-se uma referência aberta ("veja também") |
| Sem histórico | O documento descreve o estado atual, sem "antes", "foi removido" ou "passou a"; o histórico fica no `git log`, salvo num changelog |
| Sem status | Documento de arquitetura e de contrato não lista pendências ("ainda não", "a confirmar"); elas ficam num documento próprio de pendências |
| Guia de uso | Instrui o que fazer, em que ordem e o efeito de cada passo ou opção, sem justificar a escolha do método nem comparar alternativas |

## 5. Verificação

Antes do pull request, cada `.md` alterado passa por estas conferências.

| Conferência | Como |
| :--- | :--- |
| Travessão | `grep -n '—' arquivo.md` sem ocorrências |
| Espelho | O par `*.md` e `*.en.md` tem o mesmo número de seções, tabelas e blocos de código |
| Seções | Todas as seções a partir de `##` numeradas e em sequência |
| Rodapé e seletor | Presentes em todos os arquivos que a seção 2 exige |
| Revisão | Releitura frase por frase atrás das regras de conteúdo da seção 4, em especial histórico, status, redundância e nomes internos |
| Árvore | `riscv-tools --root . check-tree` confere que os arquivos obrigatórios da raiz existem |

## 6. Arquivos de Configuração

O arquivo de referência está na pasta `contributing/referencias/markdown/` do repositório `insper-riscv/.github`.

| Arquivo | Conteúdo | Como usar |
| :--- | :--- | :--- |
| `markdown.yaml` | As regras que o verificador de Markdown confere e os arquivos que ele ignora | Lido pelo `riscv-tools check-guides` |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
