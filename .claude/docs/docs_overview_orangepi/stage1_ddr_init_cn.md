# 阶段 1：DDR 初始化分析

## 日志内容（第 1-84 行）

```
 1  DDR Version V1.10 20210810
 2  ln
 3  ddrconfig:7
 4  LPDDR4X, 324MHz
 5  BW=32 Col=10 Bk=8 CS0 Row=17 CS1 Row=17 CS=2 Die BW=8 Size=8192MB
 6  tdqss: cs0 dqs0: 48ps, dqs1: -48ps, dqs2: 48ps, dqs3: -72ps,
 7  tdqss: cs1 dqs0: 48ps, dqs1: -48ps, dqs2: 24ps, dqs3: -24ps,
 8
 9  change to: 324MHz
10  PHY drv:clk:36,ca:36,DQ:29,odt:60
11  vrefinner:16%, vrefout:41%
12  dram drv:40,odt:0
13  clk skew:0x60
14
15  change to: 528MHz
16  PHY drv:clk:36,ca:36,DQ:29,odt:60
17  vrefinner:16%, vrefout:41%
18  dram drv:40,odt:0
19  clk skew:0x58
20
21  change to: 780MHz
22  PHY drv:clk:36,ca:36,DQ:29,odt:60
23  vrefinner:16%, vrefout:41%
24  dram drv:40,odt:0
25  clk skew:0x58
26
27  change to: 1056MHz(final freq)
28  PHY drv:clk:36,ca:36,DQ:29,odt:60
29  vrefinner:16%, vrefout:22%
30  dram drv:40,odt:80
31  vref_ca:00000071
32  clk skew:0x32
33  cs 0:
34  the read training result:
35  DQS0:0x42, DQS1:0x42, DQS2:0x45, DQS3:0x40,
36  min  :0x10  0xe  0xf  0xe  0x1  0x4  0x3  0x5 , ...
37  mid  :0x29 0x28 0x29 0x2a 0x1d 0x1c 0x1f 0x21 , ...
38  max  :0x42 0x42 0x44 0x46 0x3a 0x35 0x3b 0x3e , ...
39  range:0x32 0x34 0x35 0x38 0x39 0x31 0x38 0x39 , ...
40  （每行完整数据为 32 个 DQ bit，分 4 组 × 8 bit）
41
42  the write training result:
43  DQS0:0x38, DQS1:0x2c, DQS2:0x38, DQS3:0x29,
44  min  :0x59 0x5a 0x5b 0x5b 0x4f 0x4f 0x51 0x57 0x57 , ...
45  mid  :0x75 0x74 0x76 0x76 0x68 0x68 0x6b 0x70 0x70 , ...
46  max  :0x91 0x8f 0x92 0x91 0x81 0x81 0x85 0x89 0x8a , ...
47  range:0x38 0x35 0x37 0x36 0x32 0x32 0x34 0x32 0x33 , ...
48  （每行完整数据为 32 DQ + 4 DM = 36 个值，分 4 组 × 9）
49
50  cs 1:
51  （CS1 读/写训练数据格式同 CS0，第 55-74 行）
52
53  CA Training result:
54  cs:0 min  :0x41 0x3f 0x3b 0x39 0x3a 0x39 0x3e , ...
55  cs:0 mid  :0x80 0x7f 0x79 0x79 0x78 0x78 0x70 , ...
56  cs:0 max  :0xc0 0xbf 0xb7 0xb9 0xb7 0xb8 0xa2 , ...
57  cs:0 range:0x7f 0x80 0x7c 0x80 0x7d 0x7f 0x64 , ...
58  （CS1 CA 训练数据格式同上，第 80-83 行）
59
60  out
```

> 上方为精简展示，训练数据矩阵已省略重复列。完整原始日志见
> [stage0_uart_StartupLog.log](stage0_uart_StartupLog.log) 第 1-84 行。

## 功能概述

这是 Orange Pi 3B (RK3566) 启动过程的第一阶段。DDR 初始化二进制文件（DDR init blob）
由 Rockchip 提供，以预编译固件形式存在，无源代码。它在 BootROM 完成基本硬件初始化之后、
U-Boot SPL 加载之前执行，是整个启动链中最早的可观测软件阶段。

