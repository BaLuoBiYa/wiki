---
tags:
    - ethernet
    - can
    - rs485
    - ethercat
leafwiki_id: DJ1cRtCvR
leafwiki_title: EthBridge工业网关
leafwiki_created_at: "2026-10-19T14:12:57.001660752Z"
leafwiki_updated_at: "2026-12-03T06:50:24.532757174Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
# EthBridge —— 用以太网透传你的 MCU

- 还在用笨重的 24V 转 19V 电源模块吗？
- 还在忍受一碰就松的 USB 转 485 吗？
- 还在吃 `slcan` 掉线后无法自动重连的大份吗？

> **快来看看这套全栈开源解决方案！**

![zheng-ti.heic](https://wiki.qryy.fun/assets/DJ1cRtCvR/31b545891e5d9cdc.webp)

## 硬件特性：一块板子全搞定

- **大功率可调电源**：12V ~ 20V 可调，支持 5A 持续输出（100W MAX），轻松带载雷达与机载小电脑
- **4 路高速 RS-485**：最高支持 20 Mbps 波特率
- **2 路 CAN FD**：兼容 CAN 2.0B（1 Mbps）与 CAN FD（1 / 5 Mbps）
- **EtherCAT 从站**：基于 LAN9252 方案，支持双口（IN/OUT）菊花链拓扑
- **1 路百兆以太网**：有效线速可达 98 Mbps

## 全栈开源：硬件 + 固件 + 驱动
除了完全开源的 [硬件方案](/finished/ethbridge/hardware)，我们同样提供 [开源固件](/finished/ethbridge/firmware) 与 [Linux 上位机驱动](/finished/ethbridge/driver)：

- **现代嵌入式固件**：基于 Rust `Embassy` 框架编写，采用 `async` 异步协程，无 OS 开销
- **极致低延迟传输**：采用 Layer-2 Raw Ethernet 帧直接收发，省去 TCP/IP 协议栈开销
- **Linux 内核态驱动**：开机自动加载，即插即用
- **原生外设映射**：支持原始数据透传，直接映射为系统原生串口（`/dev/ttyEBx`）与 SocketCAN 网卡（`canEBx`），无缝兼容标准工具
- **灵活的从站模式**：支持 EtherCAT 寄存器透传或 PDO 透传，可按需自由配置
- **轻量级上位机 CLI**：基于 Go 语言编写，单一可执行文件，零运行时依赖
- **OTA 固件升级**：配合上位机 CLI 一条命令完成烧录，支持 A/B 分区随时回滚

> **纯上位机开发，就在现在**