---
tags: []
leafwiki_id: 9E0PlsROg
leafwiki_title: 硬件部分
leafwiki_created_at: "2026-11-30T01:52:16.604895985Z"
leafwiki_updated_at: "2026-12-05T04:42:50.313842982Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
# 硬件部分

## 1.LAN9252
lan9252作为目前应用最广泛的Ethercat从站ESC,在网上的大部分资料都是软件驱动相关的~~我们硬件什么时候才能站起来~~ \
不过Microchip提供的[手册](https://item.szlcsc.com/datasheet/LAN9252%252FPT/82085.html?spm=sc.it.xds.a&jlc_vid=TwIPV1QDT1RcAgZSRVdWBQBSElcKVwIHQQNdBgFQFVAxVlNfQVFeVFNURlVdXjsOAxUeFF5JWBYZEEoEHg8JSQcJGk4xDxASBxJUSEsPAwQDSRccGwIdBEoFGAw%3D)足够的详细,在硬件设计方面提供了足够的参考，基本上只要读了**前半部分**就可以美美画板了，殊不知，最大的坑就在后半部分中....
![图片.png](https://wiki.qryy.fun/assets/9E0PlsROg/7a3888b892422dcd.webp)
![图片.png](https://wiki.qryy.fun/assets/9E0PlsROg/cdd4345711af0f4b.webp)

分析一下手册的这两个部分，PDI(也就是ic和外部的通信接口)是通过PDI控制寄存器选择的，而PDI这个寄存器的默认值是什么呢？<span style="color:red">00h!</span> \
这就意味着，**如果你EEPROM是空片**，那么IC将不会开启任何和外部通信端口。mcu上的任何尝试探测都会失败（虽然对于一般人来说，这样一个有多种端口的IC,肯定有某种功能选择位，但是当时的我并没有想起来...) \
不过虽然它不会响应任何外部探测，但实际上整个芯片已经被拉起，其Ethercat从站协议栈已经在运行了，我们只需要用电脑连接到其主端口（portA对应的，插上去后网口的link灯会亮）然后运行一个小[脚本](https://github.com/BaLuoBiYa/Ethernet_Adapter/blob/master/tools/ecat_eeprom.py)通过以太网主站烧录EEPROM即可

## 2.IC的一脚在哪里？



