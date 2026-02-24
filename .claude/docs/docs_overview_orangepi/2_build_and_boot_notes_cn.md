# 构建与启动 Q&A 笔记

> 基于 Orange Pi 3B (RK3566) + Debian Bookworm 的实际调试记录
> 日期：2026-02-24

---

## 1. 硬件信息的运行时检测

内存大小和存储类型/容量都不是编译时写死的，而是启动过程中逐级自动探测、向下传递。

### 1.1 内存大小检测

检测分三个阶段，每个阶段读取上一阶段写入的信息：

**阶段一：DDR 初始化 blob**

Rockchip 闭源固件 `rk3566_ddr_1056MHz_v1.21.bin` 在上电后直接探测 LPDDR4X 颗粒的 MR (Mode Register)，通过训练时序确定 CS 数量、行列地址位宽、Bank 数等参数，计算出总容量并写入 PMU GRF 系统寄存器（`0xfdc20000`）。

对应日志（第 5 行）：
```
BW=32 Col=10 Bk=8 CS0 Row=17 CS1 Row=17 CS=2 Die BW=8 Size=8192MB
```

DDR blob 位置：`external/cache/sources/rkbin-tools/rk35/rk3566_ddr_1056MHz_v1.21.bin`

**阶段二：U-Boot**

`rockchip_sdram_size()` 从 PMU GRF 寄存器读取 DDR blob 写入的配置，解码 rank/column/bank/row/bus width 字段，计算总容量。

关键代码：`u-boot/v2017.09-rk3588/arch/arm/mach-rockchip/sdram.c`

```c
size_t rockchip_sdram_size(phys_addr_t reg)
{
    u32 sys_reg = readl(reg);       // 读取 PMU GRF 寄存器
    u32 sys_reg1 = readl(reg + 4);
    // 解码 rank, column, bank, row, bus width
    // chipsize_mb = (1 << (cs0_row + cs0_col + bk + bg + bw - 20))
    return (size_t)size_mb << 20;
}
```

然后通过 `bidram` 框架将内存布局传给内核（两个 memory bank）：

对应日志（第 123、203-204 行）：
```
DRAM:  7.7 GiB
Adding bank: 0x00200000 - 0xf0000000 (size: 0xefe00000)   ← ~3.75 GB
Adding bank: 0x100000000 - 0x200000000 (size: 0x100000000) ← 4 GB
```

8GB 显示为 7.7 GiB 是因为部分内存被 ATF/预留区域占用。

**阶段三：内核**

内核从 U-Boot 传入的 device tree 中读取 memory bank 信息：

对应日志（第 253 行）：
```
Memory: 7724596K/8124416K available (16896K kernel code, ...)
```

**关键点：设备树中没有硬编码 memory 节点。** `rk3566-orangepi-3b.dts` 和 U-Boot DTS 中均无 memory size 定义，完全依赖 bootloader 运行时填充。U-Boot defconfig 中 `CONFIG_ROCKCHIP_TPL_INIT_DRAM_TYPE=0` 表示自动检测 DDR 类型。因此同一个镜像可以在 2GB/4GB/8GB 不同内存版本上运行。

### 1.2 存储类型与容量检测

存储检测也分两层，U-Boot 层判断启动源，内核层探测所有控制器上的设备。

**U-Boot 层：启动源识别**

Rockchip Boot ROM 从哪个设备成功加载了 bootloader，就把 boot source ID 写到 IRAM 的固定地址。U-Boot SPL 通过 `readl(BROM_BOOTSOURCE_ID_ADDR)` 读取该值：

关键代码：`u-boot/v2017.09-rk3588/arch/arm/include/asm/arch-rockchip/bootrom.h`

```c
enum {
    BROM_BOOTSOURCE_EMMC = 2,
    BROM_BOOTSOURCE_SD   = 5,
    // ...
};
```

对应日志（第 87 行）：
```
Trying to boot from MMC1    ← SPL 识别到从 SD 卡启动
```

**设备树：定义控制器属性，不决定启动源**

设备树定义了三个 MMC 控制器的硬件地址和物理属性：

| 控制器 | 地址 | 用途 | 总线宽度 | 可移除 |
|--------|------|------|----------|--------|
| sdhci@fe310000 | mmc0 | eMMC | 8-bit | 否 |
| sdmmc0@fe2b0000 | mmc1 | SD 卡 | 4-bit | 是 |
| sdmmc1@fe2c0000 | mmc2 | SDIO WiFi | - | 否 |

DTS 位置：`kernel/orange-pi-6.6-rk35xx/arch/arm64/boot/dts/rockchip/rk356x.dtsi`

**内核层：逐个探测**

MMC 驱动初始化时探测每个控制器上是否有设备响应，并从设备的 CSD/CID 寄存器读取容量：

对应日志：
```
mmc0: Failed to initialize a non-removable card   ← eMMC 控制器，板上未焊 eMMC（第 606 行）
mmc1: new high speed SDXC card at address 0001     ← SD 卡探测成功（第 620 行）
mmcblk1: mmc1:0001 SD16G 58.2 GiB                 ← 容量从 CSD 寄存器读出（第 621 行）
mmc2: new ultra high speed SDR104 SDIO card        ← WiFi 模块 SDIO 接口（第 626 行）
```

存储容量不是配置的，换一张 128GB SD 卡，下次启动自动显示 128GB。

