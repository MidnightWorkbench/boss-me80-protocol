# 请求池、缓冲和调度参数

[时钟同步](clock-synchronization.md) · [样本转换](sample-conversion.md) · [异常恢复](stream-recovery.md)

## 请求槽与回调

把请求池容量、允许在途上限和开流时的预排数分开。Windows 参考实现为 OUT 建 32 个槽、初始化并发上限 32，IN 建 10 个槽、初始化并发上限 8。双向启动实际只需本配置的四对。不要把池大小当作延迟目标或 USB 端点要求。其他主机可用不同结构，但须为已提交和正在回收的请求留足独立存储。

每个槽保存方向、会话号、序号、占用状态、底层请求、完成上下文、数据缓冲、包数和描述符数组。底层请求可预建复用，提交前清上次状态，设置回调和对应方向上下文。完成通过该上下文找回父流及原槽。两方向独立计数。以下为可移植的所有权规则。

```text
reserve(pool):
    lock(pool)
    if pool.draining or pool.active >= pool.limit: unlock; return unavailable
    slot = firstFreeFromCursor(pool)
    if absent(slot): unlock; return unavailable
    slot.token = (session, direction, nextSequence(), freshGeneration())
    slot.state = busy
    pool.active += 1
    advanceCursorWithWrap()
    token = immutableCopy(slot.token)
    unlock(pool)
    return slot, token

complete(slot, token, result):
    if not atomicTryClaim(slot, token, busy -> completing): return
    try:
        if currentSession(token) and not slot.pool.draining:
            classifyAndSchedule(result)
    finally:
        afterConsumersFinish: settle(slot, token)

settle(slot, token):
    lock(slot.pool)
    if slot.token == token and slot.state == completing:
        slot.state = free
        slot.pool.active -= 1
        if slot.pool.draining and slot.pool.active == 0: signalDrained(slot.pool)
    unlock(slot.pool)
```

提交时把令牌值复制到请求，不能在回调时从可能已复用的槽重建。原子操作在同一临界区比较完整令牌与 busy 状态，再置 completing。需要等待消费者时异步结算，不能在回调中阻塞。开始排空时在同一锁下禁止新预留，若 active 已为零则直接完成。槽的会话号、提交序号与返回的令牌一起核对，防止迟到完成释放已复用的槽。预留后提交失败且确认未移交后端时也走同一完成权和结算路径，不单独减计数。提交可能立即完成，在调用前先发布所有权。不要在等待 I/O 时占住池锁。完成中先补交再释放原槽的实现需留出周转槽，或先转移有效数据再回收。资源不足时停下并报告，不能覆盖在途缓冲。

## 包描述符与游标

