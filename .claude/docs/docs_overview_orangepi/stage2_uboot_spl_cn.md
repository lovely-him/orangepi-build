# 阶段 2：U-Boot SPL 分析

> Orange Pi 3B (RK3566) 启动流程 — U-Boot SPL (Secondary Program Loader) 阶段
> 对应 UART 启动日志第 85-97 行，共 13 行，耗时 661.259 ms

## 日志内容（第 85-97 行）

```
85  U-Boot SPL board init
86  U-Boot SPL 2017.09-orangepi (Apr 28 2024 - 10:26:42)
87  Trying to boot from MMC1
88  No misc partition
89  Trying fit image at 0x4000 sector
90  ## Verified-boot: 0
91  ## Checking atf-1 0x00040000 ... sha256(2f01bd8955...) + OK
92  ## Checking uboot 0x00a00000 ... sha256(c309a9f5bc...) + OK
93  ## Checking fdt 0x00b45700 ... sha256(5c6babd1aa...) + OK
94  ## Checking atf-2 0xfdcc9000 ... sha256(f1fecab971...) + OK
95  ## Checking atf-3 0xfdcd0000 ... sha256(d7aa45eb18...) + OK
96  Jumping to U-Boot(0x00a00000) via ARM Trusted Firmware(0x00040000)
97  Total: 661.259 ms
```

## 功能概述

SPL（Secondary Program Loader）是 U-Boot 的精简第一阶段加载器。在 DDR 初始化完成后，
BootROM 将控制权交给 SPL，SPL 负责完成以下关键任务：

1. 初始化板级硬件（board init）
2. 检测并选择启动介质（MMC1 = SD 卡）
3. 从 MMC 的 0x4000 扇区（8MB 偏移）加载 FIT（Flattened Image Tree）镜像
4. 对 FIT 镜像中的 5 个组件逐一进行 SHA256 完整性校验
5. 校验通过后，跳转到 ARM Trusted Firmware (ATF)，再由 ATF 跳转到 U-Boot Proper

整个 SPL 阶段共输出 13 行日志，总耗时 661.259 ms（包含前序 DDR 初始化时间）。

## 代码位置

### U-Boot SPL 源码

SPL 由 U-Boot 源码编译生成，关键路径：

- U-Boot SPL 入口：`arch/arm/mach-rockchip/spl.c` → `board_init_f()`
- SPL FIT 加载逻辑：`common/spl/spl_fit.c`
- SPL MMC 驱动：`common/spl/spl_mmc.c`
- SPL 主流程：`common/spl/spl.c` → `board_init_r()`
- 编译输出：`spl/u-boot-spl.bin`

### 构建系统配置

| 配置项 | 值 | 来源文件 |
|--------|-----|----------|
| BOOTCONFIG | `orangepi-3b-rk3566_defconfig` | `external/config/boards/orangepi3b.conf:4` |
| BOOTBRANCH | `branch:v2017.09-rk3588` | `external/config/sources/families/rockchip-rk356x.conf:3` |
| BOOT_SCENARIO | `spl-blobs` | `external/config/sources/families/include/rockchip64_common.inc:76` |
| BOOT_SOC | `rk3568` | `external/config/sources/families/include/rockchip64_common.inc:77` |
| DDR_BLOB | `rk35/rk3566_ddr_1056MHz_v1.10.bin` | `rockchip64_common.inc:78` |
| BL31_BLOB | `rk35/rk3568_bl31_v1.28.elf` | `rockchip64_common.inc:79` |

### idbloader.img 打包命令

SPL 与 DDR blob 合并为 `idbloader.img`，写入 SD 卡前 8MB 区域：

```bash
# rockchip64_common.inc:180 (BOARD=orangepi3b 分支)
tools/mkimage -n rk3568 -T rksd -d $RKBIN_DIR/$DDR_BLOB:spl/u-boot-spl.bin idbloader.img
```

### FIT 镜像构建（u-boot.itb）

