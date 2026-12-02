# 2026-12-03 上游同步

## 内核和 SUSFS

LineageOS `lineage-24.0` 从 `ffa797a9c07ca73d07f11849f0522747f3185b4d` 更新到 `9a15643e7397578ccbc356a20e9cc25c02e114f6`，前进 896 个提交。使用旧 Nova 和 SUSFS pins 对新内核做的完整构建已通过。对应控制提交为 `32a5d34c62f5f08b9f05e3f875e23a7f06ef91d7`，运行编号为 `local-full-20261203-070448`。[LineageOS 差异](https://github.com/LineageOS/android_kernel_oneplus_sm8250/compare/ffa797a9c07ca73d07f11849f0522747f3185b4d...9a15643e7397578ccbc356a20e9cc25c02e114f6)

SUSFS 源码和用户态工具从 `69b8e734920b8f9ed885ab8d112969719698e242` 更新到 `795ea7abd1049927665d36935b546a13a9d04a4f`，版本仍是 v2.4.0。4.19 移植接入了路径 UID 过滤的用户态命令、查找和目录枚举，保留现有 fsnotify 回调和 priority UID 测试。4.19 继续用开机策略快照和内核内的 SELinuxfs 钩子，6.1 的 SELinux 查询实现未移植。[SUSFS 差异](https://gitlab.com/simonpunk/susfs4ksu/-/compare/69b8e734920b8f9ed885ab8d112969719698e242...795ea7abd1049927665d36935b546a13a9d04a4f)

## Nova 驱动与 Manager

`builtin` 从 `adf6e86d55229ad78a5f7758bdc43d92fd1c3729` 更新到 `ff3502b14d701d4151d8d77caa8360ceca1a1967`。适配层跟随新版内核目录结构，保留 4.19 的手工读文件钩子、动态 Manager 签名校验和 SELinux hide 启动顺序。版本号从 pin 传入 Kbuild。[Nova builtin 差异](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/compare/adf6e86d55229ad78a5f7758bdc43d92fd1c3729...ff3502b14d701d4151d8d77caa8360ceca1a1967)

正式版 `v3.0.0-r1` 的 Manager 是 `35058`，源码为 `39feda0cf136951f8908cbc39e42b0128b4468db`。Forgejo 主线成功构建 582 的源码为 `0ef923ce45609ca24a4cb505f5cef0359e0c935e`，日志记录 4,138 个主线提交，版本号为 `35134`。从正式版到这次构建共有 76 个提交，包含主题颜色切换修复、KPM 配置保存和模块加载更新。驱动版本选 `35134`。[正式版](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/releases/tag/v3.0.0-r1) · [构建 582](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU/actions/runs/582)

从上一交付版 `35095` 的 `54d6da4e7e792a7d0e70c4f5ec70f1ac1c32fa2b` 到 `35134` 有 39 个提交，也包含上述 Manager 改动，因此交付官方 `SukiSU_Nova_v3.0.0-r1_35134-arm64-v8a-release.apk`。本地文件 SHA-256 为 `c0b54e15926e014505f64e2e289b31cb5a7fed81051b88d15c274e3a7bead6b4`。两个 APK 的签名均通过 Android apksig 验证，证书 SHA-256 相同，并与 builtin 中的预期值一致。[上游 APK](https://codeberg.org/zako_nya/SukiSU/releases/tag/manager-ci)

## 构建依赖

AnyKernel3、KernelPatch 和 SM8250 参考仍与现有 pins 一致。Clang `r614150` 的 Linux x86-64 目录树仍为 `9258d4689a902416d188527e1f3592033f5bc8d5`，Android NDK 正式版仍为 `30.0.16248370`，Arm GNU 工具链仍用 `15.3.Rel2`。[AOSP Clang](https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/+/refs/heads/main-kernel/) · [Android NDK](https://developer.android.com/ndk/downloads/) · [Arm GNU 工具链](https://gitlab.arm.com/api/v4/projects/10698/packages?package_type=generic&package_name=gnu-toolchain&order_by=created_at&sort=desc)

## 本地构建

运行 `local-full-20261203-074409` 使用控制提交 `7642667f6a83f5c8c018a95788399c0942f54dba`。本地只编译了完整配置的一个 Image。KPM 注入、AnyKernel3 打包和 Windows 导出校验均通过。安装包 SHA-256 为 `9dba0f0e3b7dbd5eb51493deedda55ee78ad07a000d165640d4e2f73e2b5f0fc`。SUSFS arm64 工具 SHA-256 为 `921d4b03bcf8d9586bbf50c8cb3d396ca8b0df12edbb1e5a41359b72306da0b6`。此包为待真机验证的候选。
