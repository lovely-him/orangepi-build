# Orange Pi 3B (RK3566) 启动日志分析

Orange Pi 3B 从上电到用户登录的完整启动过程分析，将 773 行 UART 日志的每个阶段
映射到 orangepi-build 构建系统中对应的代码和配置。

## 分析概览

| 项目 | 内容 |
|------|------|
| **源日志文件** | [stage0_uart_StartupLog.log](stage0_uart_StartupLog.log)（773 行） |
| **分析日期** | 2026-02-24 |
| **开发板** | Orange Pi 3B v2（RK3566） |
| **构建版本** | Orange Pi 1.0.8 |
| **U-Boot** | 2017.09-orangepi（2026-02-21 编译） |
| **内核** | Linux 6.6.0-rc5-rockchip-rk356x |
| **发行版** | Debian Bookworm (AArch64) |
| **构建系统** | orangepi-build (`next_him` 分支) |

## 文档结构

### [阶段 1：DDR 初始化](stage1_ddr_init_cn.md)（第 1-84 行）

LPDDR4X 8GB 内存初始化与训练。

**关键主题**：
- LPDDR4X 配置（BW=32, Col=10, Bk=8, 双 CS, 8192MB）
- 频率阶梯训练（324→528→780→1056MHz）
- 读/写/CA 训练数据
- PHY 驱动强度与终端电阻配置

**代码位置**：
- `external/cache/sources/rkbin-tools/rk35/rk3566_ddr_1056MHz_v1.10.bin`
- `external/config/sources/families/include/rockchip64_common.inc:78`

---

### [阶段 2：U-Boot SPL](stage2_uboot_spl_cn.md)（第 85-97 行）
**耗时**: 661ms

SPL 从 MMC 加载 FIT 镜像并验证完整性。

**关键主题**：
- SPL 版本 2017.09-orangepi
- MMC1 启动，FIT 镜像加载
- 5 组件 SHA256 验证（atf-1, uboot, fdt, atf-2, atf-3）
- 跳转链：SPL → ATF(0x00040000) → U-Boot(0x00a00000)

**代码位置**：
- `external/config/boards/orangepi3b.conf`（BOOTCONFIG）
- `external/config/sources/families/include/rockchip64_common.inc:109`（spl-blobs 场景）

---

### [阶段 3：ARM Trusted Firmware](stage3_atf_bl31_cn.md)（第 99-116 行）

BL31 Secure Monitor — AArch64 独有阶段（RV1106 ARMv7 无此阶段）。

**关键主题**：
- BL31 v2.3 初始化
- GICv3 中断控制器配置
- DDR 频率调度参数（4 个频点）
- OPTEE 缺失警告（非致命）
- EL3 退出到 Normal World（SPSR=0x3c9 → EL2h）

**代码位置**：
- `external/cache/sources/rkbin-tools/rk35/rk3568_bl31_v1.28.elf`
- `external/config/sources/families/include/rockchip64_common.inc:79`

---

### [阶段 4：U-Boot Proper](stage4_uboot_proper_cn.md)（第 119-208 行）
**耗时**: 5069ms

完整 U-Boot 引导加载器：硬件初始化、内核加载、启动。

**关键主题**：
- 板型识别与 DRAM 检测（7.7 GiB）
- 存储设备枚举（3 个 MMC 控制器）
- PMIC RK8090 电压初始化（vdd_cpu/logic/gpu/npu）
- 时钟树（8 个 PLL + 总线时钟）
- boot.scr 脚本执行
- 内核 Image 31MB + uInitrd 14.6MiB + DTB 加载
- 内存 bank 布局（3.7GB + 4GB = 7.7GiB）

**代码位置**：
- `external/config/bootscripts/boot-rockchip64.cmd`
- `external/config/boards/orangepi3b.conf`
- `external/config/sources/families/rockchip-rk356x.conf`

---

### [阶段 5：内核早期启动与核心子系统](stage5_kernel_login_cn.md)（第 210-449 行）
**耗时**: 0 ~ 2.07s（内核时间戳）

内核解压后的早期初始化：CPU 检测、内存布局、中断控制器、SMP 多核启动、核心子系统注册。

**关键主题**：
- earlycon → ttyS2 console 切换（第 280-349 行为 earlycon 重放，属正常行为）
- CPU 识别（4× Cortex-A55, EL2 启动）、PSCI v1.1、GICv3 内核侧初始化
- 内存布局（ZONE_DMA32 3568MB + ZONE_NORMAL 4352MB = 7920MB）
- KVM 虚拟化初始化（VHE mode）
- PCIe 链路超时（~1.1s，本阶段最大耗时项）
- I/O 调度器、DMA 引擎、串口驱动注册

**代码位置**：
- `external/config/bootscripts/boot-rockchip64.cmd`（earlycon / verbosity 设置）
- `external/config/sources/families/rockchip-rk356x.conf`（内核分支）

---

### [阶段 6：设备驱动探测与文件系统挂载](stage6_drivers_cn.md)（第 450-649 行）
**耗时**: 2.24s ~ 4.61s（内核时间戳）

外设驱动 probe、存储检测、根文件系统挂载。

**关键主题**：
- USB xHCI/EHCI/OHCI 控制器枚举（7 个 USB bus）
- PMIC regulator 电压域注册（vccio_acodec 3.3→3.0V 调整）
- RTC hym8563 初始化
- MMC/SD 检测：mmc0 (eMMC) 初始化失败（板上无 eMMC 芯片，属正常）、mmc1 (SD) SDR104 tuning 失败回退 50MHz High Speed
- 以太网 GMAC (stmmac)、DRM/HDMI (rockchipdrm)、SPI-NOR (sfc) 初始化
- EXT4 根文件系统只读挂载

