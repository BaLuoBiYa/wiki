---
tags:
    - hardware
    - mps
leafwiki_id: RyDqjrRdg
leafwiki_title: 硬件方案
leafwiki_created_at: "2026-12-02T01:25:09.472502725Z"
leafwiki_updated_at: "2026-12-03T10:30:35.380193442Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
# 硬件方案

:::info
立创EDA源设计文件、Gerber、BOM 及 3D 模型请参考：[EthBridge_Hardware](https://github.com/BaLuoBiYa/EthBridge_Hardware)
:::

:::info
本项目的bom针对贴片进行优化，尽量选择了立创基础库的元件，减少换料费
:::

---

## 更新日志
- **2026.12.2** _V1版本硬件：完成首版打样、基础电源与通信链路验证_

---

## 零、系统总览

| 项目 | 规格说明 | 关键器件 / 位号 |
| :---: | :---: | :---: |
| **板卡尺寸与层数** | 90.0 mm × 70.0 mm，圆角 R3.0 mm，4 层板 | 详见 [PCB2_1.epcb2](https://github.com/BaLuoBiYa/EthBridge_Hardware/blob/master/pcb/PCB2_1.epcb2) |
| **主控 MCU** | ARM Cortex-M33，LQFP-64，25 MHz 外部晶振 | `STM32H563RGT6` (`U21`) / `X3` |
| **EtherCAT 从站** | 双口菊花链 100BASE-TX，SQI 通信接口，外挂 64Kb EEPROM | `LAN9252I/PT` (`U11`) + `M24C64` (`U12`) + `HR911205C` (`RJ4`) |
| **标准以太网** | 10/100M RMII 接口，单口带变压器 RJ45 | `LAN8720A-CP-TR` (`U2`) + `HR911105A` (`U1`) |
| **RS-485 接口** | 4 路自动收发方向控制，带 120 Ω 终端与 TVS 防护 | 4× `MAX13488EESA+T` (`U15/U17/U19/U20`)，`CN2/CN4/CN6/CN7` |
| **CAN / CAN FD** | 2 路高速 CAN 收发器，3.3V VIO 电平匹配，带 ESD 防护 | 2× `TJA1051T/3/1J` (`U16/U18`)，`CN3/CN5` |
| **电源输入** | XT30 宽压输入，10A 贴片保险丝 + 30V 双向 TVS 保护 | `CN1` (`XT30PW-M`) + `U3` (`0451010.MRL`) + `D1` (`SMAJ30CA`) |
| **对外受控供电** | 可调大功率同步 Buck（支持 MCU `EN_PC` 使能控制），XT30 输出 | `MP9931GR-Z` (`U4`) + 2× `AON7264E` (`Q1/Q2`) + `U6` (`XT30PW-F`) |
| **板载系统电源** | +5V 同步降压 + 3 路独立低噪 3.3V LDO 分域供电 | `MP9943GQ-Z` (`U23`) + 3× `MP20045DQ-33-LF-P` (`U5/U10/U13`) |
| **音频与交互** | 1 路 I2S 数字功放（背面喇叭口）、WS2812B RGB 灯、SWD 调试口 | `MAX98357AETE+T` (`U22`)、`LED2`、`CN8`、`CN9` |

---

## 一、电源
> 电源部分全部采用来自 MPS 芯源的解决方案，非常感谢 **MPS 大学计划** 对于本项目的大力支持。

### 1. 可调大功率 BUCK 电源 —— MP9931GR-Z 方案

#### 1.1 器件选型与设计指标
该路电源用于将母线电压 `PWR` 降压为 `VPC`，通过 `U6`（XT30 母座）对外提供大功率受控供电（典型应用为 19V 给上位机/工控机供电），并由 MCU 的 `EN_PC`（`U21.34`）控制使能。

| 功能 | 位号 | 型号 / 参数 | 封装 |
| :---: | :---: | :---: | :---: |
| 同步降压控制器 | `U4` | `MP9931GR-Z` | QFN-23 (4×4 mm) |
| 上/下桥 MOSFET | `Q1`, `Q2` | `AON7264E` | DFN-8 (3×3 mm) |
| 功率电感 | `L1` | `AAPS0660M4R7F` (4.7 µH) | 6.6×6.4 mm |
| 电流采样电阻 | `R8` | `FRM121WFR008TM` (8 mΩ) | R1206 |
| 输出滤波电容 | `C116`~`C119` | 4× 47 µF / 25V (`HGC1206R5476M250NSPJ`) | C1206 |

#### 1.2 反馈网络与关键参数计算
- **反馈网络拓扑**：上分压电阻 `R2 = 120 kΩ`（接 `VPC` 至 `FB_PC`），下分压支路由可调电位器 `VR1`（`3224W-1-502E`，`0 ~ 5 kΩ`）与固定电阻 `R7 = 4.7 kΩ` 串联至 `GND`。
- **输出电压公式**（以 MP9931 典型参考电压 `V_FB = 0.8 V` 计）：

$$
V_{\text{PC}} = V_{\text{FB}} \times \left(1 + \frac{R_2}{R_7 + R_{\text{VR1}}}\right)
$$

- **理论可调范围**：
  - 当 `R_VR1 = 5 kΩ` 时，`V_PC,min ≈ 0.8 × (1 + 120 / 9.7) ≈ 10.70 V`
  - 当 `R_VR1 = 0 Ω` 时，`V_PC,max ≈ 0.8 × (1 + 120 / 4.7) ≈ 21.23 V`
  - 典型工作点可平滑整定至 **12 V / 19 V** 等常用电压。
:::warn
当前环路设计下为优化体积选择了小电感，在19V纹波偏大，可通过调整 `RAMP` 引脚的斜坡档位进行修正，由于下级还有稳压，对纹波要求不大，**暂时未调整**
:::

:::warn
焊接XT30公头建议套一个母头，否则如果焊歪了公头不水平插不进去
:::

#### 1.3 实测

| 空载输入功耗（24.00V / 0.051A，1.223W） | 满载输入功耗（24.00V / 4.121A，98.86W） | 电子负载输出（19.00V / 4.99A，94.94W） |
| :---: | :---: | :---: |
| ![可调输出空载功耗](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/%E7%A9%BA%E8%BD%BD%E5%8A%9F%E8%80%97.jpg) | ![可调输出满载功耗](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/%E6%BB%A1%E8%BD%BD%E5%8A%9F%E8%80%97.jpg) | ![电子负载19V5A测试](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/%E7%94%B5%E5%AD%90%E8%B4%9F%E8%BD%BD.jpg) |

> 24 V 直流输入、可调输出 19.00 V / 5 A 恒流带负载（实测输出 **94.94 W**）时，整板输入 **98.86 W**（整机空载 **1.223 W**），含板载系统供电在内的整机效率约 **96.0%**，扣除静态功耗后 Buck 级转换效率约 **97.2%**。

| 19V 空载纹波 | 19V 满载纹波 |
| :---: | :---: |
| ![19V空载纹波](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/19V%E7%A9%BA%E8%BD%BD.png) | ![19V满载纹波](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/19%E6%BB%A1%E8%BD%BD.png) |

| 电源局部热成像（最高 65.66°C） | 满载 40 min 整板热成像（最高 69.47°C） |
| :---: | :---: |
| ![电源局部热成像](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/%E7%94%B5%E6%BA%90.png) | ![满载40min整板热成像](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/%E6%BB%A1%E8%BD%BD40min_%E6%95%B4%E4%BD%93.png) |

---

### 2. 系统电源 —— MP9943GQ-Z 方案

#### 2.1 外围电路
`U23`（`MP9943GQ-Z`）负责将母线 `PWR` 降压至板载 `+5V` 总线，为 4 路 RS-485 收发器、2 路 CAN 收发器、音频功放、WS2812B 及后级三路 3.3V LDO 供电。

- **关键外围**：
  - 功率电感：`L15 = 10 µH`（`FTC404020S100MGCA`）
  - 输出滤波：`C130`, `C131`（2× 47 µF / 25V）
  - 反馈分压：`R102 = 180 kΩ`（上）、`R103 = 33 kΩ`（下），理论输出：

$$
V_{\text{+5\_FB}} = 0.8 \times \left(1 + \frac{180}{33}\right) \approx 5.16\text{ V}
$$

  - 输出保护：经自恢复保险丝 `F1`（`BSMD1206-200-16V`，2A）输出至 `+5V` 总线（略高的 5.16V 设定用于补偿保险丝与走线压降）。

#### 2.2 实测表现

![5V电源纹波](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/5V%E7%BA%B9%E6%B3%A2.png)

---

### 3. 终端稳压 —— MP20045DQ-33-LF-P 方案

板载使用 **3 颗独立的 3.3V LDO**（`MP20045DQ-33-LF-P`）从 `+5V` 分域降压，避免数字主控、百兆 PHY 与 EtherCAT 收发器之间通过电源轨相互串扰：

| 位号 | 输出网络 | 供电对象 | 隔离/滤波措施 |
| :---: | :---: | :---: | :---: |
| `U13` | `H5_3V3` | `STM32H563RGT6` (`U21`)、CAN 收发器逻辑侧 (`VIO`) | 各电源引脚就近 100 nF 陶瓷电容去耦 |
| `U10` | `CAT_3V3` | `LAN9252I/PT` (`U11`)、`M24C64` (`U12`) | 经磁珠 `L5`~`L8`（`BLM18PG121SN1D`）隔离出 `VDD33TXRX1/2`、数字 IO 及 1.2V 内核域 |
| `U5` | `ETH_3V3` | `LAN8720A` (`U2`)、网口 `U1` 中心抽头 | 经磁珠 `L2`, `L3`（`BLM18PG121SN1D`）对 PHY 模拟电源与变压器抽头滤波 |

![3.3V LDO纹波](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/LDO%E7%BA%B9%E6%B3%A2.png)

---

## 二、逻辑与通信接口
> 逻辑部分的核心为 STM32H563RGT6，目前已完成部署验证；考虑到供应链与成本稳定性，后续版本计划评估并切换至市场价格更稳定的 STM32H7 方案。

### 1. 主控最小系统与引脚规划（STM32H563RGT6）
- **时钟与复位**：外部 25 MHz 无源晶振 `X3`（`X322525MOB4SI`）配 2× 15 pF 负载电容；独立复位按键 `H5_RST` 与启动选择按键 `H5_BOOT`。
- **主要外设分配**（依据 [PCB.ioc](https://github.com/BaLuoBiYa/EthBridge_Hardware/blob/master/doc/PCB.ioc) 与 PCB 网表）：

| 外设模块 | 用途 | 对应连接器件 / 网络 |
| :---: | :---: | :---: |
| `OCTOSPI1` (SQI) | EtherCAT 从站高速数据通信 | `U11` (`LAN9252I/PT`)：`CLK/NCS/IO0~IO3`，另配 `CAT_IRQ`、`CAT_NRST` |
| `ETH` (RMII) | 标准 10/100M 以太网 | `U2` (`LAN8720A-CP-TR`)：`REF_CLK/TXEN/TXD0~1/RXDV/RXD0~1/MDC/MDIO`、`SW_NRST` |
| `UART5` / `UART4` / `USART6` / `USART1` | 4 路 RS-485 通信 | `U15` (`CN2`)、`U17` (`CN4`)、`U19` (`CN6`)、`U20` (`CN7`) |
| `FDCAN1` / `FDCAN2` | 2 路 CAN / CAN FD 通信 | `U16` (`CN3`)、`U18` (`CN5`) |
| `I2S2` + `EN_AMP` | 音频播放输出 | `U22` (`MAX98357AETE+T`) → `CN9` |
| `GPIO` (`EN_PC`) | 大功率 Buck 使能控制 | `U4.1` (`MP9931GR-Z` EN) |
| `TIM2` / `GPIO` | RGB 状态灯控制 | `LED2` (`WS2812B-2020-V6`) |
| `SWD` | 程序下载与在线调试 | `CN8` (`SWDIO` / `SWCLK`) |

### 2. 以太网与 EtherCAT 链路（LAN9252 双口菊花链）
- **EtherCAT 从站链路**：
  - 控制器：`U11`（`LAN9252I/PT`），独立 25 MHz 晶振 `X2`，外挂 I2C EEPROM `U12`（`M24C64-RMN6TP`）用于存储 ESI 配置信息。
  - 物理端口：`RJ4`（`HR911205C`，双口集成网络变压器 RJ45），支持标准 EtherCAT IN/OUT 菊花链拓扑。
  - 匹配与防护：TX/RX 差分线配 49.9 Ω 终端匹配电阻与 100 nF 退耦，双端口均配备 `TPD4E02B04DQAR`（`D8`, `D9`）高速 ESD 防护器件；机壳地通过 1 MΩ 电阻（`R53`）与 1 nF/2kV 高压电容（`C80`）耦合至 `GND`。
- **标准百兆以太网链路**：
  - PHY：`U2`（`LAN8720A-CP-TR`），独立 25 MHz 晶振 `X1`，RMII 接口直连 STM32H563。
  - 物理端口：`U1`（`HR911105A`）+ `TPD4E02B04DQAR`（`D2`）ESD 防护。

![网卡区域热成像](https://raw.githubusercontent.com/BaLuoBiYa/EthBridge_Hardware/master/doc/%E7%BD%91%E5%8D%A1.png)
:::warn
注意LAN9252和LAN8720均为电流型PHY，必须在中间抽头通过49.9Ω电阻施加3.3V直流偏置
:::

:::warning
LAN9252搭配空的EEPROM会导致上电不响应，详情参照[这里](https://wiki.qryy.fun/problem-sharing/Hardware#1lan9252)，必须要提前烧录/通过Ethercat主站烧录
:::

### 3. 工业总线接口（4x RS-485 & 2x CAN FD）
- **4 路 RS-485**：
  - 收发器采用 `MAX13488EESA+T`（支持自动方向控制，无需占用 MCU 的 DE/RE GPIO），+5V 供电。
  - 每路标配 120 Ω 差分终端电阻、470 Ω 总线上下拉偏置电阻，以及 `PSM712-LF-T7` 专用 RS-485 TVS 防护。
- **2 路 CAN / CAN FD**：
  - 收发器采用 `TJA1051T/3/1J`，支持独立 3.3V `VIO`（接 `H5_3V3`）直接与 MCU 电平匹配。
  - 每路标配 120 Ω 终端电阻与 `PESD1CAN,215` 专用 CAN ESD 防护。

| 通道 | 协议 | 收发器位号 | 对应 MCU 外设 | 接口位号 | 终端/防护器件 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| RS485-1 | RS-485 | `U15` | `UART5` | `CN2` | `R57` (120Ω) / `D10` (`PSM712`) |
| RS485-2 | RS-485 | `U17` | `UART4` | `CN4` | `R63` (120Ω) / `D11` (`PSM712`) |
| RS485-3 | RS-485 | `U19` | `USART6` | `CN6` | `R69` (120Ω) / `D12` (`PSM712`) |
| RS485-4 | RS-485 | `U20` | `USART1` | `CN7` | `R73` (120Ω) / `D13` (`PSM712`) |
| CAN-1 | CAN FD | `U16` | `FDCAN1` | `CN3` | `R59` (120Ω) / `D15` (`PESD1CAN`) |
| CAN-2 | CAN FD | `U18` | `FDCAN2` | `CN5` | `R65` (120Ω) / `D16` (`PESD1CAN`) |

### 4. 防护、调试与状态指示
- **接口 ESD/TVS 覆盖**：电源入口（`SMAJ30CA`）、3 个网口（3× `TPD4E02B04DQAR`）、SWD 调试口（`TPD4E02B04DQAR` `D14`）、4 路 RS-485（4× `PSM712`）、2 路 CAN（2× `PESD1CAN`）全覆盖。
- **调试与按键**：`CN8`（Molex 53261-0471，4P 1.25mm）引出 `SWDIO / SWCLK / GND / +5V`；板载 `H5_RST`、`H5_BOOT` 轻触开关。
- **状态与语音提示**：`LED2`（WS2812B-2020）可编程状态灯、`LED1` 红色指示灯，以及 `U22`（MAX98357A）+ 背面 `CN9` 扬声器输出。

---

## 三、接口定义

| 位号 | 封装 / 型号 | 位置（板边） | 功能定义 | 引脚定义 (Pin 1 → N) |
| :---: | :---: | :---: | :---: | :---: |
| `CN1` | `XT30PW-M30.G.Y` | 左上 | 电源输入 | `1: GND`, `2: VIN (经U3接PWR)` |
| `U6` | `XT30PW-F20.G.Y` | 左侧中 | 可调电源输出 | `1: VPC`, `2: GND` |
| `U1` | `HR911105A` | 右上 | 标准百兆网口 | 标准 RJ45 (MDI) |
| `RJ4` | `HR911205C` | 顶/侧边 | EtherCAT 双口 | 双口标准 RJ45 (Port A / Port B) |
| `CN2` | `GH1.25-2P` | 左下 | RS485-1 (`UART5`) | `1: A`, `2: B`|
| `CN4` | `GH1.25-2P` | 左侧下 | RS485-2 (`UART4`) | `1: A`, `2: B` |
| `CN5` | `GH1.25-2P` | 左侧中下 | CAN-2 (`FDCAN2`) | `1: CANH`, `2: CANL` |
| `CN3` | `GH1.25-2P` | 底边右 | CAN-1 (`FDCAN1`) | `1: CANH`, `2: CANL` |
| `CN6` | `GH1.25-2P` | 右侧下 | RS485-3 (`USART6`) | `1: A`, `2: B` |
| `CN7` | `GH1.25-2P` | 右下 | RS485-4 (`USART1`) | `1: A`, `2: B` |
| `CN8` | `53261-0471` (4P) | 右侧中 | SWD 调试口 | `1: SWDIO`, `2: SWCLK`, `3: GND`, `4: +5V` |
| `CN9` | `GH1.25-2P` (背面) | 右侧背面 | 扬声器输出 | `1: OUT+`, `2: OUT-` |
