# Contribution Guide: Dockerfile

🌐 [Português](../pt-br/dockerfile.md) · [English](../en/dockerfile.md)

This guide defines the mandatory rules for every Dockerfile in the repositories of the organization. The rules come from the Docker build best practices and the OWASP cheat sheet, with the Docker Hardened Images (DHI) as the base, and the **Origin** column says which source each rule comes from.

## 1. Origin of the Rules

| Source | What it defines here | Reference |
| :--- | :--- | :--- |
| Docker, Building best practices | Image construction (stages, layers, `COPY`, `apt-get`, `CMD`, `WORKDIR`, `USER`) | [docs.docker.com/build/building/best-practices](https://docs.docker.com/build/building/best-practices/) |
| OWASP Docker Security Cheat Sheet | Image and runtime security (user, secrets, privileges) | [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) |
| Docker Hardened Images | Minimal base images maintained by Docker | [docs.docker.com/dhi](https://docs.docker.com/dhi/) |
| Hadolint | Static analysis of the Dockerfile, which uses ShellCheck on the `RUN` instructions | [github.com/hadolint/hadolint](https://github.com/hadolint/hadolint) |
| Project | Organization rules that the sources above do not define | This guide |

## 2. Base Image

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Base | A Docker Hardened Image (`dhi.io/<image>:<tag>`) whenever one exists for the tool; without one, a minimal official image | DHI and Docker |
| Access | `docker login dhi.io` before pulling the image, with the Docker account, an access token or the OIDC of GitHub Actions | DHI |
| Stages | Multi-stage; the build stage uses the `-dev` variant (with shell, compilers and package manager), and the final stage uses the runtime variant (with no shell or package manager) | DHI and Docker |
| Tags | Floating, such as `latest`, on the DHI images and on the organization internal images (`ghcr.io/insper-riscv/*:latest`), to receive the new features, fixes and security updates; no pinned digest | Project |
| `ubuntu` base | Pinned to the LTS series (`ubuntu:26.04`), and changed only when the next LTS ships; every pinned version has its reason documented in the repository | Project |
| Installed tools | The version of each tool the recipe installs is declared in an `ARG` at the top of the recipe | Project |
| Update | `docker build --pull`, so the base is pulled again | Docker |

## 3. Construction

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Recipes | One image per tool, each in its own Dockerfile, in a folder named after the tool | Project |
| Files | `COPY` instead of `ADD`, which is kept only for a remote URL or `tar` extraction | Docker, OWASP and Hadolint |
| Packages | `apt-get update` and `apt-get install` in the same `RUN`, with `--no-install-recommends` and with the `/var/lib/apt/lists/` lists removed at the end | Docker and Hadolint |
| Script installation | `curl` piped straight into an interpreter (`curl ... \| sh`) is forbidden | OWASP |
| Third-party binaries | Copied from an official image with `COPY --from` or downloaded with the SHA-256 checksum verified (`sha256sum -c`) before use | Project |
| Dependencies | Installed with the frozen lockfile (`uv sync --frozen`, `--frozen-lockfile`), without resolving versions during the build | Project |
| Layers | Ordered by frequency of change, with the copy of the dependencies before the copy of the code | Docker |
| Commands | `CMD` and `ENTRYPOINT` in JSON list form | Docker and Hadolint |
| Working directory | `WORKDIR` with an absolute path | Docker and Hadolint |
| Context | `.dockerignore` excludes `.git`, `.env*`, virtual environments, caches and the tests folder | Docker |
| Comments | In Portuguese, describing what each step produces | Project |

## 4. User and Execution

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| User | The final stage has an unprivileged `USER`, with fixed UID and GID; `FROM scratch` images (files only) and CI images, which run as root inside the job, are excluded | Docker, OWASP and Project |
| Privileges | `--security-opt=no-new-privileges` at runtime, and `--cap-drop all` with only the needed capabilities | OWASP |
| Health check | `HEALTHCHECK` on every service image | Project |
| Debugging | The final stage gets no shell or debugging tools; debugging uses the `-dev` variant in a separate container | DHI |

## 5. Secrets

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| In layers | Never in `ARG`, `ENV` or `COPY` followed by removal, because the value stays in an image layer | OWASP, Docker and Hadolint |
| At build | Through the BuildKit `RUN --mount=type=secret,id=<id>` | OWASP |

## 6. Verification

| Rule | Specification | Origin |
| :--- | :--- | :--- |
| Build | The image of a changed recipe must build with the command documented on its page | Project |
| Static analysis | `hadolint` with no warnings, using the organization reference `.hadolint.yaml` (`contributing/referencias/dockerfile/`), which disables only `DL3008` (pinned versions in `apt-get` packages), because the images follow the newest packages | Hadolint and Project |
| Suppressions | `# hadolint ignore=` is forbidden; the root cause is fixed | Project |

```bash
docker run --rm -i -v "$PWD/.hadolint.yaml:/.config/hadolint.yaml" hadolint/hadolint < Dockerfile   # Static analysis
docker build --pull .                               # Build
```

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](../../LICENSE).
