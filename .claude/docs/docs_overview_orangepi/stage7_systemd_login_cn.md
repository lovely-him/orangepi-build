# 阶段 7：systemd 初始化与登录

> 对应 UART 日志第 650-773 行

## 日志内容（第 650-773 行）

```
650  [    5.641806] systemd[1]: System time before build time, advancing clock.
651  [    5.672941] systemd[1]: Inserted module 'autofs4'
652  [    5.763925] systemd[1]: systemd 252.39-1~deb12u1 running in system mode ...
653  [    5.766988] systemd[1]: Detected architecture arm64.
654  [    5.775832] systemd[1]: Hostname set to <orangepi3b>.
     ...
735  [    7.516179] systemd[1]: Mounted sys-kernel-config.mount ...
736  orangepi3b login: orangepi (automatic login)
     ...
773  orangepi@orangepi3b:~$
```

> 完整日志见 [stage0_uart_StartupLog.log](stage0_uart_StartupLog.log) 第 650-773 行。

## 功能概述

EXT4 根文件系统挂载后，内核执行 `/init`（initramfs 中的 init），最终切换到 systemd。
本阶段覆盖 systemd 服务启动、自动登录和系统状态。

## 详细分析

### 第 650-654 行：systemd 启动

```
[    5.641806] systemd[1]: System time before build time, advancing clock.
[    5.672941] systemd[1]: Inserted module 'autofs4'
[    5.763925] systemd[1]: systemd 252.39-1~deb12u1 running in system mode
               (+PAM +AUDIT +SELINUX +APPARMOR +IMA +SMACK +SECCOMP +GCRYPT
                -GNUTLS +OPENSSL +ACL +BLKID +CURL +ELFUTILS +FIDO2 +IDN2
                -IDN +IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 ...
                default-hierarchy=unified)
[    5.766988] systemd[1]: Detected architecture arm64.
[    5.775832] systemd[1]: Hostname set to <orangepi3b>.
```

- **时间校正**: systemd 检测到系统时间早于构建时间（RTC 回退到 2017，见[阶段 6](stage6_drivers_cn.md)），
  自动推进时钟
- **systemd 252.39**: Debian Bookworm 的 systemd 版本，unified cgroup hierarchy
- **编译特性**: 启用了 PAM、AppArmor、SECCOMP、OpenSSL 等安全模块

### 第 656 行：串口 DMA 禁用

```
[    6.020953] dw-apb-uart fe660000.serial: forbid DMA for kernel console
```

ttyS2 作为内核 console 时禁用 DMA 传输，改用 PIO 模式。这是为了确保 panic 等紧急消息
能可靠输出（DMA 依赖中断和 DMA 控制器正常工作，在 panic 时不可靠）。

### 第 657-735 行：服务启动

systemd 在 t=6.95s 开始排队启动服务，到 t=7.52s 基本完成：

**Slice 创建**（第 658-662 行）:
- `system-getty.slice` — 终端登录服务
- `system-serial-getty.slice` — 串口登录服务
- `user.slice` — 用户会话

**Socket 监听**（第 675-683 行）:
- `rpcbind.socket` — NFS RPC 绑定
- `syslog.socket` — 系统日志
- `systemd-journald.socket` — Journal 日志
- `systemd-udevd-*.socket` — 设备管理

**模块加载**（第 692-722 行）:
configfs、dm_mod、drm、fuse、loop 等内核模块按需加载并立即卸载（`Deactivated successfully`）。

**文件系统**（第 704-734 行）:
- hugepages、mqueue、debugfs、tracingfs、fuse-connections、kernel-config 挂载
- `systemd-remount-fs`: 将根文件系统从 ro 重新挂载为 rw
  ```
  [    7.385571] EXT4-fs (mmcblk1p2): re-mounted ... r/w. Quota mode: none.
  ```

**跳过的服务**:
- `systemd-fsck-root`: 跳过（initramfs 已检查）
- `systemd-firstboot`: 跳过（非首次启动）
- `systemd-pstore`: 跳过（/sys/fs/pstore 为空）

### 第 736-748 行：自动登录与系统状态

```
orangepi3b login: orangepi (automatic login)

Welcome to Orange Pi 1.0.8 Bookworm with Linux 6.6.0-rc5-rockchip-rk356x

System load:   53%              Up time:       0 min
Memory usage:  2% of 7.51G      IP:            192.168.8.176 192.168.64.122
CPU temp:      43°C             Usage of /:    4% of 56G
```

| 指标 | 值 | 说明 |
|------|-----|------|
| 系统负载 | 53% | 比上次（26%）高，因为 loglevel=7 增加了 console 输出开销 |
| 内存 | 2% / 7.51G | 8GB LPDDR4X，内核可用 7.51G |
| CPU 温度 | 43°C | 与上次一致 |
| IP | 192.168.8.176 + 192.168.64.122 | 有线 + 无线双 IP（上次只有有线） |

### 第 754-773 行：网络状态

```
2: end0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet 192.168.8.176/24 ...
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet 192.168.64.122/24 ...
```

| 接口 | 状态 | IP | 变化 |
|------|------|-----|------|
| end0 | UP | 192.168.8.176/24 | 与上次相同 |
| wlan0 | **UP** | 192.168.64.122/24 | 上次 DOWN，这次已连接 WiFi |

wlan0 从 DOWN 变为 UP，说明 WiFi 模块（[阶段 6](stage6_drivers_cn.md) 中 mmc2 SDR104 SDIO）
已成功连接到无线网络并获取 DHCP 地址。

## 启动时间汇总

从内核日志时间戳可以提取各阶段耗时：

```
┌──────────────────────────────────────────────────────┐
│         内核启动时间线（从 Starting kernel 起）       │
├──────────────────────────────────────────────────────┤
│ 阶段                        时间点        耗时       │
├──────────────────────────────────────────────────────┤
│ 内核解压 + 早期初始化       0.000s        -          │
│ SMP 4 核启动完成            0.020s        20ms       │
│ devtmpfs 初始化             0.029s        9ms        │
│ PCIe link 超时              2.025s        1107ms ★   │
│ USB 控制器枚举              2.262-2.341s  79ms       │
│ SD 卡识别（降速后）         2.737s        -          │
│ WiFi SDIO tuning            3.196s        -          │
│ 以太网 GMAC 初始化          3.795-4.165s  370ms      │
│ EXT4 根文件系统挂载         4.606s        -          │
│ systemd PID 1 启动          5.642s        -          │
│ systemd 服务基本就绪        7.516s        1874ms     │
│ 登录提示符                  ~8s           -          │
├──────────────────────────────────────────────────────┤
│ 总计（上电到登录）          ~13.7s                   │
│   SPL + U-Boot              5.7s                     │
│   内核到登录                ~8s                      │
└──────────────────────────────────────────────────────┘
```

★ PCIe link 超时（1.1s）是内核阶段最大的单项时间消耗。如果不使用 PCIe 设备，
可在设备树中禁用 `pcie@fe260000` 节点来节省这段时间。

## 相关文件

| 文件 | 用途 |
|------|------|
| `external/config/bootscripts/boot-rockchip64.cmd` | verbosity / earlycon 配置 |
| `external/config/boards/orangepi3b.conf` | REVISION 版本号 |

## 上一阶段

← [阶段 6：设备驱动探测](stage6_drivers_cn.md)（第 450-649 行）
