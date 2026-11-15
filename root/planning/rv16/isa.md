---
tags: []
leafwiki_id: y1Cv65CDg
leafwiki_title: ISA
leafwiki_created_at: "2026-10-19T13:54:02.423460851Z"
leafwiki_updated_at: "2026-10-19T13:57:53.379727712Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
## 一、全局约定

| 项目 | 约定 |
|---|---|
| 指令长度 | 16 位定长 |
| 通用寄存器 | 16 个（`x0`–`x15`），字段宽度 4 位 |
| 零寄存器 | `x0` 硬连线为 0，写入被忽略，读取恒为 0 |
| 立即数 | 除特别说明外均为**有符号数**，符号扩展后参与运算 |
| 内存 | 按字节寻址，字长 16 位（2 字节） |
| PC | 16 位，每条指令执行后 `PC = PC + 2` |
| 对齐 | 跳转目标最低位恒为 0（半字对齐） |

---

## 二、完整指令表

### R 型指令（11 条）

| 操作码 | rd | rs1 | rs2 | 助记符 | 效果 |
|:---:|:---:|:---:|:---:|:---:|:---|
| 0000 | rd | rs1 | rs2 | **ADD** | `rd = rs1 + rs2` |
| 0001 | rd | rs1 | rs2 | **SUB** | `rd = rs1 - rs2` |
| 0010 | rd | rs1 | rs2 | **AND** | `rd = rs1 & rs2` |
| 0011 | rd | rs1 | rs2 | **OR** | `rd = rs1 \| rs2` |
| 0100 | rd | rs1 | rs2 | **XOR** | `rd = rs1 ^ rs2` |
| 0101 | rd | rs1 | rs2 | **SLL** | `rd = rs1 << rs2[3:0]` |
| 0110 | rd | rs1 | rs2 | **SRL** | `rd = rs1 >> rs2[3:0]` |
| 1000 | rd | rs1 | rs2 | **SLT** | `rd = (signed(rs1) < signed(rs2)) ? 1 : 0` |
| 1010 | rd | rs1 | rs2 | **LD** | `rd = Mem16[rs1 + rs2]` |
| 1011 | rd | rs1 | rs2 | **SD** | `Mem16[rs1 + rs2] = rd` |

### I 型指令（2 条）

| 操作码 | rd | imm | 助记符 | 效果 |
|:---:|:---:|:---:|:---:|:---|
| 1100 | rd | imm(8b) | **LDI** | `rd = sext(imm8)`，加载 8 位有符号立即数 |
| 1101 | rd | imm(8b) | **JAL** | `rd = PC + 2; PC = PC + (sext(imm8) << 1)` |

> `JAL` 偏移范围：**-256 ~ +254 字节**。

### B 型指令（2 条）

| 操作码 | rs1 | rs2 | imm | 助记符 | 效果 |
|:---:|:---:|:---:|:---:|:---:|:---|
| 0111 | rs1 | rs2 | imm(4b) | **BNE** | `if (rs1 != rs2) PC = PC + (sext(imm4) << 1)` |
| 1110 | rs1 | rs2 | imm(4b) | **BEQ** | `if (rs1 == rs2) PC = PC + (sext(imm4) << 1)` |

> 偏移范围：**-16 ~ +14 字节**。短距离条件分支，超出范围时可用 `JAL` 跳到远处。

### F 型指令（2 条）

| 操作码 | rd | rs1 | imm | 助记符 | 效果 |
|:---:|:---:|:---:|:---:|:---:|:---|
| 1001 | rd | rs1 | imm(4b) | **ADDI** | `rd = rs1 + sext(imm4)` |
| 1111 | rd | rs1 | imm(4b) | **JALR** | `rd = PC + 2; PC = (rs1 + sext(imm4)) & ~1` |

> `ADDI` 立即数范围：**-8 ~ +7**。
> `JALR` 立即数范围：**-8 ~ +7**，用于函数返回（`imm = 0`）和间接跳转。

---

## 四、伪指令

| 伪指令 | 实际编码 | 说明 |
|:---:|:---|:---|
| `NOP` | `ADD x0, x0, x0` | 空操作 |
| `MV rd, rs` | `ADD rd, rs, x0` | 寄存器复制 |
| `LI rd, imm8` | `LDI rd, imm8` | 加载 8 位立即数 |
| `J offset` | `JAL x0, offset` | 无条件直接跳转 |
| `CALL offset` | `JAL x1, offset` | 函数调用，返回地址存 `x1` |
| `RET` | `JALR x0, x1, 0` | 函数返回 |
| `JR rs` | `JALR x0, rs, 0` | 跳转到寄存器指向的地址 |
| `INC rd` | `ADDI rd, rd, 1` | 寄存器加 1 |
| `DEC rd` | `ADDI rd, rd, -1` | 寄存器减 1 |
| `BEQZ rs, offset` | `BEQ rs, x0, offset` | 若 `rs == 0` 则分支 |
| `BNEZ rs, offset` | `BNE rs, x0, offset` | 若 `rs != 0` 则分支 |
| `CLR rd` | `XOR rd, rd, rd` | 清零 |
| `NOT rd, rs` | `XOR rd, rs, x15`（需 `x15 = 0xFFFF`） | 按位取反 |
