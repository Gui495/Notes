---
title: Embedded_System
updated: 2026-12-13
tags:
  - moc
  - fpga
  - verilog
  - hardware
---

# Embedded_System

> **人类入口页 / 学科 MOC**。本页由 agent 生成，正文你可自由改写。知识内容全部在 `wiki/`，此处只做导航与进度。

**当前覆盖**：`raw/` 中 2 篇已编译——FPGA 点灯入门、电子元件与开发板速查；另有 SCM 3 篇待编译。已产出 2 摘要 + 12 概念（4 个 Verilog 基础 + [[时序约束]] external + 7 个硬件主题）+ 2 对比 + 3 实体 + 1 综合。本页从「写 Verilog 点灯」扩展到「元件—板卡—平台」的硬件选型。

## 知识地图：FPGA / Verilog

```mermaid
flowchart TD
    A["Verilog"] --> B["Verilog模块<br/>module / 端口 / endmodule"]
    A --> C["wire与reg<br/>连线的线 vs 能存值的量"]
    A --> D["阻塞与非阻塞赋值<br/>= 与 =&lt;"]
    B --> E["点灯电路<br/>计数器 + 翻转"]
    C --> E
    D --> E
    E --> F["Testbench<br/>initial + #延时 + $finish"]
    E --> G["引脚约束与位流<br/>PDS 工程 + 约束文件"]
    F --> H["仿真通过"]
    G --> I["下载进 FPGA"]
```

## 知识地图：元件 → 板卡 → 平台

```mermaid
flowchart TD
    H["硬件基础"] --> S["信号通路<br/>模拟开关"]
    H --> P["电源<br/>线性/开关稳压、USB PD"]
    H --> E["储能与滤波<br/>电解电容 + 陶瓷去耦"]
    H --> R["保护与基准<br/>稳压二极管"]
    H --> T["热管理<br/>散热片 + 硅脂"]
    H --> C["计算平台"]

    C --> C1["FPGA 板卡<br/>盘古 100Pro+ / AX301"]
    C1 --> C2["扩展模块<br/>AN108 AD/DA、AN430 LCD"]
    C --> C3["单板计算机<br/>树莓派 3B"]

    P --> T
    E --> P
    R --> P
```

## RTL 与 Testbench 的分界

```mermaid
flowchart LR
    R["RTL 设计代码<br/>可综合"] --> S["综合 → 布局布线"]
    S --> T["位流文件"]
    T --> U["烧进 FPGA"]
    V["Testbench<br/>不可综合"] --> W["ModelSim 波形"]
    W --> X["验证逻辑正确"]
```

## 页面清单

### FPGA / Verilog

| 页面 | 类型 | 成熟度 | 一句话 |
|---|---|---|---|
| [[Verilog模块]] | concept | budding | 电路的基本封装单位与端口声明 |
| [[wire与reg]] | concept | budding | 线网连信号，寄存器在 always 里存值 |
| [[阻塞与非阻塞赋值]] | concept | budding | 时序用 `<=`，组合用 `=` |
| [[引脚约束与位流]] | concept | seedling | 把端口映射到真实引脚并生成位流 |
| [[时序约束]] | concept | budding | setup/hold 不等式、slack 判读；无 raw 素材（external） |
| [[FPGA]] | entity | budding | FPGA 器件、PDS 工具链与两块板卡 |
| [[AX301]] | entity | seedling | ALINX 入门板，Cyclone IV EP4CE6 |
| [[RTL设计与Testbench]] | comparison | budding | 可综合与否、语法边界、运行环境 |
| [[2026-10-27-Verilog点灯入门]] | summary | budding | 从建工程到板上有反应的完整流程 |

### 元件、板卡与平台

