# 阶段 4：U-Boot Proper 分析

## 日志内容（第 119-208 行）

```
   119→U-Boot 2017.09-orangepi (Feb 21 2026 - 16:01:52 +0800)
   120→
   121→Model: Orange Pi 3B
   122→PreSerial: 2, raw, 0xfe660000
   123→DRAM:  7.7 GiB
   124→Sysmem: init
   125→Relocation Offset: ed233000
   126→Relocation fdt: eb9f63d0 - eb9fecd0
   127→CR: M/C/I
   128→Using default environment
   129→
   130→dwmmc@fe2b0000: 0, dwmmc@fe2c0000: 2, sdhci@fe310000: 1
   131→Bootdev(atags): mmc 0
   132→MMC0: Legacy, 52Mhz
   133→PartType: EFI
   134→DM: v1
   135→boot mode: None
   136→I2c0 speed: 100000Hz
   137→vsel-gpios- not found! Error: -2
   138→vdd_cpu init 900000 uV
   139→PMIC:  RK8090 (on=0x80, off=0x08)
   140→vdd_logic init 900000 uV
   141→vdd_gpu init 900000 uV
   142→vdd_npu init 900000 uV
   143→io-domain: OK
   144→Failed to get scmi clk dev
   145→dmc_fsp failed, ret=-19
   146→Model: Orange Pi 3B
   147→CLK: (sync kernel. arm: enter 816000 KHz, init 816000 KHz, kernel 0N/A)
   148→  apll 816000 KHz
   149→  dpll 528000 KHz
   150→  gpll 1188000 KHz
   151→  cpll 1000000 KHz
   152→  npll 1200000 KHz
   153→  vpll 24000 KHz
   154→  hpll 24000 KHz
   155→  ppll 200000 KHz
   156→  armclk 816000 KHz
   157→  aclk_bus 150000 KHz
   158→  pclk_bus 100000 KHz
   159→  aclk_top_high 300000 KHz
   160→  aclk_top_low 200000 KHz
   161→  hclk_top 150000 KHz
   162→  pclk_top 100000 KHz
   163→  aclk_perimid 300000 KHz
   164→  hclk_perimid 150000 KHz
   165→  pclk_pmu 100000 KHz
   166→Net:   eth1: ethernet@fe010000
   167→Hit key to stop autoboot('CTRL+C'):  0
   168→switch to partitions #0, OK
   169→mmc0 is current device
   170→Scanning mmc 0:1...
   171→Found U-Boot script /boot.scr
   172→reading /boot.scr
   173→3449 bytes read in 3 ms (1.1 MiB/s)
   174→## Executing script at 00c00000
   175→Boot script loaded from mmc 0
   176→reading /orangepiEnv.txt
   177→134 bytes read in 2 ms (65.4 KiB/s)
   178→reading /uInitrd
   179→15339405 bytes read in 1276 ms (11.5 MiB/s)
   180→reading /Image
   181→31119872 bytes read in 2587 ms (11.5 MiB/s)
   182→reading /dtb/rockchip/rk3566-orangepi-3b-v2.dtb
   183→118782 bytes read in 14 ms (8.1 MiB/s)
   184→reading /dtb/rockchip/overlay/rk356x-fixup.scr
   185→232 bytes read in 4 ms (56.6 KiB/s)
   186→Applying kernel provided DT fixup script (rk356x-fixup.scr)
   187→## Executing script at 09000000
   188→Fdt Ramdisk skip relocation
   189→## Loading init Ramdisk from Legacy Image at 0a200000 ...
   190→   Image Name:   uInitrd
   191→   Image Type:   AArch64 Linux RAMDisk Image (gzip compressed)
   192→   Data Size:    15339341 Bytes = 14.6 MiB
   193→   Load Address: 00000000
   194→   Entry Point:  00000000
   195→   Verifying Checksum ... OK
   196→## Flattened Device Tree blob at 0x08300000
   197→   Booting using the fdt blob at 0x08300000
   198→   reserving fdt memory region: addr=8300000 size=83000
   199→   Using Device Tree in place at 0000000008300000, end 0000000008385fff
   200→can't found rockchip,drm-logo, use rockchip,fb-logo
   201→WARNING: could not set reg FDT_ERR_BADOFFSET.
   202→failed to reserve fb-loader-logo memory
   203→Adding bank: 0x00200000 - 0xf0000000 (size: 0xefe00000)
   204→Adding bank: 0x100000000 - 0x200000000 (size: 0x100000000)
   205→== DO RELOCATE == Kernel from 0x00280000 to 0x00400000
   206→Total: 5069.195 ms
   207→
   208→Starting kernel ...
```

