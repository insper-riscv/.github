# Contribution Guide: C

🌐 [Português](../pt-br/c.md) · [English](../en/c.md)

This guide defines the mandatory rules for all C code in the repositories of the organization (test programs, runtime and fixtures). The code is written under the **ISO/IEC 9899:2024 (C23)** standard and compiled with `-std=gnu23`, which is C23 plus the GCC extensions. Where the standard has an equivalent, it is preferred over the extension.

## 1. Standard and Compilation

| Rule | Specification |
| :--- | :--- |
| Language standard | C23 with GCC extensions (`-std=gnu23`) in all `.c` and `.h` files |
| Warnings | `-Wall -Wextra -Werror`; no warning is accepted. `-Wpedantic` is not used, because it would reject the extensions that `gnu23` allows |
| Execution environment | Hosted, with picolibc, without `-ffreestanding`; `main` returns to crt0, which calls `exit`; bare-metal code in a freestanding environment depends only on the headers that the standard guarantees |
| Fixed-width types | `<stdint.h>` (`uint32_t`, `int32_t`, `uintptr_t`) instead of `int`, `unsigned` and `long` whenever the width matters; `int` is kept for counters and return codes |
| C23 keywords | `bool`, `true`, `false`, `nullptr`, `constexpr`, `alignas`, `static_assert` without a message and `typeof`; no `<stdbool.h>`, no `<stdalign.h>` and no `NULL` |
| Attributes | Standard syntax (`[[nodiscard]]`, `[[maybe_unused]]`, `[[noreturn]]`, `[[fallthrough]]`, `[[deprecated]]`) in place of `__attribute__`; `[[gnu::...]]` only where the standard has no equivalent, with a comment stating the reason |
| Constants | `static constexpr` with a fixed-width type in place of a numeric `#define`; `enum : uint32_t` for groups of masks and addresses; binary literals (`0b1010`) and separators (`1'000'000`) are allowed |
| `#define` that remains | Only where a `.S` or an `#if` reads the value, where the pointer points to a fixed address or where the file is generated; each one carries a comment with the reason |

## 2. Naming and Comments

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Files | Lowercase letters with underscores (`kbd_queue.c`) | Google guide |
| Types (`struct`, `union`, `enum` and `typedef`) | `PascalCase`, with no `_t` suffix (`KbdState`) | Google guide |
| Functions | `PascalCase` (`KbdPush`) | Google guide |
| Variables, parameters and `struct` members | `snake_case` (`queue_head`) | Google guide |
| Constants (`constexpr` and global `const`) | `k` followed by `PascalCase` (`kQueueSize`) | Google guide |
| Enumerators | `k` followed by `PascalCase` (`kModeIdle`) | Google guide |
| Macros | `UPPER_SNAKE_CASE`, with a project prefix (`KBD_BASE`) | Google guide |
| Language | Identifiers in English | Project |
| Forbidden | Aliases of `<stdint.h>` (such as `u32`) and names that POSIX reserves (such as `LINE_MAX`) | Project |
| Comments | In Portuguese; each function, global variable, constant and macro gets a descriptive comment immediately above the declaration | Project |

Naming is checked by `clang-tidy` (`readability-identifier-naming`), with the organization's [reference file](../referencias/c-cpp/.clang-tidy) copied to the root of each repository as `.clang-tidy`.

```bash
uvx clang-tidy --warnings-as-errors='*' $(git ls-files '*.c') -- -std=gnu23   # Checks the names
```## 3. Formatting

The formatting style is Google's, as implemented by the `Google` preset of `clang-format`, with two changes: **4 spaces** of indentation instead of 2, and **80 columns** of width. Naming, also from Google, is in section 2.

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Base | `BasedOnStyle: Google` | `clang-format` preset |
| Indentation | 4 spaces per level; tabs forbidden | Project (the preset uses 2) |
| Line width | 80 columns | Google preset |
| Braces | On the same line as the declaration, including on functions (K&R style, `BreakBeforeBraces: Attach`) | Google preset |
| Line continuation | 4 spaces | Google preset |
| `case` labels | Indented inside the `switch` | Google preset |
| Pointers | The `*` next to the type (`uint8_t* p`) | Google preset |
| Mandatory braces | Every `if`, `else`, `for` and `while` takes braces, even with a single statement (`InsertBraces: true`), without the exception Google gives to a short one-line `if` | Google guide |
| `#include` | In groups separated by a blank line (related header, system headers, then project headers), each group in alphabetical order, as the `clang-format` Google preset sorts them | Google guide |
| Comments | `//` or `/* */`, with `//` preferred and one style per file | Google guide |

The `.clang-format` file at the root of each repository has this content, and the organization's [reference file](../referencias/c-cpp/.clang-format) is the source.

```yaml
BasedOnStyle: Google
IndentWidth: 4
AccessModifierOffset: -4
ColumnLimit: 80
InsertBraces: true
```

To check the formatting, and to apply it with `-i`, `clang-format` is run through `uvx`.

```bash
uvx clang-format --dry-run --Werror $(git ls-files '*.c' '*.h')   # Check
uvx clang-format -i $(git ls-files '*.c' '*.h')                   # Apply
```

## 4. Behavior the Standard Does Not Define

| Topic | Rule |
| :--- | :--- |
| MMIO registers | The address is an integer constant converted to a `volatile` pointer of the register width, always aligned to that width, in a macro or in a `static inline` function that is unique per register |
| Misaligned access | Undefined in C; a test that measures misaligned access uses an explicit instruction (`lw`, `sw`) in `__asm__ volatile`, never a pointer |
| Shifts | A negative count, or one greater than or equal to the width, is undefined; `>>` of a negative value only appears in a test that measures the `sra` instruction, with a comment citing the clause; the other shifts use an unsigned operand |
| Aliasing and effective type | Only character types access any object; half-word reads over data written as a word go through an explicit instruction (`lh`, `lhu`, `sh`) |
| Writing to a `const` object | Undefined; a test that needs to write to the instruction memory uses an explicit instruction and reads back through a `volatile` pointer |
| Function pointer | The conversion goes through `uintptr_t`; direct conversion of an object pointer to a function pointer is not defined |
| Pointer subtraction | Only between elements of the same array; the size of a block comes from a constant, not from the difference of two symbols |
| `alignas` and `static_assert` | Every structure offset that the assembly reads at a fixed position has a `static_assert` with `offsetof` |

## 5. Compiler Extensions

`-std=gnu23` allows the GCC extensions, and the standard remains the first choice. An extension only enters when the standard has no equivalent, with a comment stating the reason. `__asm__` is restricted to instructions that C does not express (CSR read, `fence.i`, and the `lh`, `lhu`, `sh`, `lw` and `sw` that the test measures) and to the instruction memory update routine. The `[[gnu::...]]` attributes and the `__builtin_*` functions follow the same rule; for the unreachable end of a path, `unreachable()` from `<stddef.h>` is used.

The reference standard is [ISO/IEC 9899:2024](https://www.iso.org/standard/82075.html). In academic work, cite it with the BibTeX entry below.

```bibtex
@misc{iso9899,
  title        = {Information technology, Programming languages, C},
  author       = {{ISO/IEC}},
  year         = {2024},
  note         = {ISO/IEC 9899:2024 (C23)},
  howpublished = {\url{https://www.iso.org/standard/82075.html}}
}
```

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
