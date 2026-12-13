---
type: concept
status: budding
created: 2026-12-13
updated: 2026-12-13
sources:
  - raw/Linux/双系统默认启动项修改笔记.md
tags:
  - linux
  - uefi
  - boot
  - systemd-boot
---

「默认启动哪个系统」在 UEFI 双系统里有**两层**：引导器（systemd-boot/GRUB）选择条目，固件（UEFI BootOrder）选择先启动哪个引导器。两层的配置工具与生效顺序不同，改错层就会出现「改了没效果」。

> 素材的场景：Arch + Windows，systemd-boot，目标默认进 Windows。

## 两层对照

| 层 | 配置对象 | 工具/文件 | 典型值 | 影响 |
|---|---|---|---|---|
| 引导器层 | systemd-boot 的默认条目 | `/boot/loader/loader.conf` | `default windows.conf`、`timeout 5` | systemd-boot 启动哪个条目 |
| 固件层 | UEFI BootOrder | `efibootmgr` | `efibootmgr -o 0000,0001` | 固件先启动哪个 bootloader |

正常双系统只需要改第一层；只有 systemd-boot 菜单里**根本没有 Windows**，或固件不按预期启动 Linux Boot Manager 时，才动第二层。

## 第一层：systemd-boot

```conf
# /boot/loader/loader.conf
default windows.conf
timeout 5
```

- `default` 的值是**条目文件名（含 `.conf`）**，不是路径；也支持 glob 与 `@saved`。
- `timeout` 是菜单停留秒数；缺省/`0` 时不显示菜单，直接启动默认项。
- 条目在 `/boot/loader/entries/*.conf`；改默认项不需要改条目本身。
- 想临时回 Arch：把 `default` 改回 `arch.conf`；或在 systemd-boot 启动前按住按键让菜单出现。

## 第二层：efibootmgr

```bash
efibootmgr              # 看 BootCurrent / BootOrder / Boot####
sudo efibootmgr -o 0000,0001
```

- 编号是**十六进制**，因机而异；`0000,0001` 只是示例，必须按实际输出替换。
- `-o` 改的是 BootOrder；它不修改 `loader.conf`，也不修改 Windows 的引导文件。
- 某些固件会在更新/清 CMOS 后重置顺序，改完要验证。

## 排错顺序

```mermaid
flowchart TD
    A["开机默认不是想要的系统"] --> B{"systemd-boot 菜单里<br/>有目标系统吗？"}
    B -->|有| C["改 loader.conf 的 default<br/>+ 设置 timeout"]
    B -->|没有| D{"想通过 systemd-boot 管？"}
    D -->|想| E["手写 windows.conf<br/>efi /EFI/Microsoft/Boot/bootmgfw.efi"]
    D -->|不想| F["efibootmgr -o<br/>把 Windows Boot Manager 提前"]
    C --> G["重启验证"]
    E --> G
    F --> G
```

## 易错点

| 易错点 | 正确说法 |
|---|---|
| `default` 写 `windows` 不带后缀 | 要写条目文件名 `windows.conf`（或匹配它的 glob） |
| 改了 `default` 但没设 `timeout` | timeout 缺省/0 时菜单不显示，容易以为没生效 |
| 用 `efibootmgr -o 0000,0001` 照抄 | 编号必须按实际输出替换，顺序写错可能进不去系统 |
| 删 `/boot/loader/entries/ubuntu.conf` 等于卸载 Ubuntu | 只是删菜单项；系统仍在硬盘上 |
| 两层一起改 | 一次只改一层，改完重启验证，避免无法判断哪层生效 |

## 与其他页面的关系

- 引导器：[[systemd-boot]]、[[GRUB]]
- 双系统场景：[[UEFI双系统引导]]
- 固件工具：[[efibootmgr]]
- 对比：[[GRUB与systemd-boot]]
- 系统入口：[[Linux]]

## 来源

- [[raw/Linux/双系统默认启动项修改笔记]]（2026-12-13 读取）
- 核对：[loader.conf(5)](https://manpages.debian.org/unstable/systemd-boot/loader.conf.5.en.html)、[efibootmgr(8)](https://manpages.debian.org/unstable/efibootmgr/efibootmgr.8.en.html)，访问日期 2026-12-13