## 功能概述

**U-Boot Proper** 是完整的引导加载程序，由 ATF BL31 从 EL3 切换到 EL2 后执行。它负责：

1. **硬件初始化** — DRAM 检测、存储枚举、PMIC 电压配置、时钟树设置
2. **boot.scr 脚本执行** — 加载并执行 orangepi-build 生成的启动脚本
3. **内核加载** — 从 SD 卡读取 Image、uInitrd、DTB
4. **设备树处理** — 加载 DTB、应用 overlay fixup 脚本
5. **内核启动** — 配置内存 bank 布局，跳转到内核入口

## 代码位置

### U-Boot 源码
- **分支**: `v2017.09-rk3588`（见 `external/config/sources/families/rockchip-rk356x.conf:3`）
- **defconfig**: `orangepi-3b-rk3566_defconfig`

### 启动脚本
- **模板**: `external/config/bootscripts/boot-rockchip64.cmd`
- **编译后**: `/boot/boot.scr`（mkimage 打包）
- **引用**: `external/config/sources/families/include/rockchip64_common.inc:9`
  ```
  BOOTSCRIPT='boot-rockchip64.cmd:boot.cmd'
  ```

### 板型配置
- `external/config/boards/orangepi3b.conf`
- `external/config/sources/families/rockchip-rk356x.conf`

## 详细分析

### 第 119-128 行：基础初始化

```
U-Boot 2017.09-orangepi (Feb 21 2026 - 16:01:52 +0800)
Model: Orange Pi 3B
PreSerial: 2, raw, 0xfe660000
DRAM:  7.7 GiB
```

- **版本**: U-Boot 2017.09，用户于 2026-02-21 编译
- **UART**: UART2 @ 0xfe660000（RK3566 UART2 基地址）
- **DRAM**: 检测到 7.7 GiB（8GB 中部分被 ATF/安全区域保留）
- **CR: M/C/I**: MMU、Cache、Instruction Cache 均已启用
- **Using default environment**: 未找到已保存的环境变量，使用编译时默认值

### 第 130-135 行：存储设备枚举

```
dwmmc@fe2b0000: 0, dwmmc@fe2c0000: 2, sdhci@fe310000: 1
Bootdev(atags): mmc 0
MMC0: Legacy, 52Mhz
PartType: EFI
```

| 设备 | 编号 | 控制器 | 说明 |
|------|------|--------|------|
| dwmmc@fe2b0000 | mmc 0 | SD 卡 | 当前启动设备，Legacy 52MHz |
| dwmmc@fe2c0000 | mmc 2 | SDIO | WiFi 模块 |
| sdhci@fe310000 | mmc 1 | eMMC | SDHCI 控制器 |

分区表类型为 **GPT**（EFI），与 `orangepi3b.conf` 中 `IMAGE_PARTITION_TABLE="gpt"` 一致。

### 第 136-145 行：PMIC 与电源

```
I2c0 speed: 100000Hz
vsel-gpios- not found! Error: -2
vdd_cpu init 900000 uV
PMIC:  RK8090 (on=0x80, off=0x08)
vdd_logic init 900000 uV
vdd_gpu init 900000 uV
vdd_npu init 900000 uV
io-domain: OK
```

PMIC **RK8090** 通过 I2C0 @ 100KHz 通信，初始化 4 路电压：

| 电源域 | 电压 | 供电对象 |
|--------|------|---------|
| vdd_cpu | 900mV | CPU 核心 |
| vdd_logic | 900mV | 逻辑电路 |
| vdd_gpu | 900mV | Mali GPU |
| vdd_npu | 900mV | NPU 神经网络加速器 |

- `vsel-gpios- not found! Error: -2`：电压选择 GPIO 未配置，非严重错误
- `Failed to get scmi clk dev` / `dmc_fsp failed, ret=-19`：SCMI 时钟和 DMC 频率切换点获取失败，不影响启动

### 第 147-165 行：时钟树

```
CLK: (sync kernel. arm: enter 816000 KHz, init 816000 KHz, kernel 0N/A)
```

