# Contribution Guide: Markdown

🌐 [Português](../pt-br/markdown.md) · [English](../en/markdown.md)

This guide defines the mandatory rules for every `.md` file in the repositories of the organization (README, CONTRIBUTING, AUTHORS, technical documentation and usage guides).

## 1. Origin of the Rules

| Source | What it defines here | Reference |
| :--- | :--- | :--- |
| CommonMark and GitHub Flavored Markdown | The accepted syntax (headings, lists, tables, code blocks) | [commonmark.org](https://commonmark.org/) and [github.github.com/gfm](https://github.github.com/gfm/) |
| Project | Structure, punctuation and content of the documents | This guide |

## 2. Structure

| Rule | Specification |
| :--- | :--- |
| Mirrored versions | Every `README`, `CONTRIBUTING` and `AUTHORS` exists in Portuguese (`*.md`) and in English (`*.en.md`), with the same content |
| Language selector | Every `README` and `CONTRIBUTING` carries `🌐 [Português](...) · [English](...)` at the top, with links to both versions |
| Footer | Every `.md` file ends with the copyright and the link to `LICENSE` |
| Title | A single `#` per file, on the first line; sections use `##` and `###` |
| Sections | Every section from `##` on is numbered (`## 1.`, `### 1.1.`, `## 2.`), in logical reading order, each one building on the previous |
| Cross-references | They use the section number ("see section 3"), and when a section is renumbered, every reference to it is reviewed |
| Code blocks | Always with the language after the three backticks (` ```bash `) |
| Tables | Header followed by the `| :--- | :--- |` line, with the first column of each row describing the item |

## 3. Punctuation

Punctuation reflects the logical relation between the parts of the sentence.

| Mark | When to use |
| :--- | :--- |
| `,` | Same clause, with a light aside |
| `;` | Two independent, related clauses |
| `.` | A real break between distinct ideas |
| `:` | What follows defines or details what came before |

| Rule | Specification |
| :--- | :--- |
| Em dash | Forbidden (`—`) in prose, tables and code comments; the punctuation from the table above is used |
| Colon | At most one `:` per sentence or table cell; the rule does not apply to code, URLs, times, key-value pairs in a code block and the bold label that opens a paragraph |

## 4. Content

| Rule | Specification |
| :--- | :--- |
| Behavior described | The text describes the operation performed. The name of an internal function, file or module explains nothing by itself; the exception is names that are the documented data itself (formats, fields, commands the user types, endpoints) |
| Definitions in the document | Every term the document uses is defined in it, in an earlier section; a link to another `.md` serves as "see also" and never as the definition of the term |
| No redundancy | A sentence after a table, equation or rule already stated brings new information and does not restate the previous one |
| Visual structure | Formulas in LaTeX (`$$ ... $$` or `$ ... $`), parallel items in a table, steps in a numbered list and real data in a code block, instead of running prose |
| No counting | No text says "this is one of N documents"; an open reference ("see also") is used |
| No history | The document describes the current state, with no "before", "was removed" or "started to"; history stays in `git log`, except in a changelog |
| No status | Architecture and contract documents do not list pending items ("not yet", "to be confirmed"); they go in a document of their own for pending work |
| Usage guide | It instructs what to do, in what order and the effect of each step or option, without justifying the choice of method or comparing alternatives |

## 5. Verification

Before the pull request, each changed `.md` goes through these checks.

| Check | How |
| :--- | :--- |
| Em dash | `grep -n '—' file.md` with no matches |
| Mirror | The `*.md` and `*.en.md` pair has the same number of sections, tables and code blocks |
| Sections | All sections from `##` on numbered and in sequence |
| Footer and selector | Present in every file that section 2 requires |
| Review | A sentence-by-sentence reread against the content rules of section 4, especially history, status, redundancy and internal names |
| Tree | `riscv-tools --root . check-tree` checks that the mandatory files at the root exist |

## 6. Configuration Files

The reference file is in the `contributing/referencias/markdown/` folder of the `insper-riscv/.github` repository.

| File | Content | How to use |
| :--- | :--- | :--- |
| `markdown.yaml` | The rules the Markdown verifier checks and the files it ignores | Read by `riscv-tools check-guides` |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