| 页面 | 类型 | 成熟度 | 一句话 |
|---|---|---|---|
| [[模拟开关]] | concept | budding | CD4053B：三路 SPDT、Ron 与双向通路 |
| [[线性稳压与开关稳压]] | concept | budding | LM317T vs LM2576S：效率、热、纹波 |
| [[滤波与去耦电容]] | concept | budding | 22µF/220µF 的分工与 0.1µF 去耦 |
| [[稳压二极管]] | concept | budding | 1N47xx 的钳位、限流电阻与功率 |
| [[USB PD供电]] | concept | budding | 直连 5V vs 诱骗 9/12/15/20V 的风险 |
| [[散热与导热]] | concept | budding | 散热片、硅脂、绝缘垫片的正确用法 |
| [[FPGA开发板与扩展模块]] | concept | budding | AX301 + AN108 + AN430 的分工 |
| [[硬件元件与开发板分类]] | synthesis | budding | 按功能层分类 + 选型检查表 |
| [[FPGA与单板计算机]] | comparison | budding | 硬件逻辑 vs 软件/OS，不是替代关系 |
| [[树莓派]] | entity | budding | Pi 3B V1.2 与 SBC 的定位 |
| [[2026-12-13-电子元件与开发板]] | summary | budding | 八组元件/模块/板卡速查 |

## 点亮一个 LED 的最小闭环

1. 写 `module` + 端口（`input clk, rst_n`；`output reg led`）
2. 写计数器：`always @(posedge clk or negedge rst_n)` 内用 `<=`
3. 到阈值翻转 `led`（`parameter CNT_MAX` 便于仿真时改小）
4. 写 Testbench：`initial` 产生时钟、`#` 延时、`$finish` 结束
5. 引脚约束：把 `clk`/`rst_n`/`led` 绑到目标板引脚
6. 综合 → 布局布线 → 生成位流 → 下载

## 硬件选型三条

1. **电压、电流、功率**：输入上限、输出范围、额定电流、器件功耗是否覆盖最坏情况。
2. **效率与散热**：线性方案的压差乘电流就是热；散热片、硅脂、绝缘是电路的一部分。
3. **协议、极性与封装**：USB PD 档位、电解电容极性、TO-220/DO-41/SOIC-16 引脚不能混。

完整检查表见 [[硬件元件与开发板分类]]。

## 高频易错点

| 易错点 | 正确说法 |
|---|---|
| 时序块里用 `=` 也行 | 一律 `<=`；用 `=` 会让多条赋值串行生效，仿真与综合不一致 |
| 组合块里用 `<=` 也行 | 一律 `=`；用 `<=` 会让输出延迟一拍 |
| 组合块分支可以不全 | 分支不全综合出**锁存器**（`latch inferred`），是隐蔽时序隐患 |
| RTL 里可以写 `#10` 延时 | 不可综合；`#` 只属于 Testbench |
| `initial` 可以给电路做初始化 | RTL 里应用复位信号，`initial` 只用于仿真 |
| Testbench 也要有端口 | 通常没有端口，它是自包含的激励发生器 |
| 芯片上的批次码当型号 | `qj 15y51x g4` 是批次/日期码，型号看 CD4053BM |
| 稳压二极管直接并在电源上 | 必须串限流电阻，功耗按 0.5–0.7W 降额 |
| 22µF 与 220µF 可互替 | 容量、ESR、纹波电流与用途都不同 |
| 树莓派是单片机 | 它是跑操作系统的单板计算机；FPGA 是硬件逻辑，三者不同层 |

## 状态与待办

- [x] 2 篇素材已编译为 wiki（2 摘要 + 12 概念 + 2 对比 + 3 实体 + 1 综合）
- [ ] **SCM 3 篇待编译**：`raw/Embedded_System/SCM/`（2026-11-09 新增），见 [[_Index_Wiki]] §6.2
- [ ] **待你决定**：是否补 datasheet 级参数、参考电路、PCB/EMC 与热设计素材；当前只有选型速查
- [ ] [[引脚约束与位流]]、[[AX301]] 仍是 seedling；补原理图/约束素材后可升级

## 原始素材

- [[led_flash]]
- [[raw/Embedded_System/Chips and Components]]
- 未编译：`raw/Embedded_System/SCM/` 3 篇（HAL 库、STM32+ESP8266 入门/进阶）

## 跨学科综述

- [[寄存器时钟与分频]] —— 把本页的 clk/reg/always 与微机原理的寄存器、标志、位运算对上

返回 [[_Index_Wiki]]。
