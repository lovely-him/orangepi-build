# 阶段 5：内核早期启动与核心子系统

> 对应 UART 日志第 210-449 行（earlycon + ttyS2 console 输出）

## 日志内容（第 210-449 行）

```
210  [    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
211  [    0.000000] Linux version 6.6.0-rc5-rockchip-rk356x ...
212  [    0.000000] Machine model: Rockchip RK3566 OPi 3B
213  [    0.000000] earlycon: uart0 at MMIO32 0x00000000fe660000 (options '1500000n8')
214  [    0.000000] printk: bootconsole [uart0] enabled
     ...
277  [    0.002723] printk: console [tty1] enabled
278  [    0.003134] printk: bootconsole [uart0] disabled
279  [    0.003134] printk: bootconsole [uart0] disabled
280-349  （与 210-349 内容重复，见下方说明）
     ...
350  [    0.003737] Calibrating delay loop ... 48.00 BogoMIPS
     ...
386  [    0.020534] CPU: All CPU(s) started at EL2
     ...
420  [    0.898764] io scheduler bfq registered
     ...
449  [    2.069257] fe660000.serial: ttyS2 at MMIO 0xfe660000 ...
```

> 完整日志见 [stage0_uart_StartupLog.log](stage0_uart_StartupLog.log) 第 210-449 行。

## 功能概述

U-Boot 执行 `booti` 后，Linux 内核接管 CPU。本阶段覆盖从内核解压到核心子系统初始化完成，
包括 CPU 检测、内存管理初始化、中断控制器配置、多核启动和基础设施注册。

## 代码位置

- **内核分支**: `orange-pi-6.6-rk35xx`（`rockchip-rk356x.conf:16`）
- **内核配置**: `linux-rockchip-rk356x-current`
- **设备树**: `rk3566-orangepi-3b-v2.dtb`

## 详细分析

### 第 210-214 行：内核入口与 earlycon

```
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.6.0-rc5-rockchip-rk356x (root@him-virtual-machine)
               (aarch64-none-linux-gnu-gcc ... 9.2.1 20191025 ...) #1.0.8 SMP PREEMPT
               Sat Feb 21 16:23:07 HKT 2026
[    0.000000] Machine model: Rockchip RK3566 OPi 3B
[    0.000000] earlycon: uart0 at MMIO32 0x00000000fe660000 (options '1500000n8')
[    0.000000] printk: bootconsole [uart0] enabled
```

- **CPU ID `0x412fd050`**: ARM Cortex-A55 r2p0（MIDR_EL1 寄存器值）
  - `41` = ARM Ltd, `2f` = Cortex-A55, `d05` = variant/revision
- **编译信息**: 使用 ARM A-profile GCC 9.2.1 交叉编译，`#1.0.8` 对应 `REVISION="1.0.8"`
- **earlycon**: 内核参数 `earlycon` 触发自动探测，找到 UART0 @ 0xfe660000（即 UART2 物理地址），
  波特率 1500000n8。earlycon 在正式 console 驱动加载前提供 UART 输出

### 第 215-229 行：内存布局

```
[    0.000000] NUMA: Faking a node at [mem 0x0000000000200000-0x00000001ffffffff]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000000200000-0x00000000ffffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   [mem 0x0000000100000000-0x00000001ffffffff]
[    0.000000] cma: Reserved 128 MiB at 0x00000000e8000000 on node -1
```

| 区域 | 地址范围 | 大小 | 说明 |
|------|---------|------|------|
| DMA zone | 0x00200000 - 0xFFFFFFFF | ~3.75 GB | 4GB 以下，32-bit DMA 设备可访问 |
| DMA32 | 空 | 0 | AArch64 上 DMA32 与 DMA 合并 |
| Normal | 0x100000000 - 0x1FFFFFFFF | 4 GB | 4GB 以上高地址内存 |
| CMA | 0xE8000000 处 | 128 MB | 由 `extraargs=cma=128M` 指定，用于 GPU/VPU/DRM 连续内存分配 |

内存总量：8124416K（~7.75 GiB），可用 7724596K（~7.37 GiB）。差值 ~400MB 被内核代码（16.9MB）、
保留区域（268MB）和 CMA（128MB）占用。

### 第 230-234 行：PSCI 检测

