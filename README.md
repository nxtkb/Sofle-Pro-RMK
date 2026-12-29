# Sofle Pro

**NXTKB · 54 keys · 4×6+3 per half · Dual encoders**

[固件下载 / Releases](https://github.com/nxtkb/Sofle-Pro-RMK/releases) · [反馈 / Issues](https://github.com/nxtkb/Sofle-Pro-RMK/issues) · [产品配置 / Product](product.json)

每侧 27 键，配备双旋钮。RMK 目前处于双手键盘工程验证阶段，尚无正式版。暂不支持墨水屏、触控板和接收器。现有用户请继续使用 [Sofle Pro 原固件](https://github.com/nxtkb/Sofle-Pro)。

## 如何选择固件

| 硬件版本 | 文件名前缀 |
|---|---|
| 4×6+3 · 工程验证中 | Sofle-Pro-RMK-Standard |

Engineering builds cover the keyboard halves. Display, trackpad and dongle support are pending. No firmware has been released for this target.

在 NXTKB App 的「设备与备份」中先备份键位，再检查更新。手动刷写时，选择同一版本、相同前缀的 `-Left.uf2` 和 `-Right.uf2`，分别用于左手与右手。若下载页没有对应文件，请继续使用当前固件。旧版本仅适用于该版本说明中列出的硬件。

Back up your settings before updating. Use matching Left and Right files from the same release. Keep your current firmware if no matching pair is available.

## 反馈问题与建议

请在 Issues 中填写键盘版本、固件版本、连接方式、问题现象和复现步骤。新功能由 NXTKB 团队统一维护。

## Maintainers

产品配置在 `product.json`。在本仓库运行 `sh build.sh` 可以单独构建本产品。需要有 NXTKB 私有固件仓库访问权限的 GitHub CLI 账号。构建产物留在私有 Actions，编译不会发布版本。配置文件的版本号代表构建目标，已发布版本以 Releases 为准。

Run `sh build.sh` from a clean checkout of main to request a private build. Set `NXTKB_RMK` to a local private checkout for an offline build with an installed toolchain and dependency cache.
