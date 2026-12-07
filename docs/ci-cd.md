# CI/CD Automation & GitHub Actions

`alist-freebsd` relies on fully automated GitHub Actions workflows to maintain synchronization with upstream Alist releases, compile binaries for FreeBSD, manage releases, and clean up workflow artifacts.

---

## 1. Workflows Overview

| Workflow File | Purpose | Trigger |
| --- | --- | --- |
| `build.yml` | Fetches upstream Alist and Alist-web, builds FreeBSD binary via cross-compilation, creates GitHub Release | Daily Cron (`0 0 * * *`) / Manual Dispatch |
| `cleanup_all_actions.yml` | Cleans up historical workflow runs and storage | Manual / Scheduled |
| `cleanup_failed_actions.yml` | Prunes failed workflow runs | Scheduled |

---

## 2. Build Pipeline Details (`build.yml`)

1. **Environment Setup**: Provisions Ubuntu runner, installs wget and gawk.
2. **Sysroot Extraction**: Downloads official FreeBSD 15.1 release `base.txz` and sets up `/opt/freebsd`.
3. **Upstream Synchronization**: Dynamically queries GitHub API for the latest upstream Alist release tag.
4. **Compilation**: Clones upstream source, unpacks `alist-web` distribution assets into `public/`, and executes `build.sh`.
5. **Release Publishing**: Automatically creates a GitHub release matching the upstream version tag and attaches the compiled FreeBSD binary.