该阶段的核心职责：

1. **LPDDR4X 控制器配置** — 检测并配置 32-bit 总线宽度的双 CS 内存控制器，识别内存拓扑
2. **频率阶梯训练** — 从 324MHz 逐级提升至目标频率 1056MHz，每级独立配置 PHY 驱动强度、
   终端电阻和参考电压
3. **信号完整性训练** — 在最终频率下对每个 CS 执行 Read Training、Write Training 和
   CA Training，找到最佳信号采样窗口
4. **内存验证** — 确认 8192MB (8GB) LPDDR4X 内存可用并稳定工作

## 代码位置

### 二进制文件

- **DDR blob 路径**: `external/cache/sources/rkbin-tools/rk35/rk3566_ddr_1056MHz_v1.10.bin`
- **类型**: Rockchip 预编译二进制固件（闭源），无法反编译分析
- **版本**: V1.10，编译日期 2021-08-10

### 构建系统配置

板型配置 `external/config/boards/orangepi3b.conf` 指定 `BOARDFAMILY="rockchip-rk356x"`，
由此进入 `rockchip64_common.inc` 的 RK3566 分支。

DDR blob 选择位于 `external/config/sources/families/include/rockchip64_common.inc` 第 78 行：

```bash
DDR_BLOB="${DDR_BLOB:=rk35/rk3566_ddr_1056MHz_v1.10.bin}"
```

idbloader.img 打包位于同文件第 180 行，将 DDR blob 与 U-Boot SPL 合并：

```bash
tools/mkimage -n rk3568 -T rksd -d $RKBIN_DIR/$DDR_BLOB:spl/u-boot-spl.bin idbloader.img
```

### 集成点

RK3566 BootROM 从存储介质（eMMC/SD 卡）的固定偏移位置读取 idbloader.img，将其中的
DDR init blob 加载到芯片内部 SRAM 执行。DDR 初始化完成后，外部 DRAM 可用，BootROM
继续将 SPL 部分加载到 DRAM 并跳转执行。

## 详细分析

### 第 1-5 行：版本与内存配置

```
DDR Version V1.10 20210810
ln
ddrconfig:7
LPDDR4X, 324MHz
BW=32 Col=10 Bk=8 CS0 Row=17 CS1 Row=17 CS=2 Die BW=8 Size=8192MB
```

- **DDR Version V1.10 20210810**: DDR 初始化固件版本号 V1.10，发布日期 2021 年 8 月 10 日。
  与文件名 `rk3566_ddr_1056MHz_v1.10.bin` 中的版本号一致。
- **ln**: 内部调试标记，表示 LPDDR 类型检测（LPDDR4X 的缩写标识）。
- **ddrconfig:7**: Rockchip 内部 DDR 控制器配置编号，定义了地址映射方式（行/列/bank 的
  交织策略）。编号 7 对应 LPDDR4/4X 的标准配置。

内存参数详解：

| 参数 | 值 | 含义 |
|------|-----|------|
| BW | 32 | 总线宽度 32-bit（每次传输 4 字节） |
| Col | 10 | 列地址位宽 10-bit（1024 列） |
| Bk | 8 | 每个 die 有 8 个 bank |
| CS0 Row | 17 | CS0 行地址位宽 17-bit（131072 行） |
| CS1 Row | 17 | CS1 行地址位宽 17-bit（与 CS0 对称） |
| CS | 2 | 双片选（dual rank），两个独立的内存阵列 |
| Die BW | 8 | 每颗 LPDDR4X die 的数据宽度为 8-bit |
| Size | 8192MB | 总容量 8GB |

**容量计算验证**：

```
单颗 die 容量 = 2^17(行) × 2^10(列) × 8(bank) × 8-bit(die宽) / 8(bit→Byte)
             = 131072 × 1024 × 8 × 1
             = 1,073,741,824 Bytes = 1GB

每 CS 的 die 数量 = BW / Die BW = 32 / 8 = 4 颗
每 CS 容量 = 4 × 1GB = 4GB
总容量 = 2(CS) × 4GB = 8GB = 8192MB ✓
```

### 第 6-7 行：tDQSS 时序偏移

