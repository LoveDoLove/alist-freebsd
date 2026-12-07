# alist-freebsd Technical Whitepaper / 技术白皮书

---

## English Version

### 1. Vision & Mission
`alist-freebsd` bridges the gap between mainstream cloud storage directory solutions and enterprise-grade FreeBSD environments. While Alist has established itself as the leading file list program supporting multiple storage providers, FreeBSD users have historically lacked native, seamlessly updated binaries due to cross-compilation complexity with CGO. Our mission is to provide a robust, automated, zero-friction build and release pipeline that ensures FreeBSD users enjoy first-class, synchronized access to the latest Alist releases.

### 2. Design Philosophy
- **Fidelity to Upstream**: We maintain 100% architectural and functional compatibility with upstream [alist](https://github.com/alist-org/alist) v3. No custom modifications are introduced to core business logic.
- **Automation First**: Release synchronization, sysroot preparation, cross-compilation, and release tagging are fully automated via GitHub Actions.
- **Transparency & Reproducibility**: Every build script (`build.sh`) and CI workflow is completely open and reproducible on standard Linux runner environments.

### 3. Architecture & Core Concepts
- **Cross-Compilation Engine**: Leveraging Clang's target triplet (`x86_64-unknown-freebsd14.1`) combined with the official FreeBSD 15.1 sysroot (`base.txz`), allowing CGO-enabled Go compilation on Linux hosts.
- **Linker Injection (`ldflags`)**: Dynamically embeds build metadata (timestamp, go version, commit hash, web version) into Alist's internal configuration package.
- **Frontend Integration**: Automatically fetches and packs the latest `alist-web` distribution assets during the build sequence.

### 4. Technical Design
- **Environment Isolation**: The build process isolates cross-compilation variables (`CGO_ENABLED=1`, `GOOS=freebsd`, custom `CC` pointer).
- **Tag Parity**: Automatically mirrors upstream Alist release tags (`vX.Y.Z`), ensuring seamless version tracking and upgrade paths for FreeBSD administrators.

### 5. Roadmap & Future Direction
- Support for additional FreeBSD architectures (e.g., `aarch64 / ARM64`).
- Enhanced FreeBSD `rc.d` service integration and pkg port packaging.
- Automated security vulnerability scanning and dependency audits.

---

## 简体中文版

### 1. 项目愿景与使命
`alist-freebsd` 致力于弥合主流多云存储目录程序与企业级 FreeBSD 操作系统之间的生态鸿沟。虽然 Alist 已成为多存储支持领域的行业标准文件列表程序，但由于 CGO 交叉编译的复杂性，FreeBSD 用户长期以来缺乏原生、持续更新的官方二进制分发。我们的使命是提供一个稳健、全自动、零门槛的编译与发布管道，确保 FreeBSD 用户能够享受到与上游完全同步的最新 Alist 体验。

### 2. 设计理念
- **忠于上游**：与上游 [alist](https://github.com/alist-org/alist) v3 保持 100% 的架构与功能兼容，核心业务逻辑保持原汁原味。
- **自动化至上**：版本同步、系统根目录（sysroot）准备、交叉编译及 Release 打包全流程依托 GitHub Actions 实现全自动化。
- **透明与可复现**：所有的编译脚本 (`build.sh`) 与 CI 工作流完全开源，支持在标准 Linux 环境下完全复现。

### 3. 架构与核心概念
- **交叉编译引擎**：利用 Clang 的目标三元组 (`x86_64-unknown-freebsd14.1`) 配合官方 FreeBSD 15.1 系统根目录 (`base.txz`)，实现在 Linux 主机上成功编译启用了 CGO 的 Go 程序。
- **链接器注入 (`ldflags`)**：在编译时动态注入构建时间、Go 版本、Git 提交哈希以及前端版本等元数据至 Alist 内部配置包。
- **前端动静态同步**：在构建序列中自动拉取并打包最新的 `alist-web` 前端发行版资源。

### 4. 技术设计
- **环境变量隔离**：精确配置交叉编译变量 (`CGO_ENABLED=1`, `GOOS=freebsd`, 自定义 `CC` 指针)。
- **版本对齐**：自动镜像上游 Alist 的 Release 标签 (`vX.Y.Z`)，保障 FreeBSD 管理员无缝追踪与平滑升级。

### 5. 未来发展方向
- 扩展支持更多 FreeBSD 架构（如 `aarch64 / ARM64`）。
- 深度集成 FreeBSD `rc.d` 服务脚本及官方 Ports 打包支持。
- 引入自动化安全漏洞扫描与依赖审计。
