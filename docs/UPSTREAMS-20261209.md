# 2026-12-09 上游同步

## Nova Manager 和 builtin

Forgejo 正式版 `v3.0.0-r1` 的 Manager 版本为 `35058`，对应提交 `39feda0cf136951f8908cbc39e42b0128b4468db`。最新成功的主线 Manager 构建 591 对应 `fa770b1f0f3069a19a5e46a4389e6b32a11efb46`。版本日志记录了 4,142 个主线提交和版本号 `35138`。这 80 个提交包含 KPM 配置保存、主题切换修复和内置 Zygisk 设置更新，因此驱动版本和兼容补丁默认值都采用 `35138`。[正式版](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/releases/tag/v3.0.0-r1) · [构建 591 日志](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/actions/runs/591/jobs/1/attempt/1/logs) · [源码差异](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/compare/39feda0cf136951f8908cbc39e42b0128b4468db...fa770b1f0f3069a19a5e46a4389e6b32a11efb46)

相比上次交付的 `35136`（`a335c5bdc5fb55f0142a3ed53567002be85d9aa4`），`35138` 更新了内置 Zygisk 设置页和启用提示。本地交付上游 `SukiSU_Nova_v3.0.0-r1_35138-arm64-v8a-release.apk`，文件 SHA-256 为 `e974cd1d4775c30001d17a4189a0f86270e7e483fdb63904aa2bc049efad616f`。Android apksig 验证通过，签名证书与 `35136` 一致。[与上次交付的差异](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/compare/a335c5bdc5fb55f0142a3ed53567002be85d9aa4...fa770b1f0f3069a19a5e46a4389e6b32a11efb46) · [官方 APK](https://codeberg.org/zako_nya/SukiSU/releases/download/manager-ci/SukiSU_Nova_v3.0.0-r1_35138-arm64-v8a-release.apk)

Forgejo `builtin` 分支头仍为 `ff3502b14d701d4151d8d77caa8360ceca1a1967`。[builtin 分支](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/src/branch/builtin)

## SUSFS 和工具链

SUSFS `gki-android14-6.1` 参考从 `662d50f09ab71ff570279ee8869460b703b74ed3` 前进六个提交到 `84b95fd9aa1e653a8a876ccfb7ef47cff4e47586`，版本仍为 v2.4.0。4.19 兼容补丁移植了 `sucompat` 的凭据引用泄漏修复。上游 6.1 的符号过滤改动仅随参考 pin 记录。[SUSFS 差异](https://gitlab.com/simonpunk/susfs4ksu/-/compare/662d50f09ab71ff570279ee8869460b703b74ed3...84b95fd9aa1e653a8a876ccfb7ef47cff4e47586) · [凭据修复](https://gitlab.com/simonpunk/susfs4ksu/-/commit/daa2430319f8b047020d2537e17cd6c4379351c2)

本次沿用 Android Clang 23.0.1（`r614150`，构建 `16836431`）。在 OnePlus 8T 上，同一套 SukiSU KernelPatch 0.14.0 发布附件配合 Clang 23 内核能进入系统，配合 Clang 24 内核时卡在启动画面。[启动记录](https://github.com/bmax121/KernelPatch/issues/362)

构建时校验 [0.14.0 发布页](https://github.com/SukiSU-Nova/SukiSU_KernelPatch_patch/releases/tag/0.14.0) 的 `kpimg` 和 `kptools-linux` 两个文件的 SHA-256。发布标签的头文件声明 ABI 1，发布附件 `kpimg` 在偏移 `0x1f24c` 检查 ABI 2。`KERNELPATCH_COMMIT` 指向 ABI 2 的接口参考提交 `1c5b608`。附件的实际构建提交尚未确认。

LineageOS `lineage-24.0`、AnyKernel3 和 SM8250 参考分支头均与现有 pin 一致。
