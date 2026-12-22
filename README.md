# SukiSU Nova for OnePlus 8T

为 OnePlus 8T（kebab）的 LineageOS 24.0 构建 Linux 4.19 内核，集成 SukiSU Nova、SUSFS 和 SELinux hide。

[下载 35204 内核 ZIP](https://github.com/Chinohana/SukiSU-Nova-for-OnePlus-8T-kebab/releases/download/v2026.12.22-ksu35204-kpm/SukiSU-Nova-OnePlus8T-LOS24.0-35204-AnyKernel3.zip) · [本地构建](docs/LOCAL-BUILD.md) · [自定义构建](docs/CUSTOM-BUILD.md) · [文档目录](docs/README.md)

## 设备与版本

| 项目 | 版本 |
| --- | --- |
| 设备 | OnePlus 8T，代号 kebab；已测试 KB2000 |
| 系统 | LineageOS 24.0，Android 17 |
| 内核 | LineageOS 4.19 |
| 当前源码 | SukiSU Nova builtin，驱动版本 35204，SUSFS v2.4.0 |
| 编译器 | Android Clang 23.0.1（r614150，构建 16836431） |
| 当前正式版 | [v2026.12.22-ksu35204-kpm](https://github.com/Chinohana/SukiSU-Nova-for-OnePlus-8T-kebab/releases/tag/v2026.12.22-ksu35204-kpm) |

2026 年 12 月 22 日，维护者确认 35204 完整版通过全部 16 项真机检查，包括 KPM 模块加载和卸载。配套 Manager 来自 [SukiSU Nova 上游构建 646](https://git.nya.shirkneko.top:20003/shirkneko/SukiSU/actions/runs/646)。

## KPM

完整版默认启用 KPM。从 35138 起，构建脚本直接使用 [SukiSU KernelPatch 0.14.0](https://github.com/SukiSU-Nova/SukiSU_KernelPatch_patch/releases/tag/0.14.0) 发布的 `kpimg` 和 `kptools-linux`，按[构建配置](config/build-pins.env)逐一校验 SHA-256。该版本未应用本地 KernelPatch 补丁。

SukiSU 41176 KPM 内核已在 KB2000 上验证。hello 模块连续 25 次加载、查询和卸载，AWDL 探针连续 25 次挂接和撤除 WLAN 回调。基于 KPM 的 AirDrop 模块也完成了与 iPhone 的双向文件传输。Nova 30000 KPM 版本已通过维护者确认的 16 项真机检查，包括 KPM 加载和卸载。

## 下载与安装

[下载内核 ZIP](https://github.com/Chinohana/SukiSU-Nova-for-OnePlus-8T-kebab/releases/download/v2026.12.22-ksu35204-kpm/SukiSU-Nova-OnePlus8T-LOS24.0-35204-AnyKernel3.zip) · [下载上游 Manager 35204（arm64-v8a）](https://git.nya.shirkneko.top:20003/shirkneko/SukiSU/releases/download/manager-ci/SukiSU_Nova_v3.0.1_35204-arm64-v8a-release.apk) · [发布说明](https://github.com/Chinohana/SukiSU-Nova-for-OnePlus-8T-kebab/releases/tag/v2026.12.22-ksu35204-kpm)

内核 ZIP 的 SHA-256 为 `0a721c9bd4e46e165b162dceb9d325960dd0000735b4651aa9812c1adb900a5c`。在下载目录中运行以下 PowerShell 命令，确认结果一致后再安装。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\SukiSU-Nova-OnePlus8T-LOS24.0-35204-AnyKernel3.zip'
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

Nova 35138 继续使用 Android Clang 23.0.1（`r614150`）。在 OnePlus 8T（KB2000）上，换用 Clang 24.0.1（`r639965`）编译 Linux 4.19.325 后，带 KPM 的内核卡在启动画面。手机超过两分钟没有重新连接 ADB，最后需要手动强制关机。

我们用 SukiSU KernelPatch 0.14.0 发布的同一套 `kpimg` 和 `kptools-linux` 做了对照。下表中的 Clang 版本指编译 Linux 内核的工具链。

| 内核 | KernelPatch | 真机结果 |
| --- | --- | --- |
| Clang 23 | 官方发布附件 | Android 完成启动，内核日志中的 KP 编译时间与附件一致 |
| Clang 24 | 未注入 | 约 23 秒后 ADB 上线，Android 完成启动 |
| Clang 24 | 官方发布附件 | Fastboot 报告启动成功，随后手机卡死 |

两次 Clang 24 测试用的原始 `Image` 的 SHA-256 相同，打包所用的底包不同。下面的定位实验使用单独编译的诊断镜像。

#### 启动卡在哪一步

KernelPatch 初始化系统调用分发器时，先按完整名称查找 `invoke_syscall`。如果找不到，就调用 `kallsyms_on_each_symbol()` 遍历符号表，逐个检查编译器是否给函数名加了后缀。我们离线检查了两份内核的符号表，Clang 23 和 24 都找不到这个函数的原名或带后缀的名字。两者都会走到遍历这一步。

在 Clang 24 上，只跳过这一次后缀查找，后续的 `resolve_struct()` 就能继续执行，手机也能开机。保留查找、让初始化在 `resolve_struct()` 之前返回，手机仍会卡死。接着我们保留遍历，逐步减少回调执行的操作。

| 回调执行的操作 | 真机结果 |
| --- | --- |
| 收到第一个符号就停止遍历 | 能开机 |
| 每次直接返回，继续遍历 | 走完 218,750 个内置符号和末尾的模块遍历，能开机 |
| 执行后缀比较，丢弃比较结果 | 卡死 |
| 只读内核传入的当前符号名的首字节 | 能开机 |
| 只读 KernelPatch 中待查字符串 `invoke_syscall` 的首字节 | 卡死 |

我们发现，空回调能走完整张符号表，而回调只读一个字节就能复现卡死。区别在于读哪里。读内核栈上的符号名能开机，读 KernelPatch 映像里的 `invoke_syscall` 字符串会卡死。即使同在 KernelPatch 映像里，读回调入口（偏移 `0x3fa8`）也能开机，读字符串首字节（偏移 `0xeb80`）就会卡死。

#### 为什么没有采用本地补丁

我们把 `invoke_syscall` 提前复制到栈上，让回调读取副本。这样既保留了完整的后缀查找，也让 Clang 24 内核成功启动。

我们初步推断，卡死与回调读取待查字符串时的内存布局有关。栈复制补丁改变了读取位置，重新编译也改变了栈帧和原字符串的地址。我们把它当作临时方案。要区分这几个因素，还需要对照卡死时的实际访问地址、页表和异常寄存器记录。

我们还检查了页表。在一份能启动的诊断镜像中，抽查的四个页表项权限相同。随后，我们单独回移了上游 12 月 10 日的页表修复。两次临时启动 Clang 24 测试镜像后，我们都从 `/proc/version` 看到，最终运行的是槽内原有的 Clang 23 内核。[上游页表修复](https://github.com/bmax121/KernelPatch/commit/7033bbc7d3758bebf202f22e6ae6efab2323ed8c)

因此，35138 沿用已通过真机验收的 Clang 23 和原版 SukiSU KernelPatch 发布附件。等上游提供相关修复后，我们会在 8T 上复测 Clang 24 的多次启动和 KPM 加载、卸载，再决定是否升级。[KernelPatch #362](https://github.com/bmax121/KernelPatch/issues/362)

### TA Enhanced 与软重启

TA Enhanced v5.53.1 会停止 LineageOS 充电 HAL，导致软重启卡在启动阶段。移除模块中的停服务代码后，两次软重启通过。详见 [TA Enhanced #46](https://github.com/Enginex0/tricky-addon-enhanced/issues/46)。

## 上游项目

- [SukiSU Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)
- [SukiSU KernelPatch](https://github.com/SukiSU-Nova/SukiSU_KernelPatch_patch)
- [SUSFS4KSU](https://gitlab.com/simonpunk/susfs4ksu)
- [AnyKernel3](https://github.com/osm0sis/AnyKernel3)
- [LineageOS OnePlus SM8250 kernel](https://github.com/LineageOS/android_kernel_oneplus_sm8250)
