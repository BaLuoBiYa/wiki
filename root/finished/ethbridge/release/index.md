---
tags: []
leafwiki_id: _9MruJkdR
leafwiki_title: Release
leafwiki_created_at: "2026-12-10T04:33:04.922411822Z"
leafwiki_updated_at: "2026-12-10T11:55:09.132783354Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
_更新日志_
 - 2026.12.10 发布初版[V0.1.0](https://wiki.qryy.fun/zh/finished/ethbridge/release#release-notes-v010)
---

# Release Notes — v0.1.0

发布日期：2026-12-10

## 1. 版本锁定

| 组件 | 版本 | 分支 | Commit | 说明 |
| :---: | :---: | :---: | :---: | :---: |
| **Protocol** | `1.0` | — | — | Ethernet II 二层协议 |
| **Driver** | `0.1.0` | `main` | [e9452a7](https://github.com/BaLuoBiYa/EthBridge_Driver/tree/v0.1.0) | Linux 内核驱动、udev 规则、CLI |
| **Firmware** | `0.1.0` | `master` | [23edf4b](https://github.com/BaLuoBiYa/EthBridge_Firmware/tree/v0.1.0) | STM32H563 网关固件(standalone) |

---

## 2. 核心功能

- **Linux 内核驱动 (`ethbridge.ko`)**：支持 DKMS 部署、心跳保活、断链检测与自动重连、看门狗 `SAFE_STOP`、安全热卸载。
- **设备管理 (`99-ethbridge.rules`)**：自动创建 `/dev/ttyEB*`（`dialout` 组）与 `/dev/ethbridge/by-mac/<MAC>/<channel>` 固定软链接，屏蔽 `ModemManager` 抢占。
- **控制工具 (`ebctl`)**：支持 `scan`、`attach`、`detach`、`ls`、`apply`（配置批量下发与别名软链接）及 `xfer`（控制面原语透传）。
- **4 路 RS-485 透传**：标准 TTY 接口，支持 `termios`/`termios2`、`TIOCGRS485` 及长帧自动分片。

---

## 3. 已知限制 / 未实现项

- **CAN / FDCAN**：驱动侧 `driver/eb_can.c` 当前未实现，尚未创建 SocketCAN (`ebcan*`) 设备；固件侧 CAN FD + BRS 功能尚在完善中。
- **OTA 升级**：`ebctl ota` 暂未实现。
- **其他外设**：`lan9252:ecat` 与 `i2s2:audio` 暂未实现。

---

## 4. 发布产物

| 文件 | 说明 | 下载 |
| :---: | :---: | :---: |
| Linux驱动 `.deb` | 上位机一键安装包，适用于 Debian / Ubuntu | [amd64](https://wiki.qryy.fun/assets/_9MruJkdR/ethbridge-dkms-0-1-0-amd64.deb)/[arm64](https://wiki.qryy.fun/assets/_9MruJkdR/ethbridge-dkms-0-1-0-arm64.deb) |
| 下位机固件 `.bin` | STM32H563 独立模式固件 | [bin](https://wiki.qryy.fun/assets/_9MruJkdR/ethbridge-firmware-v0-1-0-standalone.bin) |
| `SHA256SUMS` | 发布产物校验和 | [v0.1.0-SHA256SUMS](https://wiki.qryy.fun/assets/_9MruJkdR/v0-1.0-SHA256SUMS) |

---

## 5. 上位机一键安装（Debian / Ubuntu）

```bash
# 安装驱动与 ebctl（自动 DKMS 编译、配置 udev 与权限、加载模块）
sudo apt install ./ethbridge-dkms_0.1.0_amd64.deb

# 将当前用户加入 dialout 组以访问 /dev/ttyEB*（重新登录生效）
sudo usermod -aG dialout $USER

# 扫描并验证节点
ebctl scan -timeout 1000 <ethX>

# 卸载
sudo apt remove ethbridge-dkms
```

> 若系统开启了 Secure Boot 且首次生成 MOK 密钥，请按提示重启完成一次 MOK 登记后执行 `sudo modprobe ethbridge`。

---

## 6. 下位机固件烧录（Standalone，地址 0x08000000）

本版本未启用 OTA 与 Bootloader，请使用 SWD 调试器通过 `probe-rs` 或 `OpenOCD` 直接烧录 `ethbridge-firmware-v0.1.0-standalone.bin`：

### 方式一：probe-rs（推荐）

```bash
probe-rs download --chip STM32H563RGTx --binary-format bin --base-address 0x08000000 ethbridge-firmware-v0.1.0-standalone.bin
probe-rs reset --chip STM32H563RGTx
```

### 方式二：OpenOCD

:::info
STM32H5 较新，官方openocd尚未收录，请使用[由ST维护的版本](https://github.com/STMicroelectronics/OpenOCD)
:::

```bash
# 以 ST-Link 为例（如使用 CMSIS-DAP/J-Link 请替换对应的 interface/*.cfg）
openocd -f interface/stlink.cfg -f target/stm32h5x.cfg \
  -c "program ethbridge-firmware-v0.1.0-standalone.bin 0x08000000 verify reset exit"
```
