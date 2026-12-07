<!-- Improved compatibility of back to top link -->
<a id="readme-top"></a>

[![Build Alist](https://github.com/LoveDoLove/alist-freebsd/actions/workflows/build.yml/badge.svg)](https://github.com/LoveDoLove/alist-freebsd/actions/workflows/build.yml)
[![Contributors](https://img.shields.io/github/contributors/LoveDoLove/alist-freebsd.svg?style=flat-square)](https://github.com/LoveDoLove/alist-freebsd/graphs/contributors)
[![Forks](https://img.shields.io/github/forks/LoveDoLove/alist-freebsd.svg?style=flat-square)](https://github.com/LoveDoLove/alist-freebsd/network/members)
[![Stargazers](https://img.shields.io/github/stargazers/alist-freebsd.svg?style=flat-square)](https://github.com/LoveDoLove/alist-freebsd/stargazers)
[![Issues](https://img.shields.io/github/issues/LoveDoLove/alist-freebsd.svg?style=flat-square)](https://github.com/LoveDoLove/alist-freebsd/issues)
[![License](https://img.shields.io/github/license/LoveDoLove/alist-freebsd.svg?style=flat-square)](https://github.com/LoveDoLove/alist-freebsd/blob/main/LICENSE)

<br />
<div align="center">
  <a href="https://github.com/LoveDoLove/alist-freebsd">
    <img src="images/logo.png" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">alist-freebsd</h3>

  <p align="center">
    针对上游 <a href="https://github.com/alist-org/alist">alist</a> 文件列表程序构建的自动化交叉编译管道与 FreeBSD 原生发行版包装器。
    <br />
    <br />
    <a href="docs/whitepaper.md"><strong>阅读白皮书</strong></a>
    &middot;
    <a href="README.md">English</a>
    &middot;
    <a href="https://github.com/LoveDoLove/alist-freebsd/issues/new?labels=bug&template=bug-report---.md">报告 Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/alist-freebsd/issues/new?labels=enhancement&template=feature-request---.md">提出新特性</a>
  </p>
</div>

<details>
  <summary>目录</summary>
  <ol>
    <li><a href="#关于项目">关于项目</a></li>
    <li><a href="#核心功能">核心功能</a></li>
    <li><a href="#项目优势">项目优势</a></li>
    <li><a href="#技术栈">技术栈</a></li>
    <li><a href="#快速上手">快速上手</a></li>
    <li><a href="#文档中心">文档中心</a></li>
    <li><a href="#发展路线">发展路线</a></li>
    <li><a href="#参与贡献">参与贡献</a></li>
    <li><a href="#许可证">许可证</a></li>
  </ol>
</details>

## 关于项目

`alist-freebsd` 是一个企业级的构建包装器与自动化管道，专门用于在 Linux 基础设施（如 GitHub Actions）上为 **FreeBSD** 操作系统原生交叉编译 [alist](https://github.com/alist-org/alist)（云存储文件列表程序）。

虽然 Alist 在 Linux、Windows 和 macOS 上广泛流行，但由于 CGO 交叉编译的复杂性，FreeBSD 用户以往很难获得便捷、持续更新的官方二进制版本。`alist-freebsd` 通过稳健的 Clang 交叉编译引擎和全自动的 GitHub Actions CI，完美解决了这一痛点。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 核心功能

- **🚀 自动同步上游**：每日定时运行 GitHub Actions 工作流，自动检测上游 `alist` 版本更新并编译最新二进制。
- **🛠️ CGO 交叉编译**：高级 Clang 目标配置 (`x86_64-unknown-freebsd14.1`)，完美支持官方 FreeBSD 15.1 sysroot。
- **📦 内置前端资源**：在构建序列中自动拉取并打包最新的 `alist-web` Vue 前端资源。
- **🏷️ 构建元数据保留**：通过链接器参数 (`ldflags`) 准确注入编译时间戳、Go 版本、Git 提交和前端版本。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 项目优势

- **零手动负担**：无需在 FreeBSD 服务器上繁琐配置复杂的交叉编译工具链。
- **生产环境就绪**：完全兼容 FreeBSD `rc.d` 服务管理及系统原生限制。
- **完全开源透明**：脚本 (`build.sh`) 与 CI 流程完全公开透明，支持本地轻松复现。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 技术栈

- [Go](https://golang.org/)
- [FreeBSD](https://www.freebsd.org/)
- [Clang / LLVM](https://clang.llvm.org/)
- [alist](https://github.com/alist-org/alist)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 快速上手

### 前置要求

- Go (1.21+)
- 支持 FreeBSD 目标的 Clang 编译器
- FreeBSD sysroot (`base.txz`)

### 本地编译

1. 克隆仓库：
   ```sh
   git clone https://github.com/LoveDoLove/alist-freebsd.git
   cd alist-freebsd
   ```
2. 运行构建脚本：
   ```sh
   bash build.sh
   ```

有关在 FreeBSD 上的详细部署与配置指南，请参阅 [上手与部署指南](docs/getting-started.md)。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 文档中心

欢迎查阅 `docs/` 目录中的详细文档：
- [架构与技术设计](docs/architecture.md)
- [快速上手与部署指南](docs/getting-started.md)
- [CI/CD 自动化工作流](docs/ci-cd.md)
- [中英文双语白皮书](docs/whitepaper.md)
- [AI Coding Agents 指引 (AGENTS.md)](AGENTS.md)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 发展路线

- [x] 每日自动化 FreeBSD 编译与 GitHub Release 发布管道
- [x] 完整专业的中英文双语文档体系
- [ ] 支持 ARM64 / aarch64 FreeBSD 架构
- [ ] 集成 FreeBSD 官方 Ports 包管理

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 参与贡献

开源社区因为大家的参与而充满活力。非常欢迎您贡献代码或提出建议！

1. Fork 本仓库
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 许可证

本项目基于 MIT 许可证开源。详情请参阅 [LICENSE](LICENSE) 文件。

<p align="right">(<a href="#readme-top">back to top</a>)</p>
