---
tags: []
leafwiki_id: Uw8cQ5CDR
leafwiki_title: 个人简介
leafwiki_created_at: "2026-10-19T12:10:44.408668656Z"
leafwiki_updated_at: "2026-12-04T14:58:21.297793352Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
# 👋 你好，欢迎来到我的个人技术 Wiki

这里是我的个人工程知识库（[wiki.qryy.fun](https://wiki.qryy.fun)），主要记录我在**硬件电路、嵌入式固件、Linux 驱动、机器人控制**以及**赛事统筹与工程协作**中的开源方案、设计复盘与避坑记录。

:::info
本站作为个人全栈开源项目的**文档主站**持续更新； \
已完成的开源项目均同步开放硬件工程、固件源码与上位机/驱动代码。
:::

---

## 🗺️ 站点导航

### ✅ [已完成项目](/finished)（已开源）
- **[EthBridge 工业网关](/finished/ethbridge)**：用以太网透传 MCU 的全栈开源方案——100W 可调电源 + 4 路高速 RS-485 + 2 路 CAN FD + 双口 EtherCAT 从站（LAN9252），涵盖 [硬件方案](/finished/ethbridge/hardware)、[MCU 固件](/finished/ethbridge/firmware) 与 [Linux 上位机驱动](/finished/ethbridge/driver)
- **[Tiny1B 热成像 Linux 驱动](/finished/tiny1b-ircamera-linux-driver)**：面向硬件调试场景的低成本 256×192 红外热成像模组（艾瑞光电 Tiny-1B）Linux 驱动与上位机查看器

### 🧪 [计划与探索中项目](/planning)
- **[足端激光雷达](/planning/tip-lidar)**：基于 VL53L8CX 8×8 ToF 传感器与 4 Mbps RS-485 协议（兼容宇树电机串联）的足端感知方案
- **[Black Magic Probe 无线调试器](/planning/black-magic-probe-probe-wireless)**：RP2040（PIO 模拟烧录时序）+ ESP32-C5（5G Wi-Fi）无线调试方案
- **[RV16 自制 16 位 MCU](/planning/rv16)**：从零定义 16 位定长 [指令集架构（ISA）](/planning/rv16/isa) 
- **[大功率缓启动 + 过压泄放电源监控板](/planning/high-power-softstart-ov-discharge-monitor)** & **[基于 FPGA 的 SPWM BLDC 控制](/planning/fpga-spwm-bldc)**

### 🕳️ [天坑分享](/problem-sharing)
- **[硬件踩坑实录](/problem-sharing/Hardware)**：按踩坑程度整理的实战排故记录，持续补充中

---

## 🔧 技术栈

| 方向 | 核心能力与实践 |
| :--- | :--- |
| **硬件与电源** | 器件选型、原理图与Layout、BOM 贴片优化、大功率电源与信号链路调试；熟练使用示波器、热成像、万用表进行板级实测 |
| **嵌入式与固件** | C/C++、Rust（ `Embassy` 异步框架），STM32 / RP2040 等平台开发；熟悉 UART / I2C / SPI / CAN FD / RS-485 / Ethernet / EtherCAT |
| **系统与驱动** | Linux 设备驱动与上位机工具开发，ARM 平台依赖移植；探索 FPGA 与自研指令集架构 |
| **机器人与控制** | 足式机器人运动控制、PID 与信号滤波、状态机设计、多传感器同步与通信链路排故 |
| **机械与协作** | CAD 建模、3D 打印件快速迭代、装配与干涉检查；擅长跨硬件/机械/软件接口对齐 |

---

## 🚀 竞赛与工程经历

### 🤖 ROBOCON · 马术赛道（硬件 / 电控）
- 主导 **8 自由度并联足式机器人** 的建模与运动控制开发
- 构建 **塔式机械臂控制 SDK**，打通上位机与底层硬件的通信链路
- 协助将 **FAST-LIO** 相关依赖移植至 ARM 平台，保障算法在嵌入式端稳定运行

---

## 🧑‍💻 关于我 & 阶段成果

电气工程及其自动化（本科），偏爱**软硬结合**的工程实践。习惯把复杂系统拆解为可复用的模块化方案，热衷于沉淀清晰的中/英文技术文档与 SOP，能够无障碍阅读英文芯片手册（Datasheet）与技术文献。

- **2026.08**｜第 25 届全国大学生机器人大赛 ROBOCON 马术赛道（国家二等奖）
- **2026.03**｜大学生创新训练计划（国家级）

---

## 🔗 链接与交流

- **GitHub**：[github.com/BaLuoBiYa](https://github.com/BaLuoBiYa)
- **Wiki 主站**：[wiki.qryy.fun](https://wiki.qryy.fun)
- **Wiki 仓库**：[github.com/BaLuoBiYa/wiki](https://github.com/BaLuoBiYa/wiki)

:::green
如果你在浏览时发现笔误或其他问题，或者想一起交流机器人、硬件与嵌入式开发，欢迎在 GitHub 提 Issue / PR 与我联系。
:::