| PLL | 频率 | 用途 |
|-----|------|------|
| apll | 816 MHz | ARM CPU 时钟源 |
| dpll | 528 MHz | DDR 控制器（528×2=1056MHz DDR 频率） |
| gpll | 1188 MHz | 通用 PLL（总线、外设） |
| cpll | 1000 MHz | 编解码器 PLL |
| npll | 1200 MHz | NPU PLL |
| vpll | 24 MHz | 视频 PLL（未配置显示输出） |
| hpll | 24 MHz | HDMI PLL（未配置） |
| ppll | 200 MHz | PHY PLL |

总线时钟分频：
- `aclk_bus` 150MHz, `pclk_bus` 100MHz
- `aclk_top_high` 300MHz, `aclk_top_low` 200MHz
- `aclk_perimid` 300MHz, `hclk_perimid` 150MHz

### 第 167-187 行：boot.scr 执行与文件加载

```
Hit key to stop autoboot('CTRL+C'):  0
Found U-Boot script /boot.scr
```

boot.scr 脚本（源自 `boot-rockchip64.cmd`）依次加载：

| 文件 | 大小 | 耗时 | 速率 |
|------|------|------|------|
| boot.scr | 3449 B | 3 ms | 1.1 MiB/s |
| orangepiEnv.txt | 134 B | 2 ms | 65.4 KiB/s |
| uInitrd | 14.6 MiB | 1276 ms | 11.5 MiB/s |
| Image | 29.7 MiB | 2587 ms | 11.5 MiB/s |
| rk3566-orangepi-3b-v2.dtb | 116 KiB | 14 ms | 8.1 MiB/s |
| rk356x-fixup.scr | 232 B | 4 ms | 56.6 KiB/s |

内核和 ramdisk 的读取速率稳定在 **11.5 MiB/s**，受 SD 卡 Legacy 52MHz 模式限制。

### 第 182-183 行：DTB 选择

```
reading /dtb/rockchip/rk3566-orangepi-3b-v2.dtb
```

选择了 **v2** 版本的设备树。OPi 3B 有 v1.x 和 v2.x 两个硬件版本，U-Boot 通过 `fdtfile` 环境变量（由 `orangepiEnv.txt` 或 U-Boot 自动检测设置）选择对应 DTB。`OVERLAY_PREFIX="rk356x"` 定义了 overlay 前缀。

### 第 188-205 行：内核准备

```
Fdt Ramdisk skip relocation
## Loading init Ramdisk from Legacy Image at 0a200000 ...
   Image Type:   AArch64 Linux RAMDisk Image (gzip compressed)
   Data Size:    15339341 Bytes = 14.6 MiB
```

- **uInitrd**: gzip 压缩的 AArch64 ramdisk，14.6 MiB
- **FDT**: 位于 0x08300000，保留 0x83000 字节

内存 bank 布局：

| Bank | 起始地址 | 结束地址 | 大小 |
|------|---------|---------|------|
| 0 | 0x00200000 | 0xF0000000 | ~3.75 GB |
| 1 | 0x100000000 | 0x200000000 | 4 GB |

Bank 0 起始于 2MB（0x00200000）而非 0，因为低地址被 BootROM/ATF 保留。Bank 0 结束于 0xF0000000 而非 0x100000000，因为高端 256MB 被 TF-A/安全区域保留。Bank 1 是 4GB 以上的高地址内存。

```
== DO RELOCATE == Kernel from 0x00280000 to 0x00400000
```

内核从加载地址 0x00280000 重定位到 0x00400000（4MB 对齐的标准内核入口）。

### 第 206-208 行：启动内核

```
Total: 5069.195 ms
Starting kernel ...
```

U-Boot Proper 阶段总耗时 **5069ms**，主要耗时在 SD 卡读取（uInitrd 1276ms + Image 2587ms ≈ 3863ms，占 76%）。

## 相关文件

| 文件 | 用途 |
|------|------|
| `external/config/bootscripts/boot-rockchip64.cmd` | 启动脚本模板 |
| `external/config/boards/orangepi3b.conf` | 板型配置 |
| `external/config/sources/families/rockchip-rk356x.conf` | 芯片家族配置 |
| `external/config/sources/families/include/rockchip64_common.inc` | 通用构建配置 |

## 下一阶段

→ [阶段 5：内核启动与登录](stage5_kernel_login_cn.md)（第 208-246 行）
