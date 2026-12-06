# Guia de Contribuição: C++

🌐 [Português](../pt-br/cpp.md) · [English](../en/cpp.md)

Este guia define as regras obrigatórias para todo código C++ dos repositórios da organização. Ele segue as mesmas convenções do [guia de C](c.md) e acrescenta o que é próprio da linguagem. O código é escrito sob a norma **ISO/IEC 14882:2024 (C++23)** e compilado com `-std=gnu++23`, que é o C++23 mais as extensões do GCC.

## 1. Norma e Compilação

| Regra | Especificação |
| :--- | :--- |
| Norma da linguagem | C++23 com extensões do GCC (`-std=gnu++23`) em todos os arquivos `.cpp`, `.cc` e `.hpp` |
| Avisos | `-Wall -Wextra -Werror`; nenhum aviso é aceito, e o `-Wpedantic` não entra pelo mesmo motivo do guia de C |
| Tipos de largura fixa | `<cstdint>` (`std::uint32_t`, `std::int32_t`, `std::uintptr_t`) em vez de `int`, `unsigned` e `long` sempre que a largura importa |
| Constantes | `constexpr` e `enum class` no lugar de `#define`; `#define` só onde um `.S` ou um `#if` lê o valor, com um comentário que diga o motivo |
| Atributos | Sintaxe padrão (`[[nodiscard]]`, `[[maybe_unused]]`, `[[noreturn]]`, `[[fallthrough]]`) no lugar de `__attribute__` |
| Ponteiros | Sem `new` e `delete` diretos; a posse de memória passa por `std::unique_ptr`, contêineres ou objetos com escopo |
| Conversões | `static_cast`, `std::bit_cast` e semelhantes; conversão no estilo C proibida |
| Exceções e RTTI | Em código embarcado para o RISC-V, compilar com `-fno-exceptions` e `-fno-rtti`, e tratar erros por valor de retorno (`std::expected`) |
| Extensões do compilador | Só com um comentário que diga por que a norma não oferece equivalente |

## 2. Nomenclatura e Comentários

| Elemento | Convenção |
| :--- | :--- |
| Arquivos | Letras minúsculas com sublinhado, como no [guia de C](c.md), seção 2 |
| Classes, estruturas, enumerações e aliases de tipo | `PascalCase`, sem sufixo `_t` |
| Funções e métodos | `PascalCase` |
| Variáveis, parâmetros e membros de `struct` | `snake_case` |
| Membros de dados de classe | `snake_case` com sufixo `_` |
| Constantes e enumeradores | `k` seguido de `PascalCase` |
| Namespaces | `snake_case` |
| Macros | `UPPER_SNAKE_CASE`, com um prefixo do projeto |
| Comentários | Em português; cada classe, função, variável global e constante recebe um comentário descritivo imediatamente acima da declaração |

## 3. Ferramentas e Verificação

| Regra | Especificação |
| :--- | :--- |
| Formatação | A mesma do [guia de C](c.md), seção 3 (preset Google, 4 espaços, 80 colunas), com o mesmo `.clang-format`, que no C++ também alinha os `public:` e `private:` à classe |
| Análise estática | `clang-tidy` com o `.clang-tidy` de referência da organização (nomenclatura do Google), tratando todo aviso como erro |
| Testes | Todo comportamento novo acompanha um teste |
| Supressões | `// NOLINT` e `#pragma` de silenciar aviso são proibidos; a causa raiz é corrigida |

```bash
uvx clang-format --dry-run --Werror $(git ls-files '*.cpp' '*.hpp')   # Formatação
clang-tidy --warnings-as-errors='*' src/*.cpp         # Análise estática
```

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
