# Guia de Contribuição: Dockerfile

🌐 [Português](../pt-br/dockerfile.md) · [English](../en/dockerfile.md)

Este guia define as regras obrigatórias para todo Dockerfile dos repositórios da organização. As regras vêm das boas práticas de construção do Docker e da folha de segurança do OWASP, com as Docker Hardened Images (DHI) como base, e a coluna **Origem** diz de qual fonte cada regra vem.

## 1. Origem das Regras

| Fonte | O que define aqui | Referência |
| :--- | :--- | :--- |
| Docker, Building best practices | Construção da imagem (estágios, camadas, `COPY`, `apt-get`, `CMD`, `WORKDIR`, `USER`) | [docs.docker.com/build/building/best-practices](https://docs.docker.com/build/building/best-practices/) |
| OWASP Docker Security Cheat Sheet | Segurança da imagem e da execução (usuário, segredos, privilégios) | [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) |
| Docker Hardened Images | Imagens base mínimas e mantidas pelo Docker | [docs.docker.com/dhi](https://docs.docker.com/dhi/) |
| Hadolint | Análise estática do Dockerfile, que usa o ShellCheck nas instruções `RUN` | [github.com/hadolint/hadolint](https://github.com/hadolint/hadolint) |
| Projeto | Regras da organização que as fontes acima não definem | Este guia |

## 2. Imagem Base

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Base | Uma Docker Hardened Image (`dhi.io/<imagem>:<tag>`) sempre que existe para a ferramenta; sem ela, uma imagem oficial mínima | DHI e Docker |
| Acesso | `docker login dhi.io` antes de puxar a imagem, com a conta Docker, um token de acesso ou o OIDC do GitHub Actions | DHI |
| Estágios | Multi-stage; o estágio de construção usa a variante `-dev` (com shell, compiladores e gerenciador de pacotes), e o estágio final usa a variante de execução (sem shell nem gerenciador de pacotes) | DHI e Docker |
| Tags | Flutuantes, como `latest`, nas imagens da DHI e nas imagens internas da organização (`ghcr.io/insper-riscv/*:latest`), para receber as funcionalidades, as correções e as atualizações de segurança novas; nenhum digest fixado | Projeto |
| Base `ubuntu` | Fixada na série LTS (`ubuntu:26.04`), e trocada só quando sair a LTS seguinte; cada versão fixada tem o motivo documentado no repositório | Projeto |
| Ferramentas instaladas | A versão de cada ferramenta que a receita instala fica declarada num `ARG` no topo da receita | Projeto |
| Atualização | `docker build --pull`, para a base ser puxada de novo | Docker |

## 3. Construção

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Receitas | Uma imagem por ferramenta, cada uma no seu próprio Dockerfile, numa pasta com o nome da ferramenta | Projeto |
| Arquivos | `COPY` no lugar de `ADD`, que fica só para URL remota ou extração de `tar` | Docker, OWASP e Hadolint |
| Pacotes | `apt-get update` e `apt-get install` no mesmo `RUN`, com `--no-install-recommends` e com as listas de `/var/lib/apt/lists/` removidas no fim | Docker e Hadolint |
| Instalação por script | `curl` encadeado direto num interpretador (`curl ... \| sh`) é proibido | OWASP |
| Binários de terceiros | Copiados de uma imagem oficial com `COPY --from` ou baixados com o checksum SHA-256 conferido (`sha256sum -c`) antes do uso | Projeto |
| Dependências | Instaladas com o lockfile congelado (`uv sync --frozen`, `--frozen-lockfile`), sem resolver versões durante o build | Projeto |
| Camadas | Ordenadas pela frequência de mudança, com a cópia das dependências antes da cópia do código | Docker |
| Comandos | `CMD` e `ENTRYPOINT` na forma de lista JSON | Docker e Hadolint |
| Diretório de trabalho | `WORKDIR` com caminho absoluto | Docker e Hadolint |
| Contexto | `.dockerignore` exclui `.git`, `.env*`, ambientes virtuais, caches e a pasta de testes | Docker |
| Comentários | Em português, descrevendo o que cada etapa produz | Projeto |

## 4. Usuário e Execução

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Usuário | O estágio final tem `USER` sem privilégios, com UID e GID fixos; ficam de fora as imagens `FROM scratch` (só arquivos) e as imagens de CI, que rodam como root dentro do job | Docker, OWASP e Projeto |
| Privilégios | `--security-opt=no-new-privileges` na execução, e `--cap-drop all` com só as capacidades necessárias | OWASP |
| Verificação de saúde | `HEALTHCHECK` em toda imagem de serviço | Projeto |
| Depuração | O estágio final não ganha shell nem ferramentas de depuração; a depuração usa a variante `-dev` num contêiner à parte | DHI |

## 5. Segredos

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Em camadas | Nunca em `ARG`, `ENV` ou `COPY` seguido de remoção, porque o valor fica numa camada da imagem | OWASP, Docker e Hadolint |
| No build | Pelo `RUN --mount=type=secret,id=<id>` do BuildKit | OWASP |

## 6. Verificação

| Regra | Especificação | Origem |
| :--- | :--- | :--- |
| Construção | A imagem de uma receita alterada precisa construir com o comando documentado na página dela | Projeto |
| Análise estática | `hadolint` sem avisos, com o `.hadolint.yaml` de referência da organização (`contributing/referencias/dockerfile/`), que desativa só a `DL3008` (versão fixa nos pacotes do `apt-get`), porque as imagens seguem os pacotes mais novos | Hadolint e Projeto |
| Supressões | `# hadolint ignore=` é proibido; a causa raiz é corrigida | Projeto |

```bash
docker run --rm -i -v "$PWD/.hadolint.yaml:/.config/hadolint.yaml" hadolint/hadolint < Dockerfile   # Análise estática
docker build --pull .                               # Construção
```

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../../LICENSE).
