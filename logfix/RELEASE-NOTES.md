**EVE-O Preview 10.1.0.34 + Augments combat-log ingestion fix**

### What this fixes

- System/location events were **read and silently dropped** when the client's log clock ran ahead of system UTC: the reader advanced its durable cursor past the line and never replayed it, so the Augments system name never changed while the client kept jumping.
- Chat-log writes that `FileSystemWatcher` never announced were never re-read.
- A checkpoint saved before the log header existed could classify nothing afterwards.

### Changes (one file: `src/Eve-O-Preview/Services/Logs/CombatLogService.cs`)

- Future-timestamp tolerance per event kind: system changes 15 minutes, connection/unknown 2 minutes, combat and repairs unchanged at 2 seconds.
- A 2 second self-wake plus a file-length sweep that re-reads any log which grew without a notification; recoveries are logged.
- Header rebuild when a saved checkpoint has no listener.
- One `Verbose` diagnostic line per read (length, lines, cursor, listener, language, committed entries).

---

### Before / after

Same machine, same five clients, same settings. "Before" is stock 10.1.0.34; "after" is this build.

| Scenario | 10.1.0.34 | this build |
| --- | --- | --- |
| Client jumps, game log line `[16:14:14] 从 1DH-SX 跳到 A-ELE2` | read to EOF, `entries` unchanged, `locations` stayed on the session's first system | `read ... lines=2 prev=1064 entries=2`, `locations` updated within 2 s |
| Client jumps at 22:23 / 22:24 / 22:25 local, three times in a row | all three lines consumed and lost; the system name never moved | committed on the first read after the fix |
| Chat log write that `FileSystemWatcher` never announced (100 bytes) | never re-read until the app restarted | `Combat log sweep recovered <file>: 100 bytes` and the location landed |
| A checkpoint saved before the log header existed (`listener=null`) | every later line parsed to `null` for the life of the session | re-read from the head, listener rebuilt, lines classify again |
| Log file diagnostics | nothing in the log; `Status` still says "Watching EVE logs" | one `Verbose` line per read with length, lines, cursor, listener, language, entries |

Concrete numbers from the verification session: before the fix `entries` stayed at 1 for two hours of play while five clients jumped repeatedly; after the fix a real jump produced `lines=2 entries=2` in under two seconds and the location row advanced, and the sweep recovered a write the watcher never announced.

### Known limitations

- **Chat-log timestamps are still mis-based.** Chat logs are stamped in local time, but `EveLogParser.TryTime` parses every timestamp with `AssumeUniversal`. At UTC+8 that makes evening chat lines look eight hours in the future, so "频道更换为本地" entries are still filtered (the `Unknown`/`Connection` tolerance only stretches this to two minutes). Game-log jumps carry the same location information and are not affected, so the system name is correct; player-chat-driven location updates remain partially broken until upstream fixes `TryTime`. This build does not change historical timestamp semantics.
- **The 15 minute tolerance is deliberately generous.** It applies to `SystemChange` only. A machine whose clock is far behind could therefore accept a stale location as current; combat and repair totals keep the original 2 second window, so DPS cannot be inflated by a bad clock.
- **The sweep is shallow.** It stats `Gamelogs` and `Chatlogs` directly (`*.txt`, non-recursive) every two seconds, matching the existing watcher scope. Logs moved into subfolders or renamed outside that pattern are not picked up.
- **Nothing is backfilled.** `since` is the database creation time, so combat history from before the upgrade is not replayed; only location rows are restored on a full re-read. Use Augments → Reset if you want a clean measurement start.
- **Only `CombatLogService.cs` differs from upstream.** Everything else is stock 10.1.0.34, including `Eve-O-Preview.Robin.dll`, so behaviour outside logging is unchanged.
- **Windows x64 only.** The build is self-contained (102.8 MB vs 34.4 MB for the framework-dependent upstream build) and needs no .NET runtime installed.

### Install

1. Exit EVE-O Preview completely (tray icon, Exit).
2. Replace `EVE-O Preview.exe` and `Eve-O-Preview.Robin.dll` in your install folder. Keep `Profiles`, `logs`, `StaticData` and `Cache`.
3. Start `EVE-O Preview.exe`.

### Rollback

The database schema, `ConfigVersion` and profile format are untouched, so nothing has to be migrated back.

1. Exit EVE-O Preview.
2. Restore the previous `EVE-O Preview.exe` (keep a copy before replacing it), or download the stock 10.1.0.34 build from [EveOPlus/eve-o-preview releases](https://github.com/EveOPlus/eve-o-preview/releases/tag/10.1.0.34) and extract it over the installation.
3. Optional: delete `logs\Combat.sqlite`, `Combat.sqlite-wal` and `Combat.sqlite-shm` to start the combat history from scratch. Locations are re-read from the logs on the next start.
4. Start `EVE-O Preview.exe`. The older build reads the existing database without changes.

Rollback does re-introduce the silent-drop behaviour, since it is a stock upstream binary.

---

### Verified

- 104 unit tests pass (CombatLog / LogLanguage / ChineseLog / LiveThumbnails filters).
- Live five-client session: a real jump was committed within 2 seconds, and a 100-byte chat-log write missed by the filesystem watcher was recovered by the sweep.

`sha256: aef8feb53aaf4c3d72629d248c06dca9e9bab3e5ee824f6ca551ef68ac792a24`

Source, patch and the upstream issue text: https://github.com/chuxins/eve-o-preview
