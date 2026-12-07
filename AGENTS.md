# AGENTS.md — AI Coding Agents Guide for alist-freebsd

Welcome to **alist-freebsd**. This document serves as the primary technical guide for AI coding agents and human developers working on this repository.

---

## 1. Project Overview & Scope
`alist-freebsd` is a specialized build wrapper, cross-compilation pipeline, and release automation project designed to build [alist](https://github.com/alist-org/alist) (File List / Cloud Storage List Program) natively for **FreeBSD** operating systems from a Linux host environment (such as GitHub Actions CI or Linux development boxes).

### Key Components
- **`build.sh`**: The core cross-compilation script. It clones/downloads upstream `alist` and `alist-web`, injects build-time metadata (`ldflags` for version, commit, built time, Go version, web version), configures `CGO_ENABLED=1`, sets up Clang targeting FreeBSD (`x86_64-unknown-freebsd14.1` with sysroot `/opt/freebsd`), and compiles with `-tags=jsoniter`.
- **`.github/workflows/build.yml`**: Automated daily/manual CI pipeline that downloads the FreeBSD 15.1 base sysroot (`base.txz`), compiles `alist` for FreeBSD, and publishes official GitHub releases automatically tagged with upstream `alist` releases.
- **Cleanup Workflows**: Automated GitHub Actions to keep repository artifact storage clean.

---

## 2. Technical Architecture & Build Pipeline

### Cross-Compilation Strategy
Building Go binaries with CGO enabled for a non-native target OS (FreeBSD on Linux) requires:
1. **Sysroot**: FreeBSD userland headers and libraries extracted to `/opt/freebsd`.
2. **Toolchain**: Clang configured as the cross-compiler targeting `x86_64-unknown-freebsd14.1`.
3. **Environment Variables**:
   - `CGO_ENABLED=1`
   - `CC="clang --target=x86_64-unknown-freebsd14.1 --sysroot=/opt/freebsd"`
   - `GOOS=freebsd`

### Metadata Injection (`ldflags`)
The `build.sh` script dynamically queries upstream release tags and Git commits, injecting version info via Go linker flags (`-ldflags`):
- `BuiltAt`: Timestamp of compilation
- `GoVersion`: Go compiler version
- `GitAuthor`: Upstream maintainer (`Xhofe <i@nn.ci>`)
- `GitCommit`: Latest commit hash
- `Version`: Tag / version description
- `WebVersion`: Latest `alist-web` release version

---

## 3. Documentation Structure (`docs/`)
All detailed documentation is organized in the `docs/` directory:
- [[docs/architecture.md]]: Detailed technical design of the cross-compilation pipeline and build wrapper.
- [[docs/getting-started.md]]: Step-by-step installation, local building, and FreeBSD deployment guide.
- [[docs/ci-cd.md]]: Explanation of GitHub Actions automation workflows.
- [[docs/whitepaper.md]]: Comprehensive project whitepaper (vision, design philosophy, architecture, roadmap).

---

## 4. Development Guidelines for Agents
- **Strict Adherence to Actual Code**: Never invent features or modify `build.sh` or workflows without verifying compatibility with upstream `alist` v3 structures.
- **Minimalism & Precision**: Keep scripts and configuration clean, following POSIX shell standards for `build.sh`.
- **Bilingual Standards**: Maintain parity between English and Chinese documentation where applicable.
