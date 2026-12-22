# Security Policy

🌐 [Português](SECURITY.md) · [English](SECURITY.en.md)

This policy applies to every repository of the `insper-riscv` organization.

## 1. Supported Versions

| Version | Supported |
| :--- | :--- |
| Latest published version of each repository (`main`) | Yes |
| Earlier versions | No |

## 2. How to Report a Vulnerability

Reports are private and made through GitHub, without opening a public issue.

1. Open the affected repository and go to the **Security** tab.
2. Choose **Report a vulnerability**.
3. Describe the component, the version, the steps to reproduce and the impact.

A report that spans more than one repository goes to the repository closest to the cause, naming the others.

## 3. What to Expect

| Step | Target time |
| :--- | :--- |
| Acknowledgement of receipt | 7 calendar days |
| Assessment and reply with the classification | 30 calendar days |
| Published fix | Depends on severity, agreed in the report itself |

Public disclosure happens after the fix, by agreement with the reporter.

## 4. Scope

| In scope | Out of scope |
| :--- | :--- |
| Code, workflows, images and tools of the organization repositories | Third-party components (report to the upstream project) |
| Secrets exposed in the history | Attacks that need physical access to the board |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](LICENSE).
