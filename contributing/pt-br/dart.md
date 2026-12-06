# Guia de Contribuição: Dart

🌐 [Português](../pt-br/dart.md) · [English](../en/dart.md)

Este guia define as regras obrigatórias para todo código Dart dos repositórios da organização. O estilo é o Effective Dart, formatado pelo `dart format` e conferido pelos lints oficiais, e a coluna **Origem** diz de qual fonte cada regra vem. O que é próprio de aplicativos Flutter está no [guia de Flutter](flutter.md).

## 1. Origem das Regras

| Fonte | O que define aqui | Referência |
| :--- | :--- | :--- |
| Effective Dart, Style | Nomes, largura de linha, ordem dos imports e chaves | [dart.dev/effective-dart/style](https://dart.dev/effective-dart/style) |
| Effective Dart, Documentation | Comentários e documentação | [dart.dev/effective-dart/documentation](https://dart.dev/effective-dart/documentation) |
| Effective Dart, Usage e Design | Uso da linguagem e desenho de APIs | [dart.dev/effective-dart/usage](https://dart.dev/effective-dart/usage) e [dart.dev/effective-dart/design](https://dart.dev/effective-dart/design) |
| `dart format` | Formatação do código | [dart.dev/tools/dart-format](https://dart.dev/tools/dart-format) |
| Análise do Dart e pacote `lints` | Análise estática, lints recomendados e modos estritos | [dart.dev/tools/analysis](https://dart.dev/tools/analysis) e [pub.dev/packages/lints](https://pub.dev/packages/lints) |
| Projeto | Regras da organização que as fontes acima não definem | Este guia |

## 2. Nomenclatura

Identificadores em inglês e comentários em português.

| Elemento | Convenção | Origem |
| :--- | :--- | :--- |
| Classes, enumerações, `typedef`, extensões e parâmetros de tipo | `UpperCamelCase` | Effective Dart |
| Pacotes, pastas, arquivos e prefixos de import | `lowercase_with_underscores` | Effective Dart |
| Variáveis, funções, métodos e parâmetros | `lowerCamelCase` | Effective Dart |
| Constantes e valores de enumeração | `lowerCamelCase`, e não `SCREAMING_CAPS`, que só vale para manter a consistência de código que já a usa | Effective Dart |
| Prefixos | Sem letra de prefixo (`kPadrao`) e sem sublinhado inicial em nome que não é privado | Effective Dart |
| Idioma | Identificadores em inglês | Projeto |

## 3. Formatação

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Formatador | `dart format` no padrão, e o resultado dele é a regra de espaçamento | Effective Dart |
| Indentação | 2 espaços por nível, que é o que o `dart format` produz e não tem opção de mudança; tabulações proibidas | `dart format` |
| Largura de linha | 80 caracteres | Effective Dart |
| Vírgula final | Como o `dart format` coloca e retira | `dart format` |
| Chaves | Em todo `if`, `else`, `for` e `while`, mesmo com uma instrução só, sem a exceção que o Effective Dart dá ao `if` curto de uma linha; o lint `curly_braces_in_flow_control_structures` tolera essa exceção, então a regra é conferida em revisão | Effective Dart e Projeto |
| Ordem dos imports | `dart:` primeiro, depois `package:`, depois os relativos; os `export` numa seção própria depois dos imports; cada seção em ordem alfabética | Effective Dart |

## 4. Documentação

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Comentário de documentação | `///` em membros e tipos públicos; comentário de bloco não serve como documentação | Effective Dart |
| Resumo | A primeira frase resume o item, termina em ponto e fica num parágrafo próprio | Effective Dart |
| Frases | Todo comentário é escrito como frase, com inicial maiúscula e ponto final, inclusive os `TODO` | Effective Dart |
| Idioma | Comentários e documentação em português | Projeto |

## 5. Uso da Linguagem

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Imports | Relativos quando não saem de `lib`; nenhum import atravessa a fronteira de `lib` | Effective Dart |
| Valores iniciais | Nenhuma variável é inicializada com `null` explícito | Effective Dart |
| `late` | Evitado quando é preciso saber se a variável foi inicializada | Effective Dart |
| Assíncrono | `async` e `await` no lugar de `Future` cru | Effective Dart |
| Campos | `final` sempre que possível | Effective Dart |
| Tipos | Sem `dynamic`, salvo para desligar a checagem de propósito; tipos anotados em campos e retornos quando o tipo não é óbvio | Effective Dart |
| Parâmetros | Sem parâmetro booleano posicional | Effective Dart |

## 6. Análise e Ferramentas

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Lints | `include: package:lints/recommended.yaml` no `analysis_options.yaml` (em Flutter, o `flutter_lints` do guia de Flutter) | pacote `lints` |
| Modos estritos | `strict-casts`, `strict-inference` e `strict-raw-types` sempre ligados em `analyzer.language`, em todo `analysis_options.yaml` | Análise do Dart e Projeto |
| Avisos | `dart analyze --fatal-infos`; nenhum aviso é aceito | Análise do Dart e Projeto |
| Testes | `dart test`; todo comportamento novo acompanha um teste | Projeto |
| Dependências | `pubspec.lock` versionado em aplicativos e fora do repositório em pacotes | Dart pub |
| Supressões | `// ignore:` e `// ignore_for_file:` são proibidos; a causa raiz é corrigida | Projeto |

## 7. Verificação

```bash
dart format -o none --set-exit-if-changed .   # Formatação
dart analyze --fatal-infos                    # Análise estática
dart test                                     # Testes
```

## 8. Arquivos de Configuração

O arquivo de referência está na pasta `contributing/` do repositório `insper-riscv/.github`.

| Arquivo | Conteúdo | Como usar |
| :--- | :--- | :--- |
| `analysis_options.dart.yaml` | `lints/recommended`, os três modos estritos e `page_width: 80` | Copiado para a raiz do pacote como `analysis_options.yaml` |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
