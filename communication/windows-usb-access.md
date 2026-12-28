# Windows 临时接入与释放

[原始 USB 环境](windows-usb-setup.md) · [通信基础](README.md) · [设备接口](usb-midi.md) · [启动音频](../audio/audio-stream-analysis.md#windows-采集的启动与停止)

适用范围为 Windows 11 x64、[指定版本的 UsbAssist 和 libusb](windows-usb-setup.md)。独占期间关闭模拟器、原厂编辑器和其他占用该设备的程序。目标是临时取得 WinUSB 访问权，退出后核对原绑定。

## 主机前提

已有可用 WinUSB 绑定时跳过代理，直接用 libusb 核对实际设备和端点。临时代理的路径推导限单根 Hub、单台 ME-80 直连。多根集线器、外接 Hub、多台 Roland、设备被占用或代理已存在时停止自动重定向。

## 选择唯一设备

1. 用 `pnputil.exe /enum-devices /connected /deviceid` 分别枚举 `USB\VID_0582&PID_0178` 和 `USB\VID_18D1&PID_D400`。命令行中的设备 ID 用引号包住。真实目标应恰好一个，代理应为零。记录完整实例 ID、驱动包、服务及问题码，用 /instanceid 加 /relations /services 核对原绑定。无已绑定服务也记录这一状态，不要硬编码原服务名。
2. 用 `pnputil.exe /enum-devices /connected /class USB /interfaces` 枚举 USB 类接口，取 `\\?\USB#ROOT_HUB` 开头的接口路径。要求根 Hub 路径唯一，且其设备实例须在上一步的父子关系中。取真实 ME-80 实例 ID 末段最后一个 `&` 后的十六进制数作为候选直连端口，限 1…255。不能只凭后缀识别设备。
3. 以访问 0、共享读写、OPEN_EXISTING 打开根 Hub。取 4096 B 清零缓冲，开头置小端 uint32 端口号，DeviceIoControl 的查询码 `0x220448`，同缓冲收发。返回至少 35 B。按零基下标，12…15 必须是 `82 05 78 01`，23 为 2（High Speed），31…34 为 `01 00 00 00`（已连接）。记录 22 的当前配置，关闭 Hub 句柄。配置值为 0 时仍按实际连接状态判断。

## 临时会话

检查通过后只请求已核对的物理目标。控制设备路径为 `\\.\UsbAssist`。Windows CreateFileW 参数为访问 `0xC0000000`、共享 0、创建方式 CREATE_ALWAYS（2）、属性 `0x80`。它是控制设备句柄，不是文件输出路径。

向该句柄提交 DeviceIoControl `0x229808`。输入为 24 B，按小端无填充 `<HHI8sII` 打包，输出长度 0。真实 VID `0582`、PID `0178` 各 2 B，总线号 1 占 4 B，路径占 8 B（直连端口放第一个字节，其余为零），最后两个 32 位字段均置 1。该布局限上述版本和拓扑。

- 保持句柄存活。代理建立和撤销均可按 250 ms 轮询一次，最多 40 次，超时执行清理。要求出现唯一代理节点，服务为 WinUSB，实例后缀和原设备一致。代理只用于主机识别。USB 描述符仍是 0582:0178。
- 初始化 libusb，按真实 VID/PID 打开，核对实际端点。纯 MIDI 只声明 IF3，GET_INTERFACE 为 `81 0A 00 00 03 00 01 00`，期望 1 B `00`。音频与 MIDI 同时运行时按[音频时序](../audio/audio-stream-analysis.md#windows-采集的启动与停止)共用同一设备句柄。
- [USB MIDI](usb-midi.md) 用 Cable 0。经 `03` Bulk OUT 发一条 RQ1 共 24 B，发送超时可取 800 ms。`84` Bulk IN 每次最多读 512 B，按实际返回长度跨读组帧。接收窗口按[事务规则](transactions.md#连接和读取)配置。

**释放与恢复**　所有退出路径先停传输、等回调、释放接口，关闭 libusb 设备和上下文，最后关闭 UsbAssist 控制句柄。按相同轮询上限确认原实例和接入前记录的绑定回归、代理消失。若未恢复，记录状态再排查占用或连接，停止自动重试。恢复原绑定不代表原驱动已修好。

## 首次只读查询

按[设备身份](../system/device-identity.md)确认目标后，发 [RQ1](roland-sysex.md#1-帧格式) 到 `10 00 00 00`，长度 `00 00 00 0A`。Device ID 为 `10` 时完整 MIDI 请求为 `F0 41 10 00 00 00 01 11 10 00 00 00 00 00 00 0A 66 F7`。接收端核对 Cable、设备、型号、地址、校验和及 24 B DT1 总长，按[系统字段](../memory/me80-address-map.md#系统字段)解析 10 B 数据。不能用某一套预设值判定设备是否正常。

**失败分界**　代理没建立时不要调 MIDI 超时。已有系统回包而没有录音，先查等时启动。IN 连续而回放标记缺失，检查 LOOPBACK 和发送节奏。
