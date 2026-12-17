# EVE-O Preview 10.1.0.34 — 战斗日志摄取修复

本构建基于官方 10.1.0.34 源码，只修改了一个文件：

`src/Eve-O-Preview/Services/Logs/CombatLogService.cs`

## 修复了什么

Augments 的星系名不再更新、战斗与位置记录写不进库，而 EVE-O 仍显示 “Watching EVE logs”，日志文件也确实被读到了末尾。

原因：EVE 写游戏日志时使用客户端时钟，可能比系统 UTC 快几十秒。上游读取逻辑会丢弃所有“时间戳晚于 now + 2 秒”的条目，**但仍然把持久化读取游标推过该行**，于是这条事件既没入库，也永远不会被重读。整个过程没有任何告警。

改动：

1. 按事件类型区分未来时间容差：星系变更为 15 分钟，连接/未知事件 2 分钟，战斗与维修保持 2 秒不变。
2. 每 2 秒自唤醒的文件长度巡检：只要文件大小与上次已读长度不一致就重读，即使 `FileSystemWatcher` 没有发出通知。命中时会记录一条 `Combat log sweep recovered ...`。
3. 检查点若在日志头部写入之前就已保存（`Listener` 为空），改为从头重读以重建头部，而不是让后续每一行都解析失败。
4. 每次读取写一行 `Verbose` 诊断（文件、长度、行数、上次游标、listener、语言、入库条数），便于用 `-v` 启动排查。

## 运行要求

Windows x64。本构建为**自包含**版本，已内含 .NET 10 运行时，无需另行安装。

## 安装

1. 完全退出 EVE-O Preview（托盘图标 → Exit）。
2. 把 `EVE-O Preview.exe` 与 `Eve-O-Preview.Robin.dll` 覆盖到现有安装目录。保留你的 `Profiles`、`logs`、`StaticData` 与 `Cache` 目录；若更想沿用随包发布的 Robin 库，也可保留原有 `Eve-O-Preview.Robin.dll`。
3. 启动 `EVE-O Preview.exe`。

## 回滚

把你替换掉的 `EVE-O Preview.exe` 还原即可（官方 10.1.0.34 的原始 exe 约 34.4 MB；本构建因打包了运行时体积更大）。也可以从 [EveOPlus/eve-o-preview 的 10.1.0.34 发布页](https://github.com/EveOPlus/eve-o-preview/releases/tag/10.1.0.34) 重新下载并覆盖安装。

数据库结构、`ConfigVersion` 与配置档格式均未改动，旧版可直接读取现有 `Combat.sqlite`，无需任何迁移。若想从零开始统计，退出后删除 `logs\Combat.sqlite`、`Combat.sqlite-wal`、`Combat.sqlite-shm` 即可，下次启动会从日志重新读取位置信息。

## 已验证内容

- 单元测试 104 项全部通过（`CombatLog`、`LogLanguage`、`ChineseLog`、`LiveThumbnails` 过滤条件）。
- 真机五开验证：一次真实跳跃在 2 秒内入库（`read ... lines=2 prev=1064 entries=2`，`locations` 同步更新）；一次 `FileSystemWatcher` 未通知的 100 字节聊天日志写入被巡检补回（`sweep recovered ... 100 bytes`）。

上游 issue 正文与补丁文件：`ISSUE-combat-log-clock-skew.md`、`0001-combat-log-clock-skew.patch`。
