# BOSS ME-80 Protocol Reference

An unofficial, developer-oriented specification of the BOSS ME-80, covering USB MIDI, Roland SysEx, effects control, patch management, USB audio streaming, and driver algorithms.

> **There is currently no English edition.** We recommend using an AI assistant to translate the Chinese documentation and explain it in your preferred language. Ask it to keep hexadecimal addresses, byte sequences, and parameter names unchanged.

![BOSS ME-80 front panel with effect controls, footswitches, and expression pedal](assets/boss-me-80.jpg)

*Photo from [BOSS / Roland](https://www.boss.info/us/products/me-80/).*

---

# BOSS ME-80 协议与实现规格

面向开发 ME-80 编辑器、音色库和 USB 录放程序的读者。适用设备为 BOSS ME-80（USB `0582:0178`）。这是独立整理的实现规格，涵盖通信、参数、状态转换和失败处理。原厂软件行为、设备能力和主机策略分别标明。

[按功能查找](#文件目录) · [实现路径](#从任务进入) · [手册功能索引](manual-findings.md) · [标记说明](#证据怎么读) · [维护规则](#维护规则)

## 文件目录

| 主题 | 定义 |
|---|---|
| [通信基础](communication/README.md) | 设备访问、接口与端点、USB MIDI、Roland SysEx、Editor 会话、事务与恢复 |
| [板载记忆与音色文件](memory/README.md) | 地址、音色字段、槽位、保存与排序、备份与 TSL 转换 |
| [效果调节](effects/README.md) | 效果链、类型码、旋钮含义与显示刻度 |
| [音频输入输出](audio/README.md) | 录放、时钟同步、缓冲、样本转换、恢复、全局路由、REC 试听与分段 Reamp |
| [实体控制与事件](controller/README.md) | MIDI 事件、CTL 分配、踏板定时与机内循环 |
| [设备管理](system/README.md) | 身份、版本、面板状态、调音器与全局设置 |

### 从任务进入

- **首次连接**　Windows 先[选择接入方式](audio/audio-stream-analysis.md#选择一种调度方式)。使用[Windows 官方驱动](audio/windows-host.md)时，选择 WASAPI 音频端点或 ASIO 宿主接口。仅原始 USB 路线需要核对 [WinUSB 环境](communication/windows-usb-setup.md)和[设备接入](communication/windows-usb-access.md)。已有 USB 主机访问权时从[端点和分包](communication/usb-midi.md)开始。核对[设备身份](system/device-identity.md)，按[帧格式](communication/roland-sysex.md)读取[当前选择与系统区](memory/me80-address-map.md#地址索引)。
- **编辑效果**　读[当前音色](memory/patch-layout.md#全部字段)，查[效果类型](effects/effects.md)和[刻度](effects/display-values.md)，按[读写事务](communication/transactions.md)改动并复读。临时编辑与保存分开。
- **管理用户音色**　区分[选择与未保存改动](memory/patch-state.md)，先[备份](memory/user-patches.md)，再按[保存及复制](memory/patch-operations.md)或[排序](memory/patch-order.md)处理。存储写入可能立即持久化。
- **录音与回放**　选[信号路径](audio/audio-specifications.md)，设[干湿、回环和监听](audio/usb-control.md)，启动[双向音频流](audio/audio-stream-analysis.md)，生成[发送缓冲](audio/playback-buffer.md)。完整步骤见[从零实现录放](audio/README.md#从零实现录放)。区分[按输入调度](audio/clock-synchronization.md#四对预排与反馈)和存在跳样的固定满包路径。
- **处理已有干声**　[REC 循环试听](audio/player.md)可边听边改音色。要经同一 USB 连接取回湿声，参见[分段 Reamp](audio/usb-reamp.md)。该方法占用 DELAY，保留原 DELAY 的实时湿声回采尚未确认。
- **处理面板操作**　按[通道事件](controller/midi-events.md)更新选择及踏板状态，结合[CTL](controller/ctl-assignment.md)、[循环与定时](controller/phrase-loop.md)和[面板上下文](system/panel.md)解释动作。

## 阅读约定

地址、报文字节、USB 端点号和带 `+` 的偏移用十六进制。长度、数组下标、Bank 和踏板编号用十进制，另有标注时以局部说明为准。B 表示字节。USB IN 指设备到主机，OUT 指主机到设备。IF3.0 表示接口 3 的备用设置 0。MIDI 通道号、USB Cable、设备 ID 和音色编号相互独立。

## 证据怎么读

| 标记 | 适用范围 |
|---|---|
| 🟢 实机 | 在所述条件下确认。传输成功、设备回读、听感和断电保持分别判断 |
| 🔵 参考 | 来自标准、手册、原厂应用或参考实现。主机策略只约束相应实现 |
| 🟡 推断 | 尚未独立确认的解释 |
| ⚪ 未解 | 保留原值或报告未知，不能据此执行写入 |
| 🔴 差异 | 资料或行为有冲突，按所列边界使用 |

## 维护规则

### 规格、实验与测试向量

本目录可独立发布。正文保留实现所需的完整地址、载荷格式、算法、状态、时序和验收条件。区分协议常量、可替换的主机参数和未知项。实验过程、单次读数、测试向量、个人备份和项目计划在发布目录外维护。

### 文档分工

在规格内部按 DRY 原则维护定义。[端点表](communication/usb-midi.md)、[地址表](memory/me80-address-map.md)、[音色字段表](memory/patch-layout.md#全部字段)和[刻度表](effects/display-values.md)各自定义对应数据。操作步骤直接列出所用地址和参数。合并重复讲解时保留这些值，定义变更时同步核对使用处。规格与证据独立维护，两者之间不做去重。

### 离线规格要求

1. 固定字段写清方向、地址、偏移、长度、类型、进制、字节序、单位、合法值与读写条件。重复块给出基址、索引公式、步长和边界。
2. 每项操作写清前提、输入输出、次序、超时、失败判据和恢复边界。涉及写入时说明影响范围与独立回读方法。
3. 发布前只取本目录，换一份合法输入，验证能构造请求、解析回复、判断成败并恢复。检查目录内的文件与章节链接。安装包下载和标准原文可用公开网址，核心实现不能依赖外部文档、源码或测试样例。

## 致谢与参考项目 · Acknowledgments

Thank you to the authors and contributors of the projects below. Your work helped us connect the controls on the ME-80 with the messages it sends and the data in its patch files.

这份规格由我们独立编写。感谢以下项目的作者和贡献者公开分享研究成果。你们的工作给了我们很多启发，也让我们在实机测试时有了具体的对照。

| 项目 | 给我们的启发 |
|---|---|
| [stargazingdave/me-80-patch-editor-tauri](https://github.com/stargazingdave/me-80-patch-editor-tauri) | 对照 SysEx 读写流程、71 字节音色布局和 CTL 分配，理解编辑器如何保存与恢复音色。 |
| [gilgonore/me80-bridge](https://github.com/gilgonore/me80-bridge) | 从 Editor Mode 下的脚踏事件入手，理解如何把 ME-80 的 SysEx 通知转换为 MIDI CC。 |
| [johnsrude/BossToneStudio](https://github.com/johnsrude/BossToneStudio) | 通过 `boss_tsl.py` 读取 Tone Studio 导出的 TSL 文件，把参数名与面板旋钮对应起来。 |
| [CammyBlack02/me80-tone-gen](https://github.com/CammyBlack02/me80-tone-gen) | 用效果类型枚举表核对 TSL 中的数字编码，区分效果类型与开关状态。 |
| [RussianPenguin/BossToneCentralClient](https://github.com/RussianPenguin/BossToneCentralClient) | 通过机型与目录文件的对应关系，找到 BOSS Tone Central 的 ME-80 音色库。 |

在 Android 端，我们还参考了 [kshoji/USB-MIDI-Driver](https://github.com/kshoji/USB-MIDI-Driver) 的端点选择、USB MIDI 事件封装和按 Cable 重组 SysEx 的方法。
