# orangepi-build 仓库分析

这是一个用于构建 Orange Pi 系列开发板 Linux 系统镜像的完整构建系统。

## 项目结构

- `build.sh` - 主入口脚本，检查环境后调用 `scripts/main.sh`
- `scripts/` - 核心构建脚本（17个），包括编译、打包、根文件系统创建等
- `external/config/` - 配置文件，包含 57 个板型配置和 16 个芯片家族配置
- `external/packages/` - 软件包源码和二进制固件
- `external/patch/` - 补丁文件

## 支持的板型

支持 57 款 Orange Pi 开发板，涵盖：
- Allwinner 系列：H6、H616/H618、T527、A733
- Rockchip 系列：RK3399、RK3566、RK3588/RK3588S
- 其他：Cix P1、Starfive JH7110、Ky X1

## 构建选项

- `u-boot` - 仅编译 U-Boot
- `kernel` - 仅编译内核
- `rootfs` - 创建根文件系统
- `image` - 完整可刷写镜像
