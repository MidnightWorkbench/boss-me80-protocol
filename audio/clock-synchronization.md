# 双向等时流的时钟同步

[音频入口](README.md) · [缓冲与请求](buffer-management.md) · [异常与重开](stream-recovery.md)

## 适用范围

以下为 Windows 官方驱动在 ME-80 高速双向录放时的调度逻辑，以及复现这种调度的主机约束。WASAPI 应用提交连续 PCM，底层分包由驱动完成。直接实现时，后端须能为每个 OUT 微帧分别指定长度。仅可给整组字节数的后端不一定能生成相同的包序列。其他平台的实际传输仍须验收。

先区分三种单位。音频帧是同一时刻的两个采样槽，共 8 B。USB 帧长 1 ms，高速下含 8 个微帧，每个 125 µs。此处一个等时包占一个微帧。主机 API 回调大小、采集文件块大小都不能代替 USB 包数。

## 时基与整数进位

设标称速率为 R 帧/秒，在本设备取 44100。每秒 T 个等长调度单位，按毫秒取 1000，按高速微帧取 8000。正整数除法向下取整。每个独立序列持有自己的余数，不能把毫秒余数当作微帧余数。

```text
init(rate, T):
    q = rate div T
    r = rate mod T
    phase = 0
step():
    phase += r
    carry = (phase >= T)
    if carry: phase -= T
    return q + int(carry)
```

init 返回独立的计数器，step 更新该实例。每次开流分别初始化启动和备用实例。从零开始执行 n 步，累计为 floor(n × rate / T)。不能每组都把 phase 清零。启动计数、短包替代和分包边界使用不同的状态。分包边界每组重新从零算，音频素材游标跨组连续。

## 四对预排与反馈

[端点](../communication/usb-midi.md)为 IF2.1 IN `8E`、IF1.1 OUT `0D`。本配置每组 m=3 ms，K=24 包，在途深度 D=4 对。它们是主机参数。每个 IN 包预留 56 B，实际长度由完成结果给出。

