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

我现在的做法是，打开编辑器先搭积木，不用先选板型。等到要上传了，再接上板子，在设备面板里操作。积木对应的 Python 就在旁边，想看哪块积木到底干了什么，可以直接翻过去看。板子不同的地方也不用硬做成一样。比如用 LEGO SPIKE Prime，第一次上传就得选个槽位，这个还是要问，不然可能把之前的程序盖掉。

<img src="https://blog.lsong.org/img/pyblocks/pyblocks-spike-red-tape.jpg?v=f568277" alt="PyBlocks 加载 SPIKE 红线避让示例，左边是积木，右边是生成的 Python" style="display: block; width: 100%; max-width: 100%; height: auto; margin-left: auto; margin-right: auto;" />

*PyBlocks 里加载的 [SPIKE 红线避让示例](https://github.com/lsongdev/pyblocks/blob/main/examples/spike-red-tape-avoidance.pyblocks.json)。颜色传感器识别红线后，小车停下、后退、转弯，右下角是积木生成的 Python。*

现在回头看，我们也没按什么路线学。一开始，就是觉得灯能亮挺好玩。后来想让程序来控制灯，再后来想让板子联网，就接着往下玩了。如果你家小朋友也对这些感兴趣，想搭电路可以先试试前面提到的 PhET；手边已经有一块支持的板子，也可以打开 [PyBlocks](https://blocks.lsong.org/#/editor)，把默认的 Say hello 改成一句自己的话，再上传看看。

PyBlocks 源码和示例：<https://github.com/lsongdev/pyblocks>
