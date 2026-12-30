# getMyMipad9PMROOT

小米平板 9 Pro Max（`M367FC`）的**临时 root** 工具包。获取的 root **重启即失效**，
不做持久化，不解锁 Bootloader，不写入任何分区。

> 本仓库**只分发已构建的产物**（APK），不包含源码。

---

## 一、适配范围

| 项 | 值 |
|---|---|
| 设备型号 | Xiaomi Pad 9 Pro Max · `M367FC` |
| 设备代号 | `yingtian` |
| SoC | 玄戒 O3（`xring_o3_asic`） |
| 系统 | Android 17（SDK 37）· HyperOS `OS4.0.15.0.XBMCNXM` |
| 内核 | `6.18.21-android17`（`6.18.21-android17-5-…-4k`） |
| 漏洞 | CVE-2026-98260，内核 UAF 竞态（载荷 `libk61821x.so`，来自 Shark） |
| 工具包版本 | RootOneTap 1.0 · 构建于 2026-12-30 |

**仅适配上表的内核版本。** 其他机型、其他内核版本（包括同型号但系统更新过的）不要使用，
漏洞链大概率不命中，也可能导致设备异常。请自行确认内核串：

```sh
adb shell uname -r
```

---

## 二、仓库内容

```
RootOneTap.apk                              一键提权工具（自带全部运行时脚本）
third_party/Shizuku-13.6.0.r1086.apk        Shizuku，必需（无线调试授权通道）
LICENSE                                     GPL-3.0（见第五节）
THIRD-PARTY.md                              第三方组件与许可声明
CHECKSUMS.txt                               SHA-256 校验值
```

`RootOneTap.apk` 首次启动时会把运行时脚本解压到
`/sdcard/Android/data/com.dqhl.rootone/files/`，因此**不需要额外的脚本文件**。

---

## 三、使用步骤

### 前置

1. 设置 → 关于本机 → 连点版本号，开启开发者选项；
2. 开发者选项里打开 **USB 调试**；
3. 安装上述两个 APK（`RootOneTap.apk` 与 `Shizuku`）；
4. **不要**解锁 Bootloader。

### 方式 A：免 PC（推荐）

依靠 Shizuku 提供 shell 身份，全程手机上完成。

1. 打开 **Shizuku** → 「通过无线调试启动」→ 按引导配对（每次重启设备需重做一次，约 4–6 步）；
2. Shizuku 里给 **RootOneTap** 授权；
3. 打开 **RootOneTap**，点「**免 PC：通过 Shizuku 部署并提权**」；
4. 等待出现绿字 **● 已获取 root（临时，重启失效）**；
5. （可选）点「**把 Shizuku 换成 root 身份（提权后用）**」，让 Shizuku 也拿到 uid 0。

> 第 5 步是可选的。切换后 Shizuku 服务端会以 root 重启，本 App 会自动重连；
> 若显示「Shizuku 服务未运行」，重开一次 App 即可。**不要**在需要重新提权时点它。

### 方式 B：PC + adb

适合已经接着电脑的情况，一条命令拉起 shell 桥。

```sh
# 1. 先打开一次 RootOneTap，让它释放运行时脚本
# 2. 拉起桥通道
adb shell sh /sdcard/Android/data/com.dqhl.rootone/files/boot.sh

# 3. 在 App 里点「开始获取临时 Root（需桥接）」
```

### 验证是否成功

```sh
adb shell /data/local/tmp/rootone/su -c 'id; getenforce'
```

期望输出包含 `uid=0(root)` 与 `Permissive`。App 里同时应显示 `● 已获取 root`。

### 关于「Shizuku 显示 uid=2000」

用无线调试启动的 Shizuku 天然是 shell 身份（uid 2000）。一键提权不会自动把它变成 root
（提权时 Shizuku 已在运行，工具会跳过重启它）。需要 root 身份的 Shizuku 时，
提权完成后点第三节方式 A 的第 5 步。

---

## 四、风险提示

- **可能触发内核 panic 冷重启。** 漏洞链是 UAF 竞态，命中失败时设备会直接重启，
  约 40–50 秒恢复。这不是变砖，重启后重新走一遍流程即可。
- **root 重启失效。** 每次开机都要重新提权一次，这是设计如此（不做持久化）。
- **不要用于非自有设备。** 提权会关闭 SELinux 强制模式（`Permissive`），
  期间设备的安全性下降，请在可信环境使用。
- 提权期间不要断电、不要拔线。

---

## 五、许可

| 组件 | 来源 | 许可 |
|---|---|---|
| `RootOneTap.apk` 内的漏洞载荷 `payload`（`libk61821x.so`） | Shark（Gitee `puci1/Shark`） | **GPL-3.0** |
| `RootOneTap.apk` 其余部分 | 本项目 | GPL-3.0（受上面的载荷约束，整体按 GPL-3.0 分发） |
| `third_party/Shizuku-13.6.0.r1086.apk` | RikkaApps / Shizuku | Apache-2.0 |

完整许可见 [`LICENSE`](LICENSE)（GPL-3.0）与 [`THIRD-PARTY.md`](THIRD-PARTY.md)。

---

## 六、免责声明

本项目仅供**自有设备的兼容性研究与个人使用**。使用即表示你了解临时 root 的全部风险
（包括但不限于数据丢失、系统不稳定、安全策略被临时放宽），并自行承担后果。
作者不对任何直接或间接损失负责。请遵守你所在地区的法律法规与设备厂商的服务条款。
