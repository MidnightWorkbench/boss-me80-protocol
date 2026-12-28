# User Patch 备份与恢复格式

[用户音色操作](patch-operations.md) · [板载记忆](README.md)

## 备份范围

单槽覆盖前必须能定位原来的设备、逻辑槽、原始内容及其映射。恢复检查顺序见[验收与恢复](patch-operations.md#验收与恢复)。用户区备份不能代替系统、临时区或踏板校准记录。保留所有名称填充和未定义字节，使用可回读的原件。批量粘贴的范围见 [Librarian](librarian.md#备份范围与提交判据)。

## 第三方恢复记录

🔵 以下是参考桌面编辑器的 UTF-8 JSON 文件格式。设备传送 [MIDI 报文](../communication/roland-sysex.md)。文件中的收发数据不含 USB MIDI 事件头和填充。

| 容器 | 根字段与记录位置 |
|---|---|
| 单槽恢复文件 | `schema` 为 `me80-pre-write-recovery-v1`。槽记录字段直接放在根对象。参考编辑器写入 `backups/pre-write/` |
| 用户区备份 | `schema` 为 `me80-read-only-user-backup-v1`。`patches` 为非空槽记录数组。参考编辑器在 `backups/` 中按文件名排序，取最后一个 `me80-user-backup-*.raw.json` |

两个根对象都要求 `device` 为字符串 `ME-80`，`createdAt` 为字符串。单槽文件按 UTC 的 RFC 3339 格式写时间。整库读取器只检查时间字段类型。两种容器不能直接互换。

### 槽记录

`*Hex` 均为字符串，每字节两位十六进制，写出用大写和单个空格分隔，读入按空白分词。`*Decimal` 为整数数组，每项 0…255。长度按解码后的字节数计。

| 必需字段 | 长度与规则 |
|---|---|
| `slot`、`addressHex` | 槽名字符串去首尾空白并转大写，只接受 U1-1 至 U9-4。按[编号公式](patch-operations.md#对象与编号)计算的 4 B 起点必须匹配 |
| `dataHex`、`dataDecimal` | 两者解码成相同的 [71 B 音色](patch-layout.md#全部字段)，每项 0…127。保留所有未知值和填充 |
| `name` | 字符串，与载荷前 16 B 的 ASCII 内容逐字相同，包含尾空格 |
| `requestHex` | 18 B RQ1，地址为该槽起点，长度字段为 `00 00 00 47`。重建完整请求逐字节比较 |
| `responseHex`、`responseDecimal` | 同一份 85 B DT1，含 `F0` 与 `F7`。验证型号、设备 ID、地址、校验和及 71 B 载荷。回复可以从有效字段重组，不保证保留原始分包 |
| `receivedChecksumHex` | 1 B，等于 DT1 的倒数第二字节，且通过独立计算 |

### 恢复条件

非空数组只表示存在记录。完整用户区恢复要求 36 个不同的 U 槽全部通过校验。文件不含完整的排序映射，恢复顺序还需要单独保存的[位置表](patch-order.md)。恢复前重新读取设备和目标，发现槽位重复、原件不明或现场冲突时停止。详见[批量覆盖与中断](librarian.md#批量覆盖与中断)。
