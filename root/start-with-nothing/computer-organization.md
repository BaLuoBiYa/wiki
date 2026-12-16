---
tags: []
leafwiki_id: LVD2Gskdg
leafwiki_title: 从零开始的计算机组成原理
leafwiki_created_at: "2026-12-12T05:38:59.925611273Z"
leafwiki_updated_at: "2026-12-16T02:23:25.876383917Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
# 从零开始的计算机组成原理

---

## 零、前置知识要求
 - **无**

---

## 一、基本组成构件

### 0、MOSFET
请允许我向你们介绍介绍电气时代的goat，21世界的唯一真神，掌握着全世界所有基础设施的运转的底层逻辑，从你的手机到天上的卫星，它无所不在，无所不有！让我们隆重的介绍**金属-氧化物-半导体场效应晶体管**(Metal‑Oxide‑Semiconductor Field‑Effect Transistor)，鼎鼎有名的**MOSFET**大人！ \
虽然说了这么多，但是MOSFET(以下简称MOS)的本质非常简单，虽然其真正的工作原理比较复杂，涉及很多的物理知识，但我们这里不多做赘述，具体可以查看我的[从零开始的模拟电子技术]()部分（挖坑中~~~）。在本篇文章中，你只需要将其理解为你可以将其理解为一个三端开关：

 - G（栅极）：在这里施加电压，控制G-S是否导通
 - D（源极）：电流从这里流入
 - S（栅极）：电流从这里流出

按照不同的制造工艺，MOS可以分为以下四种不同的类型。

