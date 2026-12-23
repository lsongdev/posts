---
layout: post
title: "Playing With Circuits and Building Blocks With My Child"
comments: true
---

# 这几年，我和孩子一起玩的电路和积木

这几年，我陪家里的小朋友玩过不少东西，最早玩的是一套叫「科学罐头」的电子积木，后来又玩了电路模拟器、开发板和乐高。身边不少朋友的孩子也到了爱拆爱搭的时候，我就把我们玩过的东西按先后记下来。碰到感兴趣的，可以点进去试试。

## 先搭个电路，把灯点亮

他从小就对电路挺感兴趣。科学罐头那套积木就是把一个个元件做成能拼起来的模块，像搭积木一样拼电路。最简单的是接个电池、开关和灯。灯亮了就挺兴奋，然后又拆开，换个接法继续试。

<img src="https://cdn.shopify.com/s/files/1/0348/6564/3658/products/160033G-t0.png?v=1646206703" alt="科学罐头电路积木套装，透明底板上用白色连接线接着电源、开关和其他模块" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*科学罐头的方块电路积木套装参考图。图源：[Topbright 产品页](https://topbright.cn/zh/collections/science-can/products/block-circuit-super-kit)。*

玩了一阵子，我觉得这套积木的连线有点不直观，模块一多，就得顺着一根根白色短线找，才能看清电路是怎么接的。

模块之间用带 USB-C 插头的短线连接。我家这套有些接口容易松，后来还有好几个模块的接口坏了。我也希望给小孩子用的套装能在接口上多做一点防呆，比如让正负极接错时插不上。刚开始孩子容易接错，我用下来对它的短路保护也没太有把握。

拿这套积木点亮一盏灯，入门挺容易。可再往下搭，想看懂电路为什么这么接、学着把它画出来，我觉得它能带着孩子走的路就比较短了。再加上接口的耐用性一般，如果现在有人问我该买哪套电子积木，我不太推荐这套。

后来我们也玩了电学小子，这套的连线就直观多了。它用按扣导线把元件的接点一个个连起来，和实际电路的接线逻辑是一致的。元件是串着接的，还是在哪儿分成了两路，顺着导线就能看出来。这点我挺看重。孩子先照着搭，慢慢能把搭过的电路画成电路图，以后学着设计自己的电路板，也用得上这些接线的经验。后来我们也试着把继电器、二极管、三极管接进电路，看看会有什么变化。

<img src="https://blog.lsong.org/img/pyblocks/electric-boy-kit.png?v=f568277" alt="电学小子的电子积木搭成一座红屋顶的小屋，能看到透明底板、太阳能板和风扇" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*用电学小子的积木搭成的电路小屋。透明板用来固定零件，蓝色长条是按扣导线，屋顶还装了太阳能板和风扇。图源：[套装商品图](https://www.taobao.com/list/item/cWR2NGU0WVVGb3grWGFhMTdPdThPUT09.htm)。*

我拆开看过电学小子的电池盒等几个关键部件，看到里面有防误接和防短路的设计，这点我觉得做得挺好。耐用性也不错。无线发射和接收那组模块倒是坏过，我印象里买过几次，后来都坏了。其他模块我们玩到现在都没坏过。

他还用电学小子搭了一个继电器保护电路，让电路按一下就能保持通电，过流时再断开。他把搭好的电路录了下来：

<iframe src="https://www.youtube-nocookie.com/embed/0PWd5__jE0M" title="继电器电路保护：一键自锁、过流断电" width="640" height="360" style="display: block; width: 100%; height: auto; aspect-ratio: 16 / 9; border: 0;" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="encrypted-media; picture-in-picture; web-share" allowfullscreen></iframe>

*也可以直接在 YouTube 打开：<https://www.youtube.com/watch?v=0PWd5__jE0M>。*

## 在屏幕上也能搭电路

在接触编程底座之前，我们还玩过两个电路模拟器。一个是科罗拉多大学博尔德分校做的 [PhET「电路组建实验：直流」](https://phet.colorado.edu/en/simulations/circuit-construction-kit-dc?locale=zh_CN)。电池、导线、灯泡都可以直接拖出来，接好以后还能用电压表量一量。手边没有电子积木的话，打开网页就能试，比如先接个电池和灯，再看看多接一个灯会怎么样。

<img src="https://blog.lsong.org/img/pyblocks/phet-circuit.png?v=f568277" alt="PhET 直流电路模拟界面，左边是可以拖进去的元件，右边的电压表正在测量电路" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*[PhET「电路组建实验：直流」](https://phet.colorado.edu/en/simulations/circuit-construction-kit-dc?locale=zh_CN)的官方界面图。*

后来我接触到 CircuitJS，就让他在电脑上画画看，先从以前用积木搭过的电路画起。

<img src="https://blog.lsong.org/img/pyblocks/circuitjs.png?v=f568277" alt="CircuitJS 的欧姆定律示例，同一个电源接两种阻值不同的电阻" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*[CircuitJS 里的欧姆定律示例](https://www.falstad.com/circuit/circuitjs.html?startCircuit=ohms.txt)。两边电压一样，电阻不同，电流也不同。*

他之前已经能自己用电路积木把电池、开关和灯接起来，到了屏幕上，元件换成了电路图上的符号，哪里该接到哪里还是他熟悉的那一套。他很自然地就上手了，还挺高兴。想换个接法，直接在屏幕上改几根线，就能看见小点沿着导线往哪儿走，也能马上看到电路的变化。

我后来用 CircuitJS 整理了一个网页版 [Circuit](https://lsong.org/circuit/)，主要是为了在手机上也能随手打开。它可以加到 iPhone 的主屏幕上，我也调整了独立打开时的顶部显示。以前分享出去的电路链接仍然能用，点进去会打开新版页面，并保留原来的参数。

这两个模拟器可以换着用。比如同样是接个电池和开关把灯点亮，PhET 更像在桌上搭电路，电池和灯泡一眼就能认出来，拖过来就能接。到了 CircuitJS，熟悉的元件换成了电路图上的符号，可以顺着导线看电流怎么走、开关一断哪里就没电流了。孩子可以先在 PhET 里搭一遍，再到 CircuitJS 里画一遍，同一个接法就能和电路图上的符号对起来。

## 接上 micro:bit，开始写积木

电学小子有个我觉得挺好的东西，叫编程底座，可以插 micro:bit。我们就是这么接触到 micro:bit 的。在这之前主要是搭电路，从这时候起才开始比较多地玩积木编程。那时候用微软的 MakeCode 搭一些简单的逻辑，比如让程序读传感器，再去控制电路。对他来说，手上玩的还是那套电路，只不过现在能用积木告诉它什么时候做什么了。

<img src="https://blog.lsong.org/img/pyblocks/electric-boy-microbit-base.jpg?v=f568277" alt="电学小子的 micro:bit 编程底座，左边接的是蓝色导线，右边接的是红色 LED 灯" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*电学小子的编程底座，参考：[电学小子官方教程「micro:bit 扩展学习」](https://www.bilibili.com/video/BV1sRe2eHEhP/?p=36&t=163)。*

<!-- 草稿配图：科学罐头和电学小子的商品图、官方视频截图，公开发布前确认使用授权，或替换为自己的实拍。 -->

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

*他发的[《乐高避障小车》视频](https://www.youtube.com/watch?v=-s8uPLj9ZUE)封面。*

<!-- 草稿配图：乐高产品图、教师指南和第三方界面截图，发布前确认使用授权。 -->

## 换块板子，能不能不换编辑器？

给小车编程，和之前让 micro:bit 点亮点阵，其实有点像。都是先想好要它做什么，搭几块积木，跑一次，再照着结果改。可从 micro:bit 玩到 Matrix:bit，再玩到乐高 SPIKE，每换一块板，就得熟悉一套新的编辑器。MakeCode 拿来点亮点阵很顺手，mPython 能接着玩屏幕和联网，SPIKE 的软件用来带马达和传感器也方便。每套工具都有自己做得顺手的地方，换来换去，操作和学到的东西却很难接上。

我也看过一些把工具集中起来的尝试。[Mind+](https://mindplus.dfrobot.com.cn/) 把不同硬件和编程模式放在一个软件里，[腾讯扣叮](https://wecityx.tencent.com/app/lab/articles/202649?lang=zh-cn) 则把不同的编程实验和课程放在一个平台上。我找工具的时候，入口集中是省了一步，进了不同编辑器或切了模式，还是要重新熟悉操作。还有些积木把好几步控制包在一起，刚开始拖一块就能跑起来，挺好用。可等孩子想知道电机到底是在哪一步停下来的，或者想自己用 MicroPython 写一遍，光看那一块就很难弄清楚。

我就想，能不能让手边几块板子共用一个编辑器，同时把积木生成的代码摆在旁边，让孩子能顺着看下去？ 和当初挑电子积木一样，我希望第一步好上手，后面想自己读代码、接真实的硬件，也能沿着学过的东西往下走。刚开始我有点不敢做。每块板子的连接、上传和控制接口都不一样，光想想就知道有不少细节要调。后来我决定先做个简单版，从能搭几块积木、生成 Python 开始，再一块板一块板地接、一个功能一个功能地试。PyBlocks 就这样慢慢做出来了。

做出能用的版本以后，我拿以前那辆 SPIKE 小车的红线避让程序重新试了一遍。下面就是它在 PyBlocks 里的样子。

<img src="https://blog.lsong.org/img/pyblocks/pyblocks-spike-red-tape.jpg?v=f568277" alt="PyBlocks 加载 SPIKE 红线避让示例，左边是积木，右边是生成的 Python" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*PyBlocks 里加载的 [SPIKE 红线避让示例](https://github.com/lsongdev/pyblocks/blob/main/examples/spike-red-tape-avoidance.pyblocks.json)。颜色传感器识别红线后，小车停下、后退、转弯，右下角是积木生成的 Python。*

积木和右边的 Python 可以对着看。平时小车一边往前走，一边反复读颜色。读到红线，就依次停下、后退、转弯。拆开看，还能聊聊程序里的任务。哪些动作得按顺序做？哪些工作可以分成不同任务？等颜色传感器读到红线，是等一个条件成立；让小车退一小段再转弯，可以用按时间的等待。再往下看，同样是等一会儿，同步的 `sleep` 会占住当前执行线程，异步的 `await` 则可以让当前任务先等着，给别的任务留出运行机会。孩子从自己看得见的小车动作出发，慢慢就能读懂这些写法。

我最想做成的，是让我们已经在玩的几样东西都能进同一个编辑器。桌上可以是 micro:bit V1 或 V2、Matrix:bit，也可以是乐高 SPIKE Prime 的主控。除此之外，PyBlocks 还支持原版 Raspberry Pi Pico、一些常见的 ESP32 板子（比如小喵），以及 M5Stack Core/Basic 和初代 M5Stick-C 的特定型号。后两类要看具体板型和固件，不能光看芯片名字就当成通用。

用的时候，打开编辑器就能先搭积木。等要跑了，再接 USB，从设备面板上传程序、看输出。

ESP32 我很早就开始用了。板子小，能联网，想接个屏幕或者传感器也方便。这几年 AI 编程工具和[小智语音助手](https://github.com/78/xiaozhi-esp32)这样的项目又把它带到了更多人面前。有些朋友原来没碰过单片机，也开始拿一块板子做自己的语音助手。手边有 ESP32 系列的开发板，可以用 PyBlocks 试试：装有兼容 MicroPython 固件、能通过 USB 串口通信的板子，可以从通用积木开始。至于屏幕、引脚这些板载功能，还是得看具体型号。

同一个界面也不代表同一套积木哪块板都能跑。micro:bit 上有点阵、按钮之类的积木；Matrix:bit 能用屏幕，也可以在支持联网的固件上用 Wi-Fi、HTTP 或 MQTT；SPIKE Prime 那边则可以用电机、颜色传感器和距离传感器。它用的是乐高 SPIKE App 3 的 Python 接口，第一次上传得选一个程序槽位，免得盖掉旧程序。常用的引脚、传感器、显示和控制逻辑也都有积木，具体能用哪些，要看接的设备。

积木生成的 Python 就在旁边，可以直接看，也能编辑或导出。刚开始会拖积木就够了；玩到想知道一句指令到底做了什么，或者准备自己写几行 Python，不用再换一个地方。项目存在本机浏览器里，也可以导出文件留个备份。刚想试的人，用桌面 Chrome 或 Edge 打开编辑器就能先拖几块；真正跑起来时再接板子。

现在有了 AI，写出一段代码比以前快，也更省力了。可小车压过红线还在往前跑时，总得有人想清楚：是传感器没认出红色，还是程序认出来了，电机却没停？能把问题拆开，知道该看哪一个信号、改哪一步，再跑一次验证，这些就是我希望孩子慢慢练出来的编程思维。有了这层理解，也更知道该怎么请 AI 帮忙，怎么判断它写出来的东西能不能用。

这种经验在生活里也用得上。比如菜地里有几畦菜，每天都得去看看土干不干、什么时候该浇水。知道传感器能读土壤湿度，程序能根据读数判断要不要开泵，再加上一个到时间就停的条件，就能把这件反复要做的事拆成几个可以逐一试验的小步骤。孩子玩过电机、舵机和传感器，见过程序怎么读到一个变化、又怎么让手边的东西动起来，以后遇到类似的麻烦，就更容易想到可以把哪些东西组合起来解决它。

所以我挺希望家长有机会陪孩子做一点这样的启蒙。可以从按一下按钮让灯亮起来开始，再试试让舵机转到指定角度，或者让小车看到红线就停。让孩子有一个顺手的工具，也有时间和空间自己动手、试错、再试一次。这样以后遇到一个想解决的问题，他手里已经有些能用的办法，也知道从哪里开始试。

我希望 PyBlocks 能成为这样的一个工具。以后也想陆续把点灯、按按钮、小车和联网整理成能跟着做的小实验，方便家长和孩子有空时挑一个来玩。现在就想试的话，可以打开 [PyBlocks](https://blocks.lsong.org/) 先拖几块积木。手边还没有板子，也可以从 PhET 里点亮一盏灯开始。
