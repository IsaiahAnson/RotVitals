<p align="center">
  <img src="https://raw.githubusercontent.com/IsaiahAnson/RotVitals/main/assets/banner.svg" width="100%" alt="RotVitals, a Grain Rot mod by Mentalize. Floating health bars above every enemy. Works as host or client, Line of sight only, UE4SS." />
</p>

<h1 align="center">RotVitals</h1>

<p align="center">
  <strong>Floating, line-of-sight enemy health bars for Grain Rot (UE 5.7) that track at frame rate as host or client.</strong>
</p>

<p align="center">
  <img alt="Game" src="https://img.shields.io/badge/Game-Grain%20Rot%20(UE%205.7)-0f766e?style=flat-square" />
  <img alt="Framework" src="https://img.shields.io/badge/Framework-UE4SS%20Lua-1e3a5f?style=flat-square" />
  <img alt="Multiplayer" src="https://img.shields.io/badge/Multiplayer-Host%20%2F%20Client-10b981?style=flat-square" />
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/RotVitals/"><img alt="Thunderstore" src="https://img.shields.io/thunderstore/v/Mentalize/RotVitals?style=flat-square&label=Thunderstore&color=0f766e" /></a>
  <a href="https://github.com/IsaiahAnson/RotVitals/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-All%20Rights%20Reserved-d97706?style=flat-square" /></a>
  <br />
  <img alt="Lua" src="https://img.shields.io/badge/lua-%232C2D72.svg?style=flat-square&logo=lua&logoColor=white" />
  <img alt="Unreal Engine" src="https://img.shields.io/badge/unrealengine-%23313131.svg?style=flat-square&logo=unrealengine&logoColor=white" />
  <img alt="Steam" src="https://img.shields.io/badge/steam-%23000000.svg?style=flat-square&logo=steam&logoColor=white" />
  <a href="https://github.com/IsaiahAnson/RotVitals"><img alt="GitHub" src="https://img.shields.io/badge/github-%23121011.svg?style=flat-square&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/RotVitals/"><img src="https://raw.githubusercontent.com/IsaiahAnson/RotVitals/stats/downloads.svg" width="100%" alt="Download count and latest version on Thunderstore. Get it on Thunderstore." /></a>
</p>

---

**RotVitals** adds floating enemy health bars for **Grain Rot** (UE 5.7, via UE4SS). A health bar hovers over every enemy's head, tracks them at frame rate, and reads the live replicated health value — so it works as host or as a joining client, and unmodded lobby mates see nothing.

---

## Features

