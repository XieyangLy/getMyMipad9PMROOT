# 第三方组件与许可声明

本仓库分发的二进制产物包含或依赖以下第三方组件。

## 1. Shark（漏洞载荷）

| 项 | 值 |
|---|---|
| 组件 | `libk61821x.so`（仓库内以 `payload` 为名打包在 `RootOneTap.apk` 的 assets 中） |
| 用途 | 利用 CVE-2026-98260（内核 UAF 竞态）完成提权 |
| 来源 | Shark v2.6.35，Gitee `puci1/Shark` |
| 许可 | **GNU GPL v3.0** |
| 完整性 | 载荷 md5 `1c21f5cab8444aa02c9e263b97f7609a`，大小 490,000 字节 |

因为 `RootOneTap.apk` 内**链接/打包**了这份 GPL-3.0 载荷，整个 `RootOneTap.apk`
按 GPL-3.0 分发，完整许可证见 [`LICENSE`](LICENSE)。

GPL-3.0 要求分发者能够提供对应源代码。本项目不分发源码，若你需要载荷对应的源码，
请向原始项目 Shark（Gitee `puci1/Shark`）获取。

## 2. Shizuku

| 项 | 值 |
|---|---|
| 组件 | `third_party/Shizuku-13.6.0.r1086.apk`（未修改的官方发布版本） |
| 用途 | 提供 shell 身份通道与授权管理，是「免 PC 提权」的必要前置 |
| 来源 | RikkaApps / Shizuku 官方 Release |
| 许可 | **Apache License 2.0** |

本仓库仅原样转存官方 APK 以便使用，未做任何修改。Shizuku 的许可与源码见其官方仓库。

## 3. 未包含的组件

以下组件在开发过程中使用过，但**不在本仓库分发**：

- **KernelSU 管理器** — 早期链路曾依赖，现已移除该依赖，不再需要安装。
- **构建工具链**（JDK / Android SDK）— 仅开发侧使用。

## 4. 许可兼容性说明

`RootOneTap.apk`（GPL-3.0）与 `Shizuku`（Apache-2.0）在本仓库中是**各自独立的文件**，
属于聚合分发（mere aggregation），不构成衍生作品，两者的许可互不影响。
