---
tags: []
leafwiki_id: SANgd0evR
leafwiki_title: Tiny1B 热成像Linux驱动
leafwiki_created_at: "2026-11-14T17:30:07.239989038Z"
leafwiki_updated_at: "2026-11-15T04:13:58.137995251Z"
leafwiki_creator_id: yvQn85CDR
leafwiki_last_author_id: yvQn85CDR
---
# Tiny1B Linux驱动
::: green
项目开源地址：https://github.com/BaLuoBiYa/ircam-viewer-Tiny1B
:::
![IMG_20261115_090407.heic](https://wiki.qryy.fun/assets/SANgd0evR/2ffda7a214f539c5.webp)

## 一、Tiny1B

---

作为硬件佬，怎么能没有一个热成像来看PCB发热能呢 ~~其实是想玩了~~ 但是显然，fluke这种大厂的正经热成像动辄几千大洋，我们显然是消费不起的，不过迈巴赫有迈巴赫的高速，五菱也有自己的国道，😷期间为了测温，生产了大量了热成像模组，其中最出名就是海康的TB4117，参数如下
 - 探测器类型：氧化钒（VOx）非制冷红外焦平面阵列
 - 分辨率：160×120
 - 像元尺寸：17 μm
 - 光谱范围：8～14 μm
 - 帧率：25fps
 - 价格：裸模块约270元，全改装好约330元

性能对于大多数应用来说完全足够，但是在冲浪的时候发现了另一个更带派的，艾瑞光电Tiny-1B，参数如下
 - 探测器类型：氧化钒（VOx）非制冷红外焦平面探测器。
 - 分辨率：**256×192**
 - 像元间距：12μm
 - 光谱范围：长波红外 8～14 μm。
 - 帧率：25fps
 - 价格：裸模块360元，全改好约430元

价格上比海康贵了100多，但是分辨率高了不少，那还说啥了，冲刺♿

## 二、驱动

---

漫长等待终于到货，但是打开某鱼商家给的网盘，其中只有一个安卓驱动，一个win驱动，作为一个Linux小众哥，怎么能接受没有Linux驱动😡！VSCode ~~AI~~ 启动！ \
幸运的是，Tiny1B本质上是一个标准的UVC设备，意味着我们最繁复的底层寄存器参数不需要我们来配置，连接电脑后，v4l2驱动已经可以识别到这个摄像头了，如果你尝试打开，你会发现

![截图 2026-11-15 09-51-50.png](https://wiki.qryy.fun/assets/SANgd0evR/c88aecc260e27f8a.webp)

一坨绿色，相机发送的虽然被驱动认为是一个256×384彩色图像，但实际上是两幅 256×192 图像拼在一起，前一半是8bit的灰度图，后一半是Y16的原始温度，但是相机软件按照一个正常的彩色图来读，自然读出来不可名状之物。 \
那么既然我们已经知道了数据的排列方式，我们的工作就很简单了，而且幸运的是，很多的热成像都用了类似的布局，已经有很多的现成项目可以参考，为了避免反复造轮子，本项目基于一个非常优秀的[ircam应用](https://github.com/jcalvinowens/ircam-viewer)(在这里非常感激Calvin Owens，Igor Scheller，RoboSchmied，Francisco Javier几位大佬的贡献)进行了针对Tiny1B的修改。

---

具体的项目细节请参阅[README](https://github.com/BaLuoBiYa/ircam-viewer-Tiny1B/blob/main/README.md)，这里只简单介绍一些我的修改
 - 增加 Tiny1B / CT256 的 UVC vendor 快门控制。
 - 增加快门设置持久化，支持从命令行或配置文件加载。
 - 修正 Tiny1B 温度原始值的缩放（Kelvin × 16），默认显示摄氏度。
 - 将输出旋转从 180° 翻转改为 90° 步进旋转。
 - 增加 Debian 打包文件，提供桌面入口、图标和 man page。

总的来说修改并不大，主要是添加了打包deb的功能，让软件用起来更方便，未来也计划支持更多的红外相机模组，并移植到Win/Mac/Android/鸿蒙，那么最后我们来看几个效果图 ～～～

![image.png](https://wiki.qryy.fun/assets/SANgd0evR/997c0ac7eafd244d.webp)
![image.png](https://wiki.qryy.fun/assets/SANgd0evR/71623763202561c9.webp)




