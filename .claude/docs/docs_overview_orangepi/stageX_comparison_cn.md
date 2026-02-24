# RK3566 vs RV1106 启动过程对比分析

本文档对 Orange Pi 3B (RK3566) 和 Luckfox Pico Ultra W (RV1106) 两款 Rockchip 平台的
启动过程进行横向技术对比，重点分析 AArch64 与 ARMv7 架构在 boot chain 上的差异。

## 平台概览

| 特性 | Orange Pi 3B (RK3566) | Luckfox Pico Ultra W (RV1106) |
|------|----------------------|-------------------------------|
| SoC | Rockchip RK3566 | Rockchip RV1106G3 |
| 架构 | ARMv8-A (AArch64) | ARMv7-A (32-bit) |
| CPU | 4x Cortex-A55 @ 1.8GHz | 1x Cortex-A7 @ 816MHz |
| 内存 | 8GB LPDDR4X @ 1056MHz, BW=32 | 256MB DDR3 @ 924MHz, BW=16 |
| 存储 | 64GB SD 卡（板上无 eMMC） | 8GB eMMC |
| U-Boot | 2017.09-orangepi (Rockchip fork) | 2017.09 (Rockchip fork) |
| 内核 | Linux 6.6.0-rc5-rockchip-rk356x | Linux 5.10.160 |
| 发行版 | Debian Bookworm (Orange Pi 1.0.8) | Buildroot (BusyBox init) |
| 构建系统 | orangepi-build | Luckfox SDK (project/build.sh) |
| UART 日志行数 | 773 行 | 802 行 |

## 启动链对比

两个平台均使用 Rockchip 标准 boot chain，但 AArch64 架构引入了 ATF (BL31) 阶段：

| 启动阶段 | RK3566 (AArch64) | RV1106 (ARMv7) | 说明 |
|----------|-------------------|-----------------|------|
| BootROM | 有 | 有 | 芯片内置，加载 DDR blob |
| DDR Init | DDR blob (84 行训练日志) | DDR blob (9 行) | 内存初始化 |
| SPL | TPL/SPL (661ms) | SPL (383ms) | 加载下一级 |
| ATF/BL31 | BL31 v2.3 (EL3) | **无** | ARMv7 无 EL3 |
| OP-TEE | 未使用 | 有 (FIT 组件) | 安全世界 |
| U-Boot | U-Boot proper (5069ms) | U-Boot proper (795ms) | 主引导程序 |
| Kernel | Linux 6.6 (~4.6s) | Linux 5.10 (484ms) | 操作系统内核 |
| Init | systemd (~2.4s) | BusyBox init (16.1s) | 用户空间初始化 |

关键差异：RK3566 作为 AArch64 平台，必须通过 ATF (BL31) 在 EL3 建立 Secure Monitor，
管理 Exception Level 切换。RV1106 作为 ARMv7 平台没有 EL3 概念，使用 OP-TEE 实现
TrustZone 安全世界，但不需要 Secure Monitor 层。

## 按主题横向对比

### DDR 初始化

| 对比项 | RK3566 | RV1106 |
|--------|--------|--------|
| 内存类型 | LPDDR4X 8GB | DDR3 256MB |
| 总线宽度 | BW=32 | BW=16 |
| 频率 | 1056MHz | 924MHz |
| 训练日志 | 84 行 (详细) | 9 行 (精简) |
| 频率步进 | 4 级 (328/528/780/1056 MHz) | 未显示 |
| 训练项目 | Read/Write/CA training per CS | 最小化输出 |

RK3566 的 DDR 初始化过程输出了完整的 LPDDR4X 训练数据，包含 4 个频率步进点，
每个步进点对每个 CS (Chip Select) 执行 read training、write training 和 CA training。
这反映了 LPDDR4X 协议的复杂性——高速信号需要精确的时序校准。

RV1106 的 DDR3 初始化仅输出 9 行日志。DDR3 协议较简单，256MB 容量也意味着
更少的 rank/CS 需要训练。两者均使用 Rockchip 闭源 DDR blob 完成初始化。

### 引导链架构

**RK3566 (AArch64): SPL -> ATF (BL31) -> U-Boot**

AArch64 架构定义了 4 个 Exception Level (EL0-EL3)。EL3 是最高特权级别，
运行 Secure Monitor (ATF/BL31)。启动流程为：

1. SPL 在 EL3 启动，加载 ATF BL31 到 SRAM/DRAM
2. ATF BL31 接管 EL3，初始化 GICv3、PSCI 框架
3. ATF 将 U-Boot 放置在 EL2 (Non-secure) 启动
4. U-Boot 在 EL2 运行，最终将 Linux 内核放在 EL2 或 EL1 启动

