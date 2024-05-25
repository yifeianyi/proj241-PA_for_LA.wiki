### 4.24

1. 发现LLVM不支持LA32r，简单的写了个LA32r的反汇编器框架。目前仅支持一条指令，后续的指令支持工作交给其他队员处理。

![1871b24d57a0b0dc5bd804fd4a67bf5](https://github.com/RunAllRightteam/proj241-PA_for_LA/assets/24349897/3ebb871c-045a-425f-b386-c9194d4797e6)

2. PA 框架代码对 LA 的difftest支持欠缺，有待进一步研究。
### 4.25

个人安排问题，后面相关具体开发交由两名队员负责。本人仅负责统筹规划和救火。

### 5.2
今天交流才发现两个队员LA32r的交叉编译环境配置都出现了问题，且完全没能解决，故今天直接上手帮忙。

由于gcc源码构建、编译生成可执行文件这一过程时间有点长，构建一次需要等待半个小时（开启多核的情况下，队员机器为11代i5的笔记本），所以捣鼓了七八个小时，根据编译报错的提示信息，补充安装了几个依赖插件后，依然没有跑通。

忍无可忍下，选择直接用向日葵把我已经构建好的 工具链文件直接给他们传过去。

### 5.3
1. 使用向日葵传输文件后发现，Linux的文件从虚拟机拽到Windows再放回Linux时，所有可执行权限和软链接都会丢失。故使用云服务器作为文件中转平台。
   - (一开始选用的方案是gitlab或者github作为中转，尝试时发现远程仓库平台都有文件大小限制，工具链文件压缩打包后仍然后2个多G,严重超出了限制。
   - (git过于强大，删了那个工具链还有记录。。。在本地想把gitlab上的仓库强行回滚发现相关功能好像被ban了，最后捣鼓了半天，没办法，直接删除本地仓库，重新clone
2. 关闭记录trace。ics-pa 中用来记录追踪同学们编译运行工程的trace，不知道为什么并没有像ysyx的pa那样是独立单开分支追踪的。这种trace节点直接嵌在当前git分支中的形式（如下图），对于团队开发来说简直就是灾难。。。
![image](https://github.com/yifeianyi/proj241-PA_for_LA/assets/24349897/e6752c69-f5f8-42c6-b336-03f37a132c20)

#### 小结
Docker真是一个伟大的项目，以后如果还涉及到这种架构适配的脏话，项目开始之初，还是得果断使用Docker。。。这次就算了，用Docker队员们安装、上手适应估计要花大半天时间，现在时间有点紧。

### 5.4
调研适配 LA difftest 的过程中，大概有两套方案：
1. 使用 重邮大佬cyy的[开源系统模拟器cemu](https://github.com/cyyself/cemu)，该项目支持la32r,并能在上面跑通 Linux 是一个相当完善、可靠的Ref。
2. 修改 PA 框架已有代码，直接使用 qemu 作为Ref。

最后在 对cemu的源码、PA qemu-diff源码、qemu的使用方式进行了一番研究后，选择直接在PA框架已有代码的基础上，做LA32r的适配。
目前适配成果已合并到 pa 的nemu主线中，往后的同学在做相关实验时，仅需要安装配置好qemu-system-loongarch32r 即可。（下图为PR通过邮件截图）

![aed031cbd6afc9c232b33e9fa2d6334a](https://github.com/yifeianyi/proj241-PA_for_LA/assets/24349897/886b0d0c-b9e2-4479-8f60-5b2f51105808)

因目前工程进度与预期有一定的偏差，故选择不等队员动手，直接上手移植过去已经写好的 iringbuf 和 mtrace 让他们可以更愉快的进行后续开发，追上预期进度。

### 5.5


### 5.6
参考往届 OS 功能赛道的优秀作品对README进行重构。

队员处理处理完冲突后没有重新测试代码 + 本人处理pr的时候，没有太过认真做code review，导致merge后 cpu-tests 全fail了。

### 5.8
查看队员指令实现一直卡住的地方，一通分析后发现是 LA32r-QEMU 的实现问题。把分析过程，写成了bug分析报告，并向龙芯的老师反馈。

报告原文:[la32-QEMU bug分析报告]()。

目前，该bug已修复。（有点小惊讶，龙芯的老师们反馈速度快得惊人。从问题反馈到bug解决不到一个小时，这技术支持体验是真的相当的好啊。

![image](https://github.com/yifeianyi/proj241-PA_for_LA/assets/24349897/b7b7d12b-fab9-4932-9fce-9f4cb00e4e22)

#### 待解决问题
la32r-QEMU 本地pull了后，qemu好像运行了双核，导致nemu启动difftest时指令运行直接卡住，使用-smp属性修改核数无果。

![917e92185aa9797c2719891d9cab1e6](https://github.com/yifeianyi/proj241-PA_for_LA/assets/24349897/28c8fa70-6f4a-47d8-a1ef-9a6a2308a30f)


### 5.9
与龙芯的老师交流后得知， num_node指的是内存区域的块数，后面跟的数字是该内存块的大小。

其中 debug版本 和 release的区别在于，前者支持-bios调试，后者为了在没有bios的情况下直接跑操作系统，直接在初始化时加装已经运行了bios，并开启了csr.crmd的pg位——即：目前访问的都是虚拟内存。

而 两块内存的地址分布为：[0x0,0x7ff_ffff] 和 [0x1c00_0000,0x1c3f_ffff]，所以如果qemu没有开启pg位的话，范围的地址是没有意义。简而言之，要用该qemu作Ref就不能选debug版本，只能用release。

### 5.15
#### 项目规划微调
前几天和队员们交流完发现，剩余时间让他们强行推到跑通仙剑意义弊大于利。故微调初赛目标规划。

现规划从跑通仙剑变成跑通pa4.1所指的rt-thread。

#### Log
1. 修复了la反汇编器部分指令显示出现bug的问题。
2. nemu支持异常响应。
3. 实现etrace.

### 5.25
#### 完成
1. 研究rt-thread启动过程
2. 对比使用am代替libcpu后rt-thread的移植过程变化
3. 初步完成 rt_hw_stack_init()、rt_hw_context_switch_to()的适配

#### 待解决

![image](https://github.com/yifeianyi/proj241-PA_for_LA/assets/24349897/558e87cd-cac1-447a-9a07-efd1065ce8ad)
如上图，当ARCH=Loongarch32r-nemu 时，编译器报 __xstat 找不到，但从工程上找不到该函数的定义和实现，只有stat函数的定义和实现。尝试过其他架构的启动，不存在这个问题，那就只可能是 rt-thread 的编译脚本在编译时链接出现了一些意料之外的情况了。

由于rt-thread使用的 Python 和 Makefile 这种我不太熟悉的双重脚本构建工程方式，如何通过修改构建脚本以达到调试的目标暂时存在困难。加之pa使用自定义的抽象层替换掉了一部分rt-thread官方的接口，并修改了不少的构建脚本内容，故连参考资料都莫得，有待明天解决处理。




