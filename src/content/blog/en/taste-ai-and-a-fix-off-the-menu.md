---
source_hash: "95e68505"
source_lang: "zh"
target_lang: "en"
lang: "en"
title: "Taste, AI, and a Fix That Wasn’t on the Menu"
pubDate: "2026-12-29T20:51:36+08:00"
description: "My Gentoo machine wouldn’t boot after an update. AI got it booting in a VM in 17 minutes. It took me two days to figure out why BusyBox was the thing to change."
author: "xz-dev"
category: "随想"
tags: ["AI", "Gentoo", "Linux", "BusyBox", "dracut", "软件架构"]
---

> Architecture is all about trade-offs.
> — *Fundamentals of Software Architecture*

> If Gentoo and Linux aren’t your thing, skip ahead to the [epilogue](#epilogue).

## Background

After I updated my Gentoo machine to `7.3.6-cachyos-r2`, it printed `Failed to initialize the libzfs library` and refused to boot. `r1` still booted.

> I filled in the exact error message later. I looked up my November 29 chat with the AI. My description of the problem was “something about libzfs failing,” and then I told it to try it out in QEMU itself.
>
> I was too lazy to reboot just to take a picture of the error. Besides, I knew the AI could track down the cause on its own with that much to go on. (I have a lot of faith in how much AI can automate these days.)

<!--more-->

My system lives on ZFS, which poses an interesting problem. To read the system off the disk, I first need to load the ZFS kernel module. And where does that module live? On that very system.

The solution is simple enough. Pack the module and the programs needed to load it into a tiny temporary system (an initramfs) ahead of time. Boot into that first, then switch over once the real root filesystem is mounted. I use dracut to generate the temporary system.

The AI reproduced the problem in a VM using the very boot image I’d selected at startup.

```text
modprobe: can't load module spl (extra/spl.ko.zst): invalid module format
```

Same kernel, same `spl.ko.zst`. BusyBox’s `modprobe` failed to load it. The one from `kmod` succeeded. The ZFS kernel modules had never loaded, so of course `libzfs` couldn’t initialize.

The AI replaced BusyBox with Bash in the test dracut configuration, rebuilt the image, and the VM booted.

I asked:

> But what if I just don’t want to include bash? And how did we go from a working r1 to a broken r2 so fast?

I’d gone out of my way to remove Bash and replace it with BusyBox in the first place.

## Choosing a solution

The second question was easy to answer. I’d used dracut 112 to generate the boot image for `r1`. By the time I built the one for `r2`, I’d upgraded to 113. In between, dracut had [renamed `81busybox` to `10busybox`](https://github.com/dracut-ng/dracut/commit/04eb6dd18dadaeb324164444fd199fae138c1596).

BusyBox is one program that can stand in for many. (Fun fact: BusyBox originally addressed the problem of GNU packages not fitting on a floppy.) For instance, `ls`, `cp`, and `mv` can all be symlinks to BusyBox. It decides what job to do this time based on the name you called it by.

Previously, `80base` installed my system’s `modprobe` first. By the time BusyBox came along, there was already one there, so it didn’t need to install its own. Now it was the other way around.

As for my first question, the AI offered two more options. It had already tried both in a VM:

1. Switch to dash.
2. Keep BusyBox, but compile it without the built-in `modprobe` and `switch_root`.

I asked which was the most elegant and the smallest. It compared the two complete initramfs images. The dash one was about 1 MiB larger. Maintaining a separate BusyBox build configuration to save 1 MiB wasn’t worth it, so it recommended dash.

> Well, go see what the various distros actually use.

That’s how I found out that Arch Linux’s [mkinitcpio](https://github.com/archlinux/mkinitcpio/blob/v42.2/install/base) includes both BusyBox and `kmod`, and explicitly links `modprobe` to `kmod`.

Why not just do that?

### A strange detour that worked

The AI ran another experiment. It worked. Then it gave me two commands to run. I understood the second one: install a dracut configuration file. The first installed a program called busybox at:

```text
/usr/local/libexec/dracut-busybox/busybox
```

Didn’t I already have BusyBox on my machine?

> So how did we build that first program?

It turned out the AI had found the BusyBox source in my Portage cache, applied Gentoo’s patches, exported my current BusyBox build configuration, disabled seven built-in commands, and compiled a new BusyBox. (`virtme-ng` still needed the system copy. I couldn’t just strip out `insmod`, `switch_root`, and the rest.)

In other words, here I was on Gentoo, using source downloaded by Gentoo, patched by Gentoo, and configured according to Gentoo’s settings, to build a BusyBox that Gentoo wouldn’t update for me the next time it updated BusyBox.

My exact words at the time:

> Could we change the default path or the symlinks in dracut instead of changing busybox? Because I feel like we’ve taken a strange detour that works.

We could. Spelling out `modprobe` as `/usr/bin/modprobe` in the boot script and pointing that link at `kmod` also got the machine to boot.

But the next time someone added a call to `modprobe` somewhere in dracut, I’d have to remember to change that one too. Besides, dracut already had `DRACUT_MODULE_BUSYBOX_LINKS` to specify which symlinks BusyBox should create. Why touch the scripts when I could just leave the module commands off that list?

Changing only the links did let me import the ZFS pool. But `dm_mod` still reported `invalid module format`.

The AI ran these two commands in the same BusyBox shell:

```sh
/usr/bin/modprobe --version
modprobe --version
```

The first gave us `kmod 34.2`. The second was BusyBox. It didn’t even recognize `--version`.

This was when it began to dawn on me that I’d have to learn how these things actually worked. Otherwise, every time the AI said “sure,” all I could do was ask if there was a better way.

### What does switch_root do, anyway?

Right from the start, the AI had wanted to replace BusyBox’s `switch_root` too. I’d been asking how to load kernel modules. Why replace the program that switches root filesystems?

We tried both versions, changing only `switch_root`. Both could switch to the system on ZFS and read a file we’d put there in advance. The difference was that the util-linux `switch_root` also moved mount points like `/dev`, `/proc`, and `/sys` over. Our test init opened `/dev/console` first thing, so that made quite a difference.

I started to think the util-linux implementation did things more by the book. Besides, it was from util-linux. (Blind faith.)

So I had the AI add `switch_root` to the exclusion list too. Then I asked again: what do other distros do?

Arch’s traditional boot script did use the util-linux `switch_root`. [Alpine](https://github.com/alpinelinux/mkinitfs/blob/3.12.0/initramfs-init.in#L1087-L1099) moved the mounts itself before calling BusyBox’s `switch_root`. Clearly, it seemed, util-linux was doing the “right” thing.

### Just two settings

Quite naturally, I came to believe that the entire util-linux toolchain was the right answer and BusyBox was a relic. So, back to `modprobe`: I tried to switch that to util-linux too.

My BusyBox had been built with two options that let it prefer its own built-in commands. All that time I’d spent fiddling with symlinks, and it didn’t even have to look at them.

This was Gentoo. Surely I could just change a USE flag?

There was one, as it happened: `make-symlinks`. Enable it and Gentoo’s ebuild disables both options. As the name suggests, it also adds a bunch of symlinks to BusyBox on my everyday system for commands that weren’t there before.

So to create a few fewer symlinks in the initramfs, I’d add a whole bunch to my system?

I only wanted those two options off. For everything else, I wanted Gentoo’s defaults, including any future changes. I remembered Portage had hooks, so I asked the AI to try something: wait until the ebuild finished configuring BusyBox, then use the functions already in the ebuild to turn off those two options.

We compared the build configurations. Exactly two differences.

Then I remembered Gentoo already had `savedconfig`, which lets you save a custom build configuration.

> What if we use savedconfig but put only the two settings we changed in it? Would that do the same thing?

```text
total config keys unequal: 150
```

Both lines took effect. Another 148 settings changed too, including the static linking I’d specifically enabled. When this version of the ebuild saw `savedconfig`, it assumed I’d supplied a complete configuration and skipped the code that adjusted it based on USE flags.

The nice thing about having AI run experiments is that I never have to think twice about taking a detour. One offhand question and it set up a separate Portage configuration directory, ran the configuration step twice without touching my live setup, and gave me a diff. I didn’t have to wrestle with a pile of incidental settings and commands just to test a passing thought.

Still, that night I settled. I used dracut’s link list and a Portage hook, recompiled BusyBox, and rebuilt the boot image. First things first: get the new kernel working.

## Getting ready to write this post

On November 30, I told the AI that the physical machine did indeed boot and asked it to write up what we’d done the day before. Other Gentoo users would probably run into this eventually, so I figured I’d post the solution too.

I came up with two titles:

1. AI Gave Me Five Options. The Right Answer Wasn’t One of Them.
2. Taste, AI, and a Fix That Wasn’t on the Menu

I picked the second. After all, I’d told the AI I didn’t want to include Bash. It gave me dash. The machine booted, and there was certainly no Bash in the image.

At that point, the “fix that wasn’t on the menu” still referred to yesterday’s two configuration files. But now that I was going to write a blog post, I felt I owed it to my readers to understand the problem before I started writing. I didn’t want my blog to become AI slop.

What I’d set out to write was that using AI takes taste too.

With a little Linux experience, you see `/usr/local/libexec/dracut-busybox/busybox` and know something’s off. Otherwise, when the AI tries both options, lays out the pros, cons, performance, and size in a table, and even recommends one, it’s very easy to just pick one.

But who’d insisted on switching to the util-linux `switch_root` yesterday? Me.

I’d never noticed anything wrong with this machine when it used BusyBox. If anything, booting seemed to take about five seconds longer after the switch.

I’ve always thought the standard choice isn’t necessarily the best. It might just be the most mature. Besides, my computer doubles as my test bench, and I wanted to see how far I could push it. So I decided to go back to BusyBox’s `switch_root`.

Then I looked at the solution I was about to share with everyone.

I already had a working `modprobe` on my system. To use it, I had to tell dracut not to create certain links, then recompile BusyBox to make it look for those links.

Even I thought that was odd. Had other Linux users really been putting up with such an “inelegant” solution all these years?

### Back to square one

> Why change the order?

Less than ten minutes after settling on a title, I was back asking the AI why dracut had renamed `81busybox` to `10busybox`.

It turned out that Ubuntu 26.04’s `rust-coreutils` was rather large. If BusyBox could already serve as `cp`, `ls`, and `mv`, why pack the host’s copies of those programs into the image too? Installing BusyBox first saved quite a bit of space.

Reading the diff for that commit, I spotted a bit of code specifically for removing the `switch_root` link BusyBox created so dracut could install the util-linux version.

Then why had I bothered excluding it yesterday? I checked against the dracut 113 I actually had installed. Upstream had [removed that code themselves](https://github.com/dracut-ng/dracut/commit/852d6c75ed16bcdc3512e7c9df5423a06eff25a4) before the release.

Then I dug out the other file, my Portage hook, and asked the AI what `FEATURE_SH_STANDALONE` and `FEATURE_PREFER_APPLETS` each did.

The former lets the BusyBox shell use built-in commands directly. The latter also affects places where programs invoke other programs, like `find -exec` and `xargs`. BusyBox can use its own commands even if there isn’t a single BusyBox symlink on the filesystem.

But hang on. Why did I install a statically linked BusyBox on my machine in the first place?

To rescue the system, of course.

When I actually need BusyBox to rescue my system, how do I know my `PATH` is right, the symlinks are intact, or the programs on the system will run? Yesterday I’d spent half the day successfully disabling the very features I needed.

So I reached another conclusion:

> After staring at this for ages, I’ve figured one thing out. This bug is in dracut, not busybox.

What I meant was, if dracut’s change in ordering caused the problem, why not just go back to installing `80base` first?

The AI reminded me: yesterday the symlinks already pointed to the right place. Why had `dm_mod` still failed to load?

So, naturally:

### Build another copy of BusyBox

At this point the AI found something odd. My kernel had `CONFIG_MODULE_DECOMPRESS` enabled. It could decompress modules itself. And BusyBox 1.36.1, the version I was using, did pass the open module file straight to the kernel.

```c
finit_module(fd, options, 0)
```

The problem was that last `0`. The kernel won’t guess whether the file it’s been handed is compressed. The caller needs to pass `MODULE_INIT_COMPRESSED_FILE`. My BusyBox didn’t, and it couldn’t decompress zstd itself either.

I asked two questions at once. Did other distros enable the two options I’d disabled yesterday? And had anyone upstream at BusyBox discussed this problem? I figured that if dracut had gone out of its way to change this, people in the BusyBox community would surely have run into the same thing right away.

The answers: Debian disables both options in its regular BusyBox and enables both in `busybox-static`. And the [BusyBox mailing list had discussed loading compressed modules back in 2023](https://www.mail-archive.com/busybox@busybox.net/msg28912.html). A maintainer had [fixed it right then](https://github.com/vda-linux/busybox_mirror/commit/af5277f883e8fc2e0236aa9ecc5115ecaffd0ccb). The fix was in 1.37.0.

The funny thing is, of those two answers, I gravitated toward the first. Why? Because this was *Debian*.

And then I talked myself into it. The BusyBox on my host was for rescuing the system. The BusyBox in the initramfs was for running scripts. Why did they have to share a configuration? Enable both options in my own copy and disable them when building the initramfs. Easy, right?

Except dracut doesn’t compile BusyBox when it builds the image. It just copies the BusyBox already installed on my system.

Yesterday I’d been complaining that the AI had built me an extra copy of BusyBox. Today I wanted to build two copies myself.

## The fix

But why was Gentoo’s BusyBox so old? (Look at it another way: if I’d been running the latest BusyBox, I wouldn’t have hit this problem.)

Gentoo’s repository actually had both 1.37.0 and 1.38.0. At the time, though, BusyBox upstream marked both versions unstable. Gentoo’s ebuilds said it outright: `# unstable release - no keywords`.

Then the AI made a suggestion. If all I needed was this one fix, why not backport the upstream patch to 1.36.1?

> Then give me a backport patch file.

I applied [the original upstream patch](https://github.com/vda-linux/busybox_mirror/commit/af5277f883e8.patch) to `sys-apps/busybox-1.36.1-r4`, deleted yesterday’s two configuration files, and recompiled. With both options enabled, I let BusyBox load `spl.ko.zst` and `zfs.ko.zst` itself. It worked. I rebuilt the image with my original dracut configuration, and QEMU booted from ZFS too.

That evening I filed [Gentoo bug 987634](https://bugs.gentoo.org/987634) and opened [PR #2570](https://codeberg.org/gentoo/gentoo/pulls/2570). I renamed `busybox-1.36.1-r4.ebuild` to `busybox-1.36.1-r5.ebuild` and added one line to `PATCHES`.

On December 1, [Gentoo merged the PR](https://codeberg.org/gentoo/gentoo/commit/0eebff4a2453c42f2dfa54f7cd89afad3e9ba7ae).

> So if you’re also using Gentoo, dracut 113, and BusyBox and you hit the same problem loading `.ko.zst` files, `sys-apps/busybox-1.36.1-r5` already includes the patch. After updating BusyBox, remember to regenerate the initramfs or UKI you actually boot from. Otherwise it’ll still have the old BusyBox inside.

## Epilogue

I think what makes a person irreplaceable is having convictions. What saved me was my conviction that if I’m going to write about something on my blog, I have to understand it.

I’m glad I’m not easily persuaded. I always ask why. And the AI I use doesn’t just go along with whatever I say, either. I made a point of putting this in its system prompt: “You’re obsessive-compulsive.”

Later I went back and looked at the timestamps in the chat. At 20:42 I was still saying “something about libzfs failing.” By 20:59 I was already asking, “But what if I just don’t want to include bash?” In those 17 minutes, the AI had even booted my system in a VM.

On day one I knew what dracut did, what BusyBox did, and what `kmod` did. I even knew how to configure them to make each one do what I wanted.

But as soon as `kmod` loaded the module, I started thinking: how do I get BusyBox to call `kmod`?

Why did it have to call `kmod` at all?

I’d gone as far as considering maintaining a second copy of BusyBox for this, and it never occurred to me that my kernel could do the decompression itself.

I call the intuition you develop through repeated thought and practice *taste*. When I see `/usr/local`, for instance, I want to know who’s going to update that copy of BusyBox. But when I see util-linux, I assume its `switch_root` must be better. Both intuitions are mine.

For programmers, I think architecture is part of taste too. There’s quite a gap between knowing what each module does and knowing why that particular module should do it, whether another one could, and whether it’s worth writing a new one for the job.

I think it’s the pain of writing code that pushes us programmers to understand what’s really going on. (I call this “lazy people change the world.”) That brings me to a problem I’ve had over the past few years of coding with AI that I still don’t know how to solve. Often, when I’m writing the code myself, I’ll get halfway through and realize how stupid an earlier decision of mine was. Only when I get to that point do I understand why something was designed the way it was.

This time I couldn’t be bothered to take a picture of the boot error, yet I had all the patience in the world to ask the AI whether `grep` in the following line of configuration really needed to be `/usr/bin/grep`.

```sh
grep -Ev '(^|/)(kmod|depmod|insmod|lsmod|modinfo|modprobe|rmmod|switch_root)$'
```

If I tell the AI to use standard tools wherever possible, it may well add a whole lot of `|switch_root` entries where I won’t notice them. And every one of those changes could be just like this one: it passes the tests, meets my requirements, and might even be something I specifically asked for.

Do I have the time and the ability to review every one? Even if I do look, what’s wrong with that regex?

I can read it. I can confirm it excludes `switch_root`, exactly as I asked. But why did I want to exclude `switch_root`?

I seemed to have put some thought into it. I understood the solution the AI gave me. I’d even helped design it. In reality, I hadn’t even figured out why I needed that solution.

I’d just let the AI lead me along and picked one of the options it gave me. As if I were still in kindergarten and the teacher had led us through a game, then held out a few pieces of candy and asked, “Which one do you want?”

## A lead-in

That’s why I’ve always felt that writing code the way we do now, by talking directly to an agent, is about as primitive as a programmer running a program in GDB, writing the code as it runs, and then taking a snapshot. I’m sure we won’t talk directly to agents nearly this often in the future.

> That’s another topic, and another project. See [amoeba](https://github.com/xz-dev/amoeba/blob/master/docs/amoeba-v1-design.md).
>
> If Chinese isn’t your first language, please use a translation tool or send the link to your AI and have it read the document for you. It spans several disciplines, and I can’t guarantee that an English translation would get the terminology right in every field.
