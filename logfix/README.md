# EVE-O Preview 10.1.0.34 — combat log ingestion fix

This build is the official 10.1.0.34 source with one file changed:
`src/Eve-O-Preview/Services/Logs/CombatLogService.cs`.

## What it fixes

The Augments system name stopped updating and no combat/location entries were
written, although EVE-O reported "Watching EVE logs" and the log files were
being read to EOF.

Cause: EVE stamps game-log lines with the client clock, which can run tens of
seconds ahead of system UTC. The upstream reader discards any entry newer than
`now + 2 s`, then advances the durable read cursor past the line anyway, so the
event is lost permanently and silently.

Changes:

1. Future-timestamp tolerance per event kind: system changes 15 minutes,
   connection/unknown events 2 minutes, combat and repairs stay at 2 seconds.
2. A self-waking 2 second length sweep: any log file whose size differs from the
   last committed read is re-read even when `FileSystemWatcher` never notified.
   Recoveries are logged once as `Combat log sweep recovered ...`.
3. A checkpoint saved without a listener (the client creates the log file before
   its header block exists) is rebuilt by re-reading the file from the head.
4. One `Verbose` line per read (file, length, lines, previous offset, listener,
   language, committed entries) so ingestion questions are answerable from a
   `-v` run.

## Requirements

Windows x64. This build is **self-contained**: the .NET 10 runtime is bundled,
nothing needs to be installed.

## Install

1. Exit EVE-O Preview completely (tray icon → Exit).
2. Copy `EVE-O Preview.exe` and `Eve-O-Preview.Robin.dll` over the existing
   installation folder. Keep your `Profiles`, `logs`, `StaticData` and `Cache`
   folders, and keep the existing `Eve-O-Preview.Robin.dll` if you prefer the
   shipped one.
3. Start `EVE-O Preview.exe`.

## Rollback

Restore the `EVE-O Preview.exe` you replaced (the original 10.1.0.34 build is
about 34.4 MB, this one is larger because it bundles the runtime).

## Verification performed

- 104 unit tests pass (`CombatLog`, `LogLanguage`, `ChineseLog`, `LiveThumbnails`
  filters) on `tests/Eve-O-Preview.Tests`.
- Live, five clients: a real jump was committed within 2 seconds
  (`read ... lines=2 prev=1064 entries=2`, `locations` updated), and a chat-log
  write that the filesystem watcher never announced was recovered by the sweep
  (`sweep recovered ... 100 bytes`).

The upstream issue text and the patch are in `ISSUE-combat-log-clock-skew.md`
and `0001-combat-log-clock-skew.patch`.
