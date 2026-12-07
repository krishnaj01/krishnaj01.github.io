---
title: "I Broke Ubuntu (Twice), But This Time I Fixed It Without Losing My Data"
date: 2026-12-07 12:00:00 +0530
categories: [Linux, Troubleshooting]
tags: [ubuntu, initramfs, grub, kernel, nvidia, apt, dpkg]
media_subpath: /assets/img/posts/ubuntu-initramfs
---

*Sometimes, the best way to learn something about your operating system is when it refuses to boot.*

> I know this blog is a little late. All of this happened back in April, but it was a genuinely interesting experience that I really wanted to share. Better late than never! :)
{: .prompt-info }

## The First Encounter: A Panic Before the OS Lab Exam

**19 November 2025.**

It was my fifth semester, and my Operating Systems lab exam was coming up. Just when I needed my laptop the most, Ubuntu decided not to cooperate.

My laptop dual-boots Windows and Ubuntu from the same SSD. Normally, I turn it on, the GRUB menu shows up, and Ubuntu boots.

That day, instead of the login screen, I got a wall of boot messages ending in something I had never seen before:

![Boot log ending with "ALERT! UUID=... does not exist. Dropping to a shell!" and the (initramfs) prompt](2025-11-root-device-not-found.jpeg){: w="700" }
_"Gave up waiting for root file system device… ALERT! UUID=… does not exist. Dropping to a shell!"_

The **`(initramfs)` BusyBox shell**.

I typed `help` just to see what it was, and got a list of commands that didn't mean much to me at the time.

![The BusyBox help output listing built-in commands](2025-11-busybox-help.jpeg){: w="700" }
_BusyBox: a tiny shell that lives inside the initramfs. Useful, if you know what you're looking for._

I poked around a bit more. Looking at `/dev`, there was no sign of my SSD. There was no `nvme0n1` and no partitions, and `/dev/disk/by-uuid/` didn't even exist.

![ls /dev in the initramfs shell with no nvme devices listed](2025-11-no-disk-in-dev.jpeg){: w="600" }
_`ls /dev` in the initramfs shell. Lots of `tty`s, no disk._

At some point, I also went into the BIOS settings and the boot menu, poking around to see if something was off there.

![Firmware boot device menu showing Windows Boot Manager and Ubuntu on the same SSD](2025-11-boot-device-menu.jpeg){: w="600" }
_The firmware's boot device menu, which I opened while checking my BIOS. Both Windows and Ubuntu were listed on the same Samsung NVMe SSD._

Back then I assumed my filesystem was corrupted. I didn't really understand what was happening under the hood, and with an exam coming up, I wasn't keen on spending hours debugging my operating system.

So I panicked and took what looked like the easiest way out: I wiped my Ubuntu installation completely and reinstalled it.

Problem solved? Technically, yes.

But I also lost all the data I had on that installation.

I moved on, but the experience stayed somewhere in the back of my mind.

Little did I know that I would run into the exact same screen a few months later.

## Round 2: Not This Time!

**5 April 2026.** Sixth semester.

And guess what? The same initramfs BusyBox screen greeted me again.

But this time, I had a very different mindset. I really didn't want to reinstall Ubuntu, and I definitely wasn't willing to lose my data again. I was determined to understand what had happened and fix it properly.

### Trying to fix it from BusyBox

My first instinct was still "corrupted filesystem", so I went straight for `fsck`:

![fsck attempts failing inside the initramfs shell](2026-04-fsck-attempt.jpeg){: w="700" }
_Running `fsck` at the initramfs prompt. Every attempt failed, and so did `ls /dev`, which showed no disk at all._

```text
(initramfs) fsck /dev/sda5 -y
fsck: error 2 (No such file or directory) while executing fsck.ext2 for /dev/sda5
(initramfs) fsck -f /
fsck: error 2 (No such file or directory) while executing fsck.ext2 for /
```

Two mistakes here, both worth learning from:

