# 原始旋钮值与编辑器显示值

[效果类型与旋钮](effects.md) · [字段表](../memory/patch-layout.md) · [音色文件](../memory/tsl-format.md)

## 依据

🔵 适用于 BOSS TONE STUDIO for ME-80 1.1.3 的显示刻度。

这是原厂软件的数值显示逻辑。它不能证明 DSP 的精确时长，也不能直接用于表情踏板 CC16、CTL 目标编号或 BPM 高低位。

## 正反算

先用[效果类型](effects.md)选定字段。只对下表列出的 14 个组合做转换。x 为原始十进制整数 0…99，S 是档数，O 是起点，N 是每档单位。未列出的旋钮按其自身范围显示，不套用这条公式。

```text
i = floor((2 × (S−1) × x + 99) / 198)
y = (i + O) × N
i = y / N − O                       仅接受整数且 0 ≤ i < S
x0 = max(0, ceil((2 × i − 1) × 99 / (2 × (S−1))))
```

x0 是显示值 y 对应的最小原始值。仅查看、导出或改其他参数时保留 x。用户选择另一个合法档位时才需要反算。原厂控件会先按步长取整并限制范围，导入未知数据时不要悄悄裁剪。

| 模块、类型与目标 | S | O | N | y 的意义 |
|---|---:|---:|---:|---|
| DELAY 0 TIME | 99 | 1 | 1 | ms |
| DELAY 1 TIME | 51 | 10 | 10 | ms |
| DELAY 2 TIME | 56 | 5 | 100 | ms |
| DELAY 3、4、5 TIME | 38 | 3 | 10 | ms |
| DELAY 6 TIME | 46 | 3 | 100 | ms |
| DELAY 7 TIME | 99 | 1 | 10 | ms |
| DELAY 8 TIME | 2 | 0 | 1 | 节拍分割索引 |
| MOD 5 PITCH | 49 | −24 | 1 | 半音 |
| MOD 6 KEY | 12 | 0 | 1 | 调性索引 |
| MOD 6 HARMONY | 11 | 0 | 1 | 和声音程索引 |
| MOD 9 TIME | 60 | 1 | 10 | ms |
| EQ/FX2 3 TIME | 99 | 1 | 10 | ms，字段 fx2_2 |

- **KEY**　0…11 依次 C、C♯、D、D♯、E、F、F♯、G、G♯、A、A♯、B。小调用关系大调，如 Am 选 C。
- **HARMONY**　0…10 依次显示 −8、−6、−5、−4、−3、0、3、4、5、6、8。是级数，不能按半音平移。中央 0 对应手册的 Detune。`CONVERT_PARAMS` 元数据中两个 max 为 12、11，实际下拉数组与换算函数只有 12、11 项，末索引为 11、10。
- **TEMPO**　0 绑定 eighthImg，与手册附点八分相对照。1 绑定 quarterImg，对应四分。原始值 49 和 50 分属两档。时间取决于[踏板定时](../manual-findings.md#踏板与速度)，不能把此字节换算成固定毫秒。

[效果目录](README.md) · [DELAY](effects.md#delay)