**代码位置**：
- 设备树 `rk3566-orangepi-3b-v2.dtb`（外设节点定义）

---

### [阶段 7：systemd 初始化与登录](stage7_systemd_login_cn.md)（第 650-773 行）
**耗时**: 5.64s ~ 登录完成

systemd 接管后的服务启动、自动登录、系统状态。

**关键主题**：
- systemd 252 启动（时钟校正、hostname 设置）
- 关键 mount 点挂载（tmpfs、cgroup2、configfs）
- 自动登录机制（serial-getty@ttyS2 + autologin）
- 系统状态（负载 26%、内存 7.51G、CPU 43°C）
- 网络状态（end0 有线 UP、wlan0 无线 UP）

**代码位置**：
- systemd unit 文件（`/lib/systemd/system/serial-getty@.service`）

---

### [跨平台对比：RK3566 vs RV1106](stageX_comparison_cn.md)

Orange Pi 3B (RK3566) 与 Luckfox Pico Ultra W (RV1106) 的启动过程横向对比。

**关键主题**：
- 平台规格对比（AArch64 vs ARMv7、8GB vs 256MB）
- 启动链差异（ATF 有无）
- FIT 镜像结构（5 组件 vs 3 组件）
- 内核启动与驱动加载对比
- 启动时间全链路对比

## 构建系统代码位置

Orange Pi 3B 的启动镜像由 orangepi-build 构建系统生成，关键配置文件：

```
orangepi-build/
├── build.sh                                          # 主入口脚本
├── external/config/
│   ├── boards/orangepi3b.conf                        # 板型配置
│   ├── sources/families/
│   │   ├── rockchip-rk356x.conf                      # 芯片家族配置
│   │   └── include/rockchip64_common.inc             # 通用 Rockchip64 配置
│   └── bootscripts/boot-rockchip64.cmd               # U-Boot 启动脚本模板
└── external/cache/sources/rkbin-tools/rk35/
    ├── rk3566_ddr_1056MHz_v1.10.bin                  # DDR 初始化固件
    └── rk3568_bl31_v1.28.elf                         # ATF BL31 固件
```

## 启动时间汇总

```
┌──────────────────────────────────────────────────────────┐
│           Orange Pi 3B (RK3566) 启动时间线               │
├──────────────────────────────────────────────────────────┤
│ 阶段                          耗时          备注         │
├──────────────────────────────────────────────────────────┤
│ 1. DDR 初始化                 (含在 SPL)    无独立计时   │
│ 2. U-Boot SPL                 661ms         含 DDR      │
│ 3. ARM Trusted Firmware       (含在 SPL)    无独立计时   │
│ 4. U-Boot Proper              5069ms        含内核加载   │
│ 5. 内核早期启动               ~2.1s         0→2.07s     │
│ 6. 设备驱动探测               ~2.4s         2.24→4.61s  │
│ 7. systemd→登录               ~2.4s         5.64→~8s    │
├──────────────────────────────────────────────────────────┤
│ 上电到 Starting kernel        ~5730ms                    │
│ 内核启动到根文件系统挂载      ~4.6s         内核时间戳   │
│ systemd 到登录提示符          ~2.4s                      │
│ 全程（上电到登录）            ~13.7s                     │
└──────────────────────────────────────────────────────────┘
```

> 内核阶段耗时基于 `printk.time=1` 时间戳（verbosity=7 模式采集）。
> 上电到 Starting kernel 的 5730ms 与内核 0 时刻之间存在约 1s 的 ATF + 内核解压间隙。

## 硬件配置

### SoC：Rockchip RK3566
- **CPU**: 4× ARM Cortex-A55 @ 1.8GHz
- **GPU**: Mali-G52 2EE
- **NPU**: 0.8 TOPS INT8
- **内存**: 8GB LPDDR4X @ 1056MHz
- **存储**: SD 卡启动（mmc1），板上无 eMMC 芯片（mmc0 初始化失败属正常）

### 外设（从日志可见）
- **以太网**: Gigabit（end0，stmmac GMAC）
- **WiFi**: wlan0（已连接，UP 状态）
- **PMIC**: RK8090（4 路电压域）
- **UART**: ttyS2 @ 1500000 baud（调试串口）
- **USB**: xHCI + EHCI/OHCI（7 个 USB bus）
- **显示**: rockchipdrm + dw-hdmi
- **RTC**: hym8563（I2C）
- **SPI-NOR**: sfc 控制器

## 总文档量

| 文件 | 行数 | 覆盖日志行 |
|------|------|-----------|
| stage0_README_CN.md（本文件） | ~240 | - |
| stage1_ddr_init_cn.md | ~286 | 1-84 |
| stage2_uboot_spl_cn.md | ~207 | 85-97 |
| stage3_atf_bl31_cn.md | ~253 | 99-116 |
| stage4_uboot_proper_cn.md | ~282 | 119-209 |
| stage5_kernel_login_cn.md | ~243 | 210-449 |
| stage6_drivers_cn.md | ~197 | 450-649 |
| stage7_systemd_login_cn.md | ~164 | 650-773 |
| stageX_comparison_cn.md | ~200 | - |

**日志覆盖**：全部 773 行已完整覆盖，无遗漏。第 280-349 行为 earlycon 重放（与 210-279 内容相同），在 stage5 中说明。

---

**生成日期**: 2026-02-24
**开发板**: Orange Pi 3B v2 (RK3566)
**构建系统**: orangepi-build
**参考对比**: [Luckfox Pico Ultra W (RV1106) 启动分析](/home/him/him/luckfox-pico/.claude/docs/docs_overview_luckfox/stage0_README_CN.md)
