# Contribution Guide: C++

🌐 [Português](../pt-br/cpp.md) · [English](../en/cpp.md)

This guide defines the mandatory rules for all C++ code in the repositories of the organization. It follows the same conventions as the [C guide](c.md) and adds what is specific to the language. The code is written under the **ISO/IEC 14882:2024 (C++23)** standard and compiled with `-std=gnu++23`, which is C++23 plus the GCC extensions.

## 1. Standard and Compilation

| Rule | Specification |
| :--- | :--- |
| Language standard | C++23 with GCC extensions (`-std=gnu++23`) in all `.cpp`, `.cc` and `.hpp` files |
| Warnings | `-Wall -Wextra -Werror`; no warning is accepted, and `-Wpedantic` is not used for the same reason as in the C guide |
| Fixed-width types | `<cstdint>` (`std::uint32_t`, `std::int32_t`, `std::uintptr_t`) instead of `int`, `unsigned` and `long` whenever the width matters |
| Constants | `constexpr` and `enum class` in place of `#define`; `#define` only where a `.S` or an `#if` reads the value, with a comment stating the reason |
| Attributes | Standard syntax (`[[nodiscard]]`, `[[maybe_unused]]`, `[[noreturn]]`, `[[fallthrough]]`) in place of `__attribute__` |
| Pointers | No direct `new` and `delete`; memory ownership goes through `std::unique_ptr`, containers or scoped objects |
| Conversions | `static_cast`, `std::bit_cast` and similar; C-style casts are forbidden |
| Exceptions and RTTI | In embedded code for RISC-V, compile with `-fno-exceptions` and `-fno-rtti`, and handle errors through return values (`std::expected`) |
| Compiler extensions | Only with a comment stating why the standard offers no equivalent |

## 2. Naming and Comments

| Element | Convention |
| :--- | :--- |
| Files | Lowercase letters with underscores, as in the [C guide](c.md), section 2 |
| Classes, structures, enumerations and type aliases | `PascalCase`, with no `_t` suffix |
| Functions and methods | `PascalCase` |
| Variables, parameters and `struct` members | `snake_case` |
| Class data members | `snake_case` with a `_` suffix |
| Constants and enumerators | `k` followed by `PascalCase` |
| Namespaces | `snake_case` |
| Macros | `UPPER_SNAKE_CASE`, with a project prefix |
| Comments | In Portuguese; each class, function, global variable and constant gets a descriptive comment immediately above the declaration |

## 3. Tools and Verification

| Rule | Specification |
| :--- | :--- |
| Formatting | The same as the [C guide](c.md), section 3 (Google preset, 4 spaces, 80 columns), with the same `.clang-format`, which in C++ also aligns `public:` and `private:` with the class |
| Static analysis | `clang-tidy` with the organization reference `.clang-tidy` (Google naming), treating every warning as an error |
| Tests | Every new behavior comes with a test |
| Suppressions | `// NOLINT` and warning-silencing `#pragma` are forbidden; the root cause is fixed |

```bash
uvx clang-format --dry-run --Werror $(git ls-files '*.cpp' '*.hpp')   # Formatting
clang-tidy --warnings-as-errors='*' src/*.cpp         # Static analysis
```

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