ATF 在整个系统生命周期内驻留在 EL3，处理 SMC (Secure Monitor Call) 请求，
包括 CPU 电源管理 (PSCI)、安全世界切换等。

**RV1106 (ARMv7): SPL -> U-Boot**

ARMv7 架构没有 EL3 概念，使用传统的 Secure/Non-secure 世界模型 (TrustZone)。
启动流程更简单：

1. SPL 在 Secure SVC 模式启动，直接加载 U-Boot
2. U-Boot 在 Secure SVC 模式运行
3. Linux 内核在 Non-secure SVC 模式运行

RV1106 的 FIT 镜像中包含 OP-TEE 组件用于 TrustZone 安全世界，
但不需要类似 ATF 的 Secure Monitor 层来管理 Exception Level 切换。

### FIT 镜像结构

| FIT 组件 | RK3566 | RV1106 |
|----------|--------|--------|
| uboot | 有 | 有 |
| fdt | 有 | 有 |
| atf-1 | 有 (BL31 主代码, DRAM) | 无 |
| atf-2 | 有 (BL31 辅助, SRAM) | 无 |
| atf-3 | 有 (BL31 辅助, SRAM) | 无 |
| optee | 无 | 有 |
| **总计** | **5 个组件** | **3 个组件** |

RK3566 的 ATF BL31 被拆分为 3 个 FIT 组件 (atf-1/atf-2/atf-3)，分别加载到
DRAM 和 SRAM 的不同地址。这是因为 BL31 需要在 SRAM 中保留部分代码用于
CPU suspend/resume 等低功耗操作（DRAM 可能处于 self-refresh 状态）。

RV1106 使用 OP-TEE 替代 ATF，作为单一组件打包在 FIT 镜像中。

### U-Boot 硬件初始化

| 对比项 | RK3566 | RV1106 |
|--------|--------|--------|
| Clock PLLs | 8 个 (apll/dpll/gpll/cpll/npll/vpll/hpll/ppll) | 4 个 (apll/dpll/gpll/cpll) |
| PMIC | RK8090 (4 路电压轨) | 简化电源管理 |
| 电压轨 | vdd_cpu / vdd_logic / vdd_gpu / vdd_npu | 未详细列出 |
| MMC 控制器 | 3 个 | 1 个 |
| 中断控制器 | GICv3 | GICv2 |

RK3566 的时钟树复杂度远高于 RV1106，8 个 PLL 分别服务于 CPU、DDR、GPU、
NPU、视频编解码、HDMI 等子系统。RK8090 PMIC 提供独立的电压轨，支持 DVFS
(动态电压频率调节)。

RV1106 作为精简型 IoT SoC，4 个 PLL 即可满足需求，电源管理也相应简化。
时钟和电源子系统的复杂度直接反映了 SoC 的功能定位差异。

### 内核与用户空间

| 对比项 | RK3566 | RV1106 |
|--------|--------|--------|
| 内核版本 | Linux 6.6.0-rc5 | Linux 5.10.160 |
| Init 系统 | systemd (Debian) | BusyBox init (Buildroot) |
| 根文件系统 | Debian Bookworm (完整 Linux) | Buildroot (最小化) |
| UART 日志详细度 | 高 (verbosity=7, earlycon=on) | 高 (完整内核 + init + 驱动加载) |
| 日志总行数 | 773 行 | 802 行 |
| 内核启动耗时 | ~4.6s (0→4.61s 到根文件系统挂载) | ~484ms |
| SMP 核心数 | 4 核 (CPU 0-3, EL2 启动) | 单核 (无 SMP) |
| 中断控制器 (内核侧) | GICv3 (ITS + 亲和性路由) | GICv2 |
| PCIe | 有 (链路超时 ~1.1s) | 无 |
| USB 控制器 | xHCI + EHCI/OHCI (7 bus) | 无 USB host |
| 显示 | rockchipdrm + dw-hdmi | 无 |
| 以太网 | stmmac GMAC (Gigabit) | 有 |

两个平台现在都有完整的内核启动日志。RK3566 的内核启动耗时（~4.6s）远高于 RV1106（~484ms），
主要原因：

1. PCIe 链路建立超时占 ~1.1s（RV1106 无 PCIe）
2. USB 子系统枚举 7 个 bus（RV1106 无 USB host）
3. DRM/HDMI 显示子系统初始化（RV1106 无显示输出）
4. SD 卡 SDR104 tuning 失败后回退 50MHz，额外耗时
5. 4 核 SMP 启动开销（RV1106 单核）

RK3566 使用 systemd 作为 init 系统，从 PID 1 启动到登录提示符约 2.4s。
RV1106 使用 BusyBox init，但包含大量 IoT 应用启动（摄像头、网络服务），
用户空间耗时 9.4s + 应用层 6.7s，总计远超 RK3566 的 systemd 启动。