- `/dev/sda5` was a guess copied from a forum post. My laptop has an **NVMe** SSD, so its partitions are named `nvme0n1p1`, `nvme0n1p2`, and so on. There's no `sda` at all.
- Even with the right name, it wouldn't have worked. There was no disk visible to check.

The usual tools for finding disks weren't available either:

![lsblk and fdisk not found, blkid printing nothing](2026-04-no-lsblk-fdisk.jpeg){: w="700" }
_`lsblk` and `fdisk` aren't part of this minimal shell, and `blkid` printed nothing._

Then I tried the one place that lists every block device the kernel knows about:

![cat /proc/partitions showing only the header row](2026-04-empty-proc-partitions.jpeg){: w="700" }
_`cat /proc/partitions`: just the header. The kernel couldn't see a single disk._

```text
(initramfs) cat /proc/partitions
major minor  #blocks  name

(initramfs)
```

**Empty.** This was the clue I had missed the first time. My filesystem wasn't necessarily broken. During early boot, **the kernel couldn't see my SSD at all**, so there was nothing to mount and nothing to `fsck`. That's exactly what the November message meant too: *"UUID=… does not exist."*

> An `(initramfs)` prompt doesn't point to one specific problem. It just means the early boot environment couldn't hand over to your real root filesystem. Filesystem errors, a wrong root device or UUID, a missing or broken initramfs image, or a missing storage driver can all end up here. `cat /proc/partitions` is a quick way to tell which kind of problem you have. If your disk is listed, look at the filesystem or UUID. If it's empty, the problem is the kernel or its drivers, not your data.
{: .prompt-tip }

### Checking from a live USB

To be sure the SSD itself was okay, I booted from an Ubuntu live USB and ran `lsblk`:

![lsblk from a live USB showing nvme0n1 and its seven partitions](2026-04-live-usb-lsblk.jpeg){: w="700" }
_From the live USB, the SSD (`nvme0n1`) and all its partitions show up fine. The hardware and data were okay._

There it was: `nvme0n1` with all seven partitions. The disk was fine. The problem was in how my installed Ubuntu was booting.

### A repair attempt through `chroot`

Following a few guides, I mounted my Ubuntu root partition and "stepped into" it with `chroot`, so that commands would run against my installed system rather than the live USB:

```bash
sudo mount /dev/nvme0n1p6 /mnt              # my Ubuntu root partition
sudo mount /dev/nvme0n1p1 /mnt/boot/efi     # the EFI system partition
sudo mount --bind /dev  /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys  /mnt/sys
sudo chroot /mnt

update-initramfs -u -k all
update-grub
grub-install /dev/nvme0n1
```

![Terminal from the live USB showing the chroot, update-initramfs, update-grub and grub-install output](2026-04-live-usb-chroot-repair.jpeg){: w="700" }
_Inside the chroot: rebuilding the initramfs for all three kernels (6.17.0-20, -19 and -14) and regenerating GRUB._

> `lsblk` tells you which partition is which (here, `nvme0n1p6` is the Ubuntu root and `nvme0n1p1` is the EFI partition). Yours will almost certainly be different, so check before you mount anything. Also, `grub-install` wasn't really needed here: GRUB itself was working fine, which is why it complained that *"EFI variables cannot be set"*.
{: .prompt-info }

Feeling hopeful, I rebooted, and things got **worse**:

![Kernel panic screen: VFS: Unable to mount root fs on unknown-block(0,0)](2026-04-kernel-panic.jpeg){: w="700" }
_"KERNEL PANIC! VFS: Unable to mount root fs on unknown-block(0,0)." Not the progress I was hoping for._

Rebuilding the initramfs didn't fix anything, because the problem wasn't the initramfs itself. Something about the newest kernel was broken.

## The First Breakthrough: GRUB's "Advanced options for Ubuntu"

That's when I properly discovered something that had been sitting in front of me all along:

**Advanced options for Ubuntu** in the GRUB boot menu.

> I didn't take photos of GRUB while all this was happening, so the two GRUB photos below are **recent ones**, just to give you an idea of what these menus look like. That's also why they show newer kernel versions than the ones in this story.
{: .prompt-info }

