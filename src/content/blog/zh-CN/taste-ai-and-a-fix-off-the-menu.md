---
source_hash: "95e68505"
source_lang: "zh"
target_lang: "zh-CN"
lang: "zh-CN"
is_copy: true
title: "品味、AI 与一个不在菜单里的修复"
pubDate: "2026-12-29T20:51:36+08:00"
description: "Gentoo 更新后，我的电脑启动不了了。AI 用了 17 分钟就让它在虚拟机里启动起来了。我却花了两天，才想明白为什么要改 BusyBox。"
author: "xz-dev"
category: "随想"
tags: ["AI", "Gentoo", "Linux", "BusyBox", "dracut", "软件架构"]
---

> 架构就是权衡
> --《软件架构基础》

> 如果你对 Gentoo 和 Linux 不感兴趣，可直接跳转到 [尾声](#尾声)

## 背景

我的 Gentoo 电脑更新 `7.3.6-cachyos-r2` 后，显示报错 `Failed to initialize the libzfs library` 并无法启动。`r1` 可以启动。

> 其实上面这行报错是后来补全的。我翻了一下 11 月 29 日我和 AI 的聊天记录，我对这个问题的描述是「libzfs 失败什么的」，然后让它自己用 QEMU 试试。
>
> 我懒得为了拍张照看报错再重启一次电脑。而且我知道，就这点信息，AI 也一定能自己找到故障原因。（我对现在 AI 的自动化水平非常有信心）

<!--more-->

我的系统装在 ZFS 上，所以有一个很有趣的问题，为了读取硬盘上的系统，我需要先加载 ZFS 的内核模块，而这个模块本身也在这个系统里。

解决方法也很简单，提前把模块和加载它需要用到的程序打包到一个小的临时系统（initramfs）里，开机的时候先运行这个系统，等真正的根文件系统挂载好了，再切换过去。我用的是 dracut 来生成这个临时系统。

AI 用我开机时实际选择的那份启动镜像，在虚拟机里复现了这个问题。

```text
modprobe: can't load module spl (extra/spl.ko.zst): invalid module format
```

同一个内核，同一份 `spl.ko.zst`，用 BusyBox 的 `modprobe` 加载失败，换成 `kmod` 的就成功了。ZFS 的内核模块压根没加载，后面 `libzfs` 自然也初始化不了。

于是 AI 把测试用的 dracut 配置里的 BusyBox 换成了 Bash，重新打包，虚拟机成功启动。

我问：

> 但是如果我就是不想打包 bash 呢，以及为什么 r1 还好 r2 这么快就坏了

因为这个 Bash 就是我之前故意去掉，换成 BusyBox 的。

## 选择解决方案

后一个问题很快就查清楚了。生成 `r1` 的启动镜像时我用的是 dracut 112，生成 `r2` 的时候已经更新到了 113，期间 dracut [把 `81busybox` 改成了 `10busybox`](https://github.com/dracut-ng/dracut/commit/04eb6dd18dadaeb324164444fd199fae138c1596)。

BusyBox 是一个程序，但是可以当成很多程序使用（题外话，BusyBox 本来是为了解决软盘放不下 GNU 软件包准备的）。比如 `ls`、`cp`、`mv` 都可以是指向 BusyBox 的软链接，BusyBox 根据你调用它的名字，决定自己这次是干什么的。

原本 `80base` 先把我系统里的 `modprobe` 装进去，BusyBox 来的时候，已经有了，就不用装了。现在反过来了。

至于前一个问题，AI 又给了我两个选择，而且都已经在虚拟机里试过了：

1. 换成 dash。
2. 继续用 BusyBox，编译的时候去掉内置的 `modprobe` 和 `switch_root`。

我问它哪个最优雅、最小。它比较了两份完整的 initramfs，dash 多了 1 MiB 左右。但是，为了这 1 MiB，单独维护一份 BusyBox 的编译配置，不划算。所以推荐 dash。

> 那你看各个发行版到底用啥

然后我发现，Arch Linux 的 [mkinitcpio](https://github.com/archlinux/mkinitcpio/blob/v42.2/install/base) 就同时打包了 BusyBox 和 `kmod`，而且明确把 `modprobe` 链接到 `kmod`。

那我照着做不就完了？

### 一个奇怪的但是生效的弯路

AI 又去做了实验，成功了。然后让我执行两条命令，第二条我看懂了，安装 dracut 的配置文件。第一条是把一个叫 busybox 的程序安装到：

```text
/usr/local/libexec/dracut-busybox/busybox
```

我电脑上不是已经有 BusyBox 了吗？

> 那第一个这个程序我们是怎么编译出来的

原来它从我的 Portage 缓存里找到了 BusyBox 的源码，给我打上了 Gentoo 的补丁，导出了我正在使用的 BusyBox 的编译配置，关掉了 7 个内置命令，编译了一份新的 BusyBox。（系统里的那份 `virtme-ng` 还要用，不能随便把 `insmod`、`switch_root` 都删了。）

也就是说，我在 Gentoo 上，用 Gentoo 下载的源码，打了 Gentoo 的补丁，按照 Gentoo 的配置，编译了一个以后 Gentoo 更新 BusyBox 时不会帮我更新的 BusyBox。

我当时的原话是：

> 我们是否可以在 dracut 里去修改默认路径或者修改软链接而不要修改 busybox 吗，因为我感觉我们好像走了一个奇怪的但是生效的弯路

可以。把启动脚本里的 `modprobe` 写成 `/usr/bin/modprobe`，再让这个链接指向 `kmod`，也能启动。

但是 dracut 以后再写一处 `modprobe`，我还得记得去改。何况 dracut 自己就提供了 `DRACUT_MODULE_BUSYBOX_LINKS`，可以规定哪些软链接交给 BusyBox 创建。直接把模块相关的几个命令从里面排除掉不就好了，为什么还要改脚本？

只改链接，ZFS 池确实能导入了，但是 `dm_mod` 还在报 `invalid module format`。

AI 在同一个 BusyBox shell 里分别执行了：

```sh
/usr/bin/modprobe --version
modprobe --version
```

前者是 `kmod 34.2`，后者是 BusyBox，连 `--version` 都不认识。

我在这里才开始意识到，我得自己学一下这几个东西到底是怎么工作的了。不然 AI 每次说可以，我除了接着问还有没有更好的办法，好像也没什么别的办法。

### 那 switch_root 又是干什么的

从最开始 AI 就想把 BusyBox 的 `switch_root` 也换掉。我一直在问怎么加载内核模块，怎么连切换根文件系统的程序也要换？

我们单独换了两次 `switch_root`。两个都能切换到 ZFS 上的系统，也都能读到事先放在上面的文件。区别是 util-linux 的 `switch_root` 还会把 `/dev`、`/proc`、`/sys` 等挂载点一起移过去。测试用的 init 一上来就要打开 `/dev/console`，这时候区别就很大了。

于是我开始觉得 util-linux 的实现更规范，何况还是 util-linux 的。（盲信）

于是我让 AI 把 `switch_root` 也加到排除名单里。然后接着问，别的发行版是怎么做的？

Arch 的传统启动脚本确实用了 util-linux 的 `switch_root`。而 [Alpine](https://github.com/alpinelinux/mkinitfs/blob/3.12.0/initramfs-init.in#L1087-L1099) 自己先把挂载点移过去，再调用 BusyBox 的 `switch_root`。显而易见的，似乎 util-linux 做的确实是“对的”。

### 只改两个配置

然后非常自然而然的，我开始觉得 util-linux 的整套工具链就是正确的解决方案了，而 BusyBox 是历史产物了。于是，回到 `modprobe`，我尝试把它也换成 util-linux。

我这份 BusyBox 编译的时候开了两个选项，允许它优先使用自己的内置命令。也就是我折腾了半天软链接，它根本不需要看。

我想这可是 Gentoo，改个 USE flag 应该就可以解决了吧。

还真有一个，`make-symlinks`。开启后，Gentoo 的 ebuild 会把那两个选项关掉。不过，顾名思义，它还会在我日常使用的系统里，给原本不存在的命令补上一堆指向 BusyBox 的软链接。

但是，为了少在 initramfs 里建几个软链接，给我自己的系统加一堆软链接？

我只想关掉这两个选项。其他的，Gentoo 默认开什么我就开什么，以后改了我也跟着改。我记得 Portage 有 hook，于是让 AI 试了下，等 ebuild 自己配置完 BusyBox，再用 ebuild 里现成的函数把这两项关掉。

对比编译配置，正好差两项。

我又想起来，Gentoo 本来就有 `savedconfig`，可以保存自己修改过的编译配置。

> savedconfig 但是配置只有我们改的那两个，是否作用一样呢

```text
total config keys unequal: 150
```

两行都生效了，另外还改了 148 项，包括我特意开的静态链接也没了。因为这个版本的 ebuild 读到 `savedconfig`，就认为我提供了完整的配置，后面根据 USE flag 调整配置的代码直接不跑了。

但是 AI 实验从来不需要思考走弯路，我随口多问了一句，它就另外准备了一个 Portage 配置目录，在不影响我本机的情况下跑完了两次配置，还给我做了 diff。我不用为了验证一个临时想到的事情，先和一堆无关紧要的配置和命令搏斗。

不过，当天晚上我妥协了，用 dracut 的链接名单加 Portage 的 hook，重新编译 BusyBox，重新生成启动镜像。先保证新内核能用再说。

## 准备写这篇博客

11 月 30 日，我告诉 AI，真机确实能启动了，帮我整理一下昨天的过程。估计以后还会有别的 Gentoo 用户碰到这个问题，顺便把解决方法也贴出来。

我想了两个标题：

1. AI 给了我五个方案，正确答案不在其中
2. 品味、AI 与一个不在菜单里的修复

最后选了第二个。毕竟我跟 AI 说不想打包 Bash，它给我换成了 dash，能开机，也确实没打包 Bash。

这时候，标题里那个“不在菜单里的修复”，指的还是昨天那两个配置文件。但是我毕竟是要开始写博客，我想我有责任真的弄明白再开始写，这样我的博客才不会成为 AI slop。

我本来想写的是，使用 AI 也需要品味。

有基本的 Linux 使用经验，看到 `/usr/local/libexec/dracut-busybox/busybox`，就知道这个东西不太对劲。否则 AI 把两个方案都试完了，给你列个表格，各自的优缺点、性能、体积，甚至还有一个推荐选项，很容易就从里面选一个了。

但是，昨天非要把 `switch_root` 换成 util-linux 的那个人，也是我。

原本用 BusyBox 的时候，我这台电脑也没发现什么问题。换完以后我感觉开机反而慢了大概 5 秒。

我一直认为标准的不一定是最好的，它可能只是最成熟的罢了。何况我自己的电脑也是我自己的试验台，我还想知道可以折腾到什么程度。所以我决定还是用回 BusyBox 的 `switch_root`。

然后我看了一下准备贴给别人的解决方法。

明明我的系统里就有能用的 `modprobe`，为了用上它，我需要配置 dracut 不要创建某些链接，然后重新编译 BusyBox，让它去找这些链接。

我自己都觉得这个解决方案很奇怪。难道其他 Linux 用户这么多年来也一直在忍受这种“不优雅”的实现吗？

### 回到起点

> 为什么要改这个顺序

定完标题不到十分钟，我又去问 AI，dracut 为什么要把 `81busybox` 改成 `10busybox`？

原来 Ubuntu 26.04 用的 `rust-coreutils` 体积比较大。既然 BusyBox 已经能当 `cp`、`ls`、`mv` 用了，为什么还要把宿主机上的这些程序再打包进去？先装 BusyBox 就可以少打包很多东西。

看这个提交的 diff 时，我发现它自己就有一段代码，专门把 BusyBox 创建的 `switch_root` 链接删了，好安装 util-linux 的版本。

那昨天我还排除它干什么？所以我对照实际安装的 dracut 113，发现这段代码在发布之前就[被上游自己删了](https://github.com/dracut-ng/dracut/commit/852d6c75ed16bcdc3512e7c9df5423a06eff25a4)。

然后我又翻出了另外一个文件，也就是我给 Portage 加的 hook，问 AI，`FEATURE_SH_STANDALONE` 和 `FEATURE_PREFER_APPLETS` 这两个选项分别是干什么的？

前者让 BusyBox 的 shell 可以直接使用内置命令，后者还会影响 `find -exec`、`xargs` 等调用其他程序的地方。哪怕文件系统上根本没有 BusyBox 的软链接，它也可以用自己的命令。

但是等下，我为什么要在自己电脑上装一份静态链接的 BusyBox？

为了救系统啊。

真的需要我用 BusyBox 救系统的时候，我怎么知道我的 `PATH` 是对的，软链接是好的，系统里的程序是可以运行的？昨天我花了半天时间，成功地把我需要的功能关掉了。

于是我又得出了一个结论：

> 我看了老半天，明白了一个道理，这个 bug 是 dracut 的bug，不是 busybox 的

我的意思是，既然是 dracut 调整了顺序才导致的，改回 `80base` 先装不就好了？

AI 提醒我，昨天软链接已经指对了，为什么 `dm_mod` 还会加载失败？

所以很自然的：

### 再编译一份 BusyBox

这时候 AI 查到了一个很奇怪的事情。我的内核开了 `CONFIG_MODULE_DECOMPRESS`，自己就能解压模块。而我用的 BusyBox 1.36.1 也确实会把打开的模块文件直接交给内核。

```c
finit_module(fd, options, 0)
```

问题就在最后这个 `0`。内核不会自己猜传进来的文件是不是压缩过的，需要调用方传入 `MODULE_INIT_COMPRESSED_FILE`。我这份 BusyBox 没有传，自己也不会解压 zstd。

我同时问了两个问题，别的发行版开不开昨天关掉的那两个选项，以及 BusyBox 上游有没有人讨论过这个问题。因为显而易见，如果 Dracut 专门修改了这里，说明 BusyBox 社区一定会第一时间遇到跟我一样的问题。

答案是：Debian 的普通 BusyBox 两项都关，`busybox-static` 两项都开。而 [2023 年的 BusyBox 邮件列表](https://www.mail-archive.com/busybox@busybox.net/msg28912.html)里就讨论过加载压缩模块的问题，维护者当时就[修好了](https://github.com/vda-linux/busybox_mirror/commit/af5277f883e8fc2e0236aa9ecc5115ecaffd0ccb)，1.37.0 里已经有了这份修改。

有意思的是，我看完这两个答案，倾向的是第一个，至于原因，因为这可是“Debian”。

然后我就说服了我自己。宿主机上的 BusyBox 是我拿来救系统的，initramfs 里的 BusyBox 是拿来跑脚本的，为什么一定要共用一份配置？给我自己用的两个选项都开，打包 initramfs 的时候关掉不就好了？

但是 dracut 打包的时候并不编译 BusyBox，它只是把我系统上已经安装好的 BusyBox 拷贝进去。

所以，昨天我还在嫌 AI 给我多编译了一份 BusyBox，今天我自己也想编译两份了。

## 解决方案

但是，为什么 Gentoo 的 BusyBox 这么老？（因为从另一个方面看，如果 BusyBox 是最新版本我也不会遇到这个问题）

Gentoo 仓库里其实有 1.37.0 和 1.38.0，只是当时 BusyBox 上游把这两个版本都标成了 unstable。Gentoo 的 ebuild 里也直接写了 `# unstable release - no keywords`。

然后 AI 提了个建议，既然只需要这一个修复，把上游的补丁 backport 到 1.36.1 不就好了？

> 那你给我一个 backport patch file

我把[上游原来的补丁](https://github.com/vda-linux/busybox_mirror/commit/af5277f883e8.patch)打到 `sys-apps/busybox-1.36.1-r4` 上，删掉了昨天的两个配置文件，重新编译。两个选项都开着，让 BusyBox 自己加载 `spl.ko.zst` 和 `zfs.ko.zst`，成功了。用原来的 dracut 配置重新打包，QEMU 也能从 ZFS 启动了。

当天晚上我给 Gentoo 报了 [Bug 987634](https://bugs.gentoo.org/987634)，提了 [PR #2570](https://codeberg.org/gentoo/gentoo/pulls/2570)。把 `busybox-1.36.1-r4.ebuild` 改名为 `busybox-1.36.1-r5.ebuild`，在 `PATCHES` 里加了一行。

12 月 1 日，[Gentoo 合并了这个 PR](https://codeberg.org/gentoo/gentoo/commit/0eebff4a2453c42f2dfa54f7cd89afad3e9ba7ae)。

> 所以，如果你也是用 Gentoo、dracut 113 和 BusyBox，碰到同样的 `.ko.zst` 加载失败，`sys-apps/busybox-1.36.1-r5` 已经有这个补丁了。更新 BusyBox 以后，记得重新生成你要启动的 initramfs 或者 UKI，不然里面还是旧的 BusyBox。

## 尾声

我想，之所以人不是可替代的，是因为他有信念。而我写博客一定要弄明白的信念救了我。

我很庆幸我不是一个容易被说服的人，我总是会问为什么，而我用的 AI 也不是一个墙头草，我专门在它的系统提示词里写下了：你有强迫症。

我后来回过头看了下聊天记录的时间。20:42 我还在说「libzfs 失败什么的」，20:59 我已经在问「但是如果我就是不想打包 bash 呢」了。这 17 分钟里，AI 连系统都已经在虚拟机里给我启动起来了。

第一天我知道 dracut 是干什么的，BusyBox 是干什么的，`kmod` 又是干什么的。甚至我还知道应该怎么配置它们，让它们各自做我想让它们做的事情。

但是 `kmod` 加载成功以后，我就开始想，怎么才能让 BusyBox 去调用 `kmod`？

为什么一定要调用 `kmod` 呢？

我连为了这件事再维护一份 BusyBox 都考虑过了，却一直没想到，我的内核自己就会解压。

我把一个人反复思考、实践以后形成的直觉叫作品味。比如我看见 `/usr/local`，就想问这份 BusyBox 以后谁来更新。可我一看见 util-linux，就觉得它的 `switch_root` 应该更好。这两个直觉都是我的。

对于程序员而言，我觉得架构也是品味的一部分。知道每个模块做了什么，和知道为什么这件事要交给这个模块做，换一个行不行，值不值得为此再写一个模块，差得还挺远。

对于程序员而言，写代码觉得痛苦的感受，才能推动自己更加了解这个事情的本质（我将其称作“懒人改变世界”）。这让我想到我这几年用 AI 写代码，有一个我至今不知道怎么解决的问题。很多时候我自己写着写着，就会发现我原来做的决定很蠢，因为写到这里，才知道这里为什么要这么设计。

这次我连开机的报错都懒得拍，倒是很有耐心地问了 AI，下面这行配置里的 `grep` 有没有必要写成 `/usr/bin/grep`。

```sh
grep -Ev '(^|/)(kmod|depmod|insmod|lsmod|modinfo|modprobe|rmmod|switch_root)$'
```

如果我告诉 AI，尽量使用标准的工具，AI 很有可能在我没注意到的地方，帮我加上很多个 `|switch_root`。而且这些地方都有可能像这次一样，测试通过，符合我的要求，甚至就是我自己要求它加的。

我有时间、有能力去一个个 Review 吗？就算我看了，这一行正则写得有什么问题吗？

我看得懂这行正则，也能确认它确实按我的要求排除了 `switch_root`。但是，我为什么要排除 `switch_root` 呢？

我似乎动了脑子，也理解了 AI 给我的解决方案，甚至亲自参与了这个方案的设计。实际上，我连自己为什么需要这个方案都没有真正想明白。

我只是被 AI 带着，在它给的几个选项里挑了一个。就好像我还在上幼儿园，老师带着我做游戏，玩完了拿出几颗糖问我：「你想要哪一颗？」

## 引

所以一直以来，我觉得现在这样直接和 Agent 对话写代码，就好像程序员直接用 GDB 运行程序，边运行边写代码，然后打个快照一样原始。以后我们肯定不会这么频繁地直接和 Agent 对话。

> 这是另一个话题，也是另一个项目了，详见 [amoeba](https://github.com/xz-dev/amoeba/blob/master/docs/amoeba-v1-design.md)。
>
> 如果你的母语不是汉语，请自行借助翻译工具阅读，或者把链接发给你的 AI，让它帮你读。这篇文档涉及多个学科，我无法保证翻译成英文后，各个领域的专业术语仍然准确。
