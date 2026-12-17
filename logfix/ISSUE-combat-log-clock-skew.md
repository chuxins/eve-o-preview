# Combat log ingestion silently drops location events: the client's log clock runs ahead of the system clock

## Summary

While multiboxing five clients I noticed the Augments system name on the thumbnails never changed, even though every client was jumping between systems and the in-game log showed the jumps. The logs were read (the durable cursor reached EOF on each file) but nothing was ever committed: `locations` stayed on the first system of the session and `entries` stayed empty.

Root cause: `CombatLogService.ReadFile` drops any parsed entry whose timestamp is more than two seconds ahead of `DateTimeOffset.UtcNow`:

```csharp
// src/Eve-O-Preview/Services/Logs/CombatLogService.cs
if (entry is not null && entry.Timestamp <= _now().AddSeconds(2)) entries.Add(new(line.Offset, entry));
```

EVE writes game-log lines with the client's clock, which on this machine runs **about 30-35 seconds ahead of system UTC**. Every location line was therefore discarded while `CompleteLogReader` had already advanced the durable cursor past it, so it could never be re-read. The failure is completely silent: no warning, no log line, `Status` still reads "Watching EVE logs".

The same guard also discards every chat-log event in the evening: chat logs are stamped in local time, `EveLogParser.TryTime` uses `AssumeUniversal`, and at UTC+8 a 22:11 local line is treated as 22:11 UTC, i.e. eight hours in the future.

## Environment

| | |
| --- | --- |
| EVE-O Preview | 10.1.0.34 (tag `10.1.0.34`, commit `26470b2`) |
| OS | Windows 11 26300, zh-CN, UTC+8 |
| Runtime | .NET 10.0.16 Desktop x64 |
| Clients | 5 × `exefile.exe`, all EVE log languages set to Chinese |
| Settings | Augments → "Read EVE logs" on, log language Automatic, default directory (auto-detected) |

## Evidence

All times are local (UTC+8) unless marked Z; the game log itself is UTC.

1. Client jumps at 22:23:46, 22:24:30 and 22:25:11 local. The lines are present in `Documents\EVE\logs\Gamelogs\20261213_140930_2124653461.txt`:

   ```text
   [ 2026.12.13 14:23:48 ] (None) 从<localized hint="1DH-SX">1DH-SX*跳到<localized hint="A-ELE2">A-ELE2*
   [ 2026.12.13 14:24:26 ] (None) 从<localized hint="A-ELE2">A-ELE2*跳到<localized hint="Z3V-1W">Z3V-1W*
   [ 2026.12.13 14:25:13 ] (None) 从<localized hint="Z3V-1W">Z3V-1W*跳到<localized hint="1DH-SX">1DH-SX*
   ```

2. The database disagrees. `sources.cursor` for that file equals its full length (2244), and `header` is correct (`Listener: chuxins7`, `Language: Chinese`), but `activity_offsets` has no row for it and `locations` never moved past `6Q-R50`.

3. With a build that logs every read, the mechanism is visible in one line:

   ```text
   00:08:37.988 read 20261213_150605_2124544250.txt len=954 lines=1 prev=848
                listener=chuxins1 langHeader=Chinese entries=0
   ```

   `lines=1` is `[ 2026.12.13 16:09:10 ] (None) 从 A-ELE2 跳到 1DH-SX`, read at **16:08:37Z**: the line's timestamp is 33 seconds ahead of the system clock, so the `+2 s` guard rejected it. The cursor still advanced to 954.

4. Control experiment. The identical line, rewritten with a timestamp 20 seconds in the future after relaxing the tolerance, is accepted immediately:

   ```text
   00:11:32.489 read 20261213_150605_2124544250.txt len=1064 lines=2 prev=954 ... entries=1
   entries 4 -> 5, locations chuxins1 -> 1DH-SX @ 16:11:52Z
   ```

5. A second, independent failure shows the same "read but not stored" shape: a live jump at 16:14:14Z produced `entries=2` only after the tolerance change, and a **chat** log write 100 bytes long was not notified by `FileSystemWatcher` at all, so the Local channel location update only arrived when the file length was re-checked.

## Reproduction

Deterministic, no game client needed:

1. Start the service against a temp folder (`ApplicationPreferences` + `CombatLogService`, as `CombatLogTests` does), `Enabled = true`, log language Automatic.
2. Create `Gamelogs\20261213_220000_1.txt` with the usual header block (`收听者: chuxins1`, `进程开始: …`) and one line:
   `[ <now + 30 s in "yyyy.MM.dd HH:mm:ss"> ] (None) 从<localized hint="A-ELE2">A-ELE2*跳到<localized hint="1DH-SX">1DH-SX*`
3. The read happens, `sources.cursor` reaches EOF, `entries` and `locations` stay empty.
4. Repeat with `<now - 5 s>`: the entry and the location row appear.

## Proposed fix

Patch attached (`0001-combat-log-clock-skew.patch`, applies to `src/Eve-O-Preview/Services/Logs/CombatLogService.cs` in 10.1.0.34). Three changes:

1. **Per-kind future tolerance** instead of one global two-second window. Location history is idempotent and harmless to accept late; combat totals keep the strict window so a broken clock still cannot inflate live DPS.

   ```csharp
   private static TimeSpan FutureTolerance(LogEventKind kind) => kind switch
   {
       LogEventKind.SystemChange => TimeSpan.FromMinutes(15),
       LogEventKind.Unknown or LogEventKind.Connection => TimeSpan.FromMinutes(2),
       _ => TimeSpan.FromSeconds(2)
   };
   ```

2. **A self-waking length sweep.** The worker parks on the wake channel, so a sweep that only runs inside the loop never executes when no notification arrives. A 2 s timer wakes it; `SweepLogFiles` compares file length with the last committed read and re-queues anything that grew, logging when it recovers bytes.

3. **Header rebuild for checkpoints without a listener.** The client creates the log file before its header block exists, so a checkpoint can be saved with `Listener = null`; such a checkpoint classifies nothing afterwards. Re-read from the head in that case.

Diagnostics: one `Verbose` line per read (`len`, `lines`, `prev`, `rebuild`, `listener`, language setting and header, `entries`) makes future ingestion questions answerable from `-v` output.

## Verification

- `dotnet test .\tests\Eve-O-Preview.Tests\Eve-O-Preview.Tests.csproj -c Debug --filter "FullyQualifiedName~CombatLog|FullyQualifiedName~LogLanguage|FullyQualifiedName~ChineseLog"` → 104 passed, 0 failed.
- Live, five clients: a real jump at 16:14:14Z produced `lines=2 entries=2` and `locations` updated within 2 seconds; chat-log writes missed by the watcher are now picked up by the sweep and logged as `sweep recovered`.
- Release build runs with no new warnings; the change touches one file and no configuration format.

## Open question for maintainers

`EveLogParser.TryTime` parses both game-log (UTC) and chat-log (local) timestamps with `AssumeUniversal`, so chat events are systematically shifted by the local offset. I left that alone here because it changes historical timestamps, but it is the same class of defect and probably deserves its own fix (parse chat logs as local time, or take the offset from the file's session header).