```
tdqss: cs0 dqs0: 48ps, dqs1: -48ps, dqs2: 48ps, dqs3: -72ps,
tdqss: cs1 dqs0: 48ps, dqs1: -48ps, dqs2: 24ps, dqs3: -24ps,
```

tDQSS（DQS-to-CK skew）描述每个 DQS 选通信号相对于时钟信号 CK 的时序偏移量。
4 个 DQS 通道（dqs0-dqs3）分别对应 32-bit 总线的 4 个字节通道（byte lane），
每个通道负责 8-bit 数据。

偏移量以皮秒（ps）为单位，正值表示 DQS 超前于 CK，负值表示滞后。所有偏移量均在
±72ps 范围内，远小于 LPDDR4X 规范允许的 tDQSS 容限（通常为 ±0.2 tCK，在 1056MHz
下约为 ±190ps），属于正常值。

CS0 和 CS1 的偏移模式略有不同，这是由 PCB 走线长度差异和 die 工艺偏差共同导致的，
后续训练阶段会对此进行补偿。

### 第 9-32 行：频率阶梯配置

DDR 控制器采用逐级升频策略，从低频 324MHz 开始，经过 528MHz、780MHz，最终达到
目标频率 1056MHz。每个频率级别独立配置 PHY 端和 DRAM 端的电气参数：

| 频率 | PHY clk/ca 驱动 | PHY DQ 驱动 | PHY ODT | vrefinner | vrefout | DRAM 驱动 | DRAM ODT | clk skew |
|------|----------------|-------------|---------|-----------|---------|-----------|----------|----------|
| 324MHz | 36Ω | 29Ω | 60Ω | 16% | 41% | 40Ω | 关闭(0) | 0x60 |
| 528MHz | 36Ω | 29Ω | 60Ω | 16% | 41% | 40Ω | 关闭(0) | 0x58 |
| 780MHz | 36Ω | 29Ω | 60Ω | 16% | 41% | 40Ω | 关闭(0) | 0x58 |
| 1056MHz | 36Ω | 29Ω | 60Ω | 16% | 22% | 40Ω | 80Ω | 0x32 |

最终频率 1056MHz 与前三级有三处关键差异：

- **DRAM ODT 从关闭变为 80Ω**：高频信号在传输线上容易产生反射，启用片上终端电阻
  （On-Die Termination）可以吸收反射信号，改善信号完整性。低频时信号波长远大于走线
  长度，反射不构成问题，因此 ODT 关闭以节省功耗。
- **vrefout 从 41% 降至 22%**：vrefout 是 PHY 输出给 DRAM 的参考电压百分比（相对于
  VDDQ）。高频下信号摆幅减小、眼图收窄，需要调低参考电压以匹配实际信号电平的判决阈值。
- **vref_ca 仅在最终频率出现**（值 0x00000071）：这是 Command/Address 总线的参考电压
  校准值，只在最终工作频率下才需要精确设定，用于后续 CA Training。

clk skew 从 0x60 逐步减小到 0x32，反映了高频下对时钟偏移的更严格要求。

### 第 33-74 行：读写训练数据

在 1056MHz 最终频率下，DDR 控制器对 CS0 和 CS1 分别执行读训练和写训练。训练的目的是
找到每个 DQ bit 的最佳 DQS 采样窗口位置。

**训练原理**：控制器向 DRAM 写入已知数据模式，然后逐步调整 DQS 延迟值，记录能正确
读回数据的最早位置（min）和最晚位置（max）。最佳采样点（mid）取二者中点，有效窗口
宽度（range = max - min）越大表示信号质量越好、时序裕量越充足。

**数据结构**：

- 4 个 DQS 组（DQS0-DQS3）对应 32-bit 总线 / 8-bit 每组
- 读训练：每组 8 个值（对应 8 个 DQ bit），共 32 个值，分 4 组显示
- 写训练：每组 9 个值（8 个 DQ bit + 1 个 DM），共 36 个值，分 4 组显示
- DM（Data Mask）是 LPDDR4X 的数据屏蔽信号，写训练需要同时校准其时序