![GRUB boot menu with "Advanced options for Ubuntu" as the second entry](2026-12-grub-menu.jpeg){: w="700" }
_The GRUB menu on my laptop (a recent photo). "Advanced options for Ubuntu" is right below the default entry._

I had never explored this option before.

When I opened it, I found that Ubuntu keeps boot entries for the **previously installed kernels** too. You can see them in the `update-grub` output above: `6.17.0-20`, `6.17.0-19` and `6.17.0-14`. So even if the newest kernel is broken, you can still boot an older one that works.

![GRUB Advanced options submenu listing each installed kernel with a recovery mode entry](2026-12-grub-advanced-options.jpeg){: w="700" }
_Inside Advanced options (a recent photo): one entry for every installed kernel, each with its own recovery mode entry._

The newest kernel, **`6.17.0-20-generic`**, had been installed by an automatic update **that same morning**. I picked an older kernel from the list, and Ubuntu booted.

And there it was: my desktop, my files, my whole environment. Everything was still there!

Honestly, this was a proper *aha!* moment for me. I had always thought of the GRUB menu as just something that shows up before the operating system starts. Now I understood that it's also a **recovery mechanism**. A bad kernel update doesn't mean the whole installation is gone.

If you haven't explored it before, here's how to get there:

1. Restart your laptop.
2. Open the GRUB menu. On some systems you hold `Shift` while booting; on UEFI systems you tap `Esc` repeatedly.
3. Select **Advanced options for Ubuntu**.
4. Choose an older kernel that you know worked.
5. If that doesn't boot either, try the **(recovery mode)** entry for that kernel.

> **Try this before anything else.** If I had known about it, I could have skipped the whole live USB detour (and probably my November reinstall too).
{: .prompt-tip }

For a moment, I thought I could just keep booting through Advanced options and call it a day.

But then I realised that this was a workaround, not a fix. I didn't want to pick an older kernel by hand every time I turned on my laptop. I wanted the latest kernel to work again.

## Backup First

Before touching anything else, I **backed up my important data**.

This was probably the most important decision I made in the whole process. Once your files are safe, you can experiment with the boot setup without the fear of losing everything. (Lesson learned the hard way in November.)

## What the Logs Actually Said

Once I was on my desktop, I could finally look at what had happened instead of guessing. APT and dpkg keep logs of everything they do:

```bash
less /var/log/apt/history.log   # which apt commands ran, and when
less /var/log/apt/term.log      # the full terminal output of those runs
less /var/log/dpkg.log          # every package install/upgrade/remove, line by line
```

They showed that at **08:36 that morning**, `unattended-upgrade` had installed the new kernel `6.17.0-20-generic` along with its matching NVIDIA kernel module package, `linux-modules-nvidia-580-6.17.0-20-generic`. That NVIDIA package **failed to configure**:

```text
Setting up linux-modules-nvidia-580-6.17.0-20-generic (6.17.0-20.20~24.04.1) ...
nvidia-drm.ko: FAILED open or read
nvidia-modeset.ko: FAILED open or read
nvidia-peermem.ko: FAILED open or read
nvidia-uvm.ko: FAILED open or read
nvidia.ko: FAILED open or read
sha256sum: WARNING: 5 listed files could not be read
dpkg: error processing package linux-modules-nvidia-580-6.17.0-20-generic (--configure):
 installed linux-modules-nvidia-580-6.17.0-20-generic package post-installation script subprocess returned error exit status 1
dpkg: error processing package linux-modules-nvidia-580-generic-hwe-24.04 (--configure):
...
Errors were encountered while processing:
```

So my hunch about NVIDIA was right in a sense: **the update to the new kernel had left its packages half-installed**, and dpkg considered them broken. I had always suspected an interrupted update (I vaguely remember the laptop dying mid-update, or maybe I interrupted it myself :)). The logs can't confirm that part, and I can't say for certain exactly why the new kernel couldn't see my SSD. But they do show the new kernel's packages were in an inconsistent state, while the older kernel worked perfectly.

