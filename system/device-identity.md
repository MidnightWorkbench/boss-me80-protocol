# 设备身份查询与回复

[规格索引](../README.md) · [USB 识别与封装](../communication/usb-midi.md) · [Roland 数据查询](../communication/roland-sysex.md)

身份查询用于验证 MIDI SysEx 双向通信。USB 枚举先确定接入设备，Identity Reply 再给出 MIDI 身份。它不包含当前音色，也不能代替 RQ1 读回。

## 身份消息

请求 `F0 7E dd 06 01 F7`。广播 dd = `7F`，定向使用已知 Device ID，ME-80 的定向请求为 `F0 7E 10 06 01 F7`。不能把多台设备的回复合并。ME-80 的回复采用 Roland 单字节厂商格式，共 15 B。

| 下标 | 编码 | 验收 |
|---|---|---|
| 0…1 | F0 7E | 通用非实时 SysEx |
| 2 | Device ID | 保留回复中的实际值。广播地址 `7F` 不充当后续设备 ID |
| 3…5 | 06 02 41 | 身份回复与 Roland 厂商 ID |
| 6…7、8…9 | Family、Member | 每对分别为低位 + 128 × 高位，均限 7 位。已识别组合为 385、0 |
| 10…13 | 四个版本字节 | 原样保留。全零不能作为固件版本 |
| 14 | F7 | 无 Roland 校验字节 |

这里的 `01 03 00 00` 是通用身份报文里的两组字段。实际 ME-80 RQ1/DT1 使用 `00 00 00 01` 的型号字段。不能把两者相互替换。[MIDI 协会的通用 SysEx 分类](https://midi.org/midi-1-0-universal-system-exclusive-messages)列出通用消息类别。另见 MIDI Association 的 [MIDI 1.0 详细规范下载入口（1996 年修订版）](https://midi.org/midi-1-0-detailed-specification)。其他厂商可能使用扩展厂商 ID，长度随之变化。

接收时校验请求所在 Cable、包边界、类型、长度、厂商和七位编码。身份不匹配或有歧义时停止后续写入。同一物理设备可通过两条 Cable 回复。设备枚举与当前音色读取各自核对。
