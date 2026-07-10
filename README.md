# GW3323 开发资源 / GW3323 Development Resources

[中文](#中文说明) | [English](#english)

## 中文说明

本仓库汇总 GW3323 的 SDK、开发环境、数据手册、原理图及下载工具等开发资源。

### 仓库内容

| 文件 | 说明 |
| --- | --- |
| `GW3323DataSheet_geehy V0.0.2.pdf` | GW3323 数据手册 |
| `GW3323 SDK & environment user manual_Geehy_V2.0.pdf` | SDK 与开发环境用户手册 |
| `开发者说明_极海.pdf` | 开发者说明 |
| `SDK_GW3323_20220815.rar` | GW3323 历史 SDK 包 |
| `SDK_GW3323_20221017.rar` | GW3323 SDK 包 |
| `RV32-Toolchain-Setup.rar` | RV32 工具链安装包 |
| `schematics.zip` | 硬件原理图 |
| `Downloader_v2.7.2.zip` | 下载工具 |
| `CP210x_Windows_Drivers.rar` | CP210x Windows 驱动 |

### 建议使用流程

1. 阅读数据手册、开发者说明及 SDK 环境用户手册。
2. 安装 RV32 工具链和所需的 CP210x 驱动。
3. 优先使用日期较新的 SDK 包，并确认项目所需版本。
4. 按用户手册配置开发环境并编译示例。
5. 使用对应下载工具将程序写入目标硬件。

### 注意事项

- 本仓库包含不同日期的 SDK，请勿在同一工程中混用不同版本文件。
- 烧录前请确认目标硬件、接口和下载参数。
- 部分资料属于历史版本，开展量产设计前请以[极海官网](https://www.geehy.com/)发布的最新资料为准。
- 第三方驱动与工具请遵循其各自的许可条款。

### 技术支持

更多产品资料与技术支持请访问：[www.geehy.com](https://www.geehy.com/)。

---

## English

This repository collects GW3323 development resources, including SDK packages, development-environment files, documentation, schematics, and programming tools.

### Repository contents

| File | Description |
| --- | --- |
| `GW3323DataSheet_geehy V0.0.2.pdf` | GW3323 datasheet |
| `GW3323 SDK & environment user manual_Geehy_V2.0.pdf` | SDK and development-environment user manual |
| `开发者说明_极海.pdf` | Developer notes |
| `SDK_GW3323_20220815.rar` | Historical GW3323 SDK package |
| `SDK_GW3323_20221017.rar` | GW3323 SDK package |
| `RV32-Toolchain-Setup.rar` | RV32 toolchain installer |
| `schematics.zip` | Hardware schematics |
| `Downloader_v2.7.2.zip` | Programming tool |
| `CP210x_Windows_Drivers.rar` | CP210x Windows driver |

### Recommended workflow

1. Read the datasheet, developer notes, and SDK environment manual.
2. Install the RV32 toolchain and the required CP210x driver.
3. Prefer the newer SDK package and verify the version required by your project.
4. Configure the development environment and build an example according to the manual.
5. Program the target hardware with the corresponding downloader.

### Notes

- The repository contains SDK packages from different dates. Do not mix files from different versions in one project.
- Verify the target hardware, interface, and programming parameters before flashing.
- Some resources are historical. Refer to the [Geehy website](https://www.geehy.com/) for the latest production documentation.
- Follow the applicable licenses for third-party drivers and tools.

### Support

For product information and technical support, visit [www.geehy.com](https://www.geehy.com/).
