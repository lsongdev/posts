---
layout: post
title: "Playing With Circuits and Building Blocks With My Child"
comments: true
---

# 这几年，我和孩子一起玩的电路和积木

这几年，我陪家里的小朋友玩过不少东西，最早是一套电子积木，后来又玩了电路模拟器、开发板和乐高。身边不少朋友的孩子也到了爱拆爱搭的时候，我就把我们玩过的东西按先后记下来。碰到感兴趣的，可以点进去试试。

## 先搭个电路，把灯点亮

他从小就对电路挺感兴趣。最早玩的是一套叫「电学小子」的电子积木。它就是把一个个元件做成能拼起来的模块，像搭积木一样拼电路。最简单的是接个电池、开关和灯。灯亮了就挺兴奋，然后又拆开，换个接法继续试。后来也玩继电器、二极管、三极管，搭一搭，看这些元件接进来以后有什么变化。

<img src="https://blog.lsong.org/img/pyblocks/electric-boy-kit.png?v=f568277" alt="电学小子的电子积木搭成一座红屋顶的小屋，能看到透明底板、太阳能板和风扇" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*用电学小子的积木搭成的电路小屋。透明板用来固定零件，蓝色长条是按扣导线，屋顶还装了太阳能板和风扇。图源：[套装商品图](https://www.taobao.com/list/item/cWR2NGU0WVVGb3grWGFhMTdPdThPUT09.htm)。*

后来他还用电学小子搭了一个继电器保护电路，让电路按一下就能保持通电，过流时再断开。他把搭好的电路录了下来：

<iframe src="https://www.youtube-nocookie.com/embed/0PWd5__jE0M" title="继电器电路保护：一键自锁、过流断电" width="640" height="360" style="display: block; width: 100%; height: auto; aspect-ratio: 16 / 9; border: 0;" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="encrypted-media; picture-in-picture; web-share" allowfullscreen></iframe>

*也可以直接在 YouTube 打开：<https://www.youtube.com/watch?v=0PWd5__jE0M>。*

## 在屏幕上也能搭电路

在接触编程底座之前，我们还玩过两个电路模拟器。一个是科罗拉多大学博尔德分校做的 [PhET「电路组建实验：直流」](https://phet.colorado.edu/en/simulations/circuit-construction-kit-dc?locale=zh_CN)。电池、导线、灯泡都可以直接拖出来，接好以后还能用电压表量一量。手边没有电子积木的话，打开网页就能试，比如先接个电池和灯，再看看多接一个灯会怎么样。

<img src="https://blog.lsong.org/img/pyblocks/phet-circuit.png?v=f568277" alt="PhET 直流电路模拟界面，左边是可以拖进去的元件，右边的电压表正在测量电路" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*[PhET「电路组建实验：直流」](https://phet.colorado.edu/en/simulations/circuit-construction-kit-dc?locale=zh_CN)的官方界面图。*

另一个是 [CircuitJS](https://www.falstad.com/circuit/)。这个看起来更像平时画的电路图：电阻是折线，导线用颜色和小点显示电路在怎么工作。同样是搭电路，一个像在桌上摆零件，另一个像在看一张会动的电路图。

<img src="https://blog.lsong.org/img/pyblocks/circuitjs.png?v=f568277" alt="CircuitJS 的欧姆定律示例，同一个电源接两种阻值不同的电阻" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*[CircuitJS 里的欧姆定律示例](https://www.falstad.com/circuit/circuitjs.html?startCircuit=ohms.txt)。两边电压一样，电阻不同，电流也不同。*

## 接上 micro:bit，开始写积木

电学小子有个我觉得挺好的东西，叫编程底座，可以插 micro:bit。我们就是这么接触到 micro:bit 的。在这之前主要是搭电路，从这时候起才开始比较多地玩积木编程。那时候用微软的 MakeCode 搭一些简单的逻辑，比如让程序读传感器，再去控制电路。对他来说，手上玩的还是那套电路，只不过现在能用积木告诉它什么时候做什么了。

<img src="https://blog.lsong.org/img/pyblocks/electric-boy-microbit-base.jpg?v=f568277" alt="电学小子的 micro:bit 编程底座，左边接的是蓝色导线，右边接的是红色 LED 灯" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*电学小子的编程底座。截图裁去课件边框。图源：[电学小子官方教程「micro:bit 扩展学习」](https://www.bilibili.com/video/BV1sRe2eHEhP/?p=36&t=163)。*

<!-- 草稿配图：商品图和官方视频截图，公开发布前确认使用授权，或替换为自己的实拍。 -->

<img src="https://blog.lsong.org/img/pyblocks/microbit-makecode-editor.png?v=f568277" alt="Microsoft MakeCode 的 micro:bit 积木编程界面" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*[Microsoft MakeCode](https://makecode.microbit.org/) 的 micro:bit 积木编辑器。图源：[micro:bit 官方帮助](https://support.microbit.org/support/solutions/articles/19000100884-taking-snapshots-in-makecode)。*

他那时候在用 MakeCode 接电学小子的各种零件，有些操作找不到合适的积木，就在 GitHub 上基于已有项目整理了几个扩展。比如 摇杆（<https://github.com/yimyimu/makecode-joystick>） 能读方向和按键，旋转编码器（<https://github.com/yimyimu/makecode-rotary-encoder>） 能在旋钮转动或按下时触发程序，舵机（<https://github.com/yimyimu/makecode-servo>） 可以设角度，也可以给连续旋转舵机调速度。

另外两个，一个是 超声波测距（<https://github.com/yimyimu/makecode-sonar>），用来读前面物体离多远；另一个是 TM1637 四位数码管（<https://github.com/yimyimu/makecode-tm1637>），可以显示数字、调亮度，也能单独开关中间的冒号。

那段时间他也玩了 [Scratch](https://scratch.mit.edu/projects/editor/)。实体电路、模拟器和积木编程，后来这几样其实也一直是穿插着玩的。

<img src="https://blog.lsong.org/img/pyblocks/scratch.png?v=f568277" alt="Scratch 的编程界面，左边是动作积木，中间是编辑区，右边是小猫的舞台" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*Scratch 的编辑器。不用接板子，拖积木就可以让舞台上的角色动起来。*

## 换一块能联网的板子

micro:bit 玩了挺长一段时间，后来觉得能做的事有点有限，就买了块 Matrix:bit。它能连 Wi-Fi，还有块屏幕。原来 micro:bit 上是 LED 点阵，换了这块板之后，能显示的东西多了一些，也能玩联网了。编程环境也跟着换了，原来用 MakeCode，这次用的是 mPython。这块板我们也玩了很久。

<img src="https://blog.lsong.org/img/pyblocks/mpython-editor.png?v=f568277" alt="mPython 的图形化编程界面：左边是积木分类，中间用积木在 OLED 上显示文字，右边是掌控板预览" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*mPython 的积木编程界面，这里演示在 OLED 屏幕上显示 Hello, world!。图源：[mPython 帮助文档](https://mpythonsoftware.readthedocs.io/zh/latest/mPython/File_menu_bar.html)。*

后来我们试着连 Wi-Fi、接 MQTT。那时候我印象里，MQTT 有时候断开了不会自己重连。我找了不少方案，最后自己用 C++ 写了一版，跑起来稳定多了。

## 用乐高拼一辆会躲红线的小车

Matrix:bit 之后，我先买了套 [乐高 WeDo 2.0](https://education.lego.com/en-us/products/lego-education-wedo-2-0-core-set/45300/)。它也是积木，不过多了个主控、马达和传感器。前面搭电路，接好以后大多是看灯亮不亮；到了乐高这边，就可以先拼个东西，再写个程序让马达带着它动起来。

<img src="https://blog.lsong.org/img/pyblocks/lego-wedo-milo.jpg?v=f568277" alt="用 WeDo 2.0 搭成的 Milo 小车，带有轮子和主控" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*WeDo 2.0 的官方示例 Milo，图源：[乐高教育](https://education.lego.com/en-us/products/lego-education-wedo-2-0-core-set/45300/)。*

<img src="https://blog.lsong.org/img/pyblocks/lego-wedo-editor.png?v=f568277" alt="WeDo 2.0 编程界面：积木从左到右接成一串，底下是可拖用的积木" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*WeDo 2.0 的编程界面，积木是横着接的。图源：[乐高教育教师指南，第 191 页](https://le-www-live-s.legocdn.com/sc/media/files/user-guides/wedo-2/science-teacher-guides/scienceteachersguide-en-us-v1-a927149dcfc792a230cdc8b918381ba0.pdf#page=191)。*

WeDo 之后又买了 [SPIKE Prime](https://education.lego.com/en-us/products/lego-education-spike-prime-set/45678/)。SPIKE 自己也有一个编程软件，可以拖积木，也可以写 Python。

<img src="https://blog.lsong.org/img/pyblocks/lego-spike-prime.png?v=f568277" alt="SPIKE Prime 的可编程主控、马达与传感器" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*SPIKE Prime 的主控、马达和传感器，图源：[乐高教育](https://education.lego.com/en-us/products/lego-education-spike-prime-set/45678/)。*

<img src="https://blog.lsong.org/img/pyblocks/lego-spike-editor.png?v=f568277" alt="SPIKE Prime 的积木编程界面：左边是积木分类，右边是纵向拼接的程序" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*SPIKE Prime 的积木编程界面，程序从上往下搭。图源：[Code & Sim Academy](https://academy.codensim.com/Sp-regular.php)。*

后来他还用 SPIKE 做了辆小车，在地上用红胶带贴了个框。颜色传感器一看到红线，小车就停下来，往后退一点，再转个方向继续走。做完以后他把视频发到了 YouTube，也放在了[自己的主页](https://liuyimu.com/)上。

<img src="https://blog.lsong.org/img/pyblocks/spike-rover-video.jpg?v=f568277" alt="孩子用 LEGO SPIKE 搭的避障小车，旁边是地上贴的红色胶带" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*他发的[《乐高避障小车》视频](https://www.youtube.com/watch?v=-s8uPLj9ZUE)封面，裁掉了两侧的背景。*

<!-- 草稿配图：乐高产品图、教师指南和第三方界面截图，发布前确认使用授权。 -->

## 换块板子，能不能不换编辑器？

再后来我看有些小朋友在上编程课，就顺手看了看他们用的平台。有的平台能从同一个页面进去，打开 Scratch 或 mPython 之类的编辑器。不过点进去以后，界面和操作还是各有一套，能连的板子也不一样。我找了一圈，没找到一个能把我家手边这些板子都接进来、用起来又比较一致的工具。

我们家小朋友就是这样，一会儿玩这块板，一会儿玩那块板，每换一块，我就要跟着切一次软件。后来我想，板子可以换，写积木的地方能不能不换？PyBlocks 就是从这儿来的。

我最想做成的，是让我们已经在玩的几样东西都能进同一个编辑器。桌上可以是 micro:bit V1 或 V2、Matrix:bit，也可以是乐高 SPIKE Prime 的主控。除此之外，PyBlocks 还支持原版 Raspberry Pi Pico、一些常见的 ESP32 板子（比如小喵），以及 M5Stack Core/Basic 和初代 M5Stick-C 的特定型号。后两类要看具体板型和固件，不能光看芯片名字就当成通用。

这并不是说别的工具只能支持一块板。[Mind+](https://wiki.dfrobot.com/software-2/) 也支持 micro:bit、ESP32 和 Arduino 等硬件。我在意的是我们家这几样东西能不能一起用：原来 micro:bit 用 MakeCode，Matrix:bit 用 mPython，乐高用 SPIKE App；现在在 PyBlocks 里，打开就能先搭积木，不用在进去之前先决定用哪块板。等要跑的时候，再接 USB，在设备面板里上传，看程序的输出。

ESP32 我很早就开始用了。板子小，能联网，想接个屏幕或者传感器也方便。这几年 AI 编程工具和[小智语音助手](https://github.com/78/xiaozhi-esp32)这样的项目又把它带到了更多人面前。有些朋友原来没碰过单片机，也开始拿一块板子做自己的语音助手。手边有 ESP32 系列的开发板，可以用 PyBlocks 试试：装有兼容 MicroPython 固件、能通过 USB 串口通信的板子，可以从通用积木开始。至于屏幕、引脚这些板载功能，还是得看具体型号。

同一个界面也不代表同一套积木哪块板都能跑。micro:bit 上有点阵、按钮之类的积木；Matrix:bit 能用屏幕，也可以在支持联网的固件上用 Wi-Fi、HTTP 或 MQTT；SPIKE Prime 那边则可以用电机、颜色传感器和距离传感器。它用的是乐高 SPIKE App 3 的 Python 接口，第一次上传得选一个程序槽位，免得盖掉旧程序。常用的引脚、传感器、显示和控制逻辑也都有积木，具体能用哪些，要看接的设备。

积木生成的 Python 就在旁边，可以直接看，也能编辑或导出。刚开始会拖积木就够了；玩到想知道一句指令到底做了什么，或者准备自己写几行 Python，不用再换一个地方。项目存在本机浏览器里，也可以导出文件留个备份。刚想试的人，用桌面 Chrome 或 Edge 打开编辑器就能先拖几块；真正跑起来时再接板子。

<img src="https://blog.lsong.org/img/pyblocks/pyblocks-spike-red-tape.jpg?v=f568277" alt="PyBlocks 加载 SPIKE 红线避让示例，左边是积木，右边是生成的 Python" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*PyBlocks 里加载的 [SPIKE 红线避让示例](https://github.com/lsongdev/pyblocks/blob/main/examples/spike-red-tape-avoidance.pyblocks.json)。颜色传感器识别红线后，小车停下、后退、转弯，右下角是积木生成的 Python。*

现在回头看，我们也没按什么路线学。一开始就是想把灯点亮，后来想让程序控制它，再后来让小车看见红线就掉头。小车要怎么知道自己到了边上？看到红线，是先停一下，还是马上转弯？真跑起来和想的不一样，又该从哪一步查起？我觉得这些问题，就是孩子练习编程思维的地方。

现在网上不缺教程，AI 也能很快写出一段代码。但到底想做什么，怎么把它拆成几步，跑出来又怎么判断对不对，这些还需要自己想。亲手搭一搭挺有意思的：灯没亮、小车没转，结果就在眼前，改一点，再试一次。

回想这一路，其实孩子还没开始玩，家长也得先做一遍功课：去哪找像 PhET 这样的电路实验？CircuitJS 打开以后从哪儿下手？换一块板，原来的编辑器还能用吗？我自己平时就爱折腾这些，查一圈不觉得麻烦。可要是以前没接触过，光弄明白该下哪个软件、该打开哪个网页，就够劝退了。

我做 PyBlocks，也是想把这部分门槛降下来。家长不用先把每个工具都学会，才能陪孩子试。打开网页，可以先照着做一个小程序；接上板子，就试试让灯闪一下，或者让马达转起来。以后孩子想换块板、加个传感器，也还能回到熟悉的地方接着做。遇到问题，大人和孩子可以一起看结果、一起改，不用一开始就有人站在旁边把所有答案讲明白。

我希望 PyBlocks 能陪孩子多玩几年。从三岁左右跟大人一起搭电路、看一盏灯怎么亮，到十几岁能自己写 Python、接传感器、做个联网的小项目。这不是一张按年龄打卡的课程表，也不是说三岁就得坐在电脑前编程。我只是希望，等他从摆弄零件走到拖积木，再走到自己写代码，手边能有一个熟悉的地方继续试，不必一换板子就从头学一遍工具。

后面我也想陆续做一些能跟着动手的编程课程。从点灯、按按钮这样的小实验开始，再慢慢做到传感器、小车和联网。这样家长不用自己到处找资料、拼路线，有一小段空闲时间，就能和孩子选个感兴趣的东西一起试。

想试试的话，打开 PyBlocks 就能先拖几块积木：<https://blocks.lsong.org/>。手边没有板子也没关系，先和孩子在 PhET 里点亮一盏灯，也挺好。
