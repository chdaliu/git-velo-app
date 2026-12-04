<p align="center"><img src="assets/img/appicon-512.png" width="96" alt="GitVelo"></p>

# GitVeloApp

**🌐 在线主页 / Website: [orvellake.github.io/git-velo-app](https://orvellake.github.io/git-velo-app/)**

[中文](#中文) · [English](#english)

---

## 中文

**GitVelo 的官方发布仓库 —— 当前仅提供 macOS 版本，Windows / Linux 等版本将在后续加入。**

这里提供 GitVelo 的 macOS 已构建版本、安装包、校验和与发布说明。GitVelo 是一款 Git 图形管理工具。

- 📦 **下载**：前往 [orvellake/git-velo-app Releases](https://github.com/orvellake/git-velo-app/releases) 获取最新版本，或通过[在线主页](https://orvellake.github.io/git-velo-app/#download)下载
- 📝 **发布说明**：每个版本的更新内容见对应 Release

> 本仓库不包含应用源代码、构建脚本或开发文档，也不接受代码类 Pull Request。功能建议与缺陷反馈请在本仓库提交 Issue。

### 平台支持

| 平台 | 状态 | 安装包 |
| --- | --- | --- |
| macOS（Apple Silicon + Intel） | 当前可用 | `.dmg` |
| Windows | 后续加入 | — |
| Linux | 后续加入 | — |

当前发布的 macOS 安装包是 **Universal** 版本，同时支持 Apple Silicon 与 Intel，无需按芯片选择。

### 下载

在 [Releases](https://github.com/orvellake/git-velo-app/releases) 页面下载最新的：

- `gitvelo-<version>-macos-universal.dmg`
- `SHA256SUMS`

每个 Release 同时提供 `SHA256SUMS` 校验文件。Windows、Linux 等平台的安装包将在后续版本加入。

### 安装（macOS）

1. 下载并打开 `.dmg`。
2. 将 GitVelo 拖入「应用程序」文件夹。
3. 首次启动若被系统拦截，请在「系统设置 → 隐私与安全性」中允许，或右键应用选择「打开」。

系统要求：macOS 12 或更高，Apple Silicon 或 Intel 处理器。

### 校验下载

建议安装前校验文件完整性：

```bash
shasum -a 256 -c SHA256SUMS
```

将输出与 Release 中的 `SHA256SUMS` 对比即可。

### 版本说明

- 版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)：`主版本.次版本.修订号`。
- 标记为 **Pre-release** 的版本为测试版，可能不稳定，不建议日常使用。
- 升级时直接安装新版本覆盖旧版本，配置与仓库数据会保留。

### 反馈

- 缺陷、功能建议与安装包问题：请在本仓库提交 Issue，并注明版本号与 macOS 版本。

---

## English

**The official release repository for GitVelo — currently macOS only. Windows, Linux and other platforms will follow.**

This repository hosts prebuilt macOS versions, installers, checksums and release notes for GitVelo, a Git GUI.

- 📦 **Download**: grab the latest version from [orvellake/git-velo-app Releases](https://github.com/orvellake/git-velo-app/releases), or use the [website](https://orvellake.github.io/git-velo-app/#download)
- 📝 **Release notes**: see the Release entry for each version

> This repository contains no application source code, build scripts or developer docs, and does not accept code pull requests. Please report bugs and feature requests via the issues in this repository.

### Platform support

| Platform | Status | Package |
| --- | --- | --- |
| macOS (Apple Silicon + Intel) | Available now | `.dmg` |
| Windows | Coming later | — |
| Linux | Coming later | — |

The current macOS package is **Universal**, supporting both Apple Silicon and Intel — no chip-specific download is needed.

### Download

From the [Releases](https://github.com/orvellake/git-velo-app/releases) page, download:

- `gitvelo-<version>-macos-universal.dmg`
- `SHA256SUMS`

Every release ships a `SHA256SUMS` file. Windows and Linux packages will be added in a later release.

### Installation (macOS)

1. Download and open the `.dmg`.
2. Drag GitVelo into the Applications folder.
3. If macOS blocks the first launch, allow it under System Settings → Privacy & Security, or right-click the app and choose Open.

Requires macOS 12 or later, on Apple Silicon or Intel.

### Verify downloads

Checking file integrity before installing is recommended:

```bash
shasum -a 256 -c SHA256SUMS
```

Compare the output with the `SHA256SUMS` file in the release.

### Versioning

- Versions follow [Semantic Versioning](https://semver.org/): `major.minor.patch`.
- Releases marked **Pre-release** are test builds and may be unstable; they are not recommended for daily use.
- To upgrade, install the new version over the old one — settings and repository data are preserved.

### Feedback

- Bugs, feature requests and release problems (corrupted installers, failed downloads, etc.): open an issue in this repository with the version and macOS version.
