# Windows 官方驱动的端口与 ASIO 缓冲

[录放路径](audio-stream-analysis.md#选择一种调度方式) · [主机参数表](buffer-management.md#windows-主机参数表) · [直接监听](usb-control.md#直接监听)

这里描述 Windows 1.0.1 x64 驱动和配套 ASIO 组件。使用系统音频或 ASIO 时，由驱动管理 USB 队列。下面的换算用于解释宿主参数和检查自研缓冲管理。实际可用格式、通道、缓冲区和延迟须由当前打开的宿主查询并验收。WASAPI 的连续回录结果不覆盖 ASIO。

## 端口与协商

| 主机对象 | 名称或特征 | 选择规则 |
|---|---|---|
| 系统录放 | WaveIn、WaveOut | 按[系统音频入口](audio-stream-analysis.md#选择一种调度方式)选择方向和格式 |
| MIDI 输入、输出 | 每个方向均有 ME-80、ME-80 DAW CTRL | 编辑器先选 ME-80，完成[身份核对](../system/device-identity.md)。不能用枚举顺序推断 USB Cable 或通道 |
| 混音拓扑 | ME-80 Mixer | 不按另一对 PCM 通道处理 |
| ASIO 2.0 | ME-80 | 由 ASIO 宿主选择与进程位数相符的驱动。64 位安装包分别提供 x64 和 x86 组件，系统音频端点可见不保证宿主能加载 ASIO |

Windows KS 的 PCM 格式范围模板初值为双声道、16…32 位、44,100 Hz。生成实际范围时可更新最大声道数、最大位数和采样率上下限。范围不保证其中每种组合都可打开。另一个模板的格式标识为 `0x0092`，双声道、16 位、48,000 Hz。它不能证明本设备开放 S/PDIF、AC-3 或 48 kHz。始终检查当前端口协商结果，不能用模板推算 USB 位深。

## 采样率与时钟源

ASIO 打开后先读取当前速率 R。该组件以整数存储，查询时转为双精度。能力检查用严格开区间 R − 0.1 < requested < R + 0.1，单位 Hz。无效数值或端点未就绪时拒绝，边界值也不接受。此版本的检查和设置入口共用同一个比较函数，不在该函数中写入新速率。检查通过只表示与当前配置相符，不表示已切换设备采样率或启动重采样。下层速率查询失败时存在回退至 44,100 的路径，仍须独立检查端点和回调。

时钟源查询只返回一个名为 Internal 的当前源，索引 0。选择入口只接受 0。这里选择的是宿主时钟源，不能由此推断 USB 微帧间隔、物理声道数或设备实际时钟误差。

## 方向与通道映射

按输入和输出分别查询可用总数。宿主申请的记录包含方向和从零起算的通道号。分别核对两种方向的请求数和每条通道号。映射只在当前创建缓冲的周期内有效，设备变化、切换驱动或重建缓冲后重新查询。

通道名称和缓冲定位共用下列组选择逻辑。最多扫描四个组位置。groups 是各位置是否启用的列表，width 是该方向每个启用组的通道数。不能把组数当作本机声道数。

```text
resolve(channel, width, groups):
    require width > 0 and 0 <= channel < reportedCountForDirection
    local = channel
    for slot in 0 .. 3:
        if not groups[slot]: continue
        if local < width: return (slot, local)
        local -= width
    return unmapped
```

本地通道 0、1 的输入名分别为 IN、IN(R)，输出名为 OUT、OUT(R)。组位置 0 不加后缀，其他位置追加空格和括号内的十进制 slot+1。跳过的空组仍占名称编号。不能把右声道标记当作物理插孔的验证。

创建缓冲时按申请列表顺序分别追加输入表和输出表，每项保存 (slot, local)。输入表下标是申请列表内只数输入项的序号，不一定等于原始通道号。两表各有 256 项的映射容量，未映射项不可用。对[逐通道监听](usb-control.md#逐通道编码)先查输入表，再构造设备请求。应用不能取得映射时，不按名称或输出通道猜测。通道查询的在用标志按方向和原始通道号读取，与在申请列表中的顺序分开。

## 宿主缓冲范围

先取[四整数计算](buffer-management.md#四整数计算)的结果 H。驱动的 ASIO 层还会调整这组数。令 g 为打开状态下参与该调整的两组计数之和，不能用申请的通道数、USB 在途深度或面板档位代替。未取得合法计数时直接使用宿主返回的范围，不能假定 g。

```text
require 1 <= g <= 4 and H[3] > 0
ratio = H[1] div H[3]
v = (H[3] * (g + 1)) div 2
step = ((v + 15) div 16) * 16
minimum = preferred = granularity = step
maximum = ratio * step
accept(B) = minimum <= B <= maximum and B mod granularity == 0
```

上式对正数先截断再对齐。g=1 仅做对齐，g=2、3、4 分别按 3/2、2、5/2 缩放后对齐。保持最大值与步长的原整数倍数。检查中间乘加、步长和分配长度，不接受失败查询残留值。B 为每通道每半区的样本数。控制面板 ASIO Buffer Size 指应用可选的最小值，不保证正在使用的 B 就是这个数。修改 Audio Buffer Size 或 Use Smaller ASIO Buffer Size 后重新查询，重新建流前保留原配置。

## 平面双缓冲

ASIO 的缓冲布局按组、通道和半区分开。每组内所有输入通道在前，输出在后。令 I、O 为该组可用输入和输出通道数，W 为宿主每样本字节数。此实现中 W 为 2 或 4，对应通道格式字段分别为十进制 16 或 18。格式字段是枚举值，不可直接当作采样位数。不要用 W 代替[USB 帧宽](sample-conversion.md#线上帧与主机格式)。

```text
span = B * W
payload = (I + O) * 2 * span
allocation = ceil(payload / 64) * 64 + 64
base = alignUp(rawBase, 64)
plane = local if input else I + local
offset = (2 * plane + half) * span
address = base + offset
```

half 只取 0、1。每个半区含 B 个同一通道的连续样本，通道内步长 W。按方向校验 local，要求 offset + span ≤ payload，整个有效区必须落在实际分配范围。对齐的是每组起点，不对每个半区额外插空。上述为驱动内部布局，使用 ASIO API 的应用应直接使用返回的两个缓冲指针，只访问回调指定的半区。

## 半区边界与通知合并

内核维护每个参与者在两半区内的帧游标。以下为双缓冲状态更新分支，B 为已建立的半区帧数，R 为当前采样率。毫秒换算除数 q=floor(R/1000)。每次开流或重开时初始化所有参与者和共享快照，旧会话的延时通知不得推进新游标。内核半区位与下一节宿主回调的 half 分开初始化。要求 B>0 且 q>0。该分支用整数毫秒估计跨界时间，与 USB 调度中的分数进位器分开。

```text
initialize(active):
    for p in active:
        p.cursor = B
        (p.currentBit, p.boundaryMs) = (1, referenceMs())
    (sharedBit, sharedBoundaryMs) = (1, referenceMs())

advance(p, deltaFrames, nowMs):
    require p in active and deltaFrames >= 0
    p.cursor = (p.cursor + deltaFrames) mod (2 * B)
    nextBit = int(p.cursor >= B)
    if nextBit == p.currentBit: return
    elapsedMs = (p.cursor mod B) div q
    boundaryMs = (nowMs - elapsedMs) mod 2^32
    (p.currentBit, p.boundaryMs) = (nextBit, boundaryMs)
    if any(t.currentBit != nextBit for t in active): return
    if nextBit == sharedBit: return
    (sharedBit, sharedBoundaryMs) = (nextBit, boundaryMs)
    if eventRegistered: signal()
```

伪代码按同一会话的串行更新书写。并发实现须同步活动列表、本地更新、共享比较及发布。referenceMs() 和 nowMs 均取驱动参考时钟的 32 位毫秒值。只比较参与本轮的活动项。先更新本地状态，再由最后一个达到一致的参与者发布这次边界。共享半区未变时不重复通知。读写半区和时间戳时须防止拿到来自不同更新的两个值。此算法只看最终半区位。若一次推进跨过多个边界，不能由通知次数还原全部跨界，应另记累计帧和不连续状态。不要把控制环、ASIO 半区和 USB 请求组的回绕混在一起。

## 回调、位置与时间戳

宿主先打开驱动、协商并创建缓冲，再启动。每次启动时将 position 和 half 置 0，用当前宿主毫秒值初始化 stampMs。已在运行时重新启动会先进入停止路径。初始化可在 start 返回前产生第一次回调，所以提交启动前就要准备好缓冲、回调对象和会话标识。

组件的正常通知逻辑如下。B 与上节相同。只有成功取得新的状态，且返回标志与当前半区号不同，才从运行时更新路径调用 notify。首次预调直接调用。更新时取宿主当前毫秒值 hostMs 与驱动参考时钟当前毫秒值 refMs，stampMs = (hostMs + sharedBoundaryMs − refMs) mod 2³²，把共享边界换到宿主时基。两个当前时钟并非原子同时采集，不能据其推断亚毫秒精度。同一通知中使用成对的位置与时间，不能在两个时刻分别采样拼接。

```text
notify():
    position += B
    publishTogether(position, stampMs)
    if callbackPresent: bufferSwitch(half, true)
    half = 1 - half
```

首次回调时 half=0，报告位置已经是 B。后续按 1、0 轮换。位置以每通道样本数累计，不乘通道数和字节宽度。它表示宿主缓冲进度，不证明对应样本已经送达 USB 或模拟输出。

样本位置与时间戳分别以两个 32 位字返回，高字在前。各自按无符号数重建为 high × 2³² + low，不能把两个字直接按小端 uint64 载入。时间戳由 32 位毫秒读数扩位后乘 1,000,000 形成纳秒值，单位变换不提高分辨率。跨毫秒计数回绕时先按同会话的 32 位毫秒数取模差。重开后重建基线。该时间不替代 [USB StartFrame](clock-synchronization.md#首次帧号与对齐)。

停止时撤销运行状态并同步回调。释放缓冲会走停止和清理路径，随后回调指针及 B 清零。检查未打开或尚未创建缓冲的失败结果，不能仅凭停止函数返回就认定全部播放完成。

## 两项延迟的计算

从[同一速率记录和乘数表](buffer-management.md#windows-主机参数表)读取 R、f1、f2、m、D，R 用 Hz。仅对已知有效速率和合法索引使用。内核先给出两项修正量，ASIO 层再分别加上已创建的 B。驱动保存的 B 为零时使用 preferred。速率查表必须精确匹配，不按相邻行插值。无法取得参数时报告未知，不使用过期结果。

```text
first  = f1 - f2
second = ((m * R * D + 500) div 1000) + f2
base = B if B > 0 else preferred
inputLatency  = base + first
outputLatency = base + second
```

加 500 是对正数按千分位取最近整数，半值向上。f2 带符号，相加时两项 f2 抵消。按每通道采样帧解释时，毫秒值为 1000 × 帧数 / R。这是驱动的报告模型，不能代替实测往返延迟。不能把这两项再次叠加到实测值，或把输出延迟写成 USB 帧差。实际通道及延迟数值尚未用 ASIO 宿主动态核对。

## 使用边界

- Audio Buffer Size 默认从左数第六档。面板的档位、宿主可选最小值和实际 B 分别记录。未建立面板档位与内核表索引的一一映射，不用“第六档”推断预排数。出现爆音时先保留当前配置，停止占用后适当增大缓冲或取消较小缓冲选项，再打开同一端口复测。
- 驱动记住的缓冲与监听偏好、运行中的直接监听开关、音色和全局 MIDI 参数各自核对。启用硬件监听时避免宿主再将同一路输入回送到输出。面板偏好不能作为实时监听回读。
- 宿主启动前确认驱动已打开，完成通道映射、缓冲协商和创建。参数不合法、接口被占用或创建失败时不启动。退出时停止回调，等缓冲不再使用后释放，重开时丢弃旧映射。按[连续性与恢复](stream-recovery.md#连续性与恢复)验收。
- 这些计算服务于 Windows 主机。经其他平台直接访问 USB 时，从[双向等时流](clock-synchronization.md)实现输入反馈，不能把 ASIO 的半区大小当作 USB 组长，也无需复刻 Windows 私有控制通道。
