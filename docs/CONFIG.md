# EfficientServer configuration reference (v1.19.0)

**Hub:** [`README.md`](../README.md).  
**Owns:** every config option in minute detail - exact mechanism, gameplay impact,
measured performance gain, default + rationale.
**Not:** the A/B evidence trail (session IDs, curves): [RESULTS](RESULTS.md).
File: `Config/efficientserver.json` beside the mod DLL. Init logs the exact
file consulted (`config: <path>`; a missing file logs `NO CONFIG FILE at ...
- built-in defaults applied` instead of failing). Every lever is individually
toggleable; a matched-but-disabled patch logs `(matched but config-disabled)` at init
(the replication stride and graph-update cadence are exempt: the governor drives both
from its own tiers, so an enabled governor means they can be in force whatever the
configured baseline says - `es status` names what is actually engaged).
Unknown keys are NAMED and ignored at load (`config unknown key 'X' ignored ...`),
one WARNING line per key with its section path (`Pathfinding.GraphUpdateEveryTick`),
so a typo cannot silently leave a knob at its default; the rest of the file still
loads, and missing keys keep their built-in defaults. Key names bind
case-insensitively (Newtonsoft's rule), so a recased key is a bind, not a typo.
Typos in the shipped template are caught before packaging by
`scripts/check_config_doc.py`.

**Which file is read**, highest precedence first:

1. `$ES_CONFIG_PATH` - an absolute or relative path to any config file. For an
   operator who does not tune inside the game install: config management, a
   read-only install, or one file driving several installs. A missing file there
   is a MISSING file, so the mod runs on built-in defaults and says so.
2. `Config/efficientserver.json` beside the mod DLL (where `make install`
   puts it, and what the backup/restore tooling reads and writes).
3. `efficientserver.json` beside the mod DLL (legacy single-file layout).
4. Built-in defaults, when none of the three exists.

A file that exists but loses this chain is named in a WARNING
(`config file present but NOT read: <path> (precedence: ...)`): the usual cause
is editing the `Config/` copy while an env override is in force, or editing a
sibling copy the packaged one already shadows. `ES_CONFIG_PATH` set to an empty
or whitespace value is an ERROR (`ES_CONFIG_PATH is set but empty; ignoring it
...`), not a silent fallthrough: a mistyped `ES_CONFIG_PATH=` in a unit file
would otherwise read a config nobody named. `es reload` re-resolves the path, so
exporting or unexporting the variable takes effect without a restart.

The operator tooling does not follow the override: `scripts/backup_config.py`
and the bench config guard (`scripts/es_cfg_guard.py`) snapshot, restore and
swap the INSTALLED `Config/efficientserver.json`, because that is the file an
install owns and its atomic-rename guard writes a `.swap-bak<pid>` beside. With an
env override in force, keep a copy of the file it names yourself. The
`serverconfig*.xml` this repo's own launcher writes into the install root have
no such override: `backup_config.py` covers whatever is in the install root,
which is the file the game actually reads at boot.

A file that is present but unreadable (malformed JSON, wrong type for a knob, a
document that is JSON `null`) is REJECTED: one ERROR line (`Config load failed
[<type>], using defaults: ...` or the JSON null line), plus `CONFIG FILE REJECTED
at <path>` at init. At startup there is no previous config, so the mod runs on
built-in defaults and says so. `es reload` keeps the last good config live instead
of swapping the defaults in, and the command reports `reload REJECTED` rather than
a success echo, so a half-written file edited live can never revert the operator's
tuning. A MISSING file is not a rejection: built-in defaults are the documented
answer there.

**Defaults policy:** ON when a lever improves performance with **no gameplay
impact** (provable equivalence or headless-only work). OFF when it changes anything
a player could perceive (staleness, despawns, nav freshness beyond the validated
defaults) or is experimental/unproven. Diagnostics are always OFF.

---

## Top level

### `Enabled` (default `true`)
Master switch. `false` leaves every patch installed but inert (config can be
re-enabled and reloaded without a restart via `ReloadConfig`).

### `DedicatedOnly` (default `true`)
Patches act only when `GameManager.IsDedicatedServer` confirms a dedicated host;
unknown hosts fail closed (patch inert). Protects a client/host from accidentally
running server-only behavior. No reason to change.

---

## AiLod - entity-AI level of detail

Distance-banded AI update scaling for every non-player `EntityAlive` (the
measurements cover zombies). Bands are SQUARED distances (100 = 10 m).

### `AiLod.Enabled` (default `true`)
- **Mechanism:** per-entity distance to the nearest player selects a band; the
  band's scale stretches AI update cadence (task re-evaluation, look/turn updates).
- **Gameplay impact:** distant zombies "think" less often. Within `FullAiDistSq`
  nothing changes. This band pass is purely distance-based: an alerted or
  targeting entity beyond `FullAiDistSq` is scaled down too. The alert
  exemption lives in the separate `updateTasks` LOD (`AiLod.MidTickStride`,
  `SkipTasksFarDistSq`), not here.
- **Measured:** part of the original mod package (~-8% at healthy load, RESULTS §3).

### `FullAiDistSq` (100) / `MediumAiDistSq` (400) / `SkipTasksFarDistSq` (2500)
Band edges (squared meters: 10 m / 20 m / 50 m). Widening `FullAiDistSq` restores
vanilla behavior further out (costs CPU); shrinking it saves CPU but lets nearby
zombies react sluggishly - keep >= combat range.

### `FullScale` (1.0) / `MediumScale` (0.2) / `FarScale` (0.05)
Update-rate multipliers per band. `Normalize` enforces Full >= Medium >= Far.

### `SkipTasksUnlessAlerted` (default `true`)
Far-band entities skip the heavy `updateTasks` tail entirely unless alerted -
sleeping/idle far zombies cost near zero. Alert/aggro always restores full AI.

### `MidTickStride` (default `1` = off, clamp [1,20])
- **Mechanism:** mid-band entities run the heavy `updateTasks` tail (path follow +
  EAI + `UpdateMoveHelper`) every Nth tick, striped by entityId so cost spreads.
  Slots come from the mod's TickClock, which advances once per `UpdateTick`
  invocation - and `UpdateTick` runs every frame while the ~20 Hz full sim tick is
  gated inside it (RESULTS 3k) - so striping is exact at the vanilla 20 fps
  (one counter step per tick); above 20 fps coverage of all stripe slots is
  guaranteed only when gcd(fps/20, N) = 1.
  `CheckDespawn` still runs every tick; alerted entities never stride. If the
  TickClock driver patch is missing (MISSING TARGET at init), the mid band fails
  open to full-rate AI instead of freezing stripe slots.
- **Measured: no win** (RESULTS: the mid band is a thin shell - close entities need
  full AI, far ones are already skipped). Kept for experimentation.
- **Gameplay impact at >1:** mid-range zombies path/react on a delay.

---

## SkipOnDedicated - headless-only work removal

All default `true`: this work produces output only a renderer/speaker could show,
and a dedicated server has neither. **Zero gameplay impact by construction.**
Every knob live-gates per call, so turning one off takes effect on `es reload`
without a restart (the Harmony prefix stays installed but runs the original).

### `DynamicMusicSystem` / `EnvironmentAudioUpdates` (true)
Skip the music conductor and ambient-audio graph updates (audible output only).

### `WaterSplashParticles` (true)
Skip `WaterSplashCubes.Update` (visual splash particles).

### `ClothAndJiggleBoneSimulation` (true)
Skip cloth/jiggle bone simulation (pure visual deformation). Enforced inside the
AI-LOD distance-band pass (`AiLodPatch`, where stock toggles cloth), so this knob
has an effect only while `AiLod.Enabled` is also true.

### `AmbientLightSpectrumUpdates` (true, v1.14.3)
Skip the per-frame ambient light-spectrum lerp (~650 IL) whose only outputs are
`RenderSettings` ambient-color writes; the consumer chain (light level -> stealth)
is client-computed. Found by the client-only-code sweep (RESULTS 3n).

### `ExplosionParticles` (true, v1.10.0)
- **Mechanism:** prefix on `GameManager.ExplosionClient` skips
  `Object.Instantiate(WorldStaticData.prefabExplosions[i])` - the visual explosion
  prefab - while executing every gameplay side effect exactly as vanilla: the
  physics push (`ApplyExplosionForce`, gated on the prefab existing, like vanilla),
  the block destruction (`ChangeBlocks`), and the quest event
  (`QuestEventManager.DetectedExplosion`). Returns null = vanilla's no-prefab path.
- **Measured:** explode 10.57 -> 9.42 ms/explosion (-11%) at the blood-moon
  standard (~220 explosions). The bulk of explosion cost is the block-destruction
  application, which is gameplay and untouched (RESULTS §3f).
- **Gameplay impact:** none (server-side particle was never visible to anyone).

---

## DynamicMesh - dynamic (destruction) mesh maintenance

### `Enabled` (true) + `OnlyPlayerAreas` (true) + `PlayerAreaChunkBuffer` (2)
Bound dynamic-mesh regeneration to chunks near players (buffer = extra chunk ring).
- **Gameplay impact:** none in player-visible areas; distant destroyed-terrain
  meshes regenerate when a player approaches instead of immediately.

### `MaxRegionLoadMsPerFrame` (2) / `MaxActiveSyncs` (2)
Per-frame time budget for region loads and the concurrent mesh-sync cap - they
convert bursts into bounded per-tick work.

**On V3.4.0 b10 and V3.5.0 b16 this whole group is inert on a stock server.** The engine removed
every server-side dynamic-mesh call site and starts the subsystem only from the
console, so the values are written and nothing reads them. The mod reports it
rather than claiming the lever applied: `es status` prints `updates=0
inert=no-server-call-site`, and after 1200 UpdateTick frames the log carries
`mesh budgets are inert`. The values stay applied because a console-started
subsystem still reads them.

---

## Gc - managed-heap collection management

The BIG GC lever is a **launch env var**, not mod config (see "Launch environment"
below). These knobs manage the forced-collect path.

### `Gc.Enabled` (true) + `SkipForcedCollect` (true)
- **Mechanism:** vanilla `gmUpdate` forces `GC.Collect()` every ~120 s - a full
  stop-the-world mark of the entire heap (measured up to 479 ms at 6.9 GB) on a
  fixed timer regardless of need. The transpiler reroutes that call through a guard
  that skips it while the heap is below the safety ceiling.
- **Measured:** -28% late-tick overage at moderate churn (A7, RESULTS §1).
- **Gameplay impact:** none. Boehm still collects on allocation pressure; the guard
  only removes the fixed-timer full collect.

### `SafetyCollectAboveMB` (0 = AUTO) / `SafetyCollectRamFraction` (0.5)
The guard's safety net: force a collect anyway once the managed heap exceeds the
ceiling. AUTO derives it from host RAM (fraction x system memory) so a fixed number
can never sit below the real working set (which would fire every frame).
`0` is the AUTO sentinel on **both** knobs: it means "use the shipped default"
(0.5 of host RAM), not "no ceiling". Clamp [0, 0.95].

### `Incremental` (false) / `IncrementalPauseTargetMs` (0)
Opt-in Boehm incremental mode (collection in bounded slices). **Measured: marginal**
(churn is invariant; slice count rises as pause length falls). Off by default.
One-way per process: the collector mode is a P/Invoke that cannot be undone, so
`es reload` applies a late enable but a disable needs a restart.

---

## Pathfinding - A* nav-graph maintenance

### `GraphUpdateEveryTicks` (default `4`, clamp [1,200])
- **Mechanism:** `AstarManager.UpdateGraphs` (per-player follow-graph maintenance:
  merge, repositioning scan-queue drain) runs every Nth tick instead of every tick.
  It does NOT gate path *computation* - only graph maintenance cadence.
- **Measured:** the headline lever. At a breaking load: **-28.5% ms_per_tick,
  failing -> healthy**. At the blood-moon ceiling it holds `UpdateGraphs` at ~4 ms
  avg (RESULTS §1, §3h).
- **Gameplay impact at 4 (5 Hz):** nav graphs reposition up to 200 ms later after
  fast player movement - not measurable in zombie behavior in any A/B. Raising far
  above 4 risks visibly stale walkability for sprinting players.

### `MoveRescanThresholdSq` (default `100` = vanilla, clamp [100,10000])
- **Mechanism:** a follow-graph queues a rescan only after the observer drifts more
  than sqrt(threshold) grid units (vanilla 10). Larger = fewer `InitScan` rebuilds
  (the #1 allocator) at the cost of a staler walkability window on fast motion.
- **Measured:** multiplies with the cadence lever; at 400 (2x drift) rescans drop
  ~4x under wandering load.
- **Gameplay impact:** above ~400, zombies pathing to a sprinting/driving player
  can briefly walk stale terrain data.

### `PoolInitScanNodes` (default `false`, UNSAFE, v1.8.0)
- **Mechanism:** transpiles the `<ScanInternal>` iterator inside the EXTERNAL
  `AstarPathfindingProject.dll` to reuse the graph's fixed-size `LevelGridNode[]`
  (`Array.Clear` + reuse when the size matches) instead of `newarr` on every grid
  move - eliminating the #1 large allocation.
- **Measured:** allocation eliminated (top-alloc list, RESULTS §3c) but **no
  benchable steady-state win**; 25-min soak at a 10 GB heap: zero pathfinding
  exceptions, no leak (§3d).
- **Why off:** external-DLL IL surgery (fragile across A* updates) with no measured
  perf payoff; the megapause it targeted is already eliminated by the GC env. Final
  gate: a human visual pass for wall-clipping.

---

### `MaxPathEnqueuesPerTick` (default `0`, clamp [0,2000])
- **Mechanism:** Harmony prefix on `EntityAlive.FindPath`. Non-priority path
  requests past this count within one TickClock window are dropped (original not
  called); the clock advances once per `UpdateTick` invocation (= every frame,
  RESULTS 3k), so the budget is a true per-game-tick budget only at the vanilla
  20 fps and refills fps/20 times per tick at higher `Server.TargetFps`.
  `0` = unlimited (vanilla). Priority (attack target,
  investigate, alert ticks, active sleeper) always admits and does **not**
  consume the budget. If the TickClock driver patch is missing (MISSING TARGET
  at init), the cap fails open to vanilla admission (else it would silently
  become a lifetime cap); `DropPathWhenFarDistSq` does not read the clock and
  stays available.
- **Does not** change path *compute* drain (~8 starts/frame stock).
- **When to raise/set:** blood-moon path-spam A/B only; start around 32-128.
- **Default 0:** no behavior change until explicitly tuned.

### `DropPathWhenFarDistSq` (default `0`, clamp [0,4e6])
- **Mechanism:** drop non-priority `FindPath` when `aiClosestPlayerDistSq` is at
  least this (squared meters). `0` = off. Example `2500` = 50 m.
- Same priority bypass as the enqueue cap.
- **Default 0:** vanilla.


## Network

### `FastSingleTargetSend` (default `true`, v1.13.0)
- **Mechanism:** prefix on `ConnectionManager.SendPackage`: the pure single-target
  case resolves the recipient via the O(1) `ClientInfoCollection.ForEntityId` map
  instead of vanilla's linear scan over all clients. Every other filter mode falls
  through to vanilla untouched.
- **Measured:** -4.2% at 128 players, scaling with player count (RESULTS §2).
- **Gameplay impact: none, provably** - entityId is unique, so vanilla also
  enqueues to exactly the one client the map returns. Default ON per policy.

### `ClientListSnapshot` (default `true`)
- **Mechanism:** transpiler on
  `LiteNetLibAuthWrapperServer.ConnectionRequestCheck` reroutes the duplicate-IP
  scan's `Clients.List` enumeration through a private point-in-time snapshot
  (`ICollection.CopyTo`, which does not version-check) instead of the live list.
  The scan runs on the LiteNetLib receive thread (`UnsyncedEvents=true`), so the
  vanilla live enumeration races the main thread's join/disconnect mutations and
  throws "Collection was modified" under churn; the exception escapes the event
  dispatch and cascades into `RemoteConnectionClose` bursts for connected clients
  (engine RE: network.md 4.0; measured 302 close events over 4 min at 16-28 bot
  churn on stock).
- **Gameplay impact: none** - rate limiting, the pending-IP and password rejects,
  and Accept are untouched, and the decision semantics hold up to one copy
  instant (a client added mid-copy can be missed once). A copy that races a join
  is retried against a fresh count, and if every attempt loses the race the scan
  passes empty (fail open to accept, warned once per process), never crashes.
- **Default ON per policy**: removes a stock crash mode with no behavior change;
  set false only to reproduce the stock race in a controlled A/B (false restores
  the exact vanilla enumerator).

### `EntityDistributionEveryTicks` (default `1` = vanilla, clamp [1,4])
- **Mechanism:** prefix on `NetEntityDistribution.OnUpdateEntities` runs the whole
  replication pass every Nth tick. The pass is a state-driven scan (interest
  recomputed from live positions; change flags persist until sent), so a skipped
  tick DELAYS replication by 50 ms - it cannot lose state.
- **Measured curve** (matched ~562-zombie arms): stride 1/2/3/4 = 7.69/4.25/2.97/
  2.34 ms avg = -0/-45/-61/-70%. Diminishing past 2 (RESULTS §3g).
- **Gameplay impact at 2 (10 Hz):** entity positions arrive up to 50 ms staler;
  clients interpolate, and 10 Hz is a console-game norm - but fast movers (feral
  sprinters) may rubber-band. **Needs a human-eye pass before enabling as the
  static base.** The governor dynamically doubles this value under overload
  instead (capped at 4), so from the default base 1 it applies stride 2 and from
  a static base of 3 it escalates to 4 - never faster than you configured.

---

## CrowdCollisionLod - crowd collision resolution rate (v1.17.0)

Soft-push separation keeps running every tick; the lever staggers the broadphase
neighbor collision QUERIES behind it, in tight groups. Default OFF: the human A/B
returned null (see RESULTS §3r).

### `CrowdCollisionLod.Enabled` (default `false`)
- **Mechanism:** when on, each zombie resolves entity collision every Nth tick
  instead of every tick (see `ResolveEveryNTicks`). Default OFF: the A/B
  returned null.

### `ResolveEveryNTicks` (default `4`, clamp [1,16])
- **Mechanism:** each zombie fully resolves entity collision every Nth tick,
  striped by entityId on the mod's TickClock (exact at the vanilla 20 fps; above
  it the clock steps per frame, so coverage is guaranteed only when
  gcd(fps/20, N) = 1 - see `MidTickStride`). If the TickClock driver patch is
  missing (MISSING TARGET at init), staggering fails open to vanilla collision
  on every tick instead of freezing stripe slots.
  `4` = vanilla's own response-stagger cadence family.
- **Gameplay impact:** lower N is closer to vanilla; higher N trades collision
  fidelity for CPU. Disabled entirely while `CrowdCollisionLod.Enabled` is
  `false`.

---

## WorldTransfer

### `ChunkPackagesPerObserverPerTick` (default `3` = vanilla, clamp [1,32], EXPERIMENTAL)
- **Mechanism:** transpiles the unique batch constant in
  `ChunkManager.SendChunksToClients` so config controls how many chunks each
  observer encodes+sends per tick (each is a synchronous `Chunk.write` on the sim
  thread). Floor of 1 is a deadlock guard (0 would stall the send loop forever).
- **Measured:** could NOT be validated - the send path is ~1-2% of tick in every
  survivable test; the real join stall is region load/gen, which this does not
  touch (RESULTS §3e).
- **Gameplay impact below 3:** slower world transfer to joining players.
  Kept as an experimental knob only.

---

## AnimatorLod - reduced-rate animation for calm, distant zombies (v1.15.0)

### `AnimatorLod.Enabled` (default `false`)
- **Mechanism:** every zombie runs a full Unity Animator on the headless server
  (engine-side evaluation every frame; measured 19.9 ms/frame = 28% of the loaded
  frame at ~380 zombies with 24 players). This LOD disables the Animator component
  for calm, distant zombies (stopping the engine's per-frame evaluation) and manually pumps
  `Animator.Update(FarStride x dt)` on the entity's slot frame - root motion
  arrives in aggregate, state reads lag by at most the stride. Always full rate:
  within `FullRateDistSq` of a player, attacking, stunned, or dead.
- **Measured:** NO win at the clustered blood-moon standard - the correctness
  exemptions (near players / mid-attack) cover almost the entire horde during a
  siege (RESULTS 3m-bis). The prize is real only for DISPERSED populations
  (wandering hordes, far roamers) where coverage approaches 100%.
- **Gameplay impact:** server-side animation is invisible to clients (anim params
  are never netsynced; clients animate zombies locally); the exemptions protect
  combat timing (root-motion movement, attack cadence, stuns). Far zombies react
  with up to `FarStride` frames of animation lag.
- **When to enable:** servers whose load is dominated by spread-out roamers, not
  clustered sieges.

### `FullRateDistSq` (400 = 20 m) / `FarStride` (4 = 5 Hz at 20 fps)
Band and stride; clamps [100, 1e6] and [1, 10].

## Server - loop settings (v1.14.0)

### `Server.TargetFps` (default `0` = leave vanilla, clamp [0,120])
- **Mechanism:** sets `Application.targetFrameRate` at game start (persistent form
  of the non-persistent `settargetfps` console command) and re-asserts it
  periodically (`TargetFpsPatch`), because vanilla resets the frame rate back to
  its default some time after start - a one-shot apply silently loses. The frame
  loop runs
  `UpdateTick` every frame for housekeeping, work slices, and the network pump; the
  FULL tick (entity sim + replication) is gated internally at ~20 Hz **regardless of
  frame rate** - measured: `TickEntities`/`OnUpdateEntities` stay at 19.9 calls/s at
  fps 20 and fps 60 alike (RESULTS 3k).
- **Effect: none measured.** The delivery-jitter hypothesis was refuted
  (inter-send gap distributions identical at fps 20 vs 60 under matched load - the
  send path paces on the 20 Hz tick, not frames). Does NOT raise TPS or capacity.
  A human "somewhat smoother" impression at 40 predates the measurement and is
  unconfirmed - likely placebo.
- **Cost:** modest per-frame loop overhead + idle wakeups. **Recommendation: 0.**
- **Interactions:** the governor's EMA measures FRAME intervals, so its idle floor
  equals the frame target - `Normalize` therefore caps `Governor.OverBudgetMs` at
  1.2x the target frame interval (see `OverBudgetMs` below), and a `HealthyMs`
  above the cap's counterpart is pulled down with it. Cadence levers
  (`GraphUpdateEveryTicks`, replication stride) hook methods
  that run only in the FULL-tick branch, so they count full ticks and are
  fps-independent. The TickClock-sampled stripers (`MidTickStride`,
  `ResolveEveryNTicks`, `MaxPathEnqueuesPerTick`) do NOT share that property: their
  clock steps per `UpdateTick` invocation (= per frame), so they are exact at the
  vanilla 20 fps only - see the per-knob notes above.

### `Server.JobWorkerCount` (default `0` = vanilla, clamp [0,64], v1.16.1)
Unity job-worker pool size (vanilla default 31 on a 32-thread host). Runtime-settable
via `es reload`. **Measured: no resolvable effect on the saturated frame** (sweep
4-24 workers = noise) - the main thread's fence waits are serial, not pool-bound.
Ships 0; experimenters only (RESULTS 3p).

## Governor - adaptive load management (v1.12.0)

### `Governor.Enabled` (default `true`, v1.13.0)
- **Mechanism:** a `GameManager.UpdateTick` postfix tracks the tick-interval EMA
  (~32-tick horizon). Sustained EMA > `OverBudgetMs` for `WindowTicks` switches to
  the THROTTLED state: both throttle levers double from your CONFIGURED baseline
  (replication stride x2 capped 4, pathfinding cadence x2 capped 200), and full
  recovery restores those baselines exactly. Sustained
  EMA < `HealthyMs` switches back. Transitions respect `CooldownTicks`
  and are logged with the EMA that caused them.
- **Measured:** engages autonomously past the capacity ceiling; cushioned a ~435
  zombie overload at 128 ms/frame vs 299 unthrottled; restored vanilla within
  seconds of the load clearing (RESULTS §3i).
- **Gameplay impact:** ZERO while healthy (it does nothing). Under overload it
  applies the stride-2 staleness described above - in a regime where the
  alternative is a 3 TPS server for everyone. Default ON per policy.

### `OverBudgetMs` (57) / `HealthyMs` (52)
The hysteresis band, in FRAME-INTERVAL milliseconds (the EMA is measured on
UpdateTick, which runs per frame). The loop idles at exactly the frame target
(50 ms at fps 20, 25 at 40, 16.7 at 60) and never below, so `HealthyMs` must sit
ABOVE your idle frame time or recovery never triggers (proved live at fps 20 with a
45 ms threshold). Defaults assume the vanilla fps 20; a fps-40 tune would be e.g.
OverBudget 30 / Healthy 25.
**`Server.TargetFps > 0` caps `OverBudgetMs` at 1.2x the target frame interval**
(60 at fps 20, 30 at 40, 20 at 60), because the fps-20 default of 57 can never be
exceeded above ~18 fps and the governor would sit permanently healthy, i.e. off.
A band you tuned below the cap is kept as written; a wider one is pulled down and
named in the `config corrected` log. The floor is 20 ms, so a very high target
(fps 120 and up) can only be guarded against a 2x+ frame overrun.

### `WindowTicks` (100) / `CooldownTicks` (400)
~5 s of sustained signal to transition; ~20 s minimum between transitions.

### `AnimatorEmergency` (false) / `EmergencyOverMs` (80, floor OverBudget+5)
Tier 2 (opt-in, gameplay-affecting): when tier-1 throttling has not recovered the
tick and the EMA is past `EmergencyOverMs`, cull ALL zombie animators
(`Animator.cullingMode = CullCompletely`, `enabled` left true) - the animator
burden is measured at **~40% of the saturated 64-player frame** (fence check,
RESULTS 3o). Combat timing
degrades (timer-only attack cadence, no stagger, supplementary movement path) but
nothing despawns and clients see no visual difference (zombie animation is
client-local). Steps back down one tier at a time.

**Why still default-off (RESULTS 3s + 3t):** the original `Animator.enabled`
toggle could not be undone - after an off->on cycle the rig evaluates but emits
zero root motion (`deltaPosition=0`), so restored zombies crawl until death
(3s). Since v1.17.0 the emergency instead sets `cullingMode = CullCompletely`
(keeps `enabled`), which preserves the root-motion binding: live restore now
shows non-zero dp on moving rigs (3t). Residual dp=0 on some walkers plus a
missing saturation stress A/B keep it opt-in; feel WHILE active passed human eval.

---

## TickGuard - emergency load shedding (v1.13.0)

### `TickGuard.Enabled` (default `false`)
- **Mechanism:** same EMA tracking; when EMA stays above `ShedAboveMs` (a level
  the governor's throttles could not fix) for `WindowTicks`, it despawns the
  `ShedBatch` enemies FARTHEST from any player via the game's silent despawn
  (`RemoveEntity(Despawned)` - the vanilla distance-despawn path: no loot, no XP,
  no corpse), repeating each `CooldownTicks` until recovery, never below
  `MinEnemiesKept` living enemies.
- **Gameplay impact: REAL - it removes zombies.** The farthest-first order makes
  the cut least visible (players in combat keep their attackers), but a horde that
  should have 400 zombies will thin. Ties (co-located enemies share a distance
  exactly) break on the lower entity id, so the batch is the same one on every
  run. That is the explicit trade: a thinner horde
  at 20 TPS instead of a full horde at ~3 TPS. Default OFF because the mod does
  not silently change gameplay.
- **When to enable:** servers that routinely exceed the measured capacity ceiling
  (~147 endgame zombies at 64 players, RESULTS §3h) and prefer degradation over
  collapse.

### `ShedAboveMs` (70, floor max(60, `OverBudgetMs` + 5)) / `WindowTicks` (60) / `ShedBatch` (15, max 100) / `CooldownTicks` (100) / `MinEnemiesKept` (60)
Last-resort threshold well above the governor band (the floor scales with a tuned
`OverBudgetMs`, so shedding can never fire before throttling); ~3 s of sustained
overload per shed; bounded batch and a keep-floor so a bad config cannot wipe the
horde.

---

## Diagnostics

The former GC megapause probe (`GcMegapauseTest` + `WarmupSeconds` +
`GrowSeconds`) shipped in mod 1.5.0/1.5.1 (carried in the `[0.1.0]` artifact,
which packaged mod 1.17.0) and is deleted in the unreleased `[Unreleased]`
section of the CHANGELOG, so a config edited against that install really does
carry the three keys. They parse fine, nothing reads them, and the load names
each one (`config unknown key 'Diagnostics.GcMegapauseTest' ignored`): delete
them to silence the warning. The CHANGELOG `Breaking` section for the release
that removed them is the upgrade record. RESULTS.md keeps the evidence the
probe produced (measured 479 ms forced collect at 6.9 GB). Remaining knobs:

### `AllowBenchGod` (false) and `AllowFidelityProbes` (false)
Runtime allow-switches for the bench-only console commands. `AllowBenchGod`
covers `es benchgod on` (global player damage immunity, RESULTS 3q) and
`AllowFidelityProbes` covers `es animoff` / `es rigoff` (all enemy animators
culled, unguarded rig visual components disabled). Both default false: the
command REFUSES with an audited log line unless the matching knob is true in
the installed config (`es reload` applies it), so reaching the console alone is
not enough to make every player immortal or to degrade enemy combat timing on
a live server. The flags are independent, and the restore commands
(`es benchgod off`, `es animon`, `es rigon`) plus the read-only
`es animstate` are never gated, so an armed probe can always be walked back.
An armed probe is process state and outlives the config that allowed it, so
`es reload` closes that gap: with `AllowBenchGod` false it clears the latch,
and with `AllowFidelityProbes` false it releases an armed animator/rig probe
(the damage-immunity prefix also re-checks its allow-switch on every hit).
Both releases are no-ops when nothing is armed, so a repeated reload changes
nothing.
`es status` shows the switches as `benchgodAllow=` and `probeAllow=`. The
shipped template omits the whole Diagnostics group on purpose: absent keys keep
their defaults, so a fresh install refuses.

---

## Launch environment (scripts/run_server.sh, all EAC-safe)

| Env | Default | Effect |
|---|---|---|
| `GC_FREE_SPACE_DIVISOR` | `1` | Boehm heap headroom: heap ~= live x (1 + 1/divisor). At 1: full collections 3 -> 0 in the aggregate A/B window, worst STW 274 -> 0 ms (RESULTS §3). Costs RAM (~2x live). Use 2 if RSS matters. |
| `GC_NPROCS` | `nproc` | Parallel GC marking threads. Marginal but free. |
| `MONO_ENV_OPTIONS` | `-O=all` | Mono JIT full optimization: ~5% section-avg win, direction-consistent across all timed sections (single A/B pair). |
| `GC_INITIAL_HEAP_SIZE` | unset | Optional heap preallocation (e.g. `8G`) to avoid startup collection bursts. |
| `GC_USE_ENTIRE_HEAP` | unset | Set `1` to collect only when the whole heap is full (fewer collects; see the heap-size ceiling in [runtime-tuning.md](runtime-tuning.md)). |
| `SEVENDTD_GC_INCREMENTAL` | unset | Opt-in incremental GC: sets `GC_ENABLE_INCREMENTAL=1`; pair with `GC_PAUSE_TIME_TARGET` (ms) to cap each pause. |
| (`settargetfps` console cmd) | 20 | Tick rate = frame rate (see `Server.TargetFps` above for the persistent mod knob). |
| `SEVENDTD_CPU_AFFINITY` | unset | **Leave off.** Naive pinning measured a LOSS (+122% jitter): it defeats Ryzen CPPC preferred-core boost (HOST_TUNING). |
| `SEVENDTD_CONFIG` | auto | Path of the serverconfig XML passed as `-configfile`. Default: `server/serverconfig.optimized.xml` if present, else the repo-root one. Copied into the server root when it lives elsewhere; an existing differing file there is kept once as `<name>.pre-optimized`. |
| `SEVENDTD_LOGDIR` | `server/logs` | Where run_server.sh writes timestamped server logs. |
| `SEVENDTD_DS_DIR` | Steam default | Dedicated install root used by build/install/run scripts (same var as `make ... DS=`). |


---

## Console command (`es`, v1.13.1+)

`es status` prints the config file the values came from and whether it still
exists (`config=<path> enabledFile=<bool>`), every active lever value, plus
runtime lines: uptime, governor
tier, tick EMA, the replication/graph cadences actually in force after the
governor derives them, lifetime shed/drop counters from the silent hot-path
gates, the lifetime engagement counts of the cadence throttles
(`replicationSkipped`, `graphUpdatesSkipped`, `collisionOffTicks`), and a
`degraded=` line listing every fail-open path currently active as `key=count`
pairs (`none` when healthy). See [`PRODUCTION.md`](PRODUCTION.md) for what each
degradation key means.
`es reload`
re-reads `efficientserver.json` and applies it LIVE (all patches read the config
object per call - no restart needed). A reload whose apply step fails prints
`reload FAILED` naming the cause and then `es status`: the new file is live but
the failed levers are not applied, and the full exception is on the mod's ERROR
line in the server log. Diagnostics (BENCH ONLY, gameplay breaks while active):
`es animoff` / `es animon` toggle all enemy animators' culling mode
(used to measure the
19.9 ms animator slice; skips corpses; restore is verified complete - live 2026-08-09 runs at 8p/32p/64p
restored every rig with root motion intact, the old RESULTS 3s root-motion wedge
is refuted by the current restore path); an `es animon` issued with no world
loaded cannot restore anything, so it reports the emergency as STILL ARMED and
keeps the saved culling modes instead of dropping them, and `es animstate` prints a per-zombie
animator truth table
(enabled/speed/rootMotion/culling/params/velocity/deltaPosition/state) for
debugging revival and movement issues; `es rigoff` / `es rigon` toggle the unguarded rig visual
components (eyelid/gaze/feather/held-light-raycast; measured: no resolvable cost
at saturation variance); `es benchgod on|off` makes players damage-immune so
synthetic bench bots survive endgame hordes and the load stays an active siege
(RESULTS 3q spawn-equilibrium problem) - never on a real server. Arming `on`
additionally requires `Diagnostics.AllowBenchGod: true` (see above); without it
the command refuses and logs. Arming `es animoff` / `es rigoff` likewise
requires `Diagnostics.AllowFidelityProbes: true`; the restore commands stay
ungated. Taking either allow-switch back in the config and running
`es reload` is itself a restore: the armed benchgod / animator / rig probe is
released, so a run that was killed before its own cleanup cannot leave a
degraded server behind.
