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
    Automated cross-compilation pipeline and native FreeBSD release wrapper for the upstream <a href="https://github.com/alist-org/alist">alist</a> file list program.
    <br />
    <br />
    <a href="docs/whitepaper.md"><strong>Read Whitepaper</strong></a>
    &middot;
    <a href="README_ZH.md">简体中文</a>
    &middot;
    <a href="https://github.com/LoveDoLove/alist-freebsd/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/alist-freebsd/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About The Project</a></li>
    <li><a href="#core-features">Core Features</a></li>
    <li><a href="#advantages">Advantages</a></li>
    <li><a href="#built-with">Built With</a></li>
    <li><a href="#getting-started">Getting Started</a></li>
    <li><a href="#documentation">Documentation</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
  </ol>
</details>

## About The Project

`alist-freebsd` is an enterprise-grade build wrapper and automation pipeline designed to compile [alist](https://github.com/alist-org/alist) (File List / Cloud Storage List Program) natively for **FreeBSD** operating systems from Linux infrastructure. 

While Alist powers millions of file storage portals across Linux, Windows, and macOS, FreeBSD environments previously lacked frictionless binary distribution. `alist-freebsd` solves this via a robust Clang cross-compilation engine and fully automated GitHub Actions CI that keeps pace with upstream releases.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Core Features

- **🚀 Automated Upstream Sync**: Daily GitHub Actions workflows automatically detect upstream `alist` releases and build fresh binaries.
- **🛠️ CGO Cross-Compilation**: Advanced Clang target configuration (`x86_64-unknown-freebsd14.1`) with official FreeBSD 15.1 sysroot support.
- **📦 Integrated Frontend Assets**: Automatically bundles the latest `alist-web` Vue frontend during the build sequence.
- **🏷️ Metadata Preservation**: Injects precise build timestamps, Go versions, git commits, and web versions via linker flags (`ldflags`).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Advantages

- **Zero Manual Overhead**: No need to manually configure complex cross-compilation toolchains on FreeBSD servers.
- **Production Ready**: Fully compatible with FreeBSD `rc.d` service management and native system limits.
- **Transparent & Open**: Fully inspectable build script (`build.sh`) and CI pipeline.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Built With

- [Go](https://golang.org/)
- [FreeBSD](https://www.freebsd.org/)
- [Clang / LLVM](https://clang.llvm.org/)
- [alist](https://github.com/alist-org/alist)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

- Go (1.21+)
- Clang with FreeBSD target support
- FreeBSD sysroot (`base.txz`)

### Quick Build

1. Clone the repository:
   ```sh
   git clone https://github.com/LoveDoLove/alist-freebsd.git
   cd alist-freebsd
   ```
2. Execute the build script:
   ```sh
   bash build.sh
   ```

For detailed deployment instructions on FreeBSD, see [Getting Started Guide](docs/getting-started.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Documentation

Explore our comprehensive documentation in the [docs/](docs/) directory:
- [Architecture & Technical Design](docs/architecture.md)
- [Getting Started & Deployment](docs/getting-started.md)
- [CI/CD Automation](docs/ci-cd.md)
- [Bilingual Whitepaper](docs/whitepaper.md)
- [AI Agent Guidelines (AGENTS.md)](AGENTS.md)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

- [x] Automated daily FreeBSD compilation and GitHub release pipeline
- [x] Comprehensive documentation system and bilingual whitepaper
- [ ] ARM64 / aarch64 FreeBSD support
- [ ] FreeBSD official Ports integration

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
