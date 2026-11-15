---
tags: []
leafwiki_id: IkaAHhCDg
leafwiki_title: 通讯协议
leafwiki_created_at: "2026-10-20T01:54:12.647448303Z"
leafwiki_updated_at: "2026-10-25T05:21:52.393901252Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
::: green
本协议模仿了宇树系列电机的通讯协议，可以直接和宇树电机串联
:::

# 一、串口配置
本传感器采用串口通信，通信标准为 RS-485，波特率为 4.0 Mbit/s。串口的数据位为 8 bit，无奇偶校验位，停止位为 1 bit。

---

# 二、通讯时序
采用一发一收的架构，由主机主动发起通讯请求，随后传感器应答，传感器内置超时功能，主机如果在发送请求帧后2ms内没有收到回复，则该次通讯取消。

---

# 三、数据包格式

## 1.主机-->传感器
### 传感器配置帧
| 字节范围 | bit | 字段 | 类型 | 长度 | 说明 | 写入原始值 |
| :----: | :----: | :----: | :----: | :----: | :----: | :----:|
| 0&#8209;1 | - | header.magic | uint8_t[2] | 2&nbsp;Byte | 控制帧包头 | 固定为 0xFE&nbsp;0xEE |
| 2 | 0&#8209;3 | header.id | bit field | 4&nbsp;bit | ID | 0~14；15 表示广播，无返回 |
| 2 | 4&#8209;7 | header.mode | bit field | 4&nbsp;bit | 工作模式 | 3；传感器配置 |
| 3 | 0 | payload.resolution | bit field | 1&nbsp;bit | 分辨率 | 0，4x4；1，8x8 |
| 3 | 1 | payload.target_order | bit field | 1&nbsp;bit | 过滤器顺序 | 0，最强回波；1，最近回波 |
| 3 | 2&#8209;7 | payload.framerate | uint8_t | 6&nbsp;bit | 帧率 | 4x4，最大为60hz；8x8，最大为15hz |
| 4&#8209;5 | - | payload.sharpener | uint16_t | 2&nbsp;Byte | 锐化器系数 | 0~99 |
| 6&#8209;7 | - | crc16 | uint16_t | 2&nbsp;Byte | CRC16_CCITT&nbsp;校验值 | 覆盖前 6 Byte |

### 传感器请求帧
| 字节范围 | bit | 字段 | 类型 | 长度 | 说明 | 写入原始值 |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| 0&#8209;1 | - | header.magic | uint8_t[2] | 2&nbsp;Byte | 控制帧包头 | 固定为 0xFE&nbsp;0xEE |
| 2 | 0&#8209;3 | header.id | bit field | 4&nbsp;bit | ID | 0~14；15 表示广播，无返回 |
| 2 | 4&#8209;7 | header.mode | bit field | 4&nbsp;bit | 工作模式 | 4：要求返回精简帧；5：要求返回完整帧 |
| 3&#8209;4 | - | crc16 | uint16_t | 2&nbsp;Byte | CRC16_CCITT&nbsp;校验值 | 覆盖前 3 Byte |

---

## 2.传感器-->主机
### 4x4精简返回帧
| 字节范围 | bit | 字段 | 类型 | 长度 | 说明 | 写入原始值 |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| 0&#8209;1 | - | header.magic | uint8_t[2] | 2&nbsp;Byte | 控制帧包头 | 固定为 0xFD&nbsp;0xEE |
| 2 | 0&#8209;3 | header.id | bit field | 4&nbsp;bit | ID | 0~14；15 表示广播，无返回 |
| 2 | 4&#8209;7 | header.mode | bit field | 4&nbsp;bit | 工作模式 | 3；4x4精简返回帧 |
| 3&#8209;34 | - | payload.distance | uint16_t[16] | 32&nbsp;Byte | 深度图 | 单位mm |
| 35&#8209;36 | - | crc16 | uint16_t | 2&nbsp;Byte | CRC16_CCITT&nbsp;校验值 | 覆盖前 35 Byte |

