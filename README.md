# assets-plugins

开源的桌面端媒体组件分发目录与可复现构建脚本仓库，为客户端提供基于 **LGPL** 协议编译的 FFmpeg 预构建包及统一目录索引（[`plugin-catalog.json`](./plugin-catalog.json)）。

预构建压缩包与校验和通过本仓库的 GitHub Releases 分发，构建流程完全开源并可在本地或 GitHub Actions 中复现。

## 支持平台与特性

所有预构建版本均以 `--disable-gpl --disable-nonfree`（LGPL-2.1-or-later）方式编译，并静态链接 `libdav1d`（BSD-2-Clause）以提供跨平台 AV1 软件解码支持。

| 平台 | 架构 | 硬件加速支持 | 工具链 |
| :--- | :--- | :--- | :--- |
| macOS | `arm64` | VideoToolbox | Apple Clang |
| macOS | `x64` | VideoToolbox | Apple Clang |
| Linux | `x64` | VAAPI | GCC |
| Windows | `x64` | NVENC / AMF / Intel QSV (oneVPL) | MSYS2 UCRT64 |

## 目录索引与发布包

- 目录文件：[`plugin-catalog.json`](./plugin-catalog.json)
- 发布包格式：每个平台包为标准 ZIP 归档，内含 `manifest.json`、可执行文件、运行时依赖库（如有）以及完整的开源许可证文件，并在目录中记录对应的 `sha256` 校验值与下载地址。

## 从源码构建

仓库提供统一的本地构建入口脚本 `scripts/build-local.sh`，会自动拉取指定版本的 FFmpeg 官方源码并完成编译与打包。

### 依赖准备

- **macOS**：安装 Xcode Command Line Tools，并通过 Homebrew 安装基础工具：
  ```bash
  brew install nasm pkg-config meson ninja cmake
  ```
- **Linux (Ubuntu / Debian)**：
  ```bash
  sudo apt-get update && sudo apt-get install -y \
    build-essential nasm yasm pkg-config meson ninja-build cmake \
    curl xz-utils zip libva-dev
  ```
- **Windows**：安装 MSYS2 并使用 **UCRT64** 终端安装编译工具链：
  ```bash
  pacman -S --needed --noconfirm \
    mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-nasm \
    mingw-w64-ucrt-x86_64-pkgconf mingw-w64-ucrt-x86_64-meson \
    mingw-w64-ucrt-x86_64-ninja mingw-w64-ucrt-x86_64-cmake \
    make diffutils tar xz unzip zip curl
  ```

### 运行构建

```bash
# 默认按当前平台架构编译 LGPL FFmpeg 并生成插件包
bash scripts/build-local.sh
```

常用环境变量：

- `FFMPEG_VERSION`：指定 FFmpeg 版本号（默认使用脚本内置版本）。
- `ENABLE_DAV1D=1` / `0`：是否静态编译 `libdav1d`（默认开启）。
- `ENABLE_QSV=1`：在 Windows x64 构建中启用 Intel oneVPL / QSV 硬件加速支持。
- `FULL=1`：同时构建全量编解码器配置。

构建产物默认输出到 `dist-plugins/` 目录（已加入 `.gitignore`）。

## 仓库结构

```text
assets-plugins/
├── plugin-catalog.json           # 客户端读取的组件目录与 SHA-256 索引
├── .github/workflows/            # GitHub Actions 自动化构建与发布工作流
│   ├── release-ffmpeg.yml        # 多平台 LGPL FFmpeg 编译与发布
│   └── publish-plugins.yml       # 组件打包、校验与目录更新
├── scripts/                      # 编译、打包、校验与目录维护脚本
│   ├── build-local.sh            # 本地一键构建入口
│   ├── build-lgpl-ffmpeg.sh      # 跨平台 LGPL FFmpeg 核心编译脚本
│   ├── build-ffmpeg-plugin.mjs   # 插件 ZIP 打包与 manifest 生成
│   ├── update-catalog.mjs        # 目录索引更新脚本
│   ├── verify-package-zip.mjs    # 本地包结构与校验和检查
│   └── verify-release.mjs        # 线上 Release 与目录一致性校验
└── licenses/                     # 开源许可证文本与合规说明
```

## 开源许可与合规声明

- **FFmpeg**：遵循 [LGPL-2.1-or-later](./licenses/COPYING.LGPLv2.1)，未启用 GPL 或 nonfree 组件；官方源码可从 FFmpeg 官网 Releases 获取。
- **dav1d**：遵循 BSD-2-Clause，静态链接于构建产物中。
- **oneVPL (`libvpl`)**：遵循 MIT 协议（仅 Windows x64 QSV 构建包含对应运行时库）。

完整的许可条款与第三方声明请参见 [`licenses/LICENSE.md`](./licenses/LICENSE.md)，每个发布压缩包内亦随附对应的许可证文件与源码获取说明。
