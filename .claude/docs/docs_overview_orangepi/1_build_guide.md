# Orange Pi 3B 构建指南

## 1. 快速开始

```bash
sudo ./build.sh \
    BOARD=orangepi3b \
    BRANCH=<legacy|current> \
    RELEASE=<bookworm|jammy|bullseye|focal|raspi> \
    BUILD_DESKTOP=<yes|no> \
    BUILD_OPT=image \
    KERNEL_CONFIGURE=no
```

输出位置：`output/images/`

## 2. 参数说明

### 必选参数

| 参数 | 说明 | 可选值 |
|------|------|--------|
| BOARD | 目标板型 | orangepi3b |
| BRANCH | 内核分支 | legacy, current |
| BUILD_OPT | 构建目标 | u-boot, kernel, rootfs, image |
| RELEASE | 发行版（rootfs/image 时必选） | bookworm, bullseye, jammy, focal, raspi |
| BUILD_DESKTOP | 桌面环境（rootfs/image 时必选） | yes, no |

### 可选参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| KERNEL_CONFIGURE | 交互选择 | yes=显示 menuconfig, no=跳过 |
| BUILD_MINIMAL | no | yes=最小系统（仅 BUILD_DESKTOP=no 时生效） |
| COMPRESS_OUTPUTIMAGE | no | yes=压缩为 7z, no=保留原始 img |

### 选项对比

**内核分支**

| 分支 | 版本 | 适用场景 |
|------|------|----------|
| legacy | 5.10 | GPU/VPU/摄像头等硬件加速 |
| current | 6.6 | 服务器、NAS、轻量应用 |

**发行版**

| 发行版 | 基于 | 适用场景 |
|--------|------|----------|
| bookworm | Debian 12 | 服务器、嵌入式 |
| jammy | Ubuntu 22.04 | 桌面、需要 PPA |
| bullseye | Debian 11 | 兼容旧项目 |
| focal | Ubuntu 20.04 | 兼容旧项目 |

**系统类型**

| 类型 | 参数组合 | 适用场景 |
|------|----------|----------|
| 服务器版 | BUILD_DESKTOP=no, BUILD_MINIMAL=no | SSH 远程管理 |
| 桌面版 | BUILD_DESKTOP=yes | 接显示器使用 |
| 最小系统 | BUILD_DESKTOP=no, BUILD_MINIMAL=yes | 极简需求 |

## 3. 构建流程与目录结构

### 脚本调用链

```
build.sh
├── scripts/general.sh          # 基础函数（prepare_host, fetch_from_repo）
├── scripts/extensions.sh       # 扩展管理
├── userpatches/config-*.conf   # 用户配置
└── scripts/main.sh             # 主流程
      ├── scripts/compilation.sh      # compile_atf, compile_uboot, compile_kernel
      ├── scripts/debootstrap.sh      # debootstrap_ng, create_rootfs_cache, create_image
      ├── scripts/distributions.sh    # install_distribution_specific
      ├── scripts/desktop.sh          # 桌面环境安装
      ├── scripts/makeboarddeb.sh     # 板级支持包
      └── scripts/image-helpers.sh    # 镜像工具函数
```

### 阶段 1: 环境准备

函数: `prepare_host()` (scripts/general.sh:1406)

- 检查主机系统（仅支持 Ubuntu focal/jammy/noble）
- 安装构建依赖包
- 下载交叉编译工具链

产生目录:
```
toolchains/                     # 11GB，交叉编译工具链
├── gcc-arm-11.2-2022.02-x86_64-aarch64-none-linux-gnu/
├── gcc-arm-9.2-2019.12-x86_64-aarch64-none-linux-gnu/
└── ...
```

### 阶段 2: 源码获取

函数: `fetch_from_repo()` (scripts/general.sh:497)

- 从 GitHub 克隆 U-Boot、内核、ATF 源码
- 下载板级相关的额外包

产生目录:
```
u-boot/                         # 324MB，U-Boot 源码
└── v2017.09-rk3588/

kernel/                         # 2.2GB，内核源码
└── orange-pi-6.6-rk35xx/       # 或 orange-pi-5.10-rk35xx（legacy）

external/cache/sources/         # 额外源码和工具
├── rkbin-tools/                # Rockchip 二进制工具
├── rk35xx_packages/            # RK35xx 专用包
├── orangepi-firmware-git/      # 固件
├── wiringOP/                   # GPIO 库
└── ...
```

### 阶段 3: U-Boot 编译

函数: `compile_uboot()` (scripts/compilation.sh:113)

- 应用补丁
- 编译 U-Boot
- 生成 idbloader.img、u-boot.itb

产生目录:
```
output/debs/u-boot/
└── linux-u-boot-current-orangepi3b_*.deb
```

### 阶段 4: 内核编译

函数: `compile_kernel()` (scripts/compilation.sh:371)

- 应用补丁
- 配置内核（KERNEL_CONFIGURE=yes 时显示 menuconfig）
- 编译内核和模块
- 生成 deb 包

产生目录:
```
output/debs/
├── linux-image-current-rockchip-rk356x_*.deb      # 内核镜像
├── linux-dtb-current-rockchip-rk356x_*.deb        # 设备树
└── linux-headers-current-rockchip-rk356x_*.deb   # 头文件（可选）
```

### 阶段 5: 根文件系统

函数: `debootstrap_ng()` → `create_rootfs_cache()` (scripts/debootstrap.sh:23, 141)

- 使用 debootstrap 创建基础系统
- 安装发行版特定软件包
- 安装内核和 U-Boot deb 包
- 缓存 rootfs 以加速后续构建

产生目录:
```
external/cache/rootfs/          # rootfs 缓存
└── bookworm-cli-arm64.*.tar.lz4

output/debs/<release>/          # 板级支持包
└── orangepi-bsp-cli-orangepi3b_*.deb
```

### 阶段 6: 镜像打包

函数: `prepare_partitions()` → `create_image()` (scripts/debootstrap.sh:445, 816)

- 创建 GPT 分区表
- 写入 U-Boot 到指定偏移
- 复制 rootfs 到分区
- 生成最终镜像

产生目录:
```
output/images/
└── Orangepi3b_1.0.8_debian_bookworm_server_linux6.6.0-rc5/
      ├── *.img                 # 可烧录镜像
      └── *.img.sha             # SHA256 校验文件
```

### 关键变量

| 变量 | 来源 | 说明 |
|------|------|------|
| SRC | build.sh | 项目根目录 |
| EXTER | build.sh | external/ 目录路径 |
| DEST | main.sh | output/ 目录路径 |
| BOARD | 用户指定 | 板型名称 |
| BOARDFAMILY | boards/*.conf | 芯片家族（rockchip-rk356x） |
| LINUXFAMILY | main.sh | 等于 BOARDFAMILY |
| BOOTCONFIG | boards/*.conf | U-Boot defconfig |
| KERNELBRANCH | families/*.conf | 内核 git 分支 |
| LINUXCONFIG | families/*.conf | 内核 defconfig |
| DEB_STORAGE | main.sh | output/debs 路径 |
