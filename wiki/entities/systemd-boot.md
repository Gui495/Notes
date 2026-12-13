---
type: entity
status: budding
created: 2026-10-14
updated: 2026-12-13
sources:
  - raw/Linux/ArchLinux Installation Guide.md
  - raw/Linux/Installation_Problems.md
  - raw/Linux/双系统默认启动项修改笔记.md
tags:
  - linux
  - archlinux
  - boot
---

systemd-boot 是 systemd 提供的轻量 UEFI 引导程序，靠 ESP 上的纯文本配置文件定义启动条目，不使用自动生成的复杂配置。

## 安装

```bash
bootctl install
```

**重要**：`arch-chroot` 内无法创建 UEFI 启动项（chroot 阻止修改 UEFI 变量）。此时应退出 chroot，在 Live 环境执行：

```bash
bootctl --esp-path=/mnt/boot install
```

## 配置文件

`/boot/loader/loader.conf`：
```conf
default arch.conf
timeout 5
auto-entries 0
```

`/boot/loader/entries/arch.conf`：
```conf
title   Arch Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=UUID=你的根分区UUID rw
```

`/boot/loader/entries/windows.conf`（多系统）：
```conf
title Windows 11
efi /EFI/Microsoft/Boot/bootmgfw.efi
```

## 改默认启动项

确认是 systemd-boot：`/boot/loader/` 存在，且 `/boot` 直接挂载为 ESP。

```bash
# 1. 列条目
ls /boot/loader/entries/
# arch.conf  windows.conf ...

# 2. 编辑主配置
nano /boot/loader/loader.conf
```

```conf
default windows.conf
timeout 5
```

- `default` 的值是**条目文件名（含 `.conf`）**，不带路径；也支持 glob 与 `@saved`。
- `timeout` 是菜单停留秒数；缺省或 `0` 时不显示菜单，直接启动默认项。
- 改完 `reboot`。想临时回 Arch，把 `default` 改回 `arch.conf`，或在 systemd-boot 启动前按住按键让菜单出现。
- 删除多余条目：`rm /boot/loader/entries/xxx.conf`；只删菜单项，不等于卸载系统。

## 常见故障

| 现象 | 原因 | 解决 |
|---|---|---|
| 只有 "Reboot Into Firmware Interface" | 缺 `arch.conf`，或内核/initramfs 不在 ESP 中 | 确认 ESP 挂在 `/boot`，补建条目，`root=` 用 UUID |
| 直接进 Windows，无菜单 | `loader.conf` 未设默认项；或缺 `timeout`/为 0；或 `efi` 路径拼错（如 `bottmgfu.efi`） | 补 `default` 与 `timeout 5`，改正拼写 |
| 改默认项后仍进 Arch | `default` 写成 `windows`（少 `.conf`）或条目名不对 | 按 `ls /boot/loader/entries/` 的实际文件名填写 |
| 菜单出现两个 Windows | 默认自动扫描所有 ESP 的引导文件 | `loader.conf` 加 `auto-entries 0`，再 `bootctl update` |

## 关联

- 两层启动顺序：[[UEFI启动顺序]]；固件层工具：[[efibootmgr]]
- 场景与对比：[[UEFI双系统引导]]、[[GRUB]]
- 宿主系统：[[Arch Linux]]
- 故障记录：[[2026-10-14-ArchLinux安装问题排查]]、[[2026-12-13-双系统默认启动项修改]]

来源：[[raw/Linux/ArchLinux Installation Guide]]、[[raw/Linux/Installation_Problems]]、[[raw/Linux/双系统默认启动项修改笔记]]
