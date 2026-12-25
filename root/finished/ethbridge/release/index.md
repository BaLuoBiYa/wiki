---
tags: []
leafwiki_id: _9MruJkdR
leafwiki_title: Release
leafwiki_created_at: "2026-12-10T04:33:04.922411822Z"
leafwiki_updated_at: "2026-12-25T02:54:48.021526931Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
_更新日志_
 - 2026.12.14 发布[V0.2.0](https://wiki.qryy.fun/zh/finished/ethbridge/release#release-notes-v020)
 - 2026.12.10 发布初版[V0.1.0](https://wiki.qryy.fun/zh/finished/ethbridge/release#release-notes-v010)
---

# Release Notes — v0.2.0

发布日期：2026-12-14

## 1. 版本锁定

| 组件 | 版本 | 分支 | Commit | 说明 |
| :---: | :---: | :---: | :---: | :---: |
| **Protocol** | `1.0` | — | — | Ethernet II 二层协议 |
| **Driver** | `0.2.0` | `main` | [d8e301f](https://github.com/BaLuoBiYa/EthBridge_Driver/tree/v0.2.0) | Linux 内核驱动（含 SocketCAN）、udev 规则、CLI、Go 测试工具 |
| **Firmware** | `0.2.0` | `master` | [0b94a42](https://github.com/BaLuoBiYa/EthBridge_Firmware/tree/v0.2.0) | STM32H563 网关固件(standalone) |

---

## 2. 更新内容

- **新增 SocketCAN 驱动子系统 (`ebcan*`) 与 5 Mbps CAN-FD 支持**：
  - 完整实现驱动侧 `driver/eb_can.c`，支持 Classic CAN (1 Mbps) 与 CAN-FD + BRS (1M / 5M)，支持标准 `ip link` 参数配置与固件同步、bus-off 恢复（`CAN_MODE_START`）及断链重连后配置自动重放。
  - 修复固件侧 `embassy-stm32 0.6.0` 忽略硬件 TDC 的问题（100 MHz 内核时钟），实测双路物理互连 Classic CAN 与 5 Mbps CAN-FD BRS 收发及压测（500/500 帧、0 错帧）全部通过。
- **新增板载 WS2812 RGB 状态指示灯（Firmware）**：
  - 按优先级分层指示系统状态：OTA 异常/刷写/待重启/试运行、`REBOOT`、`SAFE_STOP`、以太网断链（`Link Down`）、链路正常待机（`INIT`/`READY`）与正常运行（`RUN`），高优先级状态解除后自动恢复当前运行态灯效。
- **部署与构建精简（Driver）**：
  - `Makefile` 自动探测当前运行内核头文件（`/lib/modules/$(uname -r)/build`）与系统 `go` 路径，新增 `deb-amd64` / `deb-arm64` / `release` 一键打包流程。
  - 移除冗余的 `driver/eb_json.c` 与未实现的 `host/ota.go` 占位代码，精简驱动与 CLI。
- **新增纯 Go 一体化业务测试与压测工具 (`ebtest` / `make test`)**：
  - 使用纯 Go 标准库实现 `tools/ebtest`，统一替代原有 Python 与 C 压测脚本；全程通过 `ebctl`、Linux TTY 与 SocketCAN 接口测试运行态业务，不绕过驱动与 CLI。
  - 支持自动发现全部物理回环对（RS-485 与 CAN），内置 `-stress` 并发长程压测（8Mbps / 1kHz RS-485 1us 精度延时分位数统计 + SocketCAN Classic/FD 压测）。

---

## 3. 已知限制 / 未实现项

- **OTA 升级**：上位机 `ebctl` 侧 OTA 推送暂未实现（当前发布固件仍为 standalone 模式）。
- **其他外设**：`lan9252:ecat` 与 `i2s2:audio` 暂未接入。

---

## 4. 发布产物

| 文件 | 说明 | 下载 |
| :---: | :---: | :---: |
| Linux驱动 `.deb` | 上位机一键安装包，适用于 Debian / Ubuntu | [amd64](https://wiki.qryy.fun/assets/_9MruJkdR/ethbridge-dkms_0-2-0-amd64.deb)/[arm64](https://wiki.qryy.fun/assets/_9MruJkdR/ethbridge-dkms_0-2-0-arm64.deb) |
| 下位机固件 `.bin` | STM32H563 独立模式固件 | [bin](https://wiki.qryy.fun/assets/_9MruJkdR/ethbridge-firmware-v0-2-0-standalone.bin) |
| `SHA256SUMS` | 发布产物校验和 | [v0.1.0-SHA256SUMS](https://wiki.qryy.fun/assets/_9MruJkdR/v0-2.0-SHA256SUMS) |

---

## 5. 上位机一键安装（Debian / Ubuntu）

```bash
# 安装驱动与 ebctl（自动 DKMS 编译、配置 udev 与权限、加载模块）
sudo apt install ./ethbridge-dkms_0.2.0_amd64.deb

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

本版本未启用 OTA 与 Bootloader，请使用 SWD 调试器通过 `probe-rs` 或 `OpenOCD` 直接烧录 `ethbridge-firmware-v0.2.0-standalone.bin`：

### 方式一：probe-rs（推荐）

```bash
probe-rs download --chip STM32H563RGTx --binary-format bin --base-address 0x08000000 ethbridge-firmware-v0.2.0-standalone.bin
probe-rs reset --chip STM32H563RGTx
```

### 方式二：OpenOCD

:::info
STM32H5 较新，官方openocd尚未收录，请使用[由ST维护的版本](https://github.com/STMicroelectronics/OpenOCD)
:::

```bash
# 以 ST-Link 为例（如使用 CMSIS-DAP/J-Link 请替换对应的 interface/*.cfg）
openocd -f interface/stlink.cfg -f target/stm32h5x.cfg \
  -c "program ethbridge-firmware-v0.2.0-standalone.bin 0x08000000 verify reset exit"
```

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