# SukiSU Nova for OnePlus 8T

为 OnePlus 8T（kebab）的 LineageOS 24.0 构建 Linux 4.19 内核，集成 SukiSU Nova、SUSFS 和 SELinux hide。

[下载正式版本](https://github.com/Chinohana/SukiSU-Nova-for-OnePlus-8T-kebab/releases/latest) · [本地构建](docs/LOCAL-BUILD.md) · [自定义构建](docs/CUSTOM-BUILD.md) · [文档目录](docs/README.md)

## 设备与版本

| 项目 | 版本 |
| --- | --- |
| 设备 | OnePlus 8T，代号 kebab；已测试 KB2000 |
| 系统 | LineageOS 24.0，Android 17 |
| 内核 | LineageOS 4.19 |
| 当前源码 | SukiSU Nova builtin，驱动版本 35138，SUSFS v2.4.0 |
| 编译器 | Android Clang 23.0.1（r614150，构建 16836431） |
| 当前正式版 | [v2026.12.05-ksu35136-kpm](https://github.com/Chinohana/SukiSU-Nova-for-OnePlus-8T-kebab/releases/tag/v2026.12.05-ksu35136-kpm) |

2026 年 12 月 12 日，35138 完整版候选包在 KB2000 上通过全部 16 项真机检查，包括 KPM 模块加载和卸载。驱动和 Manager 的版本选择见[上游同步记录](docs/UPSTREAMS-20261209.md)。

## KPM

完整版默认启用 KPM，安装包名称带有 `KPM`。从 35138 起，构建脚本直接使用 [SukiSU KernelPatch 0.14.0](https://github.com/SukiSU-Nova/SukiSU_KernelPatch_patch/releases/tag/0.14.0) 发布的 `kpimg` 和 `kptools-linux`，按[构建配置](config/build-pins.env)逐一校验 SHA-256。该版本未应用本地 KernelPatch 补丁。

SukiSU 41176 KPM 内核已在 KB2000 上验证。hello 模块连续 25 次加载、查询和卸载，AWDL 探针连续 25 次挂接和撤除 WLAN 回调。基于 KPM 的 AirDrop 模块也完成了与 iPhone 的双向文件传输。Nova 30000 KPM 版本已通过维护者确认的 16 项真机检查，包括 KPM 加载和卸载。

## 下载与安装

从 [Release 页面](https://github.com/Chinohana/SukiSU-Nova-for-OnePlus-8T-kebab/releases/latest)下载内核 ZIP，配套 Manager 从发布说明中的上游链接获取。用 PowerShell 计算 ZIP 的 SHA-256，与发布说明中的校验值核对。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\下载的内核包.zip'
```

操作前解锁 Bootloader，备份 `boot_a` 和 `boot_b`，保存哈希，记录活动槽位及 Fastboot 恢复方法。

1. 确认设备、ROM 和安装包哈希，在支持 AnyKernel3 的 Recovery 中安装 ZIP。
2. 开机后检查 root、SELinux、SUSFS、网络、相机、指纹、音频和文件读写。
3. 出现启动故障时，通过 Fastboot 恢复原 boot 备份，并保留日志。

AnyKernel3 替换 boot 内的内核并保留 ramdisk。临时启动需要从当前 ROM 的原始 boot 制作包含目标 Image 的完整 `boot.img`。

## 功能配置

完整配置包括 SUS Path、SUS Mount、SUS Kstat、SUS Maps、Spoof Uname、Spoof Cmdline、Open Redirect、符号隐藏、SUSFS Logging、priority UID filter 和 SELinux hide。隐藏规则、UID 名单与 SELinux hide 运行时开关由使用者配置。

维护者在本地构建单个 `extended-full + SELinux hide` Image，按实际产物和真机记录验收。自定义配置可通过自己的 Fork 或克隆仓库使用手动工作流，具体入口见[本地构建说明](docs/LOCAL-BUILD.md)和[自定义构建说明](docs/CUSTOM-BUILD.md)。

## 已知问题

### 为什么沿用 Clang 23

在 OnePlus 8T（KB2000）上，用 Android Clang 24.0.1（r639965）编译的 Linux 4.19.325 内核可以启动。给同一份内核注入 SukiSU KernelPatch 0.14.0 后，手机卡在启动画面，需要手动强制关机。换用 Clang 23.0.1 编译内核，配合同一套 KernelPatch 发布附件，Android 能正常启动。

排查时，跳过 `invoke_syscall` 的符号后缀查找可以恢复启动。具体卡死原因仍待确认。项目暂缓升级到 Clang 24，继续用 Clang 23 构建。等上游提供修复后，再在 8T 上复测启动和 KPM 功能，通过后再考虑升级。[KernelPatch #362](https://github.com/bmax121/KernelPatch/issues/362)

### TA Enhanced 与软重启

TA Enhanced v5.53.1 会停止 LineageOS 充电 HAL，导致软重启卡在启动阶段。移除模块中的停服务代码后，两次软重启通过。详见 [TA Enhanced #46](https://github.com/Enginex0/tricky-addon-enhanced/issues/46)。

## 上游项目

- [SukiSU Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)
- [SukiSU KernelPatch](https://github.com/SukiSU-Nova/SukiSU_KernelPatch_patch)
- [SUSFS4KSU](https://gitlab.com/simonpunk/susfs4ksu)
- [AnyKernel3](https://github.com/osm0sis/AnyKernel3)
- [LineageOS OnePlus SM8250 kernel](https://github.com/LineageOS/android_kernel_oneplus_sm8250)
