# 效果器类型、参数范围与旋钮功能

[规格索引](../README.md) · [完整 71 B 表](../memory/patch-layout.md) · [CTL](../controller/ctl-assignment.md)

每个效果先查开关，再查类型，再按该类型解释固定位置的参数。下文 **类型码用十进制从 0 起算**，手册通常从 1 编号。带 + 的偏移为十六进制。旋钮从左到右固定编号，— 表示当前类型不使用或没有明确的独立功能，仍保留原值。

原始偏移、类型码范围、数值上下限和单项写入条件统一查 [71 B 字段表](../memory/patch-layout.md#全部字段)。下文按类型解释各旋钮。NS 阈值为 0 时关闭，PEDAL FX 的连续位置由踏板事件报告。

八个开关 0 为关、1 为开。模块关闭后仍保留参数。按[显示换算](display-values.md)解读，不能直接写入百分比、面板刻度或毫秒。

## 效果链和三处延迟

🔵 下面按吉他到音箱的信号顺序列出各级。地址偏移顺序见[音色字段表](../memory/patch-layout.md#全部字段)。

```text
GUITAR INPUT → PEDAL FX → COMP/FX1 → OD/DS → PREAMP → NS
             → FOOT VOLUME → MOD → EQ/FX2 → DELAY → REVERB → 输出
```

- **辅助延迟**　[MOD](#mod) 和 [EQ/FX2](#eqfx2) 都能选 DELAY，具体档位、范围和步长见对应表。两处都在[独立 DELAY](#delay)前，REVERB 在其后。辅助延迟只能在该模块让出当前算法时使用。可比较短回声，但不能假定原来的 Chorus、EQ 或主 DELAY 算法都能同时保留。
- **NS 操作**　按住 EDIT，用 BANK ▼ / ▲ 调整门限，读 [ns_thresh](../memory/patch-layout.md#全部字段)。NS 不占用独立踏板开关。
- **弱信号**　NS 太高会切掉轻拨音。比较时固定门限与踏板位置，先排除噪声抑制和音量踏板造成的静音。

## COMP/FX1

| 码 | 类型 | +20 | +21 | +22 |
|---:|---|---|---|---|
| 0 | COMP | SUSTAIN | ATTACK | LEVEL |
| 1 | T.WAH UP | SENS | TONE | PEAK |
| 2 | T.WAH DOWN | SENS | TONE | PEAK |
| 3 | OCTAVE | −1 OCT | −2 OCT | DIRECT |
| 4 | SLOW GEAR | SENS | ATTACK | LEVEL |
| 5 | DEFRETTER | SENS | TONE | LEVEL |
| 6 | RING MOD | FREQ | D.LEVEL | E.LEVEL |
| 7 | AC SIM | LOW | HIGH | LEVEL |
| 8 | SINGLE → HUM | LOW | HIGH | LEVEL |
| 9 | HUM → SINGLE | LOW | HIGH | LEVEL |
| 10 | SOLO | LOW | HIGH | LEVEL |

COMP 兼有限制强峰和维持延音的作用。T.WAH 随拨弦力度向上或向下扫频，PEAK 控制强度。OCTAVE 的前两钮分别混入低一、低二八度。SLOW GEAR 的 ATTACK 是渐强到峰值的时间，DEFRETTER 模拟无品，RING MOD 的 FREQ 控制内部振荡器。DIRECT / D.LEVEL 为直达声，E.LEVEL 为效果声。AC SIM 模拟木吉他，两个拾音器模式改变单、双线圈音色取向，SOLO 可叠加 OD/DS 和 PREAMP。

## OD/DS 与 PREAMP

两组参数位置在切换类型后保持不变。表中的音色参照用于识别模型，不定义内部 DSP 算法。

| 模块 | 码与类型 |
|---|---|
| OD/DS | 0 BOOST、1 OVERDRIVE、2 T-SCREAM、3 BLUES、4 TURBO OD、5 DISTORTION、6 TURBO DS、7 METAL DS、8 CORE、9 FUZZ、10 OCT FUZZ |
| PREAMP | 0 AC、1 CLEAN、2 TWEED、3 CRUNCH、4 COMBO、5 LEAD、6 DRIVE、7 STACK、8 METAL |

- OD/DS 按表中顺序参照增益提升（培训指南称 FB-2）、OD-1、TS-808、BD-2、OD-2 Turbo、DS-1、DS-2 Turbo、MT-2、ML-2、Big Muff、Octavia。最后一种叠加高八度。DRIVE 控失真，TONE 控明暗，LEVEL 控输出。
- PREAMP 中 AC 适合带拾音器的木吉他，CLEAN 尽量少染色，TWEED 参考 Bassman，CRUNCH 与 DRIVE 是 Advanced，COMBO 参考 AC30，LEAD 参考 Boogie Mk，STACK 参考 Marshall 1959 第一输入，METAL 参考 Uberschall。AC 不是 AC SIM。GAIN 和 LEVEL 分别调前级失真和总电平。
- OD/DS 依次为 `+23 DRIVE`、`+24 TONE`、`+25 LEVEL`。切换 PEDAL FX 的 OD/DS 控制时，踏板位置另看 CC16。
- PREAMP 依次为 `+2C GAIN`、`+2D BASS`、`+2E MIDDLE`、`+2F TREBLE`、`+30 LEVEL`。NS 阈值另在 `+39`。

## MOD

| 码 | 类型 | +26 | +27 | +28 |
|---:|---|---|---|---|
| 0 | PHASER | RATE | DEPTH | RESONANCE |
| 1 | FLANGER | RATE | DEPTH | RESONANCE |
| 2 | TREMOLO | RATE | DEPTH | E.LEVEL |
| 3 | CHORUS | RATE | DEPTH | E.LEVEL |
| 4 | VIBRATO | RATE | DEPTH | E.LEVEL |
| 5 | PITCH SHIFT | PITCH | D.LEVEL | E.LEVEL |
| 6 | HARMONIST | KEY | HARMONY | E.LEVEL |
| 7 | ROTARY | RATE | DEPTH | E.LEVEL |
| 8 | UNI-V | RATE | DEPTH | E.LEVEL |
| 9 | DELAY | TIME | FEEDBACK | E.LEVEL |
| 10 | OVERTONE | UPPER | LOWER | D.LEVEL |

PHASER、FLANGER 末钮调谐振。TREMOLO 是音量调制，VIBRATO 是音高调制。CHORUS 与 HARMONIST 的直达量固定。HARMONIST 以单音为输入，PITCH SHIFT 跨上下各两八度。ROTARY 为立体声旋转音箱，UNI-V 为旋转感调制。OVERTONE 可处理和弦，前两钮分别混入高、低八度。

MOD DELAY 的 TIME 用 `+26`，显示 10–600 ms，步长 10 ms。独立 DELAY 的 TIME 用 `+29`。见[刻度与反算](display-values.md)。

## DELAY

默认 `+29 TIME`、`+2A FEEDBACK`、`+2B E.LEVEL`。数值按当前类型解释。

| 码 | 类型 | 面板范围或例外 |
|---:|---|---|
| 0 | 1–99 ms | 时间步长 1 ms |
| 1 | 100–600 ms | 时间步长 10 ms |
| 2 | 500–6000 ms | 时间步长 100 ms |
| 3 | ANALOG | 30–400 ms |
| 4 | TAPE | 30–400 ms |
| 5 | MODULATE | 30–400 ms |
| 6 | REVERSE | 300–4800 ms，第三钮调直达与效果比例 |
| 7 | CHO + DELAY | 10–990 ms，叠加固定立体声 Chorus，不能独立调这个 Chorus |
| 8 | TEMPO | 第一钮选节拍分割，踏板控制速度 |
| 9 | TERA ECHO | 第一钮调延续长度，第二钮调衰减。无普通 DELAY 的毫秒映射 |
| 10 | PHRASE LOOP | 第一、二钮不用，第三钮为循环音量。不假设 USB 能控制录制。见[机内循环状态](../controller/phrase-loop.md) |

前三种 TIME 显示依次按 1、10、100 ms 计数。例 120 ms 显示 12，500 ms 在第三档显示 5，6000 ms 显示 60。长短范围重叠时先看 TYPE。ANALOG 较柔和，TAPE 带漂移，MODULATE 对重复声加合唱，REVERSE 反向回声。OVERTONE 与 TERA ECHO 分别见培训指南的 MO-2、TE-2 参照。

PHRASE LOOP 不使用前两颗旋钮。TEMPO 的分割与 `+3D/+3E` 的对应关系未确认。

## EQ/FX2

| 码 | 类型 | +31 | +32 | +33 | +34 |
|---:|---|---|---|---|---|
| 0 | PHASER | — | RATE | DEPTH | LEVEL |
| 1 | TREMOLO | — | RATE | DEPTH | LEVEL |
| 2 | BOOST | — | DRIVE | TONE | LEVEL |
| 3 | DELAY | — | TIME | FEEDBACK | LEVEL |
| 4 | CHORUS | — | RATE | DEPTH | LEVEL |
| 5 | EQ | BASS | MIDDLE | TREBLE | LEVEL |

🔴 BOOST、DELAY 的前两个有效项曾错列在 +31、+32。除 EQ 外五类均从 +32 开始，+31 保留原字节。FX2 PHASER 的 LEVEL 调强度。DELAY 的 LEVEL 调回声量，TIME 范围 10–990 ms、步长 10 ms。

## REVERB 与 PEDAL FX

REVERB 的 `+1F` 为 0 ROOM、1 HALL、2 SPRING。三个类型共用[同一个强度字段](../memory/patch-layout.md#全部字段)。不要把面板上连续的三段合并成一个 0–149 字节。英文手册在两位显示中用无点、右点、双点区分 ROOM、HALL、SPRING。中文表只列 0–49，实际灯点显示尚未确认。

| 码 | PEDAL FX 类型 | 踏板作用 |
|---:|---|---|
| 0 | WAH | 哇音 |
| 1 | VOICE | 人声效果 |
| 2 | +1 OCT | 上移至多一个八度 |
| 3 | +2 OCT | 上移至多两个八度 |
| 4 | −1 OCT | 下移至多一个八度 |
| 5 | FREEZE | 踩下时保持当下的声音 |
| 6 | OSC DELAY | 用踏板联动反馈与时间，产生振荡延迟 |
| 7 | OD/DS | 控制 DRIVE，旋钮定上限 |
| 8 | MOD RATE | 控制 RATE，旋钮定上限 |
| 9 | DELAY LEV | 控制延迟音量，旋钮定上限 |

升降八度三档按单音使用。后三档必须让被控制的效果生效，原旋钮限制踏板能到达的上限。脚尖开关 `+17`、效果类型 `+1E` 和连续位置 [CC16](../controller/midi-events.md) 是三个独立量。PEDAL FX 关闭时大踏板用于音量。

[返回效果调节](README.md) · [协议总目](../README.md)