**CS0 读训练 DQS 延迟值**：`0x42, 0x42, 0x45, 0x40`
4 个通道的延迟值非常接近（差异仅 0x05），说明 PCB 上 4 组数据走线的长度匹配良好。

**CS0 读训练 range 值示例**（第一组 8 bit）：
`0x32, 0x34, 0x35, 0x38, 0x39, 0x31, 0x38, 0x39`
range 值在 0x31-0x39 之间（十进制 49-57），表示有效采样窗口约为 49-57 个延迟步进，
窗口宽裕，信号质量良好。

**CS0 写训练 DQS 延迟值**：`0x38, 0x2c, 0x38, 0x29`
写训练的 DQS 延迟值与读训练不同，这是正常的，因为读/写路径的时序特性不同。

**CS0 与 CS1 对比**：
CS1 的训练结果与 CS0 高度一致（DQS 延迟值、range 范围均相近），表明两个 rank 的
信号质量均衡，双 rank 配置工作正常。如果两个 CS 的 range 值差异过大，可能意味着
PCB 走线不对称或某个 rank 的 DRAM 颗粒存在质量问题。

### 第 75-83 行：CA 训练

```
CA Training result:
cs:0 min  :0x41 0x3f 0x3b 0x39 0x3a 0x39 0x3e ,0x41 0x3f 0x3a 0x38 0x3c 0x38 0x3d ,
cs:0 mid  :0x80 0x7f 0x79 0x79 0x78 0x78 0x70 ,0x80 0x7e 0x7a 0x78 0x79 0x77 0x6f ,
cs:0 max  :0xc0 0xbf 0xb7 0xb9 0xb7 0xb8 0xa2 ,0xc0 0xbd 0xbb 0xb8 0xb7 0xb6 0xa1 ,
cs:0 range:0x7f 0x80 0x7c 0x80 0x7d 0x7f 0x64 ,0x7f 0x7e 0x81 0x80 0x7b 0x7e 0x64 ,
```

CA Training（Command/Address Training）是 LPDDR4/4X 特有的训练步骤，用于校准
命令/地址总线的时序。与数据总线不同，CA 总线是单向的（控制器→DRAM），采用
上升沿和下降沿双边采样。

每个 CS 有 7 个 CA 信号，分两组显示（对应 CK 的上升沿和下降沿采样）。训练方式与
读写训练类似，通过扫描延迟找到 min/max/mid/range。

**CS0 range 值分析**：
- 前 6 个 CA 信号：range 在 0x7c-0x80（十进制 124-128），窗口非常宽裕
- 第 7 个 CA 信号：range 为 0x64（十进制 100），略窄但仍然充足
- 两组（上升沿/下降沿）的 range 值高度对称

**CS1 range 值**：
- 整体在 0x66-0x89 范围内，与 CS0 相当
- 部分信号的 range 略有差异（如 CS1 的第 2 个 CA 信号 range 为 0x77 vs CS0 的 0x80），
  这是正常的 die-to-die 偏差

range 值越大表示 CA 信号的时序裕量越充足，所有值均远超安全阈值，CA 总线工作可靠。

### 第 84 行：完成标记

```
out
```

"out" 是 DDR 初始化固件的完成标记，表示所有训练和配置步骤均已成功完成。此时：

- LPDDR4X 控制器已配置为 1056MHz 最终工作频率
- 8GB 内存空间已完成训练并可正常访问
- 控制权返回 BootROM，BootROM 将利用已初始化的 DRAM 加载下一阶段（U-Boot SPL）

## 相关文件

| 文件 | 用途 |
|------|------|
| `external/cache/sources/rkbin-tools/rk35/rk3566_ddr_1056MHz_v1.10.bin` | DDR 初始化二进制固件 |
| `external/config/sources/families/include/rockchip64_common.inc` | DDR blob 路径配置（第 78 行）及 idbloader 打包（第 180 行） |
| `external/config/boards/orangepi3b.conf` | Orange Pi 3B 板型定义，指定 BOARDFAMILY |
| `external/cache/sources/rkbin-tools/rk35/rk3568_bl31_v1.28.elf` | 同板型使用的 ATF BL31 固件 |

## 下一阶段

→ [阶段 2：U-Boot SPL](stage2_uboot_spl_cn.md)
