---
title: Linux
updated: 2026-12-13
tags:
  - moc
  - linux
---

# Linux

> **人类入口页 / 学科 MOC**。本页由 agent 生成，正文你可自由改写。知识内容全部在 `wiki/`，此处只做导航与进度。

**当前覆盖**：一台机器装 Arch Linux 的完整实践——从分区到引导、从联网到中文环境，外加 12 个真实踩坑的解法；2026-12-13 新增一篇 systemd-boot 默认启动项修改笔记。素材已全部编译（3/3）。

## 知识地图

```mermaid
flowchart TD
    A["Arch Linux<br/>滚动更新发行版"] --> B["磁盘分区与挂载<br/>ESP / Root / Home"]
    B --> C["UEFI双系统引导<br/>GRUB 或 systemd-boot"]
    C --> D["持久化块设备命名<br/>fstab 用 UUID"]
    A --> E["pacman<br/>mirrorlist + pacman.conf"]
    A --> F["iwd<br/>无线联网"]
    A --> G["Linux中文显示与locale<br/>TTY 英文 / 图形中文"]
    G --> H["fcitx5<br/>输入法"]
    E --> I["NJUPT_Fastlogin<br/>校园网自动登录"]
    C --> J["systemd-boot"]
    C --> K["GRUB"]
    J --> L["UEFI启动顺序<br/>loader.conf vs BootOrder"]
    L --> M["efibootmgr<br/>固件层顺序"]
```

## 安装流水线（时间顺序）

```mermaid
flowchart LR
    P1["① 准备<br/>ISO+签名+关 Secure Boot"] --> P2["② Live<br/>验 UEFI+联网+对时"]
    P2 --> P3["③ 分区<br/>ESP+Root+Home"]
    P3 --> P4["④ pacstrap<br/>base linux linux-firmware"]
    P4 --> P5["⑤ chroot<br/>时区+locale+用户+网络管理器"]
    P5 --> P6["⑥ 引导<br/>GRUB / systemd-boot"]
    P6 --> P7["⑦ 重启<br/>BIOS 设第一启动项"]
    P7 --> P8["⑧ 安装后<br/>桌面+中文+镜像源+archlinuxcn"]
```

## 排错决策树

```mermaid
flowchart TD
    E["开机出问题"] --> Q1{"进紧急模式？<br/>Timed out waiting for device"}
    Q1 -->|是| A1["设备名漂移<br/>→ fstab 与引导改用 UUID"]
    Q1 -->|否| Q2{"只有 Reboot Into Firmware？"}
    Q2 -->|是| A2["缺 arch.conf<br/>或内核不在 ESP"]
    Q2 -->|否| Q3{"直接进 Windows？"}
    Q3 -->|是| A3["loader.conf 无默认项<br/>或 efi 路径拼错"]
    Q3 -->|否| Q4{"菜单出现两个 Windows？"}
    Q4 -->|是| A4["auto-entries 0 后 bootctl update"]
    Q4 -->|否| Q4B{"改了 default<br/>仍进旧系统？"}
    Q4B -->|是| A4B["default 少了 .conf<br/>或条目名不对"]
    Q4B -->|否| Q5{"重启后没网？"}
    Q5 -->|是| A5["chroot 里没装网络管理器<br/>或只有 NM 无 iwd"]
    Q5 -->|否| Q6{"TTY 中文是方块？"}
    Q6 -->|是| A6["全局 LANG=en_US.UTF-8<br/>图形界面单独覆盖中文"]
```

## 页面清单

| 页面 | 类型 | 成熟度 | 一句话 |
|---|---|---|---|
| [[磁盘分区与挂载]] | concept | budding | 分区方案、格式化、挂载、fstab、Swap |
| [[UEFI双系统引导]] | concept | budding | 两方案 + 四个高频坑 |
| [[UEFI启动顺序]] | concept | budding | 引导器默认项 vs 固件 BootOrder 两层 |
| [[持久化块设备命名]] | concept | budding | 设备名会漂移，一律用 UUID |
| [[Linux中文显示与locale]] | concept | budding | TTY 锁英文、图形覆盖中文 |
| [[pacman故障排查]] | concept | budding | 签名/密钥环/换源三类故障集中处理 |
| [[Arch Linux]] | entity | budding | 发行版本体 |
| [[pacman]] | entity | budding | 包管理器与两个配置文件 |
| [[systemd-boot]] | entity | budding | 轻量 UEFI 引导器 |
| [[efibootmgr]] | entity | budding | 查看/修改 UEFI BootOrder |
| [[GRUB]] | entity | budding | 通用引导器，可探测 Windows |
| [[iwd]] | entity | budding | 无线守护进程 |
| [[fcitx5]] | entity | budding | 输入法框架 |
| [[NJUPT_Fastlogin]] | entity | seedling | 校园网自动登录脚本 |
| [[GRUB与systemd-boot]] | comparison | budding | 安装、配置、探测与已知故障 |
| 3 篇摘要 | summary | budding | 见 [[_Index_Wiki]] |

## 四条铁律

1. **fstab 和引导配置里只写 UUID**，永不写 `/dev/nvme0n1pX`。设备名在多次启动间会互换，这是紧急模式的头号成因。
2. **网络管理器必须在 `chroot` 内装好并 enable**，出了 chroot 再补就得再进一次 Live。
3. **已有 EFI 分区不要重新格式化**，否则会连带毁掉 Windows 的引导。
4. **改默认启动项时先改引导器层**（`loader.conf`），再动固件层（`efibootmgr`）；一次只改一层，改完重启验证。

## 安全提醒

> 配置仓库时**绝不要**用 `SigLevel = never` 跳过签名验证。有人这样「图省事」，代价是失去整条软件供应链的完整性校验。

## 状态与待办

- [x] 3 篇素材已编译为 wiki
- [x] 6 个概念页 + 8 个实体页 + 1 个对比页
- [x] 已裁定：素材中的 `/dev/mem0n1`、`/dev/mem1` 是笔误，应为 `nvme*`
- [x] 把 [[GRUB]] 与 [[systemd-boot]] 的取舍搬进 [[GRUB与systemd-boot]]
- [x] 补 [[pacman故障排查]]，集中 PGP 签名 / 密钥环 / 换源三类问题
- [x] **2026-12-13**：补 [[2026-12-13-双系统默认启动项修改]]，把 loader.conf 默认项与 efibootmgr 固件顺序拆成 [[UEFI启动顺序]]；新增实体 [[efibootmgr]]

## 原始素材

- [[raw/Linux/ArchLinux Installation Guide]]
- [[raw/Linux/Installation_Problems]]
- [[raw/Linux/双系统默认启动项修改笔记]]

## 跨学科综述

- [[从裸机到Hive-Metastore]] —— 从裸 CentOS 7 到 Hive 可查的版本与依赖链（本页是其底层）

返回 [[_Index_Wiki]]。
