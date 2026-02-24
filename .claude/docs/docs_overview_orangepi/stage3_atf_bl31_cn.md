# 阶段 3：ARM Trusted Firmware (BL31) 分析

## 日志内容（第 99-116 行）

```
 99→INFO:    Preloader serial: 2
100→NOTICE:  BL31: v2.3():v2.3-152-g4e725b15f:cl
101→NOTICE:  BL31: Built : 10:51:13, Jul 15 2021
102→INFO:    GICv3 without legacy support detected.
103→INFO:    ARM GICv3 driver initialized in EL3
104→INFO:    pmu v1 is valid
105→INFO:    dfs DDR fsp_param[0].freq_mhz= 1056MHz
106→INFO:    dfs DDR fsp_param[1].freq_mhz= 324MHz
107→INFO:    dfs DDR fsp_param[2].freq_mhz= 528MHz
108→INFO:    dfs DDR fsp_param[3].freq_mhz= 780MHz
109→INFO:    Using opteed sec cpu_context!
110→INFO:    boot cpu mask: 0
111→INFO:    BL31: Initializing runtime services
112→WARNING: No OPTEE provided by BL2 boot loader, Booting device
             without OPTEE initialization. SMC's destined for OPTEE
             will return SMC_UNK
113→ERROR:   Error initializing runtime service opteed_fast
114→INFO:    BL31: Preparing for EL3 exit to normal world
115→INFO:    Entry point address = 0xa00000
116→INFO:    SPSR = 0x3c9
```

## 功能概述

**ARM Trusted Firmware BL31** 是 AArch64 Secure Monitor，运行在 ARM 最高特权级
EL3（Exception Level 3）。这一阶段是 **AArch64 架构独有的** — 例如 RV1106
（ARMv7-M 架构）的启动流程中不存在等价阶段，因为 ARMv7 没有 EL3 Secure Monitor
的概念（ARMv7 使用 TrustZone Monitor 模式，但实现方式完全不同）。

BL31 在本阶段完成以下关键任务：

1. **GICv3 中断控制器初始化** — 配置 Generic Interrupt Controller v3，建立安全世界
   与普通世界之间的中断路由
2. **PMU 固件验证** — 验证电源管理单元驱动
3. **DDR 频率调度参数注册** — 注册 4 个 DDR DVFS 频率切换点，供 Linux 内核运行时
   通过 SMC 调用进行动态频率切换
4. **安全服务初始化** — 尝试初始化 OP-TEE dispatcher（本镜像未包含 OP-TEE）
5. **异常级别切换** — 从 EL3 退出到 Normal World，将控制权交给 U-Boot Proper
   （运行在 EL2）

## 代码位置

### BL31 二进制文件

- **路径**: `external/cache/sources/rkbin-tools/rk35/rk3568_bl31_v1.28.elf`
- **类型**: 预编译 ELF 二进制（由 Rockchip 提供，无源代码）
- **ATF 版本**: v2.3-152-g4e725b15f（基于 ARM TF-A v2.3，含 Rockchip 152 个补丁）
- **编译时间**: 2021-07-15 10:51:13

### 构建系统配置

```bash
# external/config/sources/families/include/rockchip64_common.inc:79
BL31_BLOB='rk35/rk3568_bl31_v1.28.elf'
```

BL31 不由 orangepi-build 从源码编译，而是作为预编译 blob 由 SPL 打包进 FIT 镜像
（`u-boot.itb`），在 SPL 阶段被加载到 `0x00040000` 并跳转执行。

## 详细分析

### 第 99 行：串口配置

```
INFO:    Preloader serial: 2
```

ATF 继承了 SPL（Preloader）阶段的串口配置，使用 **UART2** 作为调试输出。这与
`rockchip64_common.inc:14` 中定义的 `SERIALCON=ttyS2:1500000` 一致。ATF 不会
重新初始化串口控制器，而是直接复用 SPL 已经配置好的 UART2 寄存器状态。

### 第 100-101 行：BL31 版本

```
NOTICE:  BL31: v2.3():v2.3-152-g4e725b15f:cl
NOTICE:  BL31: Built : 10:51:13, Jul 15 2021
```

版本信息解读：

