# Contribution Guide: Flutter

🌐 [Português](../pt-br/flutter.md) · [English](../en/flutter.md)

This guide defines the mandatory rules for every Flutter application in the repositories of the organization. All the Dart code of the application follows the [Dart guide](dart.md), and this guide adds what is specific to Flutter. The **Origin** column says which source each rule comes from.

## 1. Origin of the Rules

| Source | What it defines here | Reference |
| :--- | :--- | :--- |
| Organization Dart guide | Style, formatting, documentation and analysis of all Dart code | [dart.md](dart.md) |
| `flutter_lints` package | Recommended lints for Flutter applications, packages and plugins | [pub.dev/packages/flutter_lints](https://pub.dev/packages/flutter_lints) |
| Flutter repository style guide | The framework own style, which an application may adopt but is not required to | [github.com/flutter/flutter](https://github.com/flutter/flutter/blob/main/docs/contributing/Style-guide-for-Flutter-repo.md) |
| Project | Organization rules that the sources above do not define | This guide |

## 2. Style

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Language | All the rules of the [Dart guide](dart.md) hold in the application code | Project |
| Flutter repository guide | Not adopted; it governs the framework code and its samples, and an application is not required to follow it | Flutter repository guide |

## 3. Analysis and Tests

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Lints | `include: package:flutter_lints/flutter.yaml` in `analysis_options.yaml`, with `flutter_lints` in `dev_dependencies` | `flutter_lints` |
| Strict modes | `strict-casts`, `strict-inference` and `strict-raw-types` always turned on, as in the Dart guide | Project |
| Tests | `flutter test` in the application, in place of `dart test` | Dart |
| Dependencies | `pubspec.lock` versioned | Dart pub |
| Generated files | `build/` and the generated platform folders go in `analyzer.exclude` | Project |
| Suppressions | `// ignore:` and `// ignore_for_file:` are forbidden; the root cause is fixed | Project |

## 4. Verification

The commands run in the `ghcr.io/insper-riscv/ci-flutter:latest` image, the same one as the CI.

```bash
dart format -o none --set-exit-if-changed .   # Formatting
dart analyze --fatal-infos                    # Static analysis
flutter test                                  # Tests
```

```bash
docker run --rm -v "$PWD":/workspace ghcr.io/insper-riscv/ci-flutter:latest flutter test
```

## 5. Configuration Files

The reference file is in the `contributing/referencias/flutter/` folder of the `insper-riscv/.github` repository.

| File | Content | How to use |
| :--- | :--- | :--- |
| `analysis_options.yaml` | `flutter_lints/flutter`, the three strict modes and `page_width: 80` | Copied to the root of the application |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
