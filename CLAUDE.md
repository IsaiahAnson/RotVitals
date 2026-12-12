# RotVitals

RotVitals is a UE4SS Lua mod for Grain Rot (UE 5.7) by Mentalize. It draws a floating health bar over every
enemy, works as host or joining client, and unmodded lobby mates see nothing. `README.md` is the promise to
users; the header of the script is the version history and records the game fields and traps already found.

## Parts

- `Mods/RotVitals/Scripts/main.lua`: the whole mod. Settings live in the `CFG` block at the top.
- `Mods/RotVitals/enabled.txt` loads the mod. `UE4SS_Signatures/`: the UE 5.7 AOB signatures (UE4SS #1228).
- `makezip.ps1`: builds the manual-install zip.

## Commands

- Release zip: `powershell -NoProfile -File makezip.ps1 [outputPath]` (default `RotVitals.zip`)
- Draw the card offline: `python tools/make_downloads_card.py --out card.svg --downloads 1234 --version 1.0.0`
- There are no tests. A change is checked in game, as host and as a joining client, with `UE4SS.log`.

## Rules for every change

1. **Not a wallhack.** Bars show only with line of sight and within `MAX_DIST` (18 m). Unknown counts as
   hidden: no bar before a trace succeeds, LOS state expires after `LOS_STALE`, losing sight hides at once,
   and gaining it needs `LOS_HITS` clear traces in a row. Don't loosen any of these.
2. **Wall check without crash shapes.** Occlusion uses `AController::LineOfSightTo` (a bool return), never a
   trace with an `FHitResult` out-param. `WasRecentlyRendered` alone is not enough; it counts shadows.
3. **Read-only and local.** It reads health and draws its own overlay: no game writes, no network, no disk.
4. **Client maximums.** `TotalStats.MaxHealth` is trusted only where `HasAuthority()` is true. Elsewhere the
   maximum is the highest health seen for that enemy. `CurrentHealth` is the replicated value to read.
5. **Enemies and drones only.** Bars go on `CharacterType` 4 (Enemy) and on `AHeldenDrone`. Players, soul
   vessels and friendly NPCs never get one. A drone's borrowed host stats are revalidated before each read.
6. **Projection falls back safely.** The mod's own projection is used only after it agrees with the engine's
   within `CAL_TOLERANCE` px over `CAL_SAMPLES` samples; otherwise it falls back and logs the mismatch.
7. **Known crash shapes stay out.** No `LoopAsync` or `ExecuteWithDelay` timers, no key APIs, no
   `K2_Set*Location`, no FName-from-string arguments, no `FindAllOf` polling loops. Timing is gated on
   `os.clock()`, never frame counts, and everything runs in `pcall` under the error cap.
8. **Defaults and version are promises.** A changed default updates the README configuration table. The
   header version, the `loaded ...` log line and the release tag match (from 1.0.2 on); bump them together.

## Working rules

- Never commit to `main`. One topic per branch and pull request.
- Build release zips with `makezip.ps1`, not `Compress-Archive` (it writes backslash entry names).
- Don't edit `UE4SS_Signatures/` in a feature change. No personal values in code, logs or commit text.

## Reviewing a pull request

- Check the change against the rules above first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- Flag anything that lets a bar show before line of sight is proven.
- Skip style and naming, and problems that were there before the pull request.
