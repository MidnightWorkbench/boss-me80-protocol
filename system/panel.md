# 面板操作、系统设置与调音器

[功能索引](../manual-findings.md) · [系统区字节](../memory/me80-address-map.md#系统字段)

🔵 面板操作依据 ME-80 用户手册，应用行为对应 Tone Studio 1.1.3。面板操作、软件命令和设备回读的适用范围分别说明。

## 操作上下文

同一按键的含义取决于当前状态。短按 MEMORY/MANUAL 在绿灯 MANUAL 与红灯 MEMORY 之间切换。面板 Ed、软件 Editor 会话、调音器和录放路由各有自己的状态，不能从一盏灯推导全部状态。

| 起点 | 输入 | 应观察的结果 |
|---|---|---|
| MANUAL 或 MEMORY Edit | 数字踏板 1、2、3、4 | 依次切换 COMP/FX1、OD/DS、MOD、DELAY。指示灯反映开关，定时或循环时另看闪烁 |
| 同上 | BANK ▼ / AMP、BANK ▲ / EQ、CTL / REV | 分别切换 PREAMP、EQ/FX2、REVERB。第八个效果开关为表情踏板尖端。NS 用 [EDIT 组合键](../effects/effects.md#效果链和三处延迟) |
| MEMORY | BANK ▼ / ▲ 后选数字 1–4，或同 Bank 直接选数字 | 按下表 H 档解释。重复踩当前数字还可能控制[定时](../controller/phrase-loop.md#踏板定时)或[循环器](../controller/phrase-loop.md#实体基准) |
| MEMORY | 按住 EDIT 转待查旋钮 | 短时显示已存的实际参数值，物理位置吻合时左右调音指示同时亮。释放后再按 n 档判断接管。不要把这项查看动作当作一次修改 |
| MEMORY | 单按 EDIT | 显示 Ed，踏板变为逐项控制。未保存的修改可能随换音色或断电丢失 |
| MEMORY | CTL 按钮或踏板 | 按钮配置、踏板执行。见[分配与显示](../controller/ctl-assignment.md#面板行为) |
| MANUAL | 单按 EDIT 逐项循环，用 BANK ▼ / ▲ 选择 | 编辑全局项目。WRITE 保存全局设置。具体现场值在修改前先记录 |
| 普通模式 | 长按 MEMORY/MANUAL 至少两秒 | 进入调音器，看下节退出条件 |

## 全局设置

按[系统字段](../memory/me80-address-map.md#系统字段)定位参数。菜单顺序不代表地址次序，单项可读不保证可写。

| 菜单 | 面板行为 | 控制证据 |
|---|---|---|
| Knob | n0 立即跳到物理值，出厂默认。n1 转过存值才接管 | knob_mode。验证例：音色值 70，旋钮从 10 转到 20，n1 应保持原值 |
| USB LEVEL → DIRECT MONITOR → LOOPBACK → DRY REC | [L、d、b、r 的全部档位](../audio/audio-specifications.md#面板设置) | [三项系统写入与 EP0 监听](../audio/usb-control.md)。d1 上电开启，读完整系统块也不能据此还原现场 d 档 |
| MIDI channel | c1…c9 对应 1…9，c.0…c.6 对应 10…16 | usb_midi_ch。原厂界面值按十进制 0…15 转为线上 00…0F。例 c.0 → 09 → CC 状态 B9，c.6 → 0F → BF。与 Cable 无关 |
| Tuner Output | t0 静音，t1 输出直达声，表情踏板调节音量 | tuner_mute。适用于音箱与耳机输出。USB 录音点另验 |
| Bank | H0 先显示目标 Bank，踩编号才提交。H1 踩 Bank 或编号即切换 | patch_change_mode。H0 下要区分待选 Bank 与当前发声槽 |
| MEMORY → MANUAL | m0 按面板旋钮位置接管，m1 保持 MEMORY 设置并允许逐项开关 | manual_change_mode。与 [MANUAL 快照](../memory/me80-address-map.md)的关系未逐档测 |
| Auto Off | o0 禁用，o1 开启，出厂默认。约十小时没有演奏或操作后关机 | auto_off_switch。USB 轮询能否阻止关机待测 |

## 调音器

单根空弦，显示最近音名及升号，偏低或偏高看两侧指示，同时亮表示调准。主手册说按任一踏板开关退出，培训指南另列 EXIT。调音期间效果旁通。不要把旁通、静音或踏板位置变化当作切换音色。

**基准音**　调音时用 EDIT 调 A4，35…45 表示 435…445 Hz，超过上限绕回 435，约两秒不按回到调音显示。出厂 440，设置自动保存，无需 WRITE。系统区 `10 00 00 09`，1 B。基准 Hz = 435 + 原值，反向减 435。有效范围 `00…0A`，`05` 对应 440 Hz。

**软件事件**　🔵 向 [running_mode](../memory/me80-address-map.md#命令区) `7F 00 00 02` 写 1 B，`02` 打开调音器，`00` 退出。原厂应用调整基准时先重启 300 ms 延时计时器再写基准。另一个 300 ms 计时器在第一、二次触发时依次发送 `00`、`02`。这是应用时序，设备的最短间隔未知。

按 [SysEx](../communication/roland-sysex.md) 校验 `tuner_single_mode_pitch` 事件，要求地址 `7F 00 05 00`、DT1 数据恰为两字节。

1. 首字节 `0C` 时清空音名和箭头，表针归中，忽略后字节。`00…0B` 依次 C、C♯、D、D♯、E、F、F♯、G、G♯、A、A♯、B。无八度信息。
2. 第二字节按十六进制解出整数再减 **十进制 50**。偏差 d 小于 −3 时选左箭头，大于 3 时选右箭头，−3…3 两箭头同时亮。软件表针目标角度 d × 40 / 50 度，动画未结束时可忽略新的转角。标尺按十位分档，箭头和标尺的高亮门槛不同。超出表盘 ±50 或未知音名保留原始数据，等待验证。

⚪ 设备的音高事件更新率和面板阈值是否与软件相同尚未确认。

## 校准与复位

以下操作由实体面板执行，未确认对应的 USB 命令。

- **踏板校准**　无法完全静音或脚尖开关不可靠时才考虑。MANUAL 按住 EDIT 踩 DELAY，Pd → Up。脚跟到底、松脚后 WRITE，出现 dn。脚尖到底、松脚后 WRITE。闪屏则重做该端。BANK 调脚尖触发力度 1…9，越小越轻，出厂 5。WRITE 保存。CC16 能走满 0…127 并不能证明脚尖触发正常。
- **Factory Reset**　会覆盖用户音色、基准音、旋钮响应等设置，保留踏板校准。MANUAL 按住 EDIT 踩 MOD 进入，第一次 WRITE 后调音指示闪，第二次 WRITE 执行，闪屏期间不能断电。🔴 中英文主手册均记 FA，培训指南第 10 页写 FR，以设备实际显示和型号匹配的手册为准。不要把[当前音色初始化](../memory/patch-operations.md#初始化)、脚踏校准和全机复位混用。
