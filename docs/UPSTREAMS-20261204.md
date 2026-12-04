# 2026-12-04 上游同步

## Nova

正式版 `v3.0.0-r1` 的 Manager 仍是 `35058`，对应 `39feda0cf136951f8908cbc39e42b0128b4468db`。Forgejo 主线构建 589 成功，提交为 `a335c5bdc5fb55f0142a3ed53567002be85d9aa4`，版本日志记录 4,140 个主线提交和 `35136`。正式版到构建 589 相差 78 个提交，包含 KPM 配置保存、模块加载及主题切换修复，驱动版本号因此采用 `35136`。[正式版](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/releases/tag/v3.0.0-r1) · [构建日志](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/actions/runs/589/jobs/1/attempt/1/logs)

从上一交付的 `35134`（`0ef923ce45609ca24a4cb505f5cef0359e0c935e`）到 `35136`，Manager 界面源码没有变化。APK 内置的 `ksud` 更新了 `prop-rs-android`，修复持久属性文件的创建权限，使新建文件使用 `0600`，因此交付 `SukiSU_Nova_v3.0.0-r1_35136-arm64-v8a-release.apk`。APK SHA-256 为 `2e70e7ce39f3b778a0ef533d2e60a206e325ceb29911bd31f405188f23e1a4fa`，apksig 验证通过，签名证书与 `35134` 相同。[属性文件权限修复](https://github.com/KernelSU2/ksu_props/commit/f5c0e7385634e417092aee53611d9447033045de) · [官方附件](https://codeberg.org/zako_nya/SukiSU/releases/tag/manager-ci)

`builtin` 仍固定在 `ff3502b14d701d4151d8d77caa8360ceca1a1967`。主线另有一处晚加载模式的启动修复，当前 `builtin` pin 尚未包含该提交。[Nova 主线差异](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/compare/0ef923ce45609ca24a4cb505f5cef0359e0c935e...a335c5bdc5fb55f0142a3ed53567002be85d9aa4)

## SUSFS 和基础内核

SUSFS `gki-android14-6.1` 从 `795ea7abd1049927665d36935b546a13a9d04a4f` 前进四个提交到 `662d50f09ab71ff570279ee8869460b703b74ed3`，版本仍为 v2.4.0。上游修复了 6.1 路径里的类型哈希冲突，并调整权限规则哈希和分配顺序。项目将参考 pin 更新到该提交，4.19 的 SELinux 实现继续使用启动时的策略快照。LineageOS `lineage-24.0` 仍指向 `9a15643e7397578ccbc356a20e9cc25c02e114f6`，AnyKernel3 和 KernelPatch 的跟踪分支头也与现有 pin 相同。[SUSFS 差异](https://gitlab.com/simonpunk/susfs4ksu/-/compare/795ea7abd1049927665d36935b546a13a9d04a4f...662d50f09ab71ff570279ee8869460b703b74ed3)
