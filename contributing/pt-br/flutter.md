# Guia de Contribuição: Flutter

🌐 [Português](../pt-br/flutter.md) · [English](../en/flutter.md)

Este guia define as regras obrigatórias para todo aplicativo Flutter dos repositórios da organização. Todo código Dart do aplicativo segue o [guia de Dart](dart.md), e este guia acrescenta o que é próprio do Flutter. A coluna **Origem** diz de qual fonte cada regra vem.

## 1. Origem das Regras

| Fonte | O que define aqui | Referência |
| :--- | :--- | :--- |
| Guia de Dart da organização | Estilo, formatação, documentação e análise de todo código Dart | [dart.md](dart.md) |
| Pacote `flutter_lints` | Lints recomendados para aplicativos, pacotes e plugins Flutter | [pub.dev/packages/flutter_lints](https://pub.dev/packages/flutter_lints) |
| Guia de estilo do repositório Flutter | Estilo do próprio framework, que um aplicativo pode adotar mas não é obrigado | [github.com/flutter/flutter](https://github.com/flutter/flutter/blob/main/docs/contributing/Style-guide-for-Flutter-repo.md) |
| Projeto | Regras da organização que as fontes acima não definem | Este guia |

## 2. Estilo

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Linguagem | Todas as regras do [guia de Dart](dart.md) valem no código do aplicativo | Projeto |
| Guia do repositório Flutter | Não é adotado; ele governa o código do framework e os exemplos dele, e um aplicativo não é obrigado a segui-lo | Guia do repositório Flutter |

## 3. Análise e Testes

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Lints | `include: package:flutter_lints/flutter.yaml` no `analysis_options.yaml`, com `flutter_lints` em `dev_dependencies` | `flutter_lints` |
| Modos estritos | `strict-casts`, `strict-inference` e `strict-raw-types` sempre ligados, como no guia de Dart | Projeto |
| Testes | `flutter test` no aplicativo, no lugar do `dart test` | Dart |
| Dependências | `pubspec.lock` versionado | Dart pub |
| Arquivos gerados | `build/` e as pastas de plataforma geradas ficam em `analyzer.exclude` | Projeto |
| Supressões | `// ignore:` e `// ignore_for_file:` são proibidos; a causa raiz é corrigida | Projeto |

## 4. Verificação

Os comandos rodam na imagem `ghcr.io/insper-riscv/ci-flutter:latest`, a mesma do CI.

```bash
dart format -o none --set-exit-if-changed .   # Formatação
dart analyze --fatal-infos                    # Análise estática
flutter test                                  # Testes
```

```bash
docker run --rm -v "$PWD":/workspace ghcr.io/insper-riscv/ci-flutter:latest flutter test
```

## 5. Arquivos de Configuração

O arquivo de referência está na pasta `contributing/referencias/flutter/` do repositório `insper-riscv/.github`.

| Arquivo | Conteúdo | Como usar |
| :--- | :--- | :--- |
| `analysis_options.yaml` | `flutter_lints/flutter`, os três modos estritos e `page_width: 80` | Copiado para a raiz do aplicativo |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