每组描述符的逻辑三元组为 Offset、Length、Status。Windows 请求中三者各为 32 位，步长 12 B，位于主机内存，不发往设备。Offset 从本组载荷首字节起算。IN 提交时按容量给出偏移，完成后 Length 为实际长度。OUT 使用[累计边界](clock-synchronization.md#按总量分包)生成紧凑偏移和计划长度。完成后按后端约定记录实际量，不能把请求总长当作每包长度。

- K 包、单包预留 C 字节时，IN 申请 K × C 字节和 K 份描述符。ME-80 的 C 为 56。第 j 包从 j × C 开始按实际长度读取。24 包为 1,344 B，80 包为 4,480 B，均未计描述符和对象开销。
- 先校验序号、包数和状态。用宽整数计算 end = offset + length，拒绝越界、重叠、非完整帧和超容量。IN 的预留间隙不属于样本，不能按实际长度累加后反推后一个预留位置。OUT 末边界须等于已准备的有效传输字节数。
- 音频环以完整帧为单位。读写累计游标分别为 r、w，容量 H > 0，约束 0 ≤ w−r ≤ H，读位置 r mod H，写位置 w mod H。跨尾部拆成两段，分别复制后再提交游标。用单调计数或额外占用位区分空和满。消费端不足时显式填静音并计欠载，采集端无空间时报告溢出并分段。两者都不能通过连续性验收。
- 排队覆盖时间为每方向在途包数除以每秒微帧数。环内等待约为 (w−r)/R 秒。只有处于不同缓冲阶段的帧才能相加，不能把输入与输出并行队列简单相加作为往返延迟。用回环标记测实际延迟和漂移。

## Windows 主机参数表

以下为主机共用的计算数据。ME-80 使用 44,100 Hz。表内其他速率、数值分支和声道布局不能外推为设备支持能力。每条速率记录按 7 个连续有符号小端 int32 保存，顺序为 rate、f1、f2、f3、0、f5、0。下表以十进制给出非固定列，f1、f2 参与[两项延迟的计算](windows-host.md#两项延迟的计算)。其余字段的用途未全部确定。

| rate | f1 | f2 | f3 | f5 |
|---:|---:|---:|---:|---:|
| 32000 | 90 | −64 | 3 | 23 |
| 44100 | 94 | −88 | 2 | 17 |
| 48000 | 97 | −96 | 2 | 16 |
| 88200 | 110 | −176 | 1 | 10 |
| 96000 | 112 | −192 | 1 | 9 |
| 176400 | 139 | −353 | 1 | 6 |
| 192000 | 145 | −384 | 1 | 6 |

两张乘数表共用从 0 起算的配置索引，和速率表行号无关。索引须在 0…8。保留末项是为了说明边界，不能用零作除数。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| m | 1 | 1 | 1 | 2 | 2 | 3 | 4 | 6 | 10 | 0 |
| D | 3 | 4 | 5 | 3 | 4 | 4 | 4 | 5 | 7 | 0 |

初始化按方向取单包容量，组缓冲尺寸 = 容量 × 每毫秒包数 × m。高速每毫秒 8 包，普通时基为 1。D 决定预排组数。当前双向配置对应索引 5。匹配此表不足以证明更换索引可在真实设备上安全工作。

## 四整数计算

输入为正速率 R、模式标志 flag 和上表索引。按自上而下首次命中选基数 b。该计算生成主机内部四个整数。Windows ASIO 层据此[调整宿主缓冲范围](windows-host.md#宿主缓冲范围)。不能用原始四项替代端点容量、实际音频帧数或应用选定的缓冲大小。

| 条件 | flag 为 0 | flag 非 0 |
|---|---:|---:|
| R ≤ 44100 | 144 | 96 |
| R ≤ 48000 | 160 | 112 |
| R ≤ 88200 | 288 | 208 |
| R ≤ 96000 | 320 | 224 |
| R ≤ 192000 | 672 | 464 |
| R > 192000 | k=34 | k=24 |

最后一行仅给系数。对正数执行以下整数运算。先向上取整到整数，再对齐到 16 的倍数，已对齐时不再增加 16。

```text
if R > 192000:
    t = (k * R + 9999) div 10000
    b = ((t + 15) div 16) * 16
assert m > 0
a = b * m
result = [a, a * (64 div m), a, a]
```

64 div m 先舍去余数，不能化简成第二项恒为 64b。复现时乘加先用宽整数，拒绝超出原有有符号 32 位计算范围的中间量，不依赖溢出行为。

## 分段缓冲的内核视图

Windows 的段描述符与等时包描述符用途不同。对于每段半区大小 B 和元素宽度 W，先保存 B 及 2B。按段号 h 从零起算，设置 start = base + h × W × 2B，end = start + W × 2B，记录 W 和初始游标 0。end 指向段末后一字节。下段接续此前的 end。初始化前检查段数、总长和所有乘加，送出前清空需初始化的输出段。与[宿主双缓冲](windows-host.md#平面双缓冲)对照时先核对段序与方向，不把段的起点当作 USB 包起点。

## 独立控制环

Windows 另有批量控制请求路径，以 32 位字为单位。容量 0x2800 个字，即 40,960 B。字节游标均须按 4 对齐。depth = (end − start) / 4，负时加容量，free = 容量 − depth。余量谓词为 free > 4，批量提交另检查待处理字数是否达到对应配置字右移两位的门槛。管道空闲、余量、待发门槛分别判断。这一控制环与音频帧环、等时请求池各有自己的单位，不能把控制环的容量、阈值或回绕常数用于音频分包。
