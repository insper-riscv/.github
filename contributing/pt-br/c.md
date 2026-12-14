# Guia de Contribuição: C

🌐 [Português](../pt-br/c.md) · [English](../en/c.md)

Este guia define as regras obrigatórias para todo código C dos repositórios da organização (programas de teste, runtime e fixtures). O código é escrito sob a norma **ISO/IEC 9899:2024 (C23)** e compilado com `-std=gnu23`, que é o C23 mais as extensões do GCC. Onde a norma tem um equivalente, ele é preferido à extensão.

## 1. Norma e Compilação

| Regra | Especificação |
| :--- | :--- |
| Norma da linguagem | C23 com extensões do GCC (`-std=gnu23`) em todos os arquivos `.c` e `.h` |
| Avisos | `-Wall -Wextra -Werror`; nenhum aviso é aceito. O `-Wpedantic` não entra, porque ele reprovaria as extensões que o `gnu23` permite |
| Ambiente de execução | Hospedado, com a picolibc, sem `-ffreestanding`; o `main` retorna ao crt0, que chama `exit`; código bare-metal em ambiente freestanding depende só dos cabeçalhos que a norma garante |
| Tipos de largura fixa | `<stdint.h>` (`uint32_t`, `int32_t`, `uintptr_t`) em vez de `int`, `unsigned` e `long` sempre que a largura importa; `int` fica para contadores e códigos de retorno |
| Palavras-chave de C23 | `bool`, `true`, `false`, `nullptr`, `constexpr`, `alignas`, `static_assert` sem mensagem e `typeof`; sem `<stdbool.h>`, sem `<stdalign.h>` e sem `NULL` |
| Atributos | Sintaxe padrão (`[[nodiscard]]`, `[[maybe_unused]]`, `[[noreturn]]`, `[[fallthrough]]`, `[[deprecated]]`) no lugar de `__attribute__`; `[[gnu::...]]` só onde a norma não tem equivalente, com um comentário que diga o motivo |
| Constantes | `static constexpr` com tipo de largura fixa no lugar de `#define` numérico; `enum : uint32_t` para grupos de máscaras e endereços; literais binários (`0b1010`) e separadores (`1'000'000`) são permitidos |
| `#define` que permanece | Só onde um `.S` ou um `#if` lê o valor, onde o ponteiro aponta para um endereço fixo ou onde o arquivo é gerado; cada um traz um comentário com o motivo |

## 2. Nomenclatura e Comentários

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Arquivos | Letras minúsculas com sublinhado (`kbd_queue.c`) | Guia do Google |
| Tipos (`struct`, `union`, `enum` e `typedef`) | `PascalCase`, sem sufixo `_t` (`KbdState`) | Guia do Google |
| Funções | `PascalCase` (`KbdPush`) | Guia do Google |
| Variáveis, parâmetros e membros de `struct` | `snake_case` (`queue_head`) | Guia do Google |
| Constantes (`constexpr` e `const` globais) | `k` seguido de `PascalCase` (`kQueueSize`) | Guia do Google |
| Enumeradores | `k` seguido de `PascalCase` (`kModeIdle`) | Guia do Google |
| Macros | `UPPER_SNAKE_CASE`, com um prefixo do projeto (`KBD_BASE`) | Guia do Google |
| Idioma | Identificadores em inglês | Projeto |
| Proibido | Aliases de `<stdint.h>` (como `u32`) e nomes que o POSIX reserva (como `LINE_MAX`) | Projeto |
| Comentários | Em português; cada função, variável global, constante e macro recebe um comentário descritivo imediatamente acima da declaração | Projeto |

A nomenclatura é conferida pelo `clang-tidy` (`readability-identifier-naming`), com o [arquivo de referência](../referencias/c-cpp/.clang-tidy) da organização copiado para a raiz de cada repositório como `.clang-tidy`.

```bash
uvx clang-tidy --warnings-as-errors='*' $(git ls-files '*.c') -- -std=gnu23   # Confere os nomes
```## 3. Formatação