- **Frame-Rate Tracking:** Health is read every frame, so the bar never lags a hit, and placement is corrected for camera motion so bars stay locked to the enemy while you move around them.
- **Damage-Lag Ghost Bar:** A pale red bar drains behind the fill after a hit.
- **Hit Punch:** The bar pops the instant health drops.
- **Color-Coded Fill & Trim:** Green → amber → red fill over a segmented track, with a drop shadow, a hard outline, and a bone rim (gold when the enemy is enchanted).
- **Line-of-Sight Gated:** Bars are hidden when the enemy is behind geometry, and range is capped at 18 m — deliberately not a wallhack.
- **HP Numbers:** Displayed above the bar, switchable off.
- **Flying Drones Included:** Supported even though drones are not characters and have no health of their own — see [How It Works](#how-it-works).
- **Distance Polish:** Distance scaling, distance fade, and fade in/out instead of popping.

Only enemies get bars (`EHeldenCharacterType::Enemy`, plus all `AHeldenDrone`). Players, soul vessels, and friendly NPCs are ignored.

---

## Install

### Thunderstore (recommended)

Install [**RotVitals**](https://thunderstore.io/c/grain-rot/p/Mentalize/RotVitals/) by Mentalize from the Grain Rot community with Thunderstore Mod Manager or r2modman. The `GrainRot_UE4SS` dependency brings its own UE4SS build and signatures, so there is nothing else to set up.

### Manual

Requires a manual UE4SS **experimental** install in `Grain Rot\Helden\Binaries\Win64\`.

1. Download `RotVitals-1.0.0.zip` from [Releases](https://github.com/IsaiahAnson/RotVitals/releases).
2. Extract it over `Grain Rot\Helden\Binaries\Win64\ue4ss\`, so you end up with:
   ```text
   ue4ss\Mods\RotVitals\enabled.txt
   ue4ss\Mods\RotVitals\Scripts\main.lua
   ue4ss\UE4SS_Signatures\*.lua
   ```
3. Start the game. `enabled.txt` self-enables the mod — no `mods.txt` edit needed.

The bundled `UE4SS_Signatures` are the UE 5.7 AOB fixes from [UE4SS issue #1228](https://github.com/UE4SS-RE/RE-UE4SS/issues/1228); without them UE4SS fails its pattern scan on this engine version. They are harmless if you already have them.

---

## Configuration

Everything is in the `CFG` block at the top of `Mods/RotVitals/Scripts/main.lua`:

| Setting | Default | What it does |
| --- | --- | --- |
| `MAX_DIST` | `1800` | Range in uu (100 uu = 1 m) — no bars past this |
| `FADE_DIST` | `1300` | Bars start fading out here |
| `MAX_BARS` | `16` | Most bars on screen at once (nearest enemies win) |
| `WALL_CHECK` | `true` | Hide bars for enemies behind geometry |
| `LOS_INTERVAL` | `0.09` | Seconds between line-of-sight traces per enemy |
| `LOS_HITS` | `2` | Consecutive clear traces before a bar appears |
| `LOS_MISSES` | `1` | Failed traces before a bar is hidden (`1` = instant) |
| `SHOW_NUMBERS` | `true` | `42 / 118` above the bar |
| `HIDE_FULL_HP` | `false` | Set `true` to only show enemies you have hurt |
| `SEGMENTS` | `4` | Divider ticks across the track (`0` = plain bar) |
| `DRONES` | `"host"` | Drone bars: `"host"` health, `"state"` 3-step, `"off"` none |
| `DRONE_OFFSET` | `55` | Bar height above a drone (drones have no capsule) |
| `BAR_W` / `BAR_H` | `128` / `14` | Bar size at reference distance |
| `HEAD_OFFSET` | `40` | Height above the head |
| `CAMERA_LEAD` | `1.0` | One-frame camera correction — set `0` to disable |
| `POS_SMOOTH` | `0` | Extra screen-space smoothing, `0` = off |

No hotkeys, no config file, no external processes, nothing written to disk.

---

## How It Works

The HUD is a UMG overlay built from Lua at runtime, using `NotifyOnNewObject` plus a slow catch-up sweep instead of polling loops.

<details>
<summary><strong>Deep dive: projection, line of sight, client maximums, and flying drones</strong></summary>

Each bar is its own nested canvas, so moving one costs a single `SetPosition` per frame while colour and size writes only happen when the values actually change.

Enemy intake is `NotifyOnNewObject` plus a slow catch-up sweep — no polling loops. A round-robin range pass keeps the per-frame work to the handful of enemies near the camera.

Bar placement does not use the engine's `ProjectWorldLocationToWidgetPosition` directly. Everything runs from a per-frame animation-blueprint hook that fires *before* the camera manager updates, so the engine projection places bars with the previous frame's camera — the error scales with camera speed, which shows up as bars swimming whenever you move. Instead the mod builds its own view basis and projects against a camera extrapolated one frame forward. On startup it cross-checks that maths against the engine's projection for 20 samples and only adopts it if they agree within 4 px, otherwise it falls back and logs the mismatch. (Measured worst-case agreement on the shipped build: 0.3 px.)

Wall occlusion uses `AController::LineOfSightTo` rather than a trace with an `FHitResult` out-parameter, which is a known crash shape for this game under UE4SS. `WasRecentlyRendered` alone is not sufficient — it counts shadow-pass renders, so an enemy behind a wall casting a shadow into view still reads as visible.

Because the trace is throttled rather than run every frame, its state machine is deliberately biased toward hiding, and every part of that bias was a bug at some point. "Not yet traced" counts as hidden, not visible. State expires after `LOS_STALE` so an enemy last seen in the open does not return still flagged visible. Losing sight applies on the first failed trace, while *gaining* it needs `LOS_HITS` in a row — `LineOfSightTo` probes the target's head and capsule edges as well as its centre, so a single sample can succeed on a sliver round a corner. Putting the hysteresis on the reveal rather than the hide means ties resolve to hidden and boundaries settle instead of flickering.

Bar maximums are only taken from `UHeldenStatsComponent.TotalStats` where `AActor::HasAuthority()` is true. `TotalStats` is computed locally rather than replicated — the game replicates a recipe (`ReplicatedStats`: stat names plus level) and each machine derives the totals itself — and on a machine that does not own the actor that derivation does not produce real numbers; every enemy read back a flat 120 maximum on a joining client. `CurrentHealth` does replicate. So off the host, the maximum is the highest health the mod has observed for that enemy, which is exact for anything seen before it was hurt and is also the only source that survives a host-side stat mod raising max health (that raised maximum never leaves the host).

### Flying drones

`AHeldenDrone` derives from `AActor`, not `AHeldenCharacter`, so an intake watching `HeldenCharacter` never sees one — drones need their own `NotifyOnNewObject` and sweep. They also have no stats component and no hit points at all: just `EHedldenDroneHealth {Default, Wounded, Dead}`, whose state follows the health of the character flying them (`GetDroneHost`, `OnHomeHealthChanged_Auth`, `WoundedThreshold`).

So a drone's bar shows its host character's health, which is continuous, exact, and the number that actually decides whether the drone lives. If the host is also on screen you will see two bars reading the same values. `DRONES = "state"` switches to the drone's own three-step reading with the numbers suppressed — inventing values for a 3-state enum would be worse than showing none. Drones have no capsule, so their bar height is a fixed offset, and because a drone can outlive its host the borrowed stats component is revalidated before every read.

</details>

---

## License

All rights reserved — see [`LICENSE`](https://github.com/IsaiahAnson/RotVitals/blob/main/LICENSE).

- **Permitted:** View the source code, and download, install, and use the released software for your own personal, non-commercial use.
- **Not Permitted:** Copying, modifying, merging, publishing, redistributing, re-uploading, sublicensing, or selling this software or any portion of it (in source or compiled form, including as part of another project, mod pack, or service) without prior written permission from the copyright holder.

For permission requests, contact Isaiah Anson through GitHub (`@IsaiahAnson`).

`Copyright (c) 2026 Isaiah Anson. All rights reserved.`