> If you're debugging something similar, read these logs **before** you start removing things. They tell you exactly which package failed and when, which beats guessing.
{: .prompt-tip }

## Diagnosing and Fixing the Actual Problem

My system was **Ubuntu 24.04 LTS** on the **HWE kernel** (the 6.17 series), with the proprietary **NVIDIA 580** driver. Here's what I actually ran from the older kernel, in order, mistakes included.

### 1. Looking around

```bash
uname -r                     # the kernel I'm booted into right now
ls /boot                     # kernel images (vmlinuz-*) and initramfs images (initrd.img-*)
dpkg --list | grep linux-image
```

### 2. Reinstalling the kernel, and hitting the real error

```bash
sudo apt update
sudo apt install --reinstall linux-image-generic linux-headers-generic
```

This failed with the **same dpkg error** as above. As long as `linux-modules-nvidia-580-6.17.0-20-generic` was stuck half-configured, apt refused to finish anything cleanly.

> **A mistake I made here:** on Ubuntu 24.04 with the HWE kernel, the kernel meta-package is `linux-image-generic-hwe-24.04`, **not** `linux-image-generic`. Installing `linux-image-generic` pulled in a completely different kernel series (`6.8.0-107-generic`) that I didn't need. Check which one you have with `dpkg --list | grep linux-image-generic` before reinstalling.
{: .prompt-warning }

### 3. Purging the broken NVIDIA kernel modules

```bash
sudo apt remove --purge 'linux-modules-nvidia-*'
```

The quotes matter: they stop your shell from expanding the `*` itself, so apt gets the pattern. This removed:

- `nvidia-driver-580`
- `linux-modules-nvidia-580-generic-hwe-24.04`
- `linux-modules-nvidia-580-6.17.0-20-generic` (the broken one)
- the old NVIDIA module packages for previous kernels (`6.17.0-19`, `6.17.0-14`, `6.14.0-37`, `6.14.0-36`)

Then I let apt clean up and rebuilt the boot files:

```bash
sudo apt --fix-broken install
sudo apt install --reinstall linux-image-generic linux-headers-generic
sudo update-initramfs -u -k all
sudo update-grub
sudo reboot
```

`apt --fix-broken install` resolves broken or unmet dependencies. `update-initramfs` rebuilds the initial RAM filesystem each kernel boots with, and `update-grub` regenerates the boot menu so it matches the kernels that are actually installed.

### 4. Trying to bring NVIDIA back (too early)

At this point, I got a bit ahead of myself and tried to reinstall the NVIDIA driver straight away:

```bash
sudo apt install linux-headers-6.17.0-20-generic
sudo ubuntu-drivers list
sudo ubuntu-drivers autoinstall
sudo reboot
```

`ubuntu-drivers autoinstall` picked `nvidia-driver-580-open`. But the `6.17.0-20` kernel install itself still wasn't clean, so this only added more moving parts.

### 5. Starting over with the new kernel

So I took a step back and decided to **remove the `6.17.0-20` kernel completely** and let Ubuntu reinstall it fresh. I stayed booted into the older, working kernel the whole time, which is what makes this safe.

```bash
sudo apt remove --purge linux-image-6.17.0-20-generic
sudo apt remove --purge linux-image-6.8.0-107-generic linux-headers-6.8.0-107-generic
sudo apt remove --purge 'linux-modules-nvidia-580-*'
sudo apt --fix-broken install
sudo apt install linux-headers-$(uname -r)
sudo update-initramfs -u -k all
sudo update-grub
sudo reboot
```

A couple of leftovers were still hanging around: an unsigned image package for the same kernel, and the headers.

```bash
sudo apt remove --purge linux-image-unsigned-6.17.0-20-generic
sudo apt remove --purge linux-headers-6.17.0-20-generic
sudo apt autoremove --purge
sudo update-grub
```

`autoremove --purge` also cleaned out the rest of the NVIDIA 580 user-space libraries that were no longer needed.

> Honest confession: at one point I also went into `/lib/modules/` and deleted the leftover `6.17.0-20-generic` directory by hand with `sudo rm -r`. It worked out, but **don't do this casually**. Deleting the module directory of the kernel you're running (or your only working kernel) will leave you with a system that can't load drivers. Let apt do the removing whenever you can.
{: .prompt-danger }

