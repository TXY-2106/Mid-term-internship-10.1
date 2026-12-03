# 原始数据 | Raw Data

从 SD 卡导出的测试记录，用于核对时间戳、计数和三天预测的数据来源。

| 文件 | 内容 | 用途 |
| --- | --- | --- |
| `H261127.CSV` | 2026-11-27 19:00 时段，在场人数累计到 30 | 预测第 1 天 |
| `H261128.CSV` | 2026-11-28 同一时段，累计到 30 | 预测第 2 天 |
| `H261129.CSV` | 2026-11-29 同一时段，先为 0，挥手后到 30 | 预测第 3 天 |
| `STATUS.CSV` | 11-26 至 11-29 的状态日志，含 datetime、进出人数、occ、flags | 时间戳与计数核对 |
| `EVENTS.CSV` | 同期探头边沿日志（beam、level） | 双束判定过程核对 |

格式说明：

- 历史文件：`HH:MM,occ`，每分钟一条；
- `STATUS.CSV`：`datetime,uptime_ms,in,out,occ,q50_ms,q100_ms,grade,flags`；
- `EVENTS.CSV`：`datetime,uptime_ms,beam,level`；
- `flags = 19` 表示 RTC、SD、历史三项同时正常。

`H261126.CSV` 只有 2 条记录（18:51–18:54，人数 1→0），与预测测试无关，未收录。