O estilo de formatação é o do Google, na implementação do preset `Google` do `clang-format`, com duas mudanças: **4 espaços** de indentação no lugar de 2, e **80 colunas** de largura. A nomenclatura, também do Google, está na seção 2.

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Base | `BasedOnStyle: Google` | Preset do `clang-format` |
| Indentação | 4 espaços por nível; tabulações proibidas | Projeto (o preset usa 2) |
| Largura de linha | 80 colunas | Preset Google |
| Chaves | Na mesma linha da declaração, inclusive nas funções (estilo K&R, `BreakBeforeBraces: Attach`) | Preset Google |
| Continuação de linha | 4 espaços | Preset Google |
| Rótulos de `case` | Indentados dentro do `switch` | Preset Google |
| Ponteiros | O `*` junto ao tipo (`uint8_t* p`) | Preset Google |
| Chaves obrigatórias | Todo `if`, `else`, `for` e `while` leva chaves, mesmo com uma instrução só (`InsertBraces: true`), sem a exceção que o Google dá ao `if` curto de uma linha | Guia do Google |
| `#include` | Em grupos separados por linha em branco (cabeçalho relacionado, cabeçalhos de sistema, depois os do projeto), cada grupo em ordem alfabética, como o preset Google do `clang-format` ordena | Guia do Google |
| Comentários | `//` ou `/* */`, com `//` preferido e um estilo só por arquivo | Guia do Google |

O arquivo `.clang-format` na raiz de cada repositório tem este conteúdo, e o [arquivo de referência](../referencias/c-cpp/.clang-format) da organização é a fonte.

```yaml
BasedOnStyle: Google
IndentWidth: 4
AccessModifierOffset: -4
ColumnLimit: 80
InsertBraces: true
```

Para conferir a formatação, e para aplicá-la com `-i`, usa-se o `clang-format` pelo `uvx`.

```bash
uvx clang-format --dry-run --Werror $(git ls-files '*.c' '*.h')   # Confere
uvx clang-format -i $(git ls-files '*.c' '*.h')                   # Aplica
```

## 4. Comportamento que a Norma não Define

| Tema | Regra |
| :--- | :--- |
| Registradores MMIO | O endereço é uma constante inteira convertida em ponteiro `volatile` da largura do registrador, sempre alinhado a essa largura, numa macro ou numa função `static inline` única por registrador |
| Acesso desalinhado | Indefinido em C; um teste que mede o acesso desalinhado usa instrução explícita (`lw`, `sw`) em `__asm__ volatile`, nunca ponteiro |
| Deslocamentos | Contagem negativa ou maior ou igual à largura é indefinida; o `>>` de valor negativo só aparece em teste que mede a instrução `sra`, com comentário que cite a cláusula; os demais deslocamentos usam operando sem sinal |
| Alias e tipo efetivo | Só os tipos caractere acessam qualquer objeto; leituras de meia palavra sobre dado escrito como palavra passam por instrução explícita (`lh`, `lhu`, `sh`) |
| Escrita em objeto `const` | Indefinida; o teste que precisa escrever na memória de instruções usa instrução explícita e lê de volta por ponteiro `volatile` |
| Ponteiro para função | A conversão passa por `uintptr_t`; a conversão direta de ponteiro para objeto em ponteiro para função não é definida |
| Subtração de ponteiros | Só entre elementos do mesmo vetor; o tamanho de um bloco vem de uma constante, não da diferença de dois símbolos |
| `alignas` e `static_assert` | Todo deslocamento de estrutura que o assembly lê por posição fixa tem um `static_assert` com `offsetof` |

## 5. Extensões do Compilador

O `-std=gnu23` permite as extensões do GCC, e a norma continua sendo a primeira escolha. Uma extensão só entra quando a norma não tem equivalente, com um comentário que diga o motivo. O `__asm__` fica restrito a instruções que o C não expressa (leitura de CSR, `fence.i`, `lh`, `lhu`, `sh`, `lw` e `sw` que o teste mede) e à rotina de atualização da memória de instruções. Os atributos `[[gnu::...]]` e os `__builtin_*` seguem a mesma regra; para o fim de caminho inalcançável, usa-se `unreachable()` de `<stddef.h>`.

A norma de referência é a [ISO/IEC 9899:2024](https://www.iso.org/standard/82075.html). Em trabalhos acadêmicos, cite-a com a entrada BibTeX abaixo.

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

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