### 6. Making GRUB easier to recover from next time

While I was at it, I edited `/etc/default/grub` so the menu always shows up and GRUB remembers what I last booted:

```bash
sudo nano /etc/default/grub
```

```text
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=30
```

```bash
sudo update-grub
```

Now I never have to race to hit `Shift` or `Esc` to reach Advanced options.

### 7. Reinstalling the latest kernel cleanly

With everything consistent, I just upgraded normally:

```bash
sudo apt update
sudo apt upgrade
```

This time `linux-image-6.17.0-20-generic` installed **without a single error**, and the HWE meta-package moved up to it as expected.

## Back to the Latest Kernel!

I restarted my laptop. This time, instead of going into Advanced options and picking an older kernel, I let Ubuntu boot normally.

```bash
$ uname -r
6.17.0-20-generic
```

It worked!

I was back on the latest kernel, without wiping my installation or losing any data.

What first looked like a major operating system failure turned into one of the most interesting Linux troubleshooting sessions I've had. (I put the NVIDIA driver back later with `ubuntu-drivers`, once everything else was stable.)

## What I Learned From This Experience

Looking back, this taught me a lot more than how to fix one initramfs issue.

**1. Don't panic when Linux refuses to boot.**
A boot failure doesn't automatically mean your installation or data is gone. My SSD and files were fine both times. Only the boot was broken.

**2. Read the error message properly.**
*"UUID=… does not exist"* and an empty `/proc/partitions` meant the kernel couldn't see the disk. That's a very different problem from a corrupted filesystem, and `fsck` can't fix it.

**3. GRUB's Advanced options are genuinely useful.**
Booting an older kernel gives you a working system to investigate and repair the newer one from. Try it before reaching for a live USB, and definitely before reinstalling.

**4. Read the logs before you guess.**
`/var/log/apt/history.log`, `/var/log/apt/term.log` and `/var/log/dpkg.log` told me exactly which package failed and when.

**5. Understand what your commands actually do.**
`fsck`, `apt --fix-broken install`, `update-initramfs` and `update-grub` aren't magic spells. Knowing what each one does, which device names your machine uses, and which meta-package your kernel comes from makes troubleshooting much more effective.

**6. Backups are non-negotiable.**
No fix is worth losing your data over.

**7. A workaround isn't a solution.**
I could have kept booting through Advanced options, but I would have been living with an unresolved problem. Fixing the root cause was far more rewarding.

## Why I Still Choose Linux

I do have Windows installed as a backup, but interestingly, I don't really feel like going back to it.

After almost two years with Linux, I've grown quite comfortable with its ecosystem: development environments, package management, Docker and all the other tools I use every day. Linux has become a natural part of my workflow.

That's probably part of why I was so determined to fix this instead of reinstalling everything.

There's something genuinely satisfying about understanding why your system broke, getting your hands dirty in the terminal, trying things, and finally bringing everything back to life.

The first time, I panicked and reinstalled Ubuntu.

The second time, I dug into the error, tried a live USB, discovered GRUB's Advanced options, read the logs, tracked down the broken packages, and fixed the problem without losing my data.

**Same error. Different mindset. A much better outcome.**

And honestly, I'm really proud of how this one turned out. :)

---

## Resources That Helped Me

1. [Ask Ubuntu: After installing Ubuntu I get an initramfs error](https://askubuntu.com/questions/1336964/after-installing-ubuntu-i-get-an-initramfs-error)
2. [OneUptime: How to Fix Initramfs Shell at Boot on Ubuntu](https://oneuptime.com/blog/post/2026-03-02-how-to-fix-initramfs-shell-at-boot-on-ubuntu/view)

I also went through a few ChatGPT conversations while debugging, to understand what each step was doing.

*If you're facing something similar, I hope this gives you a starting point. Don't rush to reinstall your OS. A little patience and some troubleshooting can save you a lot of trouble.*
