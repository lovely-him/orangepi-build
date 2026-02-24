# 阶段 6：设备驱动探测与文件系统挂载

> 对应 UART 日志第 450-649 行

## 日志内容（第 450-649 行）

```
450  [    2.239974] tun: Universal TUN/TAP device driver, 1.6
     ...
506  [    2.289782] usb usb7: SerialNumber: xhc...
     ...
547  [    2.391534] vccio_acodec: Bringing 3300000uV into 3000000-3000000uV
     ...
606  [    2.707595] mmc0: Failed to initialize a non-removable card
     ...
620  [    2.736805] mmc1: new high speed SDXC card at address 0001
621  [    2.739006] mmcblk1: mmc1:0001 SD16G 58.2 GiB
     ...
649  [    4.605918] EXT4-fs (mmcblk1p2): mounted filesystem ... ro with writeback data mode.
```

> 完整日志见 [stage0_uart_StartupLog.log](stage0_uart_StartupLog.log) 第 450-649 行。

## 功能概述

内核核心子系统就绪后，开始探测设备树中声明的各类外设驱动。本阶段覆盖 USB 控制器枚举、
PMIC regulator 注册、存储设备检测、以太网和显示子系统初始化，直到根文件系统挂载完成。

## 详细分析

### 第 450-543 行：USB 控制器枚举

```
[    2.261986] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    2.263322] ehci-platform fd800000.usb: EHCI Host Controller
[    2.263340] ehci-platform fd880000.usb: EHCI Host Controller
[    2.263345] ohci-platform fd840000.usb: Generic Platform OHCI controller
[    2.274606] xhci-hcd xhci-hcd.1.auto: xHCI Host Controller
[    2.280672] xhci-hcd xhci-hcd.1.auto: Host supports USB 3.0 SuperSpeed
```

RK3566 集成了多个 USB 控制器，内核共注册 7 个 USB bus：

| Bus | 控制器 | 类型 | 地址 | 说明 |
|-----|--------|------|------|------|
| usb1 | xhci-hcd.0 | xHCI (USB 2.0) | 0xfcc00000 | USB3 root hub 无端口 |
| usb2 | ehci fd800000 | EHCI (USB 2.0) | 0xfd800000 | USB 2.0 Host |
| usb3 | ohci fd840000 | OHCI (USB 1.1) | 0xfd840000 | USB 1.1 兼容 |
| usb4 | ehci fd880000 | EHCI (USB 2.0) | 0xfd880000 | USB 2.0 Host |
| usb5 | ohci fd8c0000 | OHCI (USB 1.1) | 0xfd8c0000 | USB 1.1 兼容 |
| usb6 | xhci-hcd.1 | xHCI (USB 2.0) | 0xfd000000 | USB 2.0 端口 |
| usb7 | xhci-hcd.1 | xHCI (USB 3.0) | 0xfd000000 | USB 3.0 SuperSpeed |

`xhci-hcd.0` 的 USB3 root hub 无端口（`USB3 root hub has no ports`），说明该控制器仅支持 USB 2.0。
`xhci-hcd.1` 同时提供 USB 2.0 (bus6) 和 USB 3.0 (bus7) 端口。

### 第 519-546 行：PMIC regulator 与 RTC

```
[    2.302736] i2c 0-0020: Fixed dependency cycle(s) with .../rk817_slppin_rst
[    2.303510] fan53555-regulator 0-0040: FAN53555 Option[8] Rev[1] Detected!
[    2.354601] rk808-regulator rk808-regulator: there is no dvs0 gpio
[    2.391534] vccio_acodec: Bringing 3300000uV into 3000000-3000000uV
[    2.430380] input: rk805 pwrkey as .../input0
[    2.444049] rk808-rtc rk808-rtc: registered as rtc0
[    2.447309] rk808-rtc rk808-rtc: setting system clock to 2017-08-05T11:39:22 UTC
```

[阶段 4](stage4_uboot_proper_cn.md) 中 U-Boot 已通过 I2C 配置了 RK8090 PMIC 的电压。
内核侧注册 regulator 框架驱动：

- **I2C 0-0020**: RK8090 PMIC 主设备（`rk805-pwrkey` 电源键注册为 input 设备）
- **I2C 0-0040**: FAN53555 DC-DC 转换器（`vdd_cpu` 的实际供电芯片）
- **vccio_acodec**: 音频编解码器 IO 电压从 3.3V 调整到 3.0V
- **RTC**: rk808-rtc 注册，但时间回退到 2017-08-05 — 说明板上 RTC 电池未安装或已耗尽，
  systemd 后续会通过 `fake-hwclock` 服务校正时间

### 第 551-556 行：存储控制器驱动

```
[    2.461678] sdhci: Secure Digital Host Controller Interface driver
[    2.465232] sdhci-pltfm: SDHCI platform and OF driver helper
[    2.466458] dwmmc_rockchip fe2c0000.mmc: IDMAC supports 32-bit address mode.
[    2.466803] dwmmc_rockchip fe2b0000.mmc: IDMAC supports 32-bit address mode.
```

三个 MMC 控制器驱动加载（控制器编号与 [阶段 4](stage4_uboot_proper_cn.md) 中 U-Boot 枚举一致）：
- `fe2b0000` (mmc1): Synopsys DesignWare MMC — SD 卡
- `fe2c0000` (mmc2): Synopsys DesignWare MMC — SDIO (WiFi)
- `fe310000` (mmc0): SDHCI — eMMC 位置（本板无 eMMC）

### 第 576-626 行：MMC/SD 卡检测与 tuning