```bash
# rockchip64_common.inc:109 (BOOT_SCENARIO=spl-blobs)
UBOOT_TARGET_MAP="BL31=$RKBIN_DIR/$BL31_BLOB spl/u-boot-spl.bin u-boot.dtb u-boot.itb;;idbloader.img u-boot.itb"
```

## 详细分析

### 第 85-86 行：SPL 版本

```
85  U-Boot SPL board init
86  U-Boot SPL 2017.09-orangepi (Apr 28 2024 - 10:26:42)
```

- 版本号 `2017.09-orangepi` 表明这是 Rockchip 基于上游 U-Boot v2017.09 的定制分支，
  由 Orange Pi 进一步修改维护。Rockchip 长期维护此分支以支持其全系列 SoC，
  虽然版本号较旧，但持续合入了新功能和安全补丁。
- 编译时间 `Apr 28 2024 - 10:26:42` 为 SPL 二进制的构建时间戳。
- `board init` 表示 SPL 已完成板级初始化（时钟、电源域、GPIO 等基础外设配置）。
- 对应 U-Boot 分支为 `v2017.09-rk3588`（rockchip-rk356x.conf 第 3 行），
  RK3566 与 RK3588 共用同一 U-Boot 分支。

### 第 87-88 行：启动介质

```
87  Trying to boot from MMC1
88  No misc partition
```

- MMC1 对应 RK3566 的 SD 卡控制器 `dwmmc@fe2b0000`。在 Rockchip 平台上，
  MMC0 通常为 eMMC，MMC1 为 SD 卡，MMC2 为 SDIO（WiFi）。
- SPL 根据 BootROM 传递的启动介质信息选择从 MMC1 启动，说明本次从 SD 卡引导。
- `No misc partition` 表示 SPL 在 GPT 分区表中未找到名为 `misc` 的分区。
  misc 分区用于 Android 系统的 recovery 模式和 BCB（Bootloader Control Block）通信。
  Linux 镜像通常不包含此分区，这是正常的启动路径，SPL 将继续常规引导流程。

### 第 89-90 行：FIT 镜像加载

```
89  Trying fit image at 0x4000 sector
90  ## Verified-boot: 0
```

- FIT（Flattened Image Tree）是基于 Device Tree 格式的多组件镜像容器，
  可将 U-Boot、ATF、设备树等多个二进制打包在一起，并附带完整性校验信息。
- 扇区地址 `0x4000` = 十进制 16384，每扇区 512 字节，
  因此 FIT 镜像位于 SD 卡偏移 `16384 × 512 = 8,388,608 字节 = 8 MB` 处。
  这与 Rockchip 平台的标准分区布局一致：0-8MB 为 idbloader 区域，8MB 起为 u-boot.itb。
- `Verified-boot: 0` 表示启用了哈希校验模式（hash-only verification）。
  值为 0 表示"校验已启用"，SPL 将对 FIT 中每个组件计算 SHA256 并与镜像内嵌的哈希值比对。
  这不同于完整的签名验证（Secure Boot），后者需要 RSA/ECDSA 公钥验证。

### 第 91-95 行：SHA256 组件验证

```
91  ## Checking atf-1 0x00040000 ... sha256(2f01bd8955...) + OK
92  ## Checking uboot 0x00a00000 ... sha256(c309a9f5bc...) + OK
93  ## Checking fdt 0x00b45700 ... sha256(5c6babd1aa...) + OK
94  ## Checking atf-2 0xfdcc9000 ... sha256(f1fecab971...) + OK
95  ## Checking atf-3 0xfdcd0000 ... sha256(d7aa45eb18...) + OK
```

FIT 镜像包含 5 个组件，SPL 逐一加载到指定内存地址并进行 SHA256 校验：

