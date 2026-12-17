**EVE-O Preview 10.1.0.34 + Augments 战斗日志摄取修复**

### 修复了什么

- 当客户端日志时钟快于系统 UTC 时，星系/位置事件会被**读取后静默丢弃**：读取游标已推过该行、且永不重放，于是角色不断跳跃而 Augments 的星系名始终不变。
- `FileSystemWatcher` 未发出通知的聊天日志写入，此前永远不会被重读。
- 在日志头部写入之前保存的检查点，会导致之后每一行都无法归类。

### 改动（仅一个文件：`src/Eve-O-Preview/Services/Logs/CombatLogService.cs`）

- 按事件类型区分未来时间容差：星系变更 15 分钟，连接/未知事件 2 分钟，战斗与维修保持 2 秒不变。
- 每 2 秒自唤醒 + 文件长度巡检：任何变大却没有收到通知的日志都会被重读，命中时写入日志。
- 检查点缺少 listener 时重建头部。
- 每次读取写一行 `Verbose` 诊断（长度、行数、游标、listener、语言、入库条数）。

---

### 修复前后对照

同一台机器、同样五开、同样的设置。“修复前”为官方 10.1.0.34，“修复后”为本构建。

| 场景 | 10.1.0.34 | 本构建 |
| --- | --- | --- |
| 客户端跳跃，日志行 `[16:14:14] 从 1DH-SX 跳到 A-ELE2` | 读到文件末尾，`entries` 不变，`locations` 停留在本会话的第一个星系 | `read ... lines=2 prev=1064 entries=2`，2 秒内 `locations` 更新 |
| 本地时间 22:23 / 22:24 / 22:25 连续三次跳跃 | 三行全部被消费后丢弃，星系名始终不动 | 修复后第一次读取即入库 |
| `FileSystemWatcher` 未通知的 100 字节聊天日志写入 | 直到应用重启都不会被重读 | 记录 `Combat log sweep recovered <file>: 100 bytes`，位置随即落地 |
| 日志头部写入之前保存的检查点（`listener=null`） | 之后每一行都解析成 `null`，整个会话失效 | 从头重读并重建 listener，后续行恢复正常归类 |
| 日志可见性 | 日志里什么都没有，`Status` 仍显示 “Watching EVE logs” | 每次读取一行 `Verbose` 诊断（长度、行数、游标、listener、语言、入库条数） |

验证会话中的具体数字：修复前五开连续跳跃两小时，`entries` 始终停在 1 条；修复后一次真实跳跃在 2 秒内产生 `lines=2 entries=2` 并推进了位置记录，另有一次监听器未通知的写入被巡检补回。

### 已知限制

- **聊天日志的时间基准仍然不对。** 聊天日志使用本地时间，而 `EveLogParser.TryTime` 对所有时间戳都按 `AssumeUniversal` 解析。在 UTC+8 下，晚间聊天行会被看成“八小时之后”，因此 “频道更换为本地” 条目仍会被过滤（“未知/连接”容差只把它放宽到两分钟）。跳跃日志携带同样的位置信息且不受影响，所以星系名是正确的；依赖玩家聊天的位置更新要等上游修好 `TryTime`。本构建不改变历史时间戳语义。
- **15 分钟容差是刻意放宽的。** 它只作用于 `SystemChange`。若机器时钟严重偏慢，可能把过期位置当作当前位置接受；战斗与维修总量仍保持原有 2 秒窗口，因此坏时钟无法虚增 DPS。
- **巡检不递归。** 每两秒只 stat `Gamelogs` 与 `Chatlogs` 顶层的 `*.txt`，与现有监听范围一致。被移到子目录或改成其他命名的日志不会被覆盖。
- **不回填历史。** `since` 等于数据库创建时间，升级前的战斗历史不会被重放；只有位置行会在全量重读时恢复。想要干净的计量起点，请使用 Augments → Reset。
- **仅 `CombatLogService.cs` 与上游不同。** 其余全部为官方 10.1.0.34，包括 `Eve-O-Preview.Robin.dll`，因此日志以外的行为不变。
- **仅支持 Windows x64。** 本构建为自包含版本（102.8 MB；上游框架依赖版为 34.4 MB），无需安装 .NET 运行时。

### 安装

1. 完全退出 EVE-O Preview（托盘图标 → Exit）。
2. 用包内的 `EVE-O Preview.exe` 与 `Eve-O-Preview.Robin.dll` 覆盖安装目录中的同名文件。保留 `Profiles`、`logs`、`StaticData` 与 `Cache`。
3. 启动 `EVE-O Preview.exe`。

### 回滚

数据库结构、`ConfigVersion` 与配置档格式均未改动，回滚不需要迁移任何数据。

1. 退出 EVE-O Preview。
2. 还原替换前的 `EVE-O Preview.exe`（替换前请务必留一份备份），或从 [EveOPlus/eve-o-preview 的 10.1.0.34 发布页](https://github.com/EveOPlus/eve-o-preview/releases/tag/10.1.0.34) 下载官方构建并覆盖安装。
3. 可选：删除 `logs\Combat.sqlite`、`Combat.sqlite-wal`、`Combat.sqlite-shm`，让战斗历史从零开始；位置信息会在下次启动时从日志重新读取。
4. 启动 `EVE-O Preview.exe`。旧版本可直接读取现有数据库。

回滚后会重新带回静默丢弃事件的行为，因为那是官方原版二进制。

---

### 已验证

- 单元测试 104 项全部通过（CombatLog / LogLanguage / ChineseLog / LiveThumbnails 过滤条件）。
- 真机五开验证：一次真实跳跃在 2 秒内入库；一次 `FileSystemWatcher` 未通知的 100 字节聊天日志写入被巡检补回。

`sha256: 1db7342d4b900a24b5870ecf874c8bf1a8d59267a163acb3ff1bde3b985c12c0`

源码、补丁与上游 issue 正文：https://github.com/chuxins/eve-o-preview
