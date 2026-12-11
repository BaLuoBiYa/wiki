---
tags: []
leafwiki_id: Rr1pfbzdg
leafwiki_title: 配置模板
leafwiki_created_at: "2026-12-10T11:42:01.088869137Z"
leafwiki_updated_at: "2026-12-10T11:52:30.42592903Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
# 配置模板

```jsonc
{
  "schema_version": "1.0",                 // 配置文件结构版本号
  "interface": "eth0",                     // 上位机用于收发二层原始以太网帧的网卡名称
  "discover_timeout_ms": 500,              // 节点发现超时时间
  "ctrl_timeout_ms": 200,                  // 单次控制请求等待应答的超时时间（毫秒）
  "ctrl_retries": 3,                       // 控制请求超时后的最大重试次数
  "nodes": [                               // 网关节点列表（可配置多个从站节点）
    {
      "alias": "主控网关",                  // 节点可读别名
      "node_mac": "02:xx:xx:xx:xx:xx",     // 目标网关节点的 MAC 地址
      "target_state": "run",               // 下发配置后的目标运行态："init" / "ready" / "run" / "safe_stop"
      "heartbeat_interval_ms": 200,        // 上位机发送心跳保活周期（ms；建议 < watchdog.timeout_ms / 3，0 表示不发）
      "watchdog": {                        // 宿主看门狗策略配置
        "timeout_ms": 1000,                // 看门狗超时时间（毫秒），超时未收到上位机心跳则触发保护
        "on_timeout": "safe_stop",         // 超时动作："safe_stop"（切入安全停止态）或 "reboot"（整板复位）
        "on_link_down": "immediate"        // 物理网口断链动作："immediate"（立即触发保护）或 "wait_timeout"（仅等待超时）
      },
      "channels": [                        // 该节点下的外设通道配置列表
        {
          "channel": "usart1:rs485",       // 通道逻辑名（格式 <外设>:<类型>，用于匹配节点发现返回的通道路由表）
          "device_path": "/dev/ethbridge/rs485_demo", // 上位机创建的软链接路径（指向内核管理的 /dev/ttyEB*，须为绝对路径且不能与 /dev/ttyEB* 冲突）
          "alias": "示例RS485节点",        // 通道可读别名
          "state": "enabled",              // 通道目标状态："disabled" / "enabled" / "loopback"
          "setting": {                     // RS-485 通道参数
            "baud_rate": 9600,             // 串口波特率（bps）
            "data_bits": 8,                // 数据位宽：7 或 8
            "parity": "even",              // 校验位："none" / "even" / "odd"
            "stop_bits": 1,                // 停止位数：1 或 2
            "idle_timeout_us": 20000,      // 接收断帧空闲超时（微秒，0..=1000000；0 表示仅按硬件 IDLE 断帧）
            "turnaround_us": 200,          // RS-485 半双工收发切换保护间隔（微秒，0..=100000）
            "max_frame_len": 1024,         // 单次透传分帧上限字节数（1..=1494）
            "safe_stop_seq": [             // 节点进入 SAFE_STOP 时按序发送的原始字节帧序列（最多 4 帧，每帧 1..=32 字节 hex，发完后关闭下行发送）
              "01060000000089ca",          // 第 1 帧安全停止指令（示例：Modbus RTU 写单寄存器停机报文）
              "02060000000089f9"           // 第 2 帧安全停止指令（每帧发送后若 turnaround_us > 0 会等待该间隔）
            ]
          }
        },
        {
          "channel": "fdcan1:can",         // CAN/FDCAN 通道逻辑名（如 fdcan1:can / fdcan2:can）
          "can_ifname": "vcan0",           // 期望绑定的 SocketCAN 接口名
          "alias": "示例CAN通道",          // 通道可读别名
          "state": "enabled",              // 通道目标状态："disabled" / "enabled" / "loopback"
          "setting": {                     // CAN/FDCAN 通道参数
            "bitrate": 1000000,            // 仲裁段波特率（bps，10000..=1000000）
            "fd": true,                    // 是否启用 CAN FD 模式
            "brs": true,                   // 是否启用数据段速率切换 BRS（仅 fd=true 时生效）
            "data_bitrate": 5000000,       // CAN FD 数据段波特率（bps，500000..=8000000，仅 fd=true && brs=true 时生效）
            "tdc": true,                   // 是否启用发送延迟补偿 TDC（高速 FD 数据段建议开启）
            "listen_only": false,          // 是否为只听模式（true 时仅监听总线、不发送 ACK）
            "auto_retransmit": true,       // 发送失败时是否自动重传
            "filters": [                   // 硬件接收滤波表（空数组接收全部帧；最多 16 条，受硬件槽位限制）
              {
                "ext": false,              // 是否匹配 29-bit 扩展帧（false 为 11-bit 标准帧）
                "id": 256,                 // 滤波基准 ID（十进制 256，即 0x100）
                "mask": 2032               // 滤波掩码（十进制 2032，即 0x7F0；掩码对应位为 1 的 bit 必须精确匹配）
              }
            ],
            "safe_stop_seq": [             // 节点进入 SAFE_STOP 时按序发送的 CAN 安全停止帧（最多 4 帧，listen_only=false 时生效）
              {
                "id": 256,                 // 帧 ID（0x100；标准帧 0..=0x7FF，扩展帧 0..=0x1FFF_FFFF）
                "ext": false,              // 是否 29-bit 扩展帧（可选，默认 false）
                "fd": false,               // 是否 CAN FD 帧（可选，默认 false；为 true 时要求通道 fd=true）
                "brs": false,              // 是否数据段加速（可选，默认 false；仅 fd=true 时允许为 true）
                "data": "0000000000000000" // 帧载荷十六进制字符串（经典 CAN 0..=8 字节，此处为 8 字节全 0）
              },
              {
                "id": 512,                 // 帧 ID（0x200）
                "ext": false,              // 标准帧
                "fd": true,                // CAN FD 帧
                "brs": true,               // 启用数据段加速
                "data": "000000000000000000000000" // 12 字节全 0（CAN FD 须满足合法 DLC 长度：0..=8, 12, 16, 20, 24, 32, 48, 64）
              }
            ]
          }
        }
      ]
    }
  ]
}

```