![4typeof-mos.svg](https://wiki.qryy.fun/assets/LVD2Gskdg/4typeof-mos.svg)

它们各自的特性如下：
| 类型 | 默认状态 | 怎么控制 | 地位 |
| :---: | :---: | :---: | :---: |
| **N 型增强型 (NMOS)** | 断开（常关） | 给 **高电平 (1)** 导通 | **核心主力** |
| **P 型增强型 (PMOS)** | 断开（常关） | 给 **低电平 (0)** 导通 | **核心主力** |
| **N 型耗尽型** | 导通（常开） | 给负电压才断开 | 现代数字芯片基本不用 |
| **P 型耗尽型** | 导通（常开） | 给正电压才断开 | 现代数字芯片基本不用 |

从表格中可以看出，耗尽型 MOS 管默认处于导通状态，想要关断它往往需要提供反向电压（例如比 0V 更低的负电压）。这会大幅增加供电设计的复杂度，因此在现代数字电路中，我们几乎不会使用耗尽型器件。 \
而如果只单独使用增强型 NMOS 或 PMOS，当输入无效电平（给 NMOS 0 或给 PMOS 1）时，管子断开，输出端就会处于“悬空”状态。为了确定此时的输出电平，必须外接一个上拉或下拉电阻——但只要管子导通，电流就会持续流过电阻，带来额外的静态功耗和发热，同时也会拖慢切换速度。 \
为了解决这个难题，我们将一颗 NMOS 和一颗 PMOS 互补搭配，构成了经典的[推挽电路](#非门not)——也就是接下来要讲的**非门**，从而实现高速、低功耗的电平切换。

---

### 1、逻辑门
通过MOS管，我们就可以通过控制栅极的方式改变源极和漏极之间的电压关系，做到由一个信号控制另一个信号，进而实现一些逻辑运算。本节我们将由浅到深的介绍各种常见的逻辑电路。

#### 非门（NOT）
非门的逻辑非常简单，你可以将其理解为一个，输入什么，输出就是输入的相反。 \
在**逻辑表达式**中表示为 $$ \overline{A} $$ \
如果我们枚举出来其每一个输入对应的输出，并总结为表格，就构成了数字电路中极为重要的**真值表**，非门的真值表很简单，如下：

| $$A$$ | $$\overline{A}$$ |
| :-: | :-: |
| 0 | 1 |
| 1 | 0 |

其标准的电路符号和工作原理如下图：

![not.svg](https://wiki.qryy.fun/assets/LVD2Gskdg/not.svg)

> 非门的这个构造也常常被称为 **推挽（Push Pull）** 结构，除了可以在逻辑层面进行非的运算，还可以在功率层面很好的放大一个信号的驱动能力，后续在[IO]()部分会进一步说明。

#### 与非门（NAND）
与非门是整个数字电路中最为重要的一环，通过一系列的[推导](#4万能套路如何把真值表变成电路)我们可以证明，一切的布尔逻辑都可以通过与非逻辑进行实现。有了与非门，我们就掌握了空岛生存的第一桶岩浆，可以生万物了。 \
在逻辑表达式中表示为：$$ \overline{A \cdot B} $$ \
与非门只有在输入全1的情况下才输出低电平，其他均为高电平，其真值表如下：

| $$A$$ | $$B$$ | $$\overline{A \cdot B}$$ |
| :-: | :-: | :-: |
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

其标准的电路符号和工作原理如下图：
![nand.svg](https://wiki.qryy.fun/assets/LVD2Gskdg/nand.svg)

:::info
接下来我将迅速的用与非门构造出全部的常见逻辑门，有兴趣的同学可以自己思考一下为什么是这样构建的。 \
如果自己没有想清楚，在[下一小节](#二基础定律)我马上会介绍其中的原理。
:::

---

#### 与门（AND）
逻辑表达式：$$ A \cdot B $$ \
真值表：

| $$A$$ | $$B$$ | $$A \cdot B$$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

其标准的电路符号和工作原理如下图：
![and.svg](https://wiki.qryy.fun/assets/LVD2Gskdg/and.svg)

---

#### 或门（OR）
逻辑表达式：$$ A + B $$ \
真值表：

| $$A$$ | $$B$$ | $$A + B$$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

其标准的电路符号和工作原理如下图：
![or.svg](https://wiki.qryy.fun/assets/LVD2Gskdg/or.svg)

---

#### 或非门（NOR）

逻辑表达式：$$ \overline{A + B} $$ \
真值表：

| $$A$$ | $$B$$ | $$\overline{A + B}$$ |
| :-: | :-: | :-: |
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

其标准的电路符号和工作原理如下图：
![nor.svg](https://wiki.qryy.fun/assets/LVD2Gskdg/nor.svg)

---

#### 异或门（XOR）

逻辑表达式：$$ A \oplus B $$ \
真值表：

| $$A$$ | $$B$$ | $$A \oplus B$$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

其标准的电路符号和工作原理如下图：
![xor.svg](https://wiki.qryy.fun/assets/LVD2Gskdg/xor.svg)

---

#### 同或门（XNOR）

逻辑表达式：$$ A \odot B $$ \
真值表：

| $$A$$ | $$B$$ | $$A \odot B$$ |
| :-: | :-: | :-: |
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

其标准的电路符号和工作原理如下图：
![xnor.svg](https://wiki.qryy.fun/assets/LVD2Gskdg/xnor.svg)

---

## 二、基础定律

接下来，我们将引入**布尔代数**来解决之前遗留的问题

### 1、基本定律
在上方的展示中，你想必已经看到了一些熟悉的符号，比如 $$\cdot$$ 和 $$+$$ 。它们在数字逻辑中的绝大多数用法，都和小学数学里的乘法、加法非常相似 \
唯独要记住一点：**在数字电路中，最大就是 1，永远不会算出 2。**

---

##### 0-1 律
和普通数学一样，任何数乘以0都是0，乘以1或加上0都保持不变 \
唯一的小区别是**任何数加上1都是1**：

$$
\begin{aligned}
A \cdot 0 = 0 \qquad & A \cdot 1 = A \\
A + 0 = A \qquad & A + 1 = 1
\end{aligned}
$$

##### 交换律
输入的先后顺序不影响结果：
$$
A \cdot B = B \cdot A \qquad A + B = B + A
$$

##### 结合律
三个或更多信号连续做**同一种运算**时，先算哪两个都一样：
$$
(A \cdot B) \cdot C = A \cdot (B \cdot C) \qquad (A + B) + C = A + (B + C)
$$

##### 分配律
和代数里去括号一样，“与”可以对“或”进行分配：
$$
A \cdot (B + C) = A \cdot B + A \cdot C
$$

##### 还原律（双重否定）
对一个信号连续取反两次，就会变回它自己：
$$
\overline{\overline{A}} = A
$$

---

### 2、特有定律
下面的定律在普通数学里并不成立，但在只有 0 和 1 的数字世界里却是化简电路的利器。

##### 重叠律
自己和自己做运算，结果还是自己，不会变成平方或两倍：
$$
A \cdot A = A \qquad A + A = A
$$

##### 互补律
自己和自己的反面，不可能同时为 1，但也必然有一个是 1：
$$
A \cdot \overline{A} = 0 \qquad A + \overline{A} = 1
$$

##### 吸收律
化简电路时最省晶体管的一条，可以直接把多余的变量“吃掉”：
$$
A + A \cdot B = A \qquad A \cdot (A + B) = A
$$

:::info
简单证明如下
$$
\begin{aligned}
A + A \cdot B &= A \cdot 1 + A \cdot B \\
              &= A \cdot (1 + B) \\
              &= A \cdot 1 \\
              &= A
\end{aligned}
\qquad\qquad
\begin{aligned}
A \cdot (A + B) &= A \cdot A + A \cdot B \\
                &= A + A \cdot B \\
                &= A
\end{aligned}
$$
:::

##### 第二分配律
普通数学里只有乘法能对加法分配 \
但在数字电路里，**“或”也可以对“与”进行分配**：
$$
A + (B \cdot C) = (A + B) \cdot (A + C)
$$
:::info
这个部分正着看不太直观，但是如果我们反过来看
$$
\begin{aligned}
(A + B) \cdot (A + C) &= A \cdot (A + C) + B \cdot (A + C) \\
                      &= A \cdot A + A \cdot C + B \cdot A + B \cdot C \\
                      &= A + A \cdot (C + B) + (B \cdot C) \\
                      &= A \cdot (1 + C + B) + (B \cdot C) \\
                      &= A + (B \cdot C)
\end{aligned}
$$
:::

---

### 3、德摩根定律
数字电路中**最核心**的转换规则，让“与”和“或”之间可以进行转换 \
其基本规则是 **“断线变号”** ——把顶部的长横线从中间断开，同时翻转里面的运算符：
$$
\overline{A \cdot B} = \overline{A} + \overline{B} \qquad \overline{A + B} = \overline{A} \cdot \overline{B}
$$

:::info
这个定律用代数推导较为复杂，但是如果用真值表枚举情况，证明就变得很简单：

| $$A$$ | $$B$$ | $$\overline{A \cdot B}$$ | $$\overline{A} + \overline{B}$$ | $$\overline{A + B}$$ | $$\overline{A} \cdot \overline{B}$$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | **1** | **1** | **1** | **1** |
| 0 | 1 | **1** | **1** | **0** | **0** |
| 1 | 0 | **1** | **1** | **0** | **0** |
| 1 | 1 | **0** | **0** | **0** | **0** |

<details>
<summary>纯代数推导过程</summary>

在布尔代数中，一个表达式 $$X$$ 的反面（补元）是唯一的：只要找到某个表达式 $$Y$$ 同时满足 $$X + Y = 1$$ 且 $$X \cdot Y = 0$$，那么 $$Y$$ 就必然等于 $$\overline{X}$$。

以第一条 $$\overline{A \cdot B} = \overline{A} + \overline{B}$$ 为例，把 $$A \cdot B$$ 当作 $$X$$，验证 $$\overline{A} + \overline{B}$$：

$$
\begin{aligned}
(A \cdot B) + (\overline{A} + \overline{B}) &= (A + \overline{A} + \overline{B}) \cdot (B + \overline{A} + \overline{B}) \\
                                              &= (1 + \overline{B}) \cdot (1 + \overline{A}) \\
                                              &= 1 \cdot 1 \\
                                              &= 1
\end{aligned}
$$

$$
\begin{aligned}
(A \cdot B) \cdot (\overline{A} + \overline{B}) &= (A \cdot \overline{A} \cdot B) + (A \cdot B \cdot \overline{B}) \\
                                                &= (0 \cdot B) + (A \cdot 0) \\
                                                &= 0 + 0 \\
                                                &= 0
\end{aligned}
$$

两式同时成立，因此 $$\overline{A \cdot B} = \overline{A} + \overline{B}$$。（第二条 $$\overline{A + B} = \overline{A} \cdot \overline{B}$$ 的推导过程完全对称，将公式中的 $$\cdot$$ 与 $$+$$ 互换即可）

</details>
:::
---

### 4、万能套路：如何把真值表变成电路？

学完基本逻辑门和布尔代数，你可能会好奇，如果有一张复杂的真值表，怎么才能把它变成真实的逻辑电路？

其实根本不需要靠灵感硬凑，数字电路里有一个极其机械的 **“三步万能套路”**，只要按部就班照做，**任何真值表都能直接翻译成逻辑表达式**：

1. **只看输出为 1 的行**：把真值表里所有输出为1的行圈出来，输出为0的行直接忽略。
2. **用“与”锁死每一行**：针对圈出来的每一行，输入是1就写原变量（如 $$A$$），输入是0就写取反（如 $$\overline{B}$$），然后用 $$\cdot$$（与）把它们连起来——这样就造出了一个“只有这一行输入才会亮起1”的专属条件。
3. **用“或”拼成总电路**：把上面写出的所有条件，用 $$+$$（或）全部连在一起——只要满足其中任意一行，最终输出就是1，否则就是0。

#### 实战演示：反推异或门（XOR）

拿前面学过的**异或门**来试一下手。回顾它的真值表，输出为1的只有中间两行：

| $$A$$ | $$B$$ | $$A \oplus B$$ | 对应条件 |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 忽略 |
| **0** | **1** | **1** | $$\overline{A} \cdot B$$ |
| **1** | **0** | **1** | $$A \cdot \overline{B}$$ |
| 1 | 1 | 0 | 忽略 |

把这两行的条件用 $$+$$ 连起来，就得到了异或门的底层表达式：
$$
A \oplus B = \overline{A} \cdot B + A \cdot \overline{B}
$$
再用上面的定律进行变换
$$
\begin{aligned}
A \oplus B &= A \cdot \overline{B} + \overline{A} \cdot B \\
           &= (A \cdot \overline{A} + A \cdot \overline{B}) + (\overline{A} \cdot B + B \cdot \overline{B}) \\
           &= A \cdot (\overline{A} + \overline{B}) + B \cdot (\overline{A} + \overline{B}) \\
           &= A \cdot \overline{A \cdot B} + B \cdot \overline{A \cdot B} \\
           &= \overline{\overline{A \cdot \overline{A \cdot B} + B \cdot \overline{A \cdot B}}} \\
           &= \overline{\overline{A \cdot \overline{A \cdot B}} \cdot \overline{B \cdot \overline{A \cdot B}}}
\end{aligned}
$$
我们就推出了上面用与非门构建异或门的表达式

:::info
**为什么说“与非门（NAND）能生万物”？**

刚才这个三步套路证明了一件事：**只要手里有“与、或、非”这三种门，世界上任何真值表都能被机械地拼出来**（在教材里，这个套路被称为“最小项之和”）。 \
而我们在上一节已经用“与非门”独自搭出了与、或、非——两相结合，**只靠与非门一种积木，就能造出计算机里的一切逻辑电路**。
:::

---

至此，底层晶体管和布尔代数的规则就全部交代完毕了。我们可以正式把逻辑门当成现成的积木，进入下一章：用它们亲手拼出计算机最核心的两个能力——**做算术**和**记东西**。