### 4x4完整返回帧
| 字节范围 | bit | 字段 | 类型 | 长度 | 说明 | 写入原始值 |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| 0&#8209;1 | - | header.magic | uint8_t[2] | 2&nbsp;Byte | 控制帧包头 | 固定为 0xFD&nbsp;0xEE |
| 2 | 0&#8209;3 | header.id | bit field | 4&nbsp;bit | ID | 0~14；15 表示广播，无返回 |
| 2 | 4&#8209;7 | header.mode | bit field | 4&nbsp;bit | 工作模式 | 4；4x4完整返回帧 |
| 3 | - | payload.temp | int8_t | 1&nbsp;Byte | 芯片内部温度 | 单位℃ |
| 4&#8209;179 | - | payload.zones[16] | zone_data_t[16] | 176&nbsp;Byte | 16区的完整数据 | 结构见[下表](#zonedatat) |
| 180&#8209;181 | - | crc16 | uint16_t | 2&nbsp;Byte | CRC16_CCITT&nbsp;校验值 | 覆盖前 180 Byte |

### 8x8精简返回帧
| 字节范围 | bit | 字段 | 类型 | 长度 | 说明 | 写入原始值 |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| 0&#8209;1 | - | header.magic | uint8_t[2] | 2&nbsp;Byte | 控制帧包头 | 固定为 0xFD&nbsp;0xEE |
| 2 | 0&#8209;3 | header.id | bit field | 4&nbsp;bit | ID | 0~14；15 表示广播，无返回 |
| 2 | 4&#8209;7 | header.mode | bit field | 4&nbsp;bit | 工作模式 | 5；8x8精简返回帧 |
| 3&#8209;130 | - | payload.distance | uint16_t[64] | 128&nbsp;Byte | 深度图 | 单位mm |
| 131&#8209;132 | - | crc16 | uint16_t | 2&nbsp;Byte | CRC16_CCITT&nbsp;校验值 | 覆盖前 131 Byte |

### 8x8完整返回帧
| 字节范围 | bit | 字段 | 类型 | 长度 | 说明 | 写入原始值 |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| 0&#8209;1 | - | header.magic | uint8_t[2] | 2&nbsp;Byte | 控制帧包头 | 固定为 0xFD&nbsp;0xEE |
| 2 | 0&#8209;3 | header.id | bit field | 4&nbsp;bit | ID | 0~14；15 表示广播，无返回 |
| 2 | 4&#8209;7 | header.mode | bit field | 4&nbsp;bit | 工作模式 | 6；8x8完整返回帧 |
| 3 | - | payload.temp | int8_t | 1&nbsp;Byte | 芯片内部温度 | 单位℃ |
| 4&#8209;707 | - | payload.zones[64] | zone_data_t[64] | 704&nbsp;Byte | 64区的完整数据 | 结构见[下表](#zonedatat) |
| 708&#8209;709 | - | crc16 | uint16_t | 2&nbsp;Byte | CRC16_CCITT&nbsp;校验值 | 覆盖前 708 Byte |

### zone_data_t 
| zone 内偏移 | 字段 | 类型 | 长度 | 说明 |
| :----: | :----: | :----: | :----: | :----: |
| 0 | nb_target_detected | uint8_t | 1&nbsp;Byte | 该 zone 检测到的有效目标数 |
| 1&#8209;4 | signal_per_spad | uint32_t | 4&nbsp;Byte | 回波信号强度，单位 kcps/spad |
| 5&#8209;6 | range_sigma_mm | uint16_t | 2&nbsp;Byte | 测距标准差，单位 mm |
| 7&#8209;8 | distance_mm | int16_t | 2&nbsp;Byte | 测量距离，单位 mm |
| 9 | reflectance | uint8_t | 1&nbsp;Byte | 估计反射率，单位 % |
| 10 | target_status | uint8_t | 1&nbsp;Byte | 测量有效性状态 |