## 启动时间对比

| 启动阶段 | RK3566 耗时 | RV1106 耗时 | 说明 |
|----------|-------------|-------------|------|
| DDR Init | (包含在 SPL 中) | 34ms | RK3566 未单独计时 |
| SPL | 661ms | 383ms | RK3566 含 DDR 训练 |
| ATF/BL31 | (包含在 U-Boot 计时中) | N/A | RV1106 无 ATF |
| U-Boot | 5069ms | 795ms | RK3566 含设备扫描 |
| Kernel (到根文件系统挂载) | ~4.6s | 484ms | 内核时间戳 |
| Init/Userspace | ~2.4s (systemd) | 9448ms | systemd vs BusyBox |
| 应用启动 | N/A | 6693ms | Luckfox IoT 应用层 |
| **合计** | **~13.7s (到 login)** | **17.8s (到 login)** | 全链路对比 |

RK3566 全程约 13.7s 到达登录提示符，RV1106 约 17.8s。但两者不可简单比较：

1. RK3566 是 4× A55 @ 1.8GHz + 8GB RAM 的桌面级 SBC，运行 Debian + systemd
2. RV1106 是 1× A7 @ 816MHz + 256MB RAM 的 IoT 设备，运行 Buildroot + BusyBox init + 大量 IoT 服务
3. RK3566 的内核启动耗时（4.6s）远高于 RV1106（484ms），主要因为外设更多（PCIe、USB、HDMI、SD tuning）
4. RV1106 的用户空间耗时（16.1s）远高于 RK3566（2.4s），因为包含摄像头、网络等 IoT 服务启动
5. RK3566 的 U-Boot 阶段（5069ms）包含从 SD 卡加载 31MB 内核 + 14.6MB ramdisk，I/O 是瓶颈

## 架构差异总结

AArch64 (ARMv8-A) 与 ARMv7-A 的关键架构差异直接影响了启动流程设计：

| 架构特性 | AArch64 (RK3566) | ARMv7 (RV1106) |
|----------|-------------------|-----------------|
| Exception Level | EL0-EL3 (4 级) | USR/FIQ/IRQ/SVC/ABT/UND/SYS (7 模式) |
| Secure Monitor | ATF BL31 (EL3 常驻) | 无需 (TrustZone 通过 Monitor 模式) |
| 中断控制器 | GICv3 (亲和性路由) | GICv2 (CPU interface) |
| 地址空间 | 64-bit (支持 >4GB RAM) | 32-bit (最大 4GB，含 LPAE 扩展) |
| CPU 电源管理 | PSCI (通过 SMC 调用 ATF) | 直接寄存器操作或简化 PSCI |
| 安全世界 | ATF + 可选 OP-TEE | OP-TEE (直接) |
| 启动复杂度 | 高 (多级 EL 切换) | 低 (模式切换较简单) |

AArch64 的 Exception Level 模型是启动链差异的根本原因：

- EL3 (Secure Monitor) 必须由 ATF BL31 占据，负责安全世界切换和 PSCI 服务
- EL2 (Hypervisor) 可选，U-Boot 和 Linux 可在此级别运行
- EL1 (OS Kernel) 是 Linux 内核的标准运行级别
- EL0 (User) 运行用户态程序

ARMv7 没有这种层级结构，Secure Monitor 模式是可选的，启动流程因此更加直接。
RV1106 选择使用 OP-TEE 实现 TrustZone 功能，但不需要常驻的 Secure Monitor 层。

## 参考文档

本对比分析基于以下阶段文档：

**Orange Pi 3B (RK3566) 启动分析系列：**

- [stage1_ddr_init_cn.md](stage1_ddr_init_cn.md) — DDR 初始化阶段分析
- [stage2_uboot_spl_cn.md](stage2_uboot_spl_cn.md) — U-Boot SPL 阶段分析
- [stage3_atf_bl31_cn.md](stage3_atf_bl31_cn.md) — ATF BL31 阶段分析
- [stage4_uboot_proper_cn.md](stage4_uboot_proper_cn.md) — U-Boot proper 阶段分析
- [stage5_kernel_login_cn.md](stage5_kernel_login_cn.md) — 内核早期启动与核心子系统分析
- [stage6_drivers_cn.md](stage6_drivers_cn.md) — 设备驱动探测与文件系统挂载分析
- [stage7_systemd_login_cn.md](stage7_systemd_login_cn.md) — systemd 初始化与登录分析
- [stage0_uart_StartupLog.log](stage0_uart_StartupLog.log) — 原始 UART 启动日志 (773 行)

**Luckfox Pico Ultra W (RV1106) 启动日志：**

- RV1106 UART 启动日志 (802 行) — 来自 Luckfox SDK 构建的 Buildroot 系统
