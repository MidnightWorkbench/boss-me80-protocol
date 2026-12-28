# ME-80 · 音频输入输出

[协议总目](../README.md) · [证据图例](../README.md#证据怎么读)

怎样录下干声或湿声？电脑回放能否进入效果链？采到的字节怎样对应左右声道？

## 从零实现录放

先[选择主机路径](audio-stream-analysis.md#选择一种调度方式)，核对[接口和描述符](../communication/usb-midi.md#配置描述符)，再确认[信号路径](audio-specifications.md)与[样本格式](sample-conversion.md)。使用系统音频接口时用应用回调交付 PCM。实现原始等时主机时，依次设计[缓冲](buffer-management.md)、[调度](clock-synchronization.md)和[故障处理](stream-recovery.md)，最后用[回环验收](playback-buffer.md#发送与验收)检查连续性。固定满包的 Reamp 探针有独立起流顺序。

## 专题

| 文档 | 用途 |
|---|---|
| [调度选择](audio-stream-analysis.md#选择一种调度方式) · [中断恢复](stream-recovery.md#连续性与恢复) | 区分 24 包与 80 包路径、短包、超时、故障监视和重开 |
| [Windows 官方驱动与 ASIO](windows-host.md) | 端口识别、通道映射、缓冲大小、平面双缓冲和延迟计算 |
| [时钟同步](clock-synchronization.md) | 毫秒和微帧进位、启动对齐、输入反馈与分包 |
| [缓冲管理](buffer-management.md) | 请求池、环形游标、主机表与尺寸计算 |
| [样本转换](sample-conversion.md) | USB 字节序、整数与浮点、两平台的转换路径 |
| [播放缓冲生成](playback-buffer.md) | 声道布局、插值、量化、分包和连续性验收 |
| [面板设置与信号路径](audio-specifications.md) | 解释干湿选择、回放、回环和直接监听 |
| [USB 音频的软件控制](usb-control.md) | 按目标选择 SysEx 或 USB 控制传输，核对实际声音 |
| [采集文件结构](capture-format.md) | 解析 M80I0001、完整性和起录判据 |
| [REC 与 PLAY](player.md) | 原厂录音、循环试听、播放器格式与控制 |
| [USB 采集](audio-stream-analysis.md) | 启停、排队、连续性、样本布局及 PCM 导出 |
| [纯 USB 分段 Reamp](usb-reamp.md) | 录放命令、路由切换、返回窗口和退出恢复 |

## 关联阅读

[USB 端点与描述符](../communication/usb-midi.md) · [Windows 设备访问](../communication/windows-usb-access.md) · [Editor 会话](../communication/editor-handshake.md)
