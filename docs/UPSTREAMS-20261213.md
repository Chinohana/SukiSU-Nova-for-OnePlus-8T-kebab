# 2026-12-13 上游同步

## Nova Manager

Forgejo 正式版 `v3.0.0-r1` 仍为 `35058`，源码是 `39feda0cf136951f8908cbc39e42b0128b4468db`。最新成功的主线构建 611 使用 `2fdbb653c467b3335d3a3d17c279a4fd750ff5d9`。日志记录 4,193 个主线提交，版本号为 `35189`，与 Codeberg 的 arm64 APK 文件名一致。正式版到构建 611 相差 131 个提交，其中包含 AnyKernel3 刷写修复和界面更新。驱动版本和 4.19 兼容补丁的默认值均采用 `35189`。[正式版](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/releases/tag/v3.0.0-r1) · [构建 611 日志](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/actions/runs/611/jobs/1/attempt/1/logs) · [源码差异](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/compare/39feda0cf136951f8908cbc39e42b0128b4468db...2fdbb653c467b3335d3a3d17c279a4fd750ff5d9)

上次交付的 `35138` 对应 `fa770b1f0f3069a19a5e46a4389e6b32a11efb46`。此后 51 个提交修复了进程重建后的模块列表加载，改用 `ksud mkbootfs` 刷写 AnyKernel3，更新了 Miuix 导航和 MD3e 搜索。本次本地交付上游 `SukiSU_Nova_v3.0.0-r1_35189-arm64-v8a-release.apk`，SHA-256 为 `e26438d255996ea14bcf79bf544a73ff78d61546b73b8fc8569039e8c31a929a`。Android apksig 验证通过，签名证书与 `35138` 一致。[与上次交付的差异](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/compare/fa770b1f0f3069a19a5e46a4389e6b32a11efb46...2fdbb653c467b3335d3a3d17c279a4fd750ff5d9) · [上游下载页（随主线构建更新）](https://codeberg.org/zako_nya/SukiSU/releases/tag/manager-ci)

## 内核依赖

Forgejo `builtin` 由 `ff3502b14d701d4151d8d77caa8360ceca1a1967` 前进两个提交至 `5803ed42d1076c18fd4a9a2f8affa24a5fd0876a`。上游增加了 UID 策略快照和变更通知，将内核 UAPI 升至 7。构建审计随之检查版本 7。上游也改为按 `avc_has_perm()` 的实际声明识别 SELinux 接口。现有 4.19 和 SELinux hide 补丁均能应用到新提交。[builtin 差异](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/compare/ff3502b14d701d4151d8d77caa8360ceca1a1967...5803ed42d1076c18fd4a9a2f8affa24a5fd0876a)

LineageOS `lineage-24.0`、SUSFS `gki-android14-6.1`、AnyKernel3、SM8250 参考分支和 KernelPatch 0.14.0 均与现有 pin 一致。内核沿用真机已验证的 Clang 23.0.1（`r614150`）和 Android NDK r30 正式版。Arm GNU 已发布 16.2.Rel1，当前构建直接使用 KernelPatch 0.14.0 的发布附件，无本地 Arm GNU 编译步骤。[Clang 24 启动记录](https://github.com/bmax121/KernelPatch/issues/362) · [Android NDK 下载页](https://developer.android.com/ndk/downloads/) · [Arm GNU 16.2.Rel1](https://gitlab.arm.com/tooling/gnu-toolchains-for-arm/-/packages/5371)
