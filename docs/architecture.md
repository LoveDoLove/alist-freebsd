# Architecture & Technical Design

This document details the architecture and technical design of **alist-freebsd**, outlining how upstream Alist is cross-compiled for FreeBSD on Linux infrastructure.

---

## 1. System Overview

Alist is a powerful file list program supporting multiple storage providers, written in Go with a Vue-based frontend (`alist-web`). While upstream Alist provides pre-compiled binaries for Linux, Windows, and macOS, native FreeBSD binaries require specialized cross-compilation with CGO enabled (due to SQLite or driver dependencies).

`alist-freebsd` bridges this gap by providing:
1. A robust cross-compilation wrapper (`build.sh`) leveraging Clang and FreeBSD userland sysroot.
2. Automated daily CI builds via GitHub Actions (`.github/workflows/build.yml`) that track upstream releases.
3. Automated release publishing and cleanup pipelines.

---

## 2. Cross-Compilation Pipeline

### The Challenge
Compiling Go code with CGO (`CGO_ENABLED=1`) for a target operating system (`GOOS=freebsd`) on a host running Linux requires target headers, libraries, and a compatible C compiler (Clang) configured with the correct target triple and sysroot.

### The Solution (`build.sh`)
The compilation script performs the following sequence:

1. **Metadata Harvesting**:
   - Captures current timestamp (`BuiltAt`), Go compiler version (`GoVersion`), git commit hash (`GitCommit`), and release version tags.
   - Automatically queries the GitHub API for the latest `alist-web` version to ensure frontend assets stay synchronized.

2. **Linker Flags Injection (`ldflags`)**:
   Injects build metadata into upstream Alist internal packages (`github.com/alist-org/alist/v3/internal/conf`):
   - `-w -s`: Strips debugging symbols to minimize binary size.
   - `-X 'github.com/alist-org/alist/v3/internal/conf.BuiltAt=...'`
   - `-X 'github.com/alist-org/alist/v3/internal/conf.GoVersion=...'`
   - `-X 'github.com/alist-org/alist/v3/internal/conf.GitAuthor=...'`
   - `-X 'github.com/alist-org/alist/v3/internal/conf.GitCommit=...'`
   - `-X 'github.com/alist-org/alist/v3/internal/conf.Version=...'`
   - `-X 'github.com/alist-org/alist/v3/internal/conf.WebVersion=...'`

3. **Environment Configuration**:
   ```bash
   export CGO_ENABLED=1
   export CC="clang --target=x86_64-unknown-freebsd14.1 --sysroot=/opt/freebsd"
   export GOOS=freebsd
   go build -ldflags="$ldflags" -tags=jsoniter .
   ```

---

## 3. Automation & CI/CD Architecture

The GitHub Actions workflow (`.github/workflows/build.yml`) operates as follows:

1. **Trigger**: Runs on a daily cron schedule (`0 0 * * *`) or via manual workflow dispatch.
2. **Sysroot Provisioning**: Downloads official FreeBSD 15.1 base release archive (`base.txz`) from FreeBSD mirrors and extracts it to `/opt/freebsd`.
3. **Upstream Retrieval**: Fetches the latest stable tag of upstream `alist` and `alist-web`, embedding the frontend `dist` assets into `alist/public`.
4. **Compilation & Release**: Executes `build.sh`, producing a standalone `alist` binary optimized for FreeBSD, and publishes it to GitHub Releases using `softprops/action-gh-release`.