```
[    2.484591] mmc_host mmc1: Bus speed (slot 0) = 375000Hz
[    2.560205] mmc_host mmc1: Bus speed (slot 0) = 150000000Hz
[    2.565919] dwmmc_rockchip fe2b0000.mmc: All phases bad!
[    2.566492] mmc1: tuning execution failed: -5
[    2.566940] mmc1: error -5 whilst initialising SD card
     ...（第二次 tuning 同样失败）
[    2.735289] mmc_host mmc1: Bus speed (slot 0) = 50000000Hz
[    2.736805] mmc1: new high speed SDXC card at address 0001
[    2.739006] mmcblk1: mmc1:0001 SD16G 58.2 GiB
[    2.749257]  mmcblk1: p1 p2
```

SD 卡初始化经历了三个阶段：

1. **375KHz 识别**: 低速识别 SD 卡存在
2. **150MHz SDR104 尝试**: tuning 失败（`All phases bad!`，错误码 -5 = -EIO）。
   这说明 SD 卡或卡槽信号质量不足以支持 UHS-I SDR104 模式
3. **50MHz High Speed 降速**: 放弃 UHS-I，回退到 High Speed 模式成功

最终识别为 **SDXC 58.2 GiB**（SD16G 是厂商内部型号），包含 2 个分区（p1 boot, p2 rootfs）。

**mmc0 (eMMC) 失败**:
```
[    2.707595] mmc0: Failed to initialize a non-removable card
```
板上未焊接 eMMC，但设备树中 `sdhci@fe310000` 标记为 `non-removable`，
控制器尝试初始化后超时失败。这是预期行为，不影响系统运行。

**mmc2 (WiFi SDIO) 成功**:
```
[    3.188608] dwmmc_rockchip fe2c0000.mmc: Successfully tuned phase to 225
[    3.195704] mmc2: new ultra high speed SDR104 SDIO card at address 0001
```
WiFi 模块的 SDIO 接口 tuning 成功（phase 225），以 SDR104 150MHz 运行。

### 第 627-648 行：以太网 GMAC

```
[    3.794977] rk_gmac-dwmac fe010000.ethernet: IRQ eth_lpi not found
[    3.797445] rk_gmac-dwmac fe010000.ethernet: clock input or output? (input).
[    3.798136] rk_gmac-dwmac fe010000.ethernet: TX delay(0x30).
[    3.798672] rk_gmac-dwmac fe010000.ethernet: RX delay(0x10).
[    3.824602] rk_gmac-dwmac fe010000.ethernet: User ID: 0x30, Synopsys ID: 0x51
[    3.825307] rk_gmac-dwmac fe010000.ethernet:         DWMAC4/5
[    3.844656] rk_gmac-dwmac fe010000.ethernet: TSO supported
[    3.848956] rk_gmac-dwmac fe010000.ethernet: device MAC address 9e:64:8f:15:11:47
[    4.165080] rk_gmac-dwmac fe010000.ethernet end0: renamed from eth0
```

RK3566 内置 Synopsys DWMAC4/5 以太网控制器，RGMII 模式：

| 参数 | 值 | 说明 |
|------|-----|------|
| TX delay | 0x30 | 发送时钟延迟 |
| RX delay | 0x10 | 接收时钟延迟 |
| 时钟模式 | input | 时钟由外部 PHY 提供 |
| MAC 版本 | DWMAC4/5 (ID 0x51) | Synopsys DesignWare |
| 功能 | RX Checksum Offload, TSO, WoL | 硬件加速 |

接口从 `eth0` 重命名为 `end0`（systemd predictable naming）。

### 第 607-614 行：显示子系统

```
[    2.716829] rockchip-drm display-subsystem: bound fe040000.vop (ops vop2_component_ops)
[    2.719954] dwhdmi-rockchip fe0a0000.hdmi: Detected HDMI TX controller v2.11a with HDCP
[    2.725366] [drm] Initialized rockchip 1.0.0 20140818 for display-subsystem on minor 0
[    2.726241] rockchip-drm display-subsystem: [drm] Cannot find any crtc or sizes
```

- **VOP2**: RK3566 的视频输出处理器，绑定到 DRM 子系统
- **HDMI**: DesignWare HDMI 2.0 TX，支持 HDCP
- `Cannot find any crtc or sizes`: 无显示器连接，DRM 无法配置输出分辨率

### 第 647 行：SPI-NOR Flash

```
[    3.863192] spi-nor spi4.0: spi-nor-generic (16384 Kbytes)
```

板上有一颗 16MB SPI-NOR Flash（`spi4.0`），用于存储 SPI 启动固件（`orangepi3b.conf` 中
`BOOT_SUPPORT_SPI="yes"`）。

### 第 649 行：根文件系统挂载

```
[    4.605918] EXT4-fs (mmcblk1p2): mounted filesystem 57ffbc11-... ro with writeback data mode.
```

内核从 SD 卡第二分区（mmcblk1p2）以只读模式挂载 EXT4 根文件系统。
UUID `57ffbc11-811e-4c88-949f-7ef543ee49a1` 与内核命令行中的 `root=UUID=...` 一致。
systemd 启动后会通过 `systemd-remount-fs` 重新挂载为读写模式。

## 相关文件

| 文件 | 用途 |
|------|------|
| `external/config/boards/orangepi3b.conf` | BOOT_SUPPORT_SPI 配置 |
| `external/config/bootscripts/boot-rockchip64.cmd` | rootdev / rootfstype 配置 |

## 下一阶段

→ [阶段 7：systemd 初始化与登录](stage7_systemd_login_cn.md)（第 650-773 行）