```
[    0.000000] psci: PSCIv1.1 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: SMC Calling Convention v1.2
```

内核通过设备树探测到 PSCI v1.1 接口，由[阶段 3 ATF BL31](stage3_atf_bl31_cn.md) 提供。
内核后续通过 SMC 调用 ATF 来完成 CPU 电源管理（hotplug、suspend 等）。

### 第 236-240 行：CPU features

```
[    0.000000] CPU features: detected: GIC system register CPU interface
[    0.000000] CPU features: detected: Virtualization Host Extensions
[    0.000000] CPU features: detected: Qualcomm erratum 1009, or ARM erratum 1286807, 2441009
[    0.000000] CPU features: detected: ARM errata 1165522, 1319367, or 1530923
```

| Feature | 说明 |
|---------|------|
| GIC system register | GICv3 通过系统寄存器（ICC_*）访问，非 MMIO |
| VHE | 虚拟化宿主扩展，KVM 可在 EL2 直接运行 host 内核 |
| ARM erratum 1286807 | Cortex-A55 speculative AT 指令可能导致 TLB 错误，内核已 workaround |
| ARM erratum 1165522 | Cortex-A55 speculative store 可能绕过 permission check |

### 第 242-244 行：内核命令行

```
[    0.000000] Kernel command line: root=UUID=57ffbc11-... rootwait rootfstype=ext4
               splash=verbose earlycon console=ttyS2,1500000 console=tty1
               consoleblank=0 loglevel=7 ... cma=128M cgroup_enable=cpuset
               cgroup_memory=1 cgroup_enable=memory swapaccount=1
```

由 [boot-rockchip64.cmd](../../../external/config/bootscripts/boot-rockchip64.cmd) 拼接生成。
`loglevel=7` 来自 `/boot/orangepiEnv.txt` 中 `verbosity=7`。
`cgroup_*` 参数由 boot script 的 `docker_optimizations` 选项添加。

### 第 263-272 行：GICv3 内核侧初始化

```
[    0.000000] GICv3: 320 SPIs implemented
[    0.000000] GICv3: 0 Extended SPIs implemented
[    0.000000] GICv3: MBI range [296:319]
[    0.000000] GICv3: CPU0: found redistributor 0 region 0:0x00000000fd460000
```

[阶段 3](stage3_atf_bl31_cn.md) 中 ATF 在 EL3 完成了 GICv3 的安全配置。内核在 EL1 进一步初始化：
- **320 SPIs**: 共享外设中断数量（Shared Peripheral Interrupts）
- **MBI [296:319]**: Message Based Interrupts 范围，用于 PCIe MSI 等
- **Redistributor**: 每个 CPU 核心一个，CPU0 的 redistributor 位于 0xfd460000

### 第 274-279 行：时钟源与 console 切换

```
[    0.000000] arch_timer: cp15 timer(s) running at 24.00MHz (phys).
[    0.000001] sched_clock: 56 bits at 24MHz, resolution 41ns
[    0.002723] printk: console [tty1] enabled
[    0.003134] printk: bootconsole [uart0] disabled
```

- **arch_timer 24MHz**: ARM 通用定时器，由 RK3566 的 24MHz 晶振驱动
- **console 切换**: 在 t=3.1ms 时，正式 console 驱动（tty1 + ttyS2）接管，earlycon 关闭

### 第 280-349 行：重复日志说明

第 280-349 行与第 210-279 行内容完全相同。这是 earlycon → 正式 console 切换时的正常行为：

1. earlycon 在内核启动最早期直接写 UART 寄存器，输出第 210-279 行
2. 这些消息同时存入内核 ring buffer
3. 正式 console（ttyS2）注册后，内核将 ring buffer 中的历史消息重新输出一遍（第 280-349 行）
4. 之后的消息（第 350 行起）只输出一次

### 第 350-363 行：基础子系统

```
[    0.003737] Calibrating delay loop (skipped), value calculated using timer frequency..
               48.00 BogoMIPS (lpj=96000)
[    0.003912] LSM: initializing lsm=capability,yama,apparmor,integrity
[    0.004126] AppArmor: AppArmor initialized
```

- **48.00 BogoMIPS**: 基于 24MHz timer 计算（24MHz × 2 = 48），非实际 CPU 性能指标
- **LSM**: Linux Security Modules 启用了 capability、Yama、AppArmor、integrity 四个模块