- **v2.3** — 基于 ARM Trusted Firmware-A（TF-A）上游 v2.3 版本
- **152-g4e725b15f** — 在 v2.3 tag 之上有 152 个额外提交，最新提交哈希为
  `4e725b15f`。这些是 Rockchip 针对 RK35xx 平台的定制补丁
- **Built : 10:51:13, Jul 15 2021** — 编译时间戳

注意版本号差异：BL31 blob 文件名中的 **v1.28** 是 Rockchip 内部的发布版本编号
体系，与 ARM TF-A 上游版本号 **v2.3** 是两套独立的版本管理。v1.28 对应的是
Rockchip rkbin 仓库中的第 28 次 BL31 发布。

### 第 102-103 行：GICv3 初始化

```
INFO:    GICv3 without legacy support detected.
INFO:    ARM GICv3 driver initialized in EL3
```

RK3566 集成了 **GICv3**（Generic Interrupt Controller v3）中断控制器。GICv3 相比
GICv2 的主要改进：

- **Affinity Routing** — 支持基于亲和性的中断路由，适用于多核/多簇拓扑
- **系统寄存器访问** — 通过 ICC_* 系统寄存器访问 CPU Interface，不再需要
  Memory-Mapped 方式
- **安全分组** — Group 0（Secure）/ Group 1 Secure / Group 1 Non-Secure
  三组中断分离

"without legacy support" 表示该 GICv3 实现 **不包含 GICv2 兼容模式**。某些
GICv3 实现提供 Legacy 模式以兼容 GICv2 软件，但 RK3566 的 GIC 不支持此模式。
这意味着所有中断处理软件（包括 U-Boot 和 Linux 内核）都必须使用 GICv3 原生驱动。

GICv3 在 EL3 初始化是必要的，因为安全组（Group 0）中断的配置只能在 EL3 完成。
BL31 作为常驻 EL3 固件，后续还负责处理来自 Normal World 的 SMC 调用中涉及中断
控制器重配置的请求。

### 第 104 行：PMU 验证

```
INFO:    pmu v1 is valid
```

**PMU**（Power Management Unit）驱动版本 v1 验证通过。RK3566 的 PMU 负责：

- CPU 核心的电源域管理（power domain on/off）
- 系统休眠/唤醒控制
- 电压域切换

BL31 验证 PMU 固件版本以确保与当前 ATF 版本兼容。PMU 驱动在 BL31 运行期间持续
工作，处理来自 Linux 内核的 PSCI（Power State Coordination Interface）调用，
例如 CPU hotplug、系统挂起等操作。

### 第 105-108 行：DDR 频率调度参数

```
INFO:    dfs DDR fsp_param[0].freq_mhz= 1056MHz
INFO:    dfs DDR fsp_param[1].freq_mhz= 324MHz
INFO:    dfs DDR fsp_param[2].freq_mhz= 528MHz
INFO:    dfs DDR fsp_param[3].freq_mhz= 780MHz
```

BL31 注册了 4 个 DDR **FSP**（Frequency Set Point）频率切换点，用于运行时 DDR
DVFS（Dynamic Voltage and Frequency Scaling）：

| FSP 索引 | 频率 | 用途 |
|----------|------|------|
| 0 | 1056 MHz | 最高性能（满载运行） |
| 1 | 324 MHz | 最低功耗（待机/空闲） |
| 2 | 528 MHz | 中等负载 |
| 3 | 780 MHz | 较高负载 |

这 4 个频率与[阶段 1：DDR 初始化](stage1_ddr_init_cn.md)中 DDR PHY 训练的 4 个
频率阶梯完全对应。DDR 训练阶段已经为每个频率点校准了时序参数（PHY 驱动强度、
ODT、Vref、clock skew 等），BL31 在此注册这些频率点后，Linux 内核的 devfreq
子系统可以通过 SMC 调用请求 BL31 在运行时切换 DDR 频率。

频率切换的实际操作必须在 EL3（BL31）中完成，因为 DDR 控制器的重配置涉及到
关键的时序窗口，需要暂停所有内存访问，这只有在最高特权级才能安全执行。

### 第 109-110 行：CPU 上下文

```
INFO:    Using opteed sec cpu_context!
INFO:    boot cpu mask: 0
```

- **"Using opteed sec cpu_context"** — ATF 为 OP-TEE dispatcher（opteed）准备了
  Secure CPU 上下文结构体。即使最终 OP-TEE 未被加载，ATF 仍然会预分配这个上下文，
  因为上下文分配发生在 OP-TEE 存在性检查之前