| 组件 | 加载地址 | SHA256 前缀 | 说明 |
|------|----------|-------------|------|
| atf-1 | 0x00040000 (256KB) | 2f01bd8955... | ARM Trusted Firmware BL31 主体代码 |
| uboot | 0x00a00000 (10MB) | c309a9f5bc... | U-Boot Proper 主程序 |
| fdt | 0x00b45700 (~11.3MB) | 5c6babd1aa... | U-Boot 设备树 (Device Tree Blob) |
| atf-2 | 0xfdcc9000 | f1fecab971... | ATF SRAM 代码段（PMU SRAM 区域） |
| atf-3 | 0xfdcd0000 | d7aa45eb18... | ATF SRAM 数据段（系统 SRAM 区域） |

关于各组件的加载地址：

- `atf-1` (0x00040000)：BL31 主体加载到 DRAM 低地址区域，这是 ATF 的主要运行代码。
  对应二进制文件为 `rk35/rk3568_bl31_v1.28.elf`。
- `uboot` (0x00a00000)：U-Boot Proper 加载到 10MB 处，位于 ATF 之后。
- `fdt` (0x00b45700)：设备树紧随 U-Boot 之后加载，包含 RK3566 硬件描述。
- `atf-2` (0xfdcc9000)：ATF 的 PMU（Power Management Unit）相关代码，
  加载到 RK3566 的 PMU SRAM 地址空间，用于休眠唤醒等电源管理功能。
- `atf-3` (0xfdcd0000)：ATF 的系统 SRAM 数据段，
  加载到 RK3566 的系统 SRAM 地址空间，用于运行时安全服务。

SHA256 校验确保每个组件在传输和存储过程中未被篡改或损坏。
每行末尾的 `+ OK` 表示计算出的哈希值与 FIT 镜像中预存的哈希值匹配，校验通过。
如果任一组件校验失败，SPL 将终止启动流程并输出错误信息。

### 第 96 行：跳转链

```
96  Jumping to U-Boot(0x00a00000) via ARM Trusted Firmware(0x00040000)
```

这行日志揭示了 AArch64 平台的标准安全启动跳转链：

```
SPL (EL3) → ATF BL31 (EL3) → U-Boot Proper (EL2)
```

- SPL 运行在 Exception Level 3（最高特权级），完成所有组件加载和校验后，
  首先跳转到 ATF BL31 入口地址 0x00040000。
- ATF BL31 在 EL3 完成安全世界初始化（GIC、安全内存区域配置等），
  然后将 CPU 切换到 EL2 并跳转到 U-Boot Proper 入口地址 0x00a00000。
- ATF BL31 在跳转后并不退出，而是常驻内存，作为 Secure Monitor 处理
  SMC（Secure Monitor Call）请求，为后续的 Linux 内核提供 PSCI 等安全服务。

### 第 97 行：SPL 耗时

```
97  Total: 661.259 ms
```

SPL 阶段总耗时 661.259 ms，这个时间包括：

- DDR 初始化时间（阶段 1，约 300-400ms）
- 板级硬件初始化
- MMC 控制器初始化和分区表读取
- FIT 镜像从 SD 卡读取到 DRAM
- 5 个组件的 SHA256 计算和校验
- 内存搬运和跳转准备

注意：此计时器从 SPL 入口开始计算，包含了前序 DDR 初始化的时间。
SD 卡的读取速度（通常 20-50 MB/s）是影响此阶段耗时的主要因素之一。

## 相关文件

| 文件路径 | 用途 |
|----------|------|
| `external/config/boards/orangepi3b.conf` | 板型配置，定义 BOOTCONFIG |
| `external/config/sources/families/rockchip-rk356x.conf` | 芯片家族配置，定义 U-Boot 分支 |
| `external/config/sources/families/include/rockchip64_common.inc` | Rockchip 通用构建逻辑，SPL 打包和 FIT 构建 |
| `external/cache/sources/rkbin-tools/rk35/rk3568_bl31_v1.28.elf` | ATF BL31 预编译二进制 |
| `external/cache/sources/rkbin-tools/rk35/rk3566_ddr_1056MHz_v1.10.bin` | DDR 初始化固件 |

## 下一阶段

→ [阶段 3：ARM Trusted Firmware](stage3_atf_bl31_cn.md)