1. 清空当前会话的序号、两方向帧号锁存和时钟余数，准备[请求池](buffer-management.md#请求槽与回调)。按 [PCM 布局](sample-conversion.md)准备 44,100 Hz 连续素材。应用无素材时明确发送静音。
2. 开始时使用 init(R,1000)，按 IN、OUT 次序连续预排 D 对，不等第一组完成。每个 OUT 取 m 次 step() 之和。第 k 组等价于 floor((k+1) × R × m / 1000) − floor(k × R × m / 1000)。首四组分别 132、132、132、133 帧。启动提交不指定绝对帧号。
3. 正常双向稳态由 IN 完成驱动。按提交顺序验收整组，调用下文的 countInputFrames。仅在所有包均有效且无需替代时，N = Σ(L[j] div 8) 等于实际帧数。先按 N 生成并补交 OUT，再补 IN。第 i 个 IN 对应第 i+D 个 OUT，前提是未跳组或缩组。12 ms 是该配置下对应请求的起始帧间隔，不是要在回调中再等待的时间。
4. OUT 完成负责状态、帧号与槽回收，不再另补一份播放。单向发送分支才会在 OUT 回调累加计数并续交。不能两头同时为同一批素材推进游标。关闭后重新开流从步骤 1 开始。

正常输入常见 40、48 B，组内顺序不固定。组总量可能为 131 帧，不能硬编码为 132 或 133。不要照抄输入的包长向量，也不要使用[固定满包](playback-buffer.md#固定满包发送)的 56,000 位置率、80 包队列、启动静音或 Reamp 的 next 计数。

## 按总量分包

输入为本组音频帧数 N 和包数 K。K 必须为正，0 ≤ N ≤ 7K。实际提交还须满足后端的组长和非空要求。所有乘法先扩位并检查容量。定义 B[j] = 8 × floor(j × N / K)，j=0…K。

```text
end = 0
for j in 0 .. K-1:
    begin = end
    end = 8 * (((j + 1) * N) div K)
    packet[j] = (begin, end - begin, pending)
assert end == 8 * N
```

相邻边界之差为包长，每包不超过 56 B，全部为完整的音频帧。单包数量是 N/K 的向下或向上取整。输出缓冲按帧序填充，不能用 56 × j 读取紧凑 OUT。N 为零时不推进播放，不把空请求当作静音。有效静音仍携带全零的完整帧。

## 首次帧号与对齐

Windows 的 ASAP 调度允许提交时 StartFrame 留零。只读完成时主机控制器给出的起始帧号，单位为 USB 毫秒帧。首对同序号帧号相同的路径已确认。下述非零差分支是驱动处理逻辑，非零补偿实际效果尚未验证。

驱动在配置的对齐控制值为零时启用对齐。该值不是设备命令。开启对齐时，初始化为“等首个 IN”，另设 outReady=false。不启用时直接进入稳态。双向首次 OUT 成功完成且尚未锁存时，保存 outRef 并置 outReady。首个 IN 成功完成时保存 inBase，转为“等 OUT”。OUT 先到同样适用。未得到 outRef 前按过渡路径生成一组 OUT，再补 IN，保留最初 inBase。只在未进入稳态时检查启动差值。

```text
begin():
    firstInput = true
    outReady = false
    steady = not alignEnabled

onFirstSuccessfulOutput(request):
    if not outReady: outRef = request.startFrame; outReady = true

normalFeedback(group):
    N = countInputFrames(group)
    submitOutputOrStop(K, N)
    submitInputOrStop()

transitionFeedback(group):
    N = countInputFrames(group)
    submitTransitionOutputOrStop(K, N)
    submitInputOrStop()

onInputComplete(group):
    validate(group)
    if steady: return normalFeedback(group)
    if firstInput: inBase = group.startFrame; firstInput = false
    if not outReady: return transitionFeedback(group)
    d = (outRef - inBase) mod 2^32
    if d == 0:
        steady = true
        return normalFeedback(group)
    submitInputOrStop()
    if d > m:
        outRef = (outRef - m) mod 2^32
        return
    steady = true
    if d == m: return
    J = packetsPerMs * (m - d)
    N = countInputFrames(group)
    submitOutputOrStop(J, (N * J) div K)
```

d 为正时先补 IN。大于 m 时本轮少交一组 OUT，下轮再比较，等于 m 时本轮不补 OUT 并回稳态。小于 m 时仅为本次请求改用 J 个包，先按原包数 K 缩放帧数，再按 J 均分。高速配置 packetsPerMs=8，另一时基为 1。驱动的包数系数与计数时基分别选取，移植时须核对 K=m × packetsPerMs。缩组不可永久改变槽容量或后续组长。此处只描述请求生成，不能据此擅自丢弃文件中的相同数量素材。

例如 m=3、K=24、N=133，d=1 时 J=16，发送 floor(133 × 16 / 24)=88 帧。d=4 则本轮只补 IN，剩余 1 ms 留到下一轮用该轮 N 计算。不补 OUT 与提交全零 PCM 的 OUT 不同。

所有分支以同一把调度锁或串行事件队列保护锁存和组号。正常与过渡均只计量一次，过渡分支使用预备素材。任一 OrStop 失败立即退出当前回调的调度路径并进入[停流](stream-recovery.md#连续性与恢复)。缩组只修改当前请求的局部副本，不改变模板 K。复用可变槽时，在取得缓冲失败、构造失败、提交失败和正常退出时都要还原模板，已提交请求自身的 J 保持至完成。启动失败后丢弃本轮差值，绝不以半初始化状态继续。

**回绕保护**　运算按 32 位无符号取模，不能取绝对值。先核实同一设备、同一会话和同一帧号域。反向差可能变成极大正数，不能据此长期停发。第一版主机对非零首差采用[保守重开](stream-recovery.md#连续性与恢复)，不直接启用上述补偿。稳态时钟由实际输入总量维持，非每组重复执行启动差分。

## 异常短包的备用计数

Windows 计数器取每个 IN 描述符的实际字节数除以帧宽。低于整数门槛时才消耗另一套余数。高速下基础帧数为 (R div 1000) div 8，门槛为该数 div 2，本配置为 2 帧。普通毫秒路径基础数为 R div 1000。高速备用速率对本设备由 R − (R div 1000) 得 44056。毫秒路径仍使用 R。

```text
fallback = init(44056, 8000)     # q=5, r=4056, phase=0
countInputFrames(group):
    n = 0
    for packet in group:
        v = packet.actualBytes div 8
        if v < 2: v = fallback.step()
        n += v
    return n
```

余数仅随替代次数推进，不按正常包、组号或墙钟推进。过渡和稳态共用这一备用状态，重新初始化流时清零。该值只补计数，无法重建丢失的输入。整组失败不能走短包估算。原始 USB 主机在采用这一逻辑前仍须检查状态、边界和对齐，第一版直接拒收低于门槛的包。