- **"boot cpu mask: 0"** — 启动 CPU 掩码为 0，表示 **CPU0** 是引导处理器（BSP,
  Bootstrap Processor）。其他 CPU 核心（CPU1-CPU3）此时处于关闭状态，将在 Linux
  内核启动后通过 PSCI CPU_ON 调用由 BL31 逐一唤醒

### 第 111-113 行：OPTEE 缺失

```
INFO:    BL31: Initializing runtime services
WARNING: No OPTEE provided by BL2 boot loader, Booting device
         without OPTEE initialization. SMC's destined for OPTEE
         will return SMC_UNK
ERROR:   Error initializing runtime service opteed_fast
```

BL31 在初始化运行时服务（Runtime Services）时发现 OP-TEE 缺失：

- **根本原因**: BL31 编译时启用了 **opteed**（OP-TEE Dispatcher）支持，期望 SPL
  （在 ATF 术语中称为 BL2）通过 FIT 镜像提供 OP-TEE 二进制。但当前构建配置中
  未包含 OP-TEE 镜像
- **WARNING 含义**: 所有发往 Secure World 的 SMC（Secure Monitor Call）将返回
  `SMC_UNK`（Unknown），即调用方会收到"不支持"的响应
- **ERROR 含义**: `opteed_fast` 运行时服务注册失败。opteed_fast 是处理 Fast SMC
  （用于 OP-TEE 通信的 SMC 子类型）的服务

**对系统的实际影响**: 这对普通 Linux 运行 **无功能影响**。OP-TEE 主要用于以下
安全场景：

- DRM 内容保护（如 Widevine L1）
- 安全密钥存储（Secure Key Storage）
- 可信应用（Trusted Applications）执行

在不需要这些安全功能的场景下（如开发板日常使用），缺少 OP-TEE 完全正常。Linux
内核中的 TEE 子系统会检测到 OP-TEE 不可用并优雅地跳过初始化。

### 第 114-116 行：EL3 退出

```
INFO:    BL31: Preparing for EL3 exit to normal world
INFO:    Entry point address = 0xa00000
INFO:    SPSR = 0x3c9
```

BL31 完成所有初始化后，准备从 EL3 退出到 Normal World：

- **Entry point address = 0xa00000** — U-Boot Proper 的入口地址。这与
  [阶段 2：SPL](stage2_uboot_spl_cn.md) 中 FIT 镜像的 uboot 组件加载地址
  `0x00a00000` 完全一致。BL31 通过 `ERET` 指令跳转到此地址

- **SPSR = 0x3c9** — Saved Program Status Register，决定目标异常级别和处理器
  状态。二进制解码：

  ```
  0x3c9 = 0b 0000 0011 1100 1001

  位域分解：
  [3:0]  M = 0b1001 = 9  → EL2h 模式（使用 SP_EL2 栈指针）
  [4]    M[4] = 0        → AArch64 执行状态
  [5]    (reserved)
  [6]    F = 1           → FIQ 异常屏蔽
  [7]    I = 1           → IRQ 异常屏蔽
  [8]    A = 1           → SError 异常屏蔽
  [9]    D = 1           → Debug 异常屏蔽
  ```

  这意味着 U-Boot Proper 将在 **EL2h**（Hypervisor 模式，使用 SP_EL2）下运行，
  且所有四类异常（Debug、SError、IRQ、FIQ）均被屏蔽（DAIF 全部置 1）。

  选择 EL2 而非 EL1 是因为 U-Boot 需要在 EL2 配置虚拟化相关寄存器后，再将
  Linux 内核降级到 EL1 运行。异常屏蔽确保 U-Boot 初始化早期不会被未配置的
  中断打断。

## 相关文件

| 文件 | 用途 |
|------|------|
| `external/cache/sources/rkbin-tools/rk35/rk3568_bl31_v1.28.elf` | BL31 预编译二进制 |
| `external/config/sources/families/include/rockchip64_common.inc` | BL31 blob 路径配置（第 79 行） |
| `external/config/sources/families/include/rockchip64_common.inc` | UART 配置（第 14 行） |

## 下一阶段

→ [阶段 4：U-Boot Proper](stage4_uboot_proper_cn.md)
