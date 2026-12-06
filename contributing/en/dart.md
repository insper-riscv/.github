# Contribution Guide: Dart

🌐 [Português](../pt-br/dart.md) · [English](../en/dart.md)

This guide defines the mandatory rules for all Dart code in the repositories of the organization. The style is Effective Dart, formatted by `dart format` and checked by the official lints, and the **Origin** column says which source each rule comes from. What is specific to Flutter applications is in the [Flutter guide](flutter.md).

## 1. Origin of the Rules

| Source | What it defines here | Reference |
| :--- | :--- | :--- |
| Effective Dart, Style | Names, line width, import order and braces | [dart.dev/effective-dart/style](https://dart.dev/effective-dart/style) |
| Effective Dart, Documentation | Comments and documentation | [dart.dev/effective-dart/documentation](https://dart.dev/effective-dart/documentation) |
| Effective Dart, Usage and Design | Use of the language and API design | [dart.dev/effective-dart/usage](https://dart.dev/effective-dart/usage) and [dart.dev/effective-dart/design](https://dart.dev/effective-dart/design) |
| `dart format` | Code formatting | [dart.dev/tools/dart-format](https://dart.dev/tools/dart-format) |
| Dart analysis and the `lints` package | Static analysis, recommended lints and strict modes | [dart.dev/tools/analysis](https://dart.dev/tools/analysis) and [pub.dev/packages/lints](https://pub.dev/packages/lints) |
| Project | Organization rules that the sources above do not define | This guide |

## 2. Naming

Identifiers in English and comments in Portuguese.

| Element | Convention | Origin |
| :--- | :--- | :--- |
| Classes, enumerations, `typedef`, extensions and type parameters | `UpperCamelCase` | Effective Dart |
| Packages, folders, files and import prefixes | `lowercase_with_underscores` | Effective Dart |
| Variables, functions, methods and parameters | `lowerCamelCase` | Effective Dart |
| Constants and enumeration values | `lowerCamelCase`, not `SCREAMING_CAPS`, which only holds to stay consistent with code that already uses it | Effective Dart |
| Prefixes | No prefix letter (`kDefault`) and no leading underscore on a name that is not private | Effective Dart |
| Language | Identifiers in English | Project |

## 3. Formatting

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Formatter | `dart format` with the defaults, and its output is the whitespace rule | Effective Dart |
| Indentation | 2 spaces per level, which is what `dart format` produces and has no option to change; tabs forbidden | `dart format` |
| Line width | 80 characters | Effective Dart |
| Trailing comma | As `dart format` adds and removes it | `dart format` |
| Braces | On every `if`, `else`, `for` and `while`, even with a single statement, without the exception Effective Dart gives to a short one-line `if`; the `curly_braces_in_flow_control_structures` lint tolerates that exception, so the rule is checked in review | Effective Dart and Project |
| Import order | `dart:` first, then `package:`, then relative ones; the `export` lines in their own section after the imports; each section in alphabetical order | Effective Dart |

## 4. Documentation

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Documentation comment | `///` on public members and types; a block comment does not serve as documentation | Effective Dart |
| Summary | The first sentence summarizes the item, ends with a period and sits in its own paragraph | Effective Dart |
| Sentences | Every comment is written as a sentence, with a capital letter and a final period, including `TODO` | Effective Dart |
| Language | Comments and documentation in Portuguese | Project |

## 5. Language Use

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Imports | Relative when they do not leave `lib`; no import crosses the `lib` boundary | Effective Dart |
| Initial values | No variable is initialized with an explicit `null` | Effective Dart |
| `late` | Avoided when it is necessary to know whether the variable was initialized | Effective Dart |
| Asynchrony | `async` and `await` instead of raw `Future` | Effective Dart |
| Fields | `final` whenever possible | Effective Dart |
| Types | No `dynamic`, except to turn checking off on purpose; types annotated on fields and returns when the type is not obvious | Effective Dart |
| Parameters | No positional boolean parameter | Effective Dart |

## 6. Analysis and Tooling

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Lints | `include: package:lints/recommended.yaml` in `analysis_options.yaml` (in Flutter, the `flutter_lints` of the Flutter guide) | `lints` package |
| Strict modes | `strict-casts`, `strict-inference` and `strict-raw-types` always turned on under `analyzer.language`, in every `analysis_options.yaml` | Dart analysis and Project |
| Warnings | `dart analyze --fatal-infos`; no warning is accepted | Dart analysis and Project |
| Tests | `dart test`; every new behavior comes with a test | Project |
| Dependencies | `pubspec.lock` versioned in applications and kept out of the repository in packages | Dart pub |
| Suppressions | `// ignore:` and `// ignore_for_file:` are forbidden; the root cause is fixed | Project |

## 7. Verification

```bash
dart format -o none --set-exit-if-changed .   # Formatting
dart analyze --fatal-infos                    # Static analysis
dart test                                     # Tests
```

## 8. Configuration Files

The reference file is in the `contributing/` folder of the `insper-riscv/.github` repository.

| File | Content | How to use |
| :--- | :--- | :--- |
| `analysis_options.dart.yaml` | `lints/recommended`, the three strict modes and `page_width: 80` | Copied to the root of the package as `analysis_options.yaml` |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
