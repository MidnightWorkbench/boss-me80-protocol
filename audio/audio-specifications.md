# ME-80 音频接口规格与路由控制

[音频目录](README.md) · [系统字段](../memory/me80-address-map.md#系统字段) · [USB 音频控制](usb-control.md)

## 官方音频规格

🔵 电气规格依据 [BOSS 产品资料](https://www.boss.info/us/products/me-80/)及 ME-80 用户手册。数字传输格式见[采集规格](audio-stream-analysis.md)。

### 转换器与连接器

- **AD**　24 位，采用 Roland/BOSS 的 AF（Adaptive Focus）技术提高信噪比。
- **DA**　24 位。
- **标称采样率**　44.1 kHz。
- **接口**　USB B 型设备端。

### 模拟端口和供电

标称电平是接口基准，不能直接换算为 USB 峰值。0 dBu 为 0.775 Vrms。

| 插孔 | 电平、阻抗 | 行为 |
|---|---|---|
| GUITAR INPUT | −10 dBu、1 MΩ | 6.35 mm，进入[吉他效果链](../effects/effects.md#效果链和三处延迟) |
| AUX IN | −20 dBu、27 kΩ | 3.5 mm 立体声，音源端调音量，可在两类模拟输出听见。未证明会混入 USB 录音 |
| Gt. AMP OUTPUT L/MONO、R | −10 dBu、2 kΩ，建议负载 ≥10 kΩ | 6.35 mm，单声道只接 L。若同时插入耳机口，本输出也受到下述模拟处理 |
| REC OUT/PHONES | −10 dBu、44 Ω，建议负载 ≥16 Ω | 3.5 mm 立体声，插头插入即自动开启内部吉他音箱模拟。做回录比较必须记录插头状态 |

面板 OUTPUT LEVEL 控制上述两类模拟输出，不属于音色字段。接好后降低音量，先开 ME-80，等保护期数秒后开音箱，关机反向。机身 POWER 长按数秒。主机使用 PSA 系列适配器或六节 AA，手册列 200 mA，碱性约 7 小时、碳锌约 2 小时，低电量指示闪烁。USB 已枚举不代表能靠 USB 供电。自动关机见[全局设置](../system/panel.md#全局设置)。

### 音频信号路径

方向统一从 USB 主机看。普通路由下，吉他由 GUITAR INPUT 进入效果链。主机回放经 OUT `0D` 混入效果链之后。回录走 IN `8E`，吉他取样点由 DRY REC 选择，是否混入电脑回放由 LOOPBACK 选择。DIRECT MONITOR 控制吉他声能否到达两类模拟输出。详见[端点表](../communication/usb-midi.md)。

## 回环与效果处理

同一段电脑音频经普通回放和 REC 试听进入不同的信号路径。

| 目标 | 选择什么 |
|---|---|
| 录吉他干声或湿声 | 用 USB DRY REC 选择效果链之前或之后的取样点 |
| 录下电脑伴奏 | 普通模式开启 LOOPBACK。回环的电脑音频不经过吉他 OD/DS 和 DELAY |
| 用同一段干声试听多个音色 | 进入 Editor 会话，使用 REC 试听。要从同一 USB 连接取得处理结果，见[分段 Reamp](usb-reamp.md) |

样本是否连续另查[播放与回录](audio-stream-analysis.md#播放与回录)。

## 面板设置

这四项是全机共享的系统设置，不随 Bank 或 Patch 分别保存。软件能否临时更改与断电保持是不同问题。具体命令与适用值见[四项音频控制](usb-control.md)。

下表按七段显示转写，末位为数字。

| 面板项目 | 显示值 | 控制什么 |
|---|---|---|
| USB DRY REC | `r0` 湿声，`r1` 干声 | 送往电脑的吉他声是否经过 ME-80 效果链 |
| USB LEVEL | `L0`–`L9` | 电脑回放混入效果后声音的电平，共十档 |
| USB LOOPBACK | `b0` 关闭，`b1` 开启 | 是否将电脑回放再送回电脑 |
| USB DIRECT MONITOR | `d0` 关闭，`d1` 开启 | 是否把 ME-80 的声音送到 REC OUT/PHONES 和 Gt. AMP OUTPUT。手册标注上电时开启 |

手册的保存流程为进入 MANUAL，按 EDIT 逐项选择，用 BANK ▼/▲ 改值，按 WRITE 写入记忆。明确需要持久保存时才执行 WRITE。

USB 样本的容器宽度和排列按[音频流格式](audio-stream-analysis.md)处理。四项设置的控制路径与判据见[软件控制](usb-control.md#选择控制路径)。

[返回音频输入输出](README.md) · [协议总目](../README.md)
