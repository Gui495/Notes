---
type: entity
status: budding
created: 2026-12-13
updated: 2026-12-13
sources:
  - raw/Linux/双系统默认启动项修改笔记.md
tags:
  - linux
  - uefi
  - boot
  - tool
---

efibootmgr 是用户态工具，用来查看和修改 UEFI Boot Manager 的启动项与启动顺序（BootOrder、Boot####、BootNext），常用于「系统能启动，但固件不按预期顺序启动」的场景。

## 基本用法

```bash
# 安装（Arch）
pacman -S efibootmgr

# 查看当前启动项与顺序
efibootmgr

# 设置启动顺序（十六进制编号，逗号分隔）
sudo efibootmgr -o 0000,0001
```

`efibootmgr` 输出里通常有：

- `BootCurrent`：本次从哪一项启动；
- `BootOrder`：固件尝试启动的顺序；
- `Boot####`：每个启动项的编号与描述（如 Windows Boot Manager、Linux Boot Manager）。

## 关键限制

1. **编号因机而异**：`0000,0001` 只是示例，必须按 `efibootmgr` 实际输出替换；把顺序写错可能导致下次启动进不去系统。
2. **改的是固件层**：它不修改 systemd-boot 的 `loader.conf`，也不修改 Windows 的引导文件；它只改 UEFI 先启动哪个 bootloader。
3. **需要 root**：修改 NVRAM 需要权限；某些主板/固件会拒绝或在更新后重置顺序。
4. **不是首选方案**：如果只是想让 systemd-boot 默认进 Windows，先改 `loader.conf` 的 `default`（见 [[systemd-boot]]）；只有在菜单里根本没有 Windows 时才考虑改固件顺序。

## 关联

- 两层启动顺序：[[UEFI启动顺序]]
- 双系统场景：[[UEFI双系统引导]]
- 引导器：[[systemd-boot]]、[[GRUB]]
- 系统：[[Linux]]

## 来源

- [[raw/Linux/双系统默认启动项修改笔记]]（2026-12-13 读取）
- 用法核对：[efibootmgr(8) man page](https://manpages.debian.org/unstable/efibootmgr/efibootmgr.8.en.html)，访问日期 2026-12-13
