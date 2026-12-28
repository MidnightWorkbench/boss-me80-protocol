# ME-80 手册功能与实现对照

[协议总目](README.md) · [效果链](effects/effects.md#效果链和三处延迟) · [故障判断](#按现象排查)

## 按手册查规格

主机页码对应 ME-80 英文使用说明书的印刷页，合订 PDF 页号加 2。Tone Studio 和培训指南按 PDF 页号。各表链接到本目录的功能规格。软件提供某项操作，不代表设备有同名的 USB 命令。

| 主机页 | 功能与技术入口 | 实现边界 |
|---|---|---|
| 2–4 | [按键、指示灯与旋钮查值](system/panel.md#操作上下文) · [接线、供电和开关机](audio/audio-specifications.md#模拟端口和供电) · [调音](system/panel.md#调音器) | [调音器事件](memory/me80-address-map.md#命令区)的设备上报仍待确认 |
| 5–11 | [九组效果与信号顺序](effects/effects.md) · [数值转换](effects/display-values.md) · [71 B 位置](memory/patch-layout.md) | 类型码、原始值及显示刻度分别处理 |
| 12–13 | [选槽、编辑、保存、另存与取消](memory/librarian.md#面板写入与复制) · [换槽与旋钮接管](memory/patch-state.md) | [存储写入](memory/patch-operations.md)与[排序](memory/patch-order.md)分开处理 |
| 14–16 | [两种定时](#踏板与速度) · [循环与叠录](controller/phrase-loop.md) · [踏板校准](system/panel.md#校准与复位) · [CTL 控制](controller/ctl-assignment.md) | 远程触发循环、校准和全部 CTL 动作尚未确认 |
| 17 | [接入 PC](communication/windows-usb-access.md) · [采集与播放](audio/audio-stream-analysis.md#windows-采集的启动与停止) · [路由控制](audio/usb-control.md) · [MIDI](controller/midi-events.md) | [PC 选槽](controller/midi-events.md#主机发往设备的控制)与 CC 输入能力分开判断。固定满包播放可能跳样 |
| 18 | [全部菜单和复位](system/panel.md) · [全局字段和独立监听](memory/me80-address-map.md#系统字段) | 全局设置与音色参数分开保存。音频设置的掉电保持未确认 |
| 19–20 | [故障判断](#按现象排查) · [电气规格](audio/audio-specifications.md#模拟端口和供电) · [预置寻址](memory/me80-address-map.md#地址索引) | 推荐拾音器类型不属于音色字段 |

| Tone Studio 页 | 功能入口 | 区分 |
|---|---|---|
| 1–2、17 | [安装、升级、选设备、DETAIL、离线](memory/librarian.md#连接与编辑) | 区分原厂驱动与自研程序的 WinUSB 访问 |
| 3–5 | [EDITOR 图形、列表、改名与 WRITE](memory/librarian.md#连接与编辑) · [CTL](controller/ctl-assignment.md) | [设备命令与索引](memory/me80-address-map.md#命令区) |
| 5–7 | [备份、Apply、恢复与文件出入](memory/librarian.md#备份范围与提交判据) · [TSL 转换](memory/tsl-format.md) | Library、设备槽和文件是不同目标 |
| 8–13 | [新建、复制、插入、覆盖、排序、移动、删除、备注和图标](memory/librarian.md#音色库的编辑规则) · [TONE CENTRAL](memory/librarian.md#连接与编辑) | 软件操作不等于存在同名 SysEx |
| 13–16 | [REC 录干声与循环](#弹一次循环试听多个音色) · [PLAY 导入、循环、变速变调](#练琴时的播放器) · [模式帧](audio/usb-reamp.md#录放模式) | 需要湿声文件时另查[分段回采](audio/usb-reamp.md) |

培训指南将效果分为九组，其中八组有独立开关，NS 用门限。指南的音色参照省略了 RING MOD 和 AC SIM。按[类型表](effects/effects.md)编码，不能把参照表的行号用作类型码。

## 弹一次，循环试听多个音色

[REC 录制、播放与关闭窗口](audio/player.md#弹一次循环试听多个音色) · [设备路由与模式帧](audio/usb-reamp.md#录放模式)

普通 PLAY 用于混听，REC 试听可让干声进入效果链，机内 PHRASE LOOP 可录制并叠加乐句。要从同一 USB 连接取得经过效果处理的音频，见[分段回录](audio/usb-reamp.md)。

## 练琴时的播放器

[PLAY 文件约束、列表循环、变速与变调](audio/player.md#练琴时的播放器)

## 切换音色与实体操作

[操作上下文](system/panel.md#操作上下文)说明看到 Ed 或进入 MANUAL 后，原来的换音色踏板为何变成效果开关。查[全局档位](system/panel.md#全局设置)时，先区分 BANK 选中、编号确认和旋钮实际接管。查[调音器](system/panel.md#调音器)时，区分基准音、音高和静音状态。

## 踏板与速度

- [DELAY TEMPO 与通用踩点定时](controller/phrase-loop.md#踏板定时) · [机内循环状态](controller/phrase-loop.md#实体基准)
- **CTL**　见[按音色保存、指示灯优先级和模式](controller/ctl-assignment.md#面板行为)。表情踏板的 FREEZE、OSC DELAY、DRIVE / RATE / E.LEVEL 控制范围及上限见[踏板效果](effects/effects.md#reverb-与-pedal-fx)。
- **电脑反向控制**　参见[PC 选槽及返回事件](controller/midi-events.md#主机发往设备的控制)和[CTL 执行](controller/ctl-assignment.md#演奏时的判据)。不能由设备发出的 CC 直接推出反向控制能力。

## 编辑、连接和音色库

[Librarian 与设备](memory/librarian.md) · [初始化、复制与保存](memory/patch-operations.md) · [音色文件转换](memory/tsl-format.md) · [备份与恢复](memory/user-patches.md)

## 按现象排查

先核对连接和可逆设置。结合声音、灯和设备回读定位问题，修改前保存原状态。

| 现象 | 先核对 | 下一项 |
|---|---|---|
| 无声、音量过低 | 连接、线材、电池、外部设备电源与音量、OUTPUT LEVEL | 调音静音、踏板位置、效果 LEVEL、NS 过高。仅电脑回放弱查 USB LEVEL |
| 耳机没有吉他、电脑仍能录 | 直接监听与调音器输出 | [d 档和 d1 上电行为](audio/audio-specifications.md#面板设置)，不能用系统区未变判定监听正常 |
| AUX 很弱或出现自激 | AUX 查音源电平与带电阻线材 | 振荡先降低相关增益和音量，检查反馈、回环与极短循环 |
| 显示换 Bank 却没换声音 | H0 待编号确认 | 检查是否进入 Ed。用零地址、声音、槽位对照 |
| 踏板或 MIDI 改不了参数 | 目标模块是否打开、脚尖开关、控制上限 | 查通道、控制器号、实际行程和 CTL 分配。校准是最后一项 |
| 乐句不能保存 | PHRASE LOOP 只保留临时乐句 | 不能靠 WRITE 或备份音色保存音频。另录外部音频 |
