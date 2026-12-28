# ME-80 · 通信基础

[协议总目](../README.md) · [证据图例](../README.md#证据怎么读)

怎样从 USB 数据还原消息？如何判断读写、模式切换和异常恢复是否完成？

## 专题

| 文档 | 用途 |
|---|---|
| [Windows 原始 USB 配置](windows-usb-setup.md) | 获取固定版本、核对签名、安装双组件、配置 libusb 并验收 |
| [Windows 官方驱动](../audio/windows-host.md) | 区分 MIDI 端口、系统音频和 ASIO 通道 |
| [Windows 临时连接](windows-usb-access.md) | 核对真实设备、代理与释放状态，区分连接和音频启动 |
| [USB 接口与 MIDI 分包](usb-midi.md) | 查端点、备用设置、Cable、CIN 和跨包重组 |
| [Roland SysEx](roland-sysex.md) | 构造和核对 RQ1、DT1、地址、长度与校验和 |
| [Editor 握手](editor-handshake.md) | 查会话命令，区分主动通知和轮询回复 |
| [读写时序与恢复](transactions.md) | 查回读、超时和失败处理 |

## 关联阅读

[设备身份](../system/device-identity.md) · [MIDI 事件](../controller/midi-events.md) · [地址与命令](../memory/me80-address-map.md)