---

## 2. 编译镜像的启动日志配置

默认编译出的镜像内核日志级别为 1（仅 KERN_ALERT），UART 上几乎看不到内核启动信息。以下是配置链路和修改方法。

### 配置链路

```
编译时                          运行时
───────                        ───────
bootenv 模板                    U-Boot boot.cmd
(rockchip.txt)                 ┌─ 设置默认值: verbosity="1", earlycon="off"
       │                       │
       ▼ 复制为                 ├─ 加载 /boot/orangepiEnv.txt
/boot/orangepiEnv.txt ─────────┤  env import 覆盖默认值
                               │
                               ├─ 组装内核命令行:
                               │  loglevel=${verbosity}
                               │  earlycon (如果 earlycon=on)
                               │
                               └─ booti 启动内核
```

关键文件：
- boot 脚本：`external/config/bootscripts/boot-rockchip64.cmd`（第 10、15、28、40 行）
- bootenv 模板：`external/config/bootenv/rockchip.txt`
- 镜像中的配置：`/boot/orangepiEnv.txt`

### 三种修改方式

**方式一：修改 bootenv 模板**（直接改源文件）

编辑 `external/config/bootenv/rockchip.txt`：

```
verbosity=7
bootlogo=false
earlycon=on
extraargs=cma=128M
```

构建时 `scripts/distributions.sh:202` 将此文件复制为镜像中的 `/boot/orangepiEnv.txt`。

注意：此文件是所有 rockchip64 系列板子共用的（RK3566/RK3399 等）。

**方式二：修改 boot 脚本默认值**

编辑 `external/config/bootscripts/boot-rockchip64.cmd` 第 10、15 行：

```
setenv verbosity "7"    # 原来是 "1"
setenv earlycon "on"    # 原来是 "off"
```

但因为 `orangepiEnv.txt` 中的值会覆盖脚本默认值，所以单独改脚本不生效，需要同时改方式一。

**方式三：userpatches 覆盖**（推荐，不动原始文件）

创建 `userpatches/bootenv/rockchip.txt`：

```
verbosity=7
bootlogo=false
earlycon=on
extraargs=cma=128M
```

构建脚本优先检查 `$USERPATCHES_PATH/bootenv/${BOOTENV_FILE}`（`distributions.sh:200`），存在则使用它而非 `external/` 下的模板。

优先级：`userpatches/bootenv/` > `external/config/bootenv/`

---

## 3. 构建系统的非交互编译

### 弹窗原因

`scripts/main.sh` 对每个关键变量做 `-z` 检查，未设置则调用 `whiptail` 弹出交互选择界面。检查顺序：

| 顺序 | 变量 | 未设置时的弹窗内容 | 代码位置 |
|------|------|-------------------|---------|
| 1 | `BOARD` | 选择开发板型号 | main.sh:165 |
| 2 | `BUILD_OPT` | 选择编译目标（u-boot/kernel/rootfs/image） | main.sh:238 |
| 3 | `KERNEL_CONFIGURE` | 是否打开内核配置菜单 | main.sh:267 |
| 4 | `BRANCH` | 选择内核分支（legacy/current/next） | main.sh:286 |
| 5 | `RELEASE` | 选择发行版（focal/jammy/bookworm 等） | main.sh:309 |
| 6 | `BUILD_DESKTOP` | 选择桌面/服务器镜像 | main.sh:329 |
| 7 | `BUILD_MINIMAL` | 选择标准/最小化镜像（仅 BUILD_DESKTOP=no 时） | main.sh:352 |

### 完整非交互编译命令

```bash
sudo ./build.sh \
    BOARD=orangepi3b \
    BRANCH=current \
    RELEASE=bookworm \
    BUILD_DESKTOP=no \
    BUILD_MINIMAL=no \
    BUILD_OPT=image \
    KERNEL_CONFIGURE=no
```

`BUILD_MINIMAL` 的含义：
- `no`：标准 CLI 镜像，包含完整软件包
- `yes`：最小化镜像，仅基础系统

---

## 相关文件索引

| 文件 | 用途 |
|------|------|
| `external/config/boards/orangepi3b.conf` | 板型配置 |
| `external/config/sources/families/rockchip-rk356x.conf` | 芯片家族配置 |
| `external/config/sources/families/include/rockchip64_common.inc` | 通用配置（定义 BOOTSCRIPT、BOOTENV_FILE） |
| `external/config/bootscripts/boot-rockchip64.cmd` | U-Boot 启动脚本 |
| `external/config/bootenv/rockchip.txt` | bootenv 模板 |
| `userpatches/bootenv/rockchip.txt` | 用户覆盖的 bootenv（本次创建） |
| `scripts/main.sh` | 构建主流程（交互菜单逻辑） |
| `scripts/distributions.sh` | 镜像打包（orangepiEnv.txt 复制逻辑） |
| `u-boot/v2017.09-rk3588/arch/arm/mach-rockchip/sdram.c` | U-Boot 内存大小计算 |
| `u-boot/v2017.09-rk3588/arch/arm/include/asm/arch-rockchip/bootrom.h` | Boot ROM 启动源定义 |
| `kernel/orange-pi-6.6-rk35xx/arch/arm64/boot/dts/rockchip/rk356x.dtsi` | MMC 控制器设备树定义 |