### 第 364-387 行：SMP 多核启动

```
[    0.014951] EFI services will not be available.
[    0.015638] smp: Bringing up secondary CPUs ...
[    0.016820] Detected VIPT I-cache on CPU1
[    0.016912] GICv3: CPU1: found redistributor 100 region 0:0x00000000fd480000
[    0.016983] CPU1: Booted secondary processor 0x0000000100 [0x412fd050]
[    0.018259] Detected VIPT I-cache on CPU2
[    0.018340] GICv3: CPU2: found redistributor 200 region 0:0x00000000fd4a0000
[    0.019714] Detected VIPT I-cache on CPU3
[    0.019795] GICv3: CPU3: found redistributor 300 region 0:0x00000000fd4c0000
[    0.020033] smp: Brought up 1 node, 4 CPUs
[    0.020534] CPU: All CPU(s) started at EL2
```

内核通过 PSCI `CPU_ON` 调用（由 ATF BL31 处理）逐一唤醒 CPU1-CPU3：

| CPU | MPIDR | GIC Redistributor | 启动时间 |
|-----|-------|-------------------|---------|
| CPU0 | 0x000 | 0xfd460000 | 0ms（BSP） |
| CPU1 | 0x100 | 0xfd480000 | 16.9ms |
| CPU2 | 0x200 | 0xfd4a0000 | 18.3ms |
| CPU3 | 0x300 | 0xfd4c0000 | 19.7ms |

所有 CPU 在 **EL2** 启动（与 [阶段 3](stage3_atf_bl31_cn.md) 中 SPSR=0x3c9 指定的 EL2h 一致）。

### 第 388-420 行：核心子系统注册

```
[    0.028791] devtmpfs: initialized
[    0.064993] pinctrl core: initialized pinctrl subsystem
[    0.831614] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.836918] kvm [1]: IPA Size Limit: 40 bits
[    0.837090] kvm [1]: GIC system register CPU interface enabled
[    0.837236] kvm [1]: VHE mode initialized successfully
[    0.898625] io scheduler mq-deadline registered
```

| 子系统 | 时间 | 说明 |
|--------|------|------|
| devtmpfs | 28ms | /dev 设备文件系统 |
| pinctrl | 65ms | GPIO 引脚复用控制 |
| PF_UNIX | 831ms | Unix domain socket |
| KVM | 837ms | 虚拟化，VHE 模式，40-bit IPA |
| xor | 879-898ms | RAID5 校验算法测试，8regs 最快 1781 MB/s |
| io scheduler | 898ms | mq-deadline / kyber / bfq 三种调度器 |

### 第 421-449 行：PCIe、DMA、串口

```
[    0.916925] rockchip-dw-pcie 3c0000000.pcie: host bridge /pcie@fe260000 ranges:
[    2.024862] rockchip-dw-pcie 3c0000000.pcie: Phy link never came up
[    2.042935] dma-pl330 fe530000.dma-controller: Loaded driver for PL330 DMAC-241330
[    2.046510] Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
[    2.066717] fe650000.serial: ttyS1 at MMIO 0xfe650000 ... is a 16550A
[    2.069257] fe660000.serial: ttyS2 at MMIO 0xfe660000 ... is a 16550
```

- **PCIe**: RK3566 的 PCIe 2.1 控制器初始化，但 PHY link 未建立（板上无 PCIe 设备连接）。
  从 0.917s 等待到 2.025s（约 1.1 秒超时），这是本阶段最大的时间消耗
- **DMA PL330**: 两个 DMA 控制器，各 8 通道 32 外设
- **Serial**: ttyS1 (0xfe650000, 16550A) 和 ttyS2 (0xfe660000, 16550) 注册。
  ttyS2 即调试串口，此前由 earlycon 驱动，现在由正式 8250 驱动接管

## 相关文件

| 文件 | 用途 |
|------|------|
| `external/config/sources/families/rockchip-rk356x.conf` | 内核分支配置 |
| `external/config/bootscripts/boot-rockchip64.cmd` | 内核命令行生成 |

## 下一阶段

→ [阶段 6：设备驱动探测](stage6_drivers_cn.md)（第 450-649 行）
