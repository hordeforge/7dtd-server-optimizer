# EfficientServer results ledger (minute detail)

**Hub:** [`README.md`](../README.md).  
**Current pin:** V3.5.0 (b16). Every measurement below was taken on an earlier build (V3.0.1 or V3.1.0 unless noted) and has not been re-measured on V3.5.0.
V3.1.0 APM: [V310_APM_BASELINE.md](V310_APM_BASELINE.md) moderate 16p + heavy 48p + canonical 64p (004634/005248 mixed) + animator stress 20260803.

Authoritative record of every lever: RE target, mechanism, config knob, IL target,
A/B session IDs + numbers, and verdict. Companion: graded backlog
[`OPTIMIZATION_CANDIDATES.md`](OPTIMIZATION_CANDIDATES.md); bottleneck catalog
[`bottlenecks.md`](bottlenecks.md); allocation
[`ALLOCATION_UPSTREAM.md`](ALLOCATION_UPSTREAM.md). Next-work map:
[`PERF_RESEARCH_BRIEF.md`](PERF_RESEARCH_BRIEF.md).

All A/B captures: `7dtd-server-apm capture --only all,alloc`, 150 s window, matched load,
same world/seed, back-to-back restarts. Sessions under `~/.local/share/7dtd-server-apm/`.

## V3.5.0 application check (2026-12-21)

First run on V3.5.0 b16. Stock dedicated, fresh Navezgane world, no client, ES
1.23.0 Release. The log records
`versions: mod=1.23.0.0 Assembly-CSharp=0.0.0.0 game=V 3.5.0 (b16)`,
`init OK. matched methods=22`, and no `MISSING TARGET`. `es status` after 113 s
reported `dynamicMesh=True(buffer=2 regionMs=2 updates=0
inert=no-server-call-site)`, `graphUpdatesSkipped=562`, `tickEmaMs=50.0`, and
only the two known `EnvironmentAudioManager` skip degradations.

The dynamic-mesh budget group stays inert on this build: the engine still has no
server-side call site, the probes counted zero updates, and the liveness check
logged `mesh budgets are inert` at uptime 82 s.

Not re-run: the 120 s idle APM pair and every loaded-play campaign. The b18 idle
pair below and the V3.1.0 campaigns stay the last measured numbers, so the
GC-guard win (full collections 1 -> 0, worst STW 174.1 -> 0.0 ms) is not
re-measured on V3.5.0, and entity levers remain unmeasured under load.
Evidence: `.scratch/live-v350/evidence/server-output.log` sha256
`b3da5e7e1d5e03cdb9bbd2336c88ec8a680e069fd74740dd7e760f920e8d28ec`,
`es-status.txt` sha256
`d839720c021624bde4adb274ca92db7dc1436e7e915b478b68ea3c01213118c0`,
`install.log` sha256
`fb122c3de617396119afe191f828c98cf6270b98efffe25bf0d29ca2442ea723`, and
`commands.txt` sha256
`470ca2709295e0733151dc7dd23300130852695e3dd1ec6456db20b67b69f49c`.
Command: `./7DaysToDieServer.x86_64 -logfile server-output.log -batchmode
-nographics -dedicated -configfile=serverconfig.es.xml`, then `es status` over
telnet 8090.

## V3.4.0 application check (2026-11-05)

First run on V3.4.0 b10. Stock dedicated, fresh Navezgane world, no client, ES
1.22.0 Release. The log records
`versions: mod=1.22.0.0 Assembly-CSharp=0.0.0.0 game=V 3.4.0 (b10)`,
`init OK. matched methods=22`, and no `MISSING TARGET`. `es status` after 118 s
reported `dynamicMesh=True(buffer=2 regionMs=2 updates=0
inert=no-server-call-site)`, `graphUpdatesSkipped=593`, `tickEmaMs=50.0`, and
only the two known `EnvironmentAudioManager` skip degradations.

The dynamic-mesh budget group is inert on this build: the engine removed every
server-side call site, so the probes counted zero updates and the liveness check
logged `mesh budgets are inert` at uptime 87 s. That is the expected V3.4.0
behavior, not a patch failure.

Not re-run: the 120 s idle APM pair and every loaded-play campaign. The b18 idle
pair below and the V3.1.0 campaigns stay the last measured numbers, so the
GC-guard win (full collections 1 -> 0, worst STW 174.1 -> 0.0 ms) is not
re-measured on V3.4.0, and entity levers remain unmeasured under load.
Evidence: `.scratch/live-v340/evidence/server-output.log` sha256
`3328ab22e221b7d15fc571f3fd41c68e1227c5be44e88d6bf8b988d757cc58c2`,
`es-status.txt` sha256
`e894967203a5b8e55c1f97b4d3ea3614f6e8dd5b9b95f891147bef323b429273` and
`install.log` sha256
`f32d41976a5e358a292f9ff610a1a36134beaa2ac90081cfc43908588107b4be`.
Command: `./7DaysToDieServer.x86_64 -logfile server-output.log -batchmode
-nographics -dedicated -configfile=serverconfig.es.xml`, then `es status` over
telnet 8090.

## b18 idle pair (2026-11-05)

First live b18 measurement. Stock V3.3.0 b18 dedicated, fresh Navezgane world in
both arms, same server config, 120 s each, no client connected, APM bridge
present in both arms as measurement only, ES 1.21.0 Release on the candidate.
Entity simulation is observer-gated with zero players, so this pair exercises
the server loop and the GC guard, not entity AI.

| Metric | stock | EfficientServer |
|---|---:|---:|
| full collections in window | 1 | 0 |
| worst STW pause ms | 174.1 | 0.0 |
| late ticks | 10 | 4 |
| tick stall total ms | 306.4 | 60.0 |
| gmUpdate avg ms | 0.405 | 0.335 |
| gross alloc MB/s | 0.0559 | 0.0544 |

`es status` showed the graph throttle live (`graphUpdatesSkipped=1006`) and the
entity levers inert (`tasksSkippedFar=0`). This is a single idle pair, not a
re-measurement of the loaded campaigns above; the entity-tick and replication
wins still need a b18 run with clients. Evidence: `.scratch/live-b18/evidence/`
(`compare.md` sha256 `c99356b57f793a7ea6fa352dd454fa6cef043dcdadc70a16619c9200b9b7f146`,
`session-es/summary.json` sha256
`8c504af14c71facb44e46dbd0851f8e3318941300cef87eac83d189dc723492c`).

**Standing caveat:** absolute `ms_per_tick` drifts run-to-run (world state on
restart), so only **within-campaign** (off vs on, same session pair) deltas are
comparable. The mod's benefit is **load-dependent** - largest when the server is
tick-starved, small when it has headroom.

---

## Executive summary (campaign final, 2026-07-21)

**Headline numbers** (each A/B'd, sessions recorded below):
- Breaking load: **-28.5% ms/tick** (P1 throttle) - failing -> healthy.
- GC megapause **eliminated** (worst STW 274 ms -> 0; env `GC_FREE_SPACE_DIVISOR=1`
  + guard); tick-stall total -28% in the aggregate A/B.
- Replication wall: **-45%** at stride 2 (curve to -70% at stride 4), governor-managed.
- **Blood-moon capacity: ~147 -> ~232 sustained endgame zombies at 64 players (+58%)**
  under shipping defaults (adaptive governor).
- Emergency reserve: governor tier 2 (animators off, **~40% of the saturated 64p
  frame**) and TickGuard (farthest-first shedding) - both live-validated, both opt-in.

**The walls, precisely named:** entity tick (serial main-thread by design; the
per-zombie constant is fully attributed - 54% irreducible world-collision physics,
27% already-LOD'd AI, neighbor-collision share measured at only 4-6%), replication
(20 Hz-locked, O(N^2.26) player axis), engine job fences (~half the saturated 64p
frame is main-thread waiting; worker-pool size measured irrelevant). Frame rate is
NOT the tick rate. PhysX ~0. GC exonerated at saturation. Zero unattributed tick
time (0.4% residual). At 8 players no CPU ceiling exists at all.

**Honest refutations on record (eleven):** spatial interest grid, serialize-once,
mid-band stride, parallel interest scan, chunk-send throttle sizing, fps/TPS +
delivery jitter, buff-system throttling, clustered-horde animator LOD, job-worker
pool, crowd-collision LOD (neighbor share 4-6%), engagement-cap director (killed
by arithmetic pre-build).

**What remains beyond modding:** the custom-server long game (zdtd) for the frame
structure; ops config for capacity targets; allocation-source work for the ~13%
write-barrier tax.

---

## 0. Version history

| Ver | Change |
|---|---|
| 1.2.0 | AI LOD, dedicated skips, dynamic-mesh budgets, GC guard (A7), GC incremental (opt-in) |
| 1.3.0 | P1 pathfinding graph-update throttle (`AstarGraphThrottlePatch`) |
| 1.4.0 | P2 rescan dead-zone (`AstarMoveThresholdPatch`); 8 correctness/fidelity fixes; P3 dropped (unsound) |
| 1.4.1 | Follow-up fixes: DedicatedSkip drift log, Gc Normalize, Config test harness, config-disabled init label |
| 1.5.0/1.5.1 | GC megapause diagnostic (`GcDiagnostics`, opt-in) |
| 1.6.0 | #1 single-target fast send (`FastSendPatch`) |
| 1.7.0 | Mid-band tick-stride (measured no-win, default off) + config test harness |
| 1.8.0 | P4 InitScan node-array pool (unsafe, opt-in; alloc eliminated, no perf win) |
| 1.9.0 | P6 chunk-send throttle (experimental; mis-targeted, kept as knob) |
| 1.10.0 | Explosion particles skip (-11%/explosion) |
| 1.11.0 | Entity-replication stride (curve -45/-61/-70% at 2/3/4; governor-managed) |
| 1.12.0 | Adaptive governor (live-validated closed loop) |
| 1.13.0/1 | TickGuard shedding; defaults policy (FastSend+Governor on); descriptive config names; CONFIG.md; `es` console command (live reload) |
| 1.14.0-3 | Server.TargetFps (+enforcement; later measured no-effect - frame != tick); ambient-spectrum skip; anim/rig diagnostics |
| 1.15.0 | Animator LOD (20 ms prize, exemption-limited to dispersed populations) |
| 1.16.0/1 | Governor tier 2: animator emergency (~40% of the 64p frame); JobWorkerCount (measured null) |
| 1.17.0 | Path admission (default off); crowd-collision LOD (null A/B, default off); animator emergency rewritten to `CullCompletely` (root-motion-safe exit) |
| 1.18.0 | `ClientListSnapshot` (stock join-churn race, default on); apply-once knobs undo on reload; `es benchgod on` behind `Diagnostics.AllowBenchGod`; LICENSE.txt in the artifact |
| 1.19.0 | Logging collapsed to one `EsLog.Emit`; stride gate folded into `TickClock`; runtime unknown-key scan dropped (typos caught pre-packaging instead); SBOM and `.buildinfo.txt` dropped from the release zip |
| 1.20.0 | Admin/whitelist and `serverconfig*.xml` backup coverage; `ES_CONFIG_PATH` override; unknown config key named at load again; `es animoff`/`es rigoff` gated behind `Diagnostics.AllowFidelityProbes`; GC megapause diagnostic removed |
| 1.21.0 | Retarget to 7 Days to Die V3.3.0 b18 with all Harmony targets re-checked; bench config-guard backup named after the owning run pid |
| 1.22.0 | Retarget to 7 Days to Die V3.4.0 b10; dynamic-mesh budget lever detected as inert (probe counters, `es status`, warning) |
| 1.23.0 | Retarget to 7 Days to Die V3.5.0 b16; all 19 Harmony targets and 4 transpiler anchors held, chunk diagnostics rework recorded |

---

## 1. Shipped levers (A/B validated)

### P1 - pathfinding graph-update throttle (v1.3.0)
- **Target:** `AstarManager.UpdateGraphs(float)` (IL 185). Harmony **prefix**,
  returns `false` on non-Nth ticks.
- **Config:** `Pathfinding.GraphUpdateEveryTicks` (default 4; 1 = vanilla).
- **RE:** UpdateGraphs repositions the player-following voxel nav-graphs every tick;
  it also drains one queued grid move via `UpdateMoveGraph` (its sole caller - not a
  separate per-tick method, corrected 2026-07-18). Throttling slows the whole
  maintenance cadence by N; path *compute* (`FindPath`->`PathFinderThread`) is the
  separate every-tick system, so AI keeps moving against a slightly staler graph.
- **A/B (32 bots + ~270 zombies, breaking load):** sessions `074155` (off) /
  `074952` (on). **ms_per_tick 54.95 -> 39.28 (-28.5%)** - pulled the server from
  over the 50 ms budget (sub-20 TPS, tick-starved) to healthy 20 TPS. UpdateGraphs
  total -35%, avg 14.0 -> 3.1 ms (3-of-4 calls short-circuit), p95 -55%. Gross alloc
  -3.6%. **Fidelity: zombies 277 -> 277 stable** (vs 273 -> 266 baseline).
- **Verdict:** the standout. Turns a failing stressed server into a working one.
  Benefit is largest exactly when the server is drowning; small with headroom.

### P2 - rescan dead-zone (v1.4.0)
- **Target:** `AstarManager.UpdateGraphPos(AstarVoxelGrid, Vector2)`. Transpiler
  replaces the sole `ldc.r4 100` (the `SqrMagnitude` rescan gate) with config.
- **Config:** `Pathfinding.MoveRescanThresholdSq` (default 100 = vanilla; clamp
  [100, 10000]). Throws MISSING if the `100` constant drifts.
- **A/B (60 bots, 0 zombies, matched 116/111, dead-zone 100 vs 400):** sessions
  `085903` (100) / `090329` (400). **UpdateGraphs total -20.2%** (avg 5.78 -> 5.15,
  p95 34 -> 32) - hits its target. **ms_per_tick flat (+1.9%, noise)** because at a
  healthy ~20 ms/tick UpdateGraphs is only ~14% of the tick. A prior mixed-load run
  (`084350`/`085228`) was inconclusive (unequal zombie load).
- **Verdict:** real (-20% graph work) but tick-time-neutral except under
  graph-dominated stress. Ships vanilla-default (100); 400 is a mild safe tune.

### #1 - single-target fast send (v1.6.0)
- **Target:** `ConnectionManager.SendPackage(NetPackage, bool, int, int, int,
  Nullable<Vector3>, int, bool)`. Harmony **prefix**.
- **Config:** `Network.FastSingleTargetSend` (default false at ship; flipped to
  **true** in v1.13.0 under the defaults policy - see 3j).
- **RE:** vanilla linear-scans the whole `Clients` list filtering by `entityId`;
  `SendToPlayers` calls it once per tracked player, `updatePlayerList` calls
  `SendToPlayers` ~7x/entity/tick -> fan-out O(entities x players x clients). The
  prefix short-circuits **only** the pure single-target case via the existing
  O(1) `ClientInfoCollection.ForEntityId` map, then reuses `ClientInfo.SendPackage`
  (the game's own enqueue). Provably equivalent: `entityId` is unique, so vanilla
  also enqueues to exactly one client (identical send-queue refcount: one
  `RegisterSendQueue` + one `AddToSendQueue`). Every other filter mode -> vanilla.
- **A/B (pure player-scale, 0 zombies):**
  - 60 players (`013125`/`013542`): ms_per_tick -1.8%, NetEntityDistribution -2.5%,
    ConnectionManager.Update -0.2%. **60/60 clients stable.**
  - 128 players (`014109`/`014539`): **ms_per_tick -4.2%**, ConnectionManager.Update
    **-5.2%**, NetEntityDistribution -3.6%. **120/120 clients stable.**
- **Verdict:** correct + **scales with client count** (-1.8% -> -4.2% from 60 -> 128
  players), targeting the 450-500 player death-spiral wall. Marginal at low counts
  (the scan is a few cheap int-compares); grows with the regime it targets.

### Mid-band entity tick-stride (v1.7.0) - INCONCLUSIVE / low value
- **Target:** `EntityAlive.updateTasks` prefix. Entities in the mid band
  (`MediumAiDistSq` <= d < `SkipTasksFarDistSq`) run the heavy tail every
  `AiLod.MidTickStride`-th frame, striped by entity id. `CheckDespawn` every tick;
  alerted never strided.
- **Config:** `AiLod.MidTickStride` (default 1 = off, clamp [1,20]).
- **A/B (32 bots + ~290 zombies, stride 1 vs 4):** sessions `004441` (off) /
  `005308` (on). **No benefit:** ms_per_tick +7.5%, TickEntities +4.9% - but
  stride_on had ~6% more zombies (298 vs 281), so the deltas track the load
  imbalance, not the stride. **Fidelity OK** (entity-tick magnitude normal
  throughout - no despawn bug; `post=0` was a run-end observer-gating artifact).
- **Why low value (mechanism):** the entity-axis cost is **close-combat-bound** -
  the dominant cost is zombies within ~20 m attacking players (must run full AI),
  the far band is already skipped, and the 20-50 m mid band is a thin shell with
  few entities. Little middle ground to stride. Ships **default-off** (harmless);
  may help profiles with many mid-range wandering-horde entities, but not the
  standard close-combat load. Honest negative result - striding is not the entity
  lever; the entity cost is largely irreducible without breaking combat fidelity.

### AI LOD + dedicated skips + dynamic-mesh budgets + GC guard (v1.2.0)
- **AiLodPatch** (`World.EntityActivityUpdate` postfix): tighter far/medium/full
  `aiActiveScale` bands; cloth toggled level-triggered (self-heals, v1.4.0).
- **UpdateTasksLodPatch** (`EntityAlive.updateTasks` prefix): far-skip the whole
  tail; calls `CheckDespawn()` first so far entities still despawn (v1.4.0 fix).
- **DedicatedSkipPatch:** music/splash/environment-audio skips on dedicated.
- **DynamicMeshBudgetPatch:** player-area filter + load/sync budgets.
- **GcGuardPatch** (A7, `gmUpdate` transpiler): skip the forced 120 s `GC.Collect`,
  host-aware safety ceiling. **A/B (three-way):** at 150 zombies, guard -28% overage
  (2->1 full GC); at 128 players, wash (churn drives collects regardless).
- **Aggregate full-mod A/B (mod OFF vs all-ON, 32 bots + ~280 zombies, healthy
  38 ms baseline):** sessions `082030` (off) / `082834` (on). **ms_per_tick -8.0%**
  (UpdateGraphs -14.9%, NetEntityDistribution -16.8%, TickEntities -6.4%). Gross
  alloc +3.8% (noise). Fidelity intact. *Measured before #1 and the v1.4-1.6 work.*

---

## 2. GC / allocation findings

- **Cadence is a wash:** gross churn 15.16 / 14.84 / 14.52 MB/s across forced /
  guard / incremental at 128p. GC tuning is downstream of allocation.
- **Megapause diagnostic (v1.5.1, `Diagnostics.GcMegapauseTest`):** disabled Boehm
  under load, grew the heap 120 s, timed one forced collect. **PAUSE_MS = 479** on a
  **6.91 GB heap (~5.6 GB live)**, growing ~10 MB/s. Confirms a never-collect scheme
  concentrates the cost into one ~0.5 s freeze (scales with heap toward ~1 s+ at
  16 GB). `GC_get_heap_size` reports Boehm capacity (retained), so `freed` reads 0 -
  the pause is the real signal.
- **Corrected APM allocator ranking:** #1 `AstarVoxelGrid.InitScan`, #2
  `ItemStack.Clone`, #3 `TerrainSubMesh.Add`, #4 `PooledBinaryWriter.Write` ->
  `ChunkBlockChannel.Write`. Allocation is the true steady floor; **untouched by any
  shipped lever** (they cut CPU sections, not churn).
- **Heavy re-profile (2026-07-20, 48 bots + 334 zombies, 57 ms/tick over budget):**
  section wall is **`World.TickEntities` ~32 s** (entity sim, close-combat AI -
  irreducible per the stride test), then `NetEntityDistribution.OnUpdateEntities`
  15 s (O(N^2) interest). Churn allocators (after an **APM fix**, below):
  `ItemStack.Clone`, `InitScan`, `ChunkBlockLayer.OnLoad`, `ASPPathNavigate.CreatePath`
  (`new ASPPathFinder`/build - tiny, gated, skipped). No new *safe* Harmony target.
- **APM fix (found via this profile):** alloc attribution was skipping `System.` /
  `Unity.Profiling` but not `UnityEngine.`, so an engine struct leaf
  (`Quaternion.FromToRotation`, a 16-byte value type - impossible as a >4 KB alloc)
  was attributed instead of the game caller. Now skips `UnityEngine.` / `Unity.` too
  (consistent with the CPU filter); re-mining then revealed the real game allocators
  (`ChunkBlockLayer.OnLoad`, `ASPPathNavigate.CreatePath`). Regression-tested.
- **Buffer-retain correction:** `PooledExpandableMemoryStream.Reset()` = `SetLength(0)`
  keeps the buffer, so pooled stream buffers do NOT realloc in steady state - #5
  (presize+retain) downgraded. The reallocating allocator is `InitScan` (array +
  N `LevelGridNode` objects per move).

---

## 3. Current aggregate + honest state

- **At a breaking (tick-starved) load:** P1 alone = **-28.5% ms/tick**, failing ->
  healthy. This is the headline improvement.
- **At an already-healthy load:** full mod ~**-8%**; individual levers 2-5%.
- **At high player count (128p):** #1 adds **-4.2%** and scales toward 500p.
- **NOT summable** into one figure (levers overlap, regime-specific, run drift).
- **Definitive aggregate A/B (2026-07-20, v1.8.0):** true vanilla (mod `Enabled=false`
  + Boehm-default GC) vs everything-on (full safe mod + `GC_FREE_SPACE_DIVISOR=1`;
  both toggles verified live in `/proc/<pid>/environ`), matched ~320 zombies + 32 bots,
  150 s, sessions `053013` / `053846`. **The mod's win at a heavy-but-not-breaking load
  is smoothness, not raw throughput:**
  - **worst STW 274 ms -> 0 ms**, **full collections 3 -> 0**: vanilla ate a 274 ms
    megapause-class freeze (5.5 ticks lost at once) in the window; everything-on had
    zero full collections (the `GC_FREE_SPACE_DIVISOR=1` headroom + skip-forced-collect
    guard). This is the standout number.
  - **tick-stall total -27.9%** (9990 -> 7205 ms), late-tick share -13.9%.
  - **UpdateGraphs -26.6%** (3132 -> 2299 ms): the P1 pathfinding throttle delivering.
  - **Per-tick compute flat** (tick interval -1.4%, ms_per_tick +1.0%, TickEntities
    +2.2%, OnUpdateEntities +3.7%): at this load neither side fully tick-starves, and
    the entity/network walls are irreducible. The **-28.5% ms/tick headline is a
    *breaking-load* result** (vanilla tick-starved, mod pulls it back to healthy) - a
    regime heavier than this bench pushed into.
- **Biggest gains still on the table (unshipped):** the allocation floor / 479 ms
  megapause (P4 `InitScan` pooling, L1 serialize-once) and the two O(N^2.26/2.27)
  player-axis quadratic walls / death-spiral (spatial interest grid). See §5.

---

## 3b. Safe Harmony ceiling reached (proven 2026-07-20) + next levers

Deep bottom-up RE proved the two big remaining costs have **no safe Harmony lever**:
- **Entity tick (~32 s at 334 zombies):** close-combat AI. The mid-band stride
  A/B showed no win (thin shell; close entities need full AI, far are already
  skipped). Fidelity-bound.
- **Network replication (`OnUpdateEntities` ~15 s, O(N^2.26)):** interest is already
  distance-gated and cheap; the O(N^2) is **inherent replication** (each entity ->
  each nearby player). A spatial grid cannot cull genuinely-nearby players, a
  conservative cull breaks removals (desync), and network LOD hits the same
  close-high-interest wall as the AI stride. See
  [`bottlenecks.md`](bottlenecks.md) §5.

So the next-best levers are **not Harmony patches** - they are process/ops and config:

| Lever | Type | Why | Status |
|---|---|---|---|
| Boehm RAM-headroom (`GC_FREE_SPACE_DIVISOR=1` env) | process/env, EAC-safe | GC is ~30% of aggregate CPU; 128 GB host - trade RAM for **fewer collections** | **VALIDATED, see below** |
| ~~CPU affinity (naive main-thread pin)~~ | ops (host) | | **MEASURED LOSS** - pinning the sim thread to a fixed core HURT (jitter +122%): it overrides Ryzen CPPC preferred-core boost + adds cross-CCD latency. OS scheduler wins. See HOST_TUNING. Knob stays opt-in, default off. |
| `settargetfps` | vanilla console | caps the render/update rate (dedicated tick is separate) | documented |
| `ServerMaxAllowedViewDistance` (default 12) | vanilla config, gameplay tradeoff | fewer interested players per entity -> less replication (the only lever for the O(N^2) wall) | config |
| `MaxSpawnedZombies` / spawn caps | vanilla config, gameplay tradeoff | fewer entities -> less entity-tick | config |
| P4 `InitScan` node reuse | Harmony (UNSAFE) | #1 large-alloc, external-DLL iterator - fragile | **BUILT v1.8.0, default off - see §3c** |

**Boehm RAM-headroom A/B (2026-07-20, `GC_FREE_SPACE_DIVISOR=1` vs default, 40 bots
+ ~350 zombies):** sessions `015900` (default) / `020645` (headroom). Env verified in
`/proc/<pid>/environ`. **Boehm honors it:** full collections **2 -> 1**, total STW
**102.8 -> 72.5 ms (-30%)**, incremental slices -12% - and it did this with *higher*
gross churn (10.35 vs 8.7 MB/s), so the collection-frequency cut is the clean signal.
ms_per_tick read 58.6 -> 49.9 (-14.7%) but is **confounded** (default sustained ~370
zombies vs headroom ~326). Tradeoff: the *worst single* STW grew 52 -> 72 ms (bigger
heap = bigger mark; still ~1.4 ticks). **Verdict: a genuine EAC-safe, zero-code,
zero-fidelity-risk lever** - trades RAM (128 GB available) for fewer GC collections.
**Ship as a launch env var** (`GC_FREE_SPACE_DIVISOR=1` or `2`), NOT a mod P/Invoke
(env is EAC-safe and set before GC init; the mod path would force EAC-off). Prefer
`2` if RSS matters; `1` for max headroom. Not a `ms_per_tick` headline (GC is
downstream of allocation) but a real STW-smoothness win. See
[`runtime-tuning.md`](runtime-tuning.md).

## 3c. P4 InitScan node-array pool (first UNSAFE lever, A/B 2026-07-20)

`InitScanPoolPatch` (v1.8.0, `Pathfinding.PoolInitScanNodes`, **default off**)
transpiles the external `AstarPathfindingProject.dll` iterator
`LayerGridGraph.<ScanInternal>d__21:MoveNext()` to reuse the graph's fixed-size
`LevelGridNode[]` (`Array.Clear` + reuse when `Length==count`) instead of
`newarr LevelGridNode[]` every grid move. It attacks the **#1 large-allocation**
site (`AstarVoxelGrid.InitScan`, the megapause feeder).

**A/B (p4_off vs p4_on, 32 bots + ~314 zombies, 150 s, sessions `032225` / `033047`,
matched counts off 313->305 / on 314->309):**

| metric | off | on | delta |
|---|---|---|---|
| ms_per_tick | 48.6 | 46.7 | -3.9% (noise) |
| gross alloc MB/s | 8.07 | 8.33 | +3.2% (noise) |
| full collections | 3 | 3 | 0 |
| TickEntities totalMs | 39332 | 38260 | -2.7% (noise) |
| top large-alloc #1 | **`AstarVoxelGrid.InitScan`** | *(gone: `Entity.OnDestroy`, `StabilityInitializer`, `BlockEntityData`)* | **eliminated** |
| top churn | incl. `InitScan` | *(InitScan gone)* | **eliminated** |

**Mechanically works, cleanly:** server log `rerouted 1 LevelGridNode newarr ->
patched LayerGridGraph+<ScanInternal>d__21:MoveNext()`, `matched methods=7`, no
MISSING, **no pathfinding exception**. The `InitScan` alloc left both the large-alloc
and churn top lists (causal - it was #1 off, absent on). **Fidelity signals clean:**
zombies stable (309 alive), `TickEntities` cost comparable (still path-following; a
corrupted graph would freeze entities and collapse that cost - it didn't).

**But no measurable steady-state win:** gross alloc flat, collections unchanged. The
node array is **large but infrequent** (only on grid moves), so removing it doesn't
dent per-tick churn (dominated by `ItemStack.Clone` etc.) or the collection count at
a 150 s heap far below the 6.9 GB megapause threshold. Its real value is
**long-session heap-growth / megapause-tail** reduction, which a short bench cannot
capture.

**Verdict: keep BUILT, default off.** It is the cleanest unsafe lever (bounded,
concurrency-proven, fail-visible, no fidelity break in-bench) but pays off only on
multi-hour / blood-moon sessions where the large-object heap actually approaches the
megapause. **Final AI-fidelity sign-off needs a visual blood-moon soak** (bench signals
are necessary, not sufficient - subtle wall-clipping would not throw an exception).
Same honesty as the other unsafe levers: mechanically sound, marginal in benchable
steady-state.

## 3d. P4 fidelity soak (pool ON, 25 min sustained, 2026-07-20)

The A/B (§3c) proved P4 eliminates the alloc cleanly but gave no fidelity confidence
over time (a reused buffer could corrupt nav slowly, or leak). Soak: **pool ON only,
8 x 150 s captures over ~25 min, 32 persistent bots + ~300 zombies, heap 9.6 -> 10.3
GB** (already in the megapause regime). Per-sample: bot count (load-valid guard),
`alive` (AI-freeze guard), RSS, worst STW, and a cumulative grep for **any**
pathfinding exception (`NullReference|IndexOutOfRange|Argument` near
`Astar|LayerGridGraph|LevelGridNode|ScanInternal|Path|Grid`).

| t (min) | bots | alive | RSS MB | worst STW ms | nav exc |
|---|---|---|---|---|---|
| 3.2 | 32/32 | 352->349 | 9624 | 51.8 | 0 |
| 6.3 | 32/32 | 349->345 | 9891 | 55.2 | 0 |
| 9.5 | 32/32 | 342->326 | 10133 | 57.8 | 0 |
| 12.7 | 32/32 | 316->256 | 10156 | 60.2 | 0 |
| 15.8 | 32/32 | 304->229 | 10144 | 66.7 | 0 |
| 19.0 | 32/32 | 306->279 | 10539 | 65.3 | 0 |
| 22.2 | 32/32 | 364->319 | 10555 | 75.2 | 0 |
| 25.3 | 32/32 | 314->298 | 10295 | 78.3 | 0 |

**Fidelity: CLEAN.** Zero pathfinding exceptions across 25 min of sustained heavy
pathing at a 10 GB heap. `alive` stayed stable (zombies pathing, no freeze / mass
death), bots held 32/32 the whole run. **No leak:** RSS grew +672 MB then plateaued
(~10.1-10.5 GB); the reused node buffer does not accumulate. The unsafe lever is
**safe under load** - cleared for opt-in use.

**Two honest limits:**
1. **Still no proven perf win.** This is pool-ON only; there is no matched pool-OFF
   soak at a 10 GB heap, so the STW climb (51.8 -> 78.3 ms, monotonic with heap
   growth = the megapause-tail relationship: bigger heap = bigger mark) **cannot be
   attributed to or against P4**. Consistent with §3c: P4 buys fidelity-safe alloc
   elimination, not measurable speed.
2. **STW 78 ms worst != the 479 ms megapause.** That 479 ms was a *forced* full
   collect on a GC-disabled 6.9 GB heap (the `GcMegapauseTest` probe). *Natural*
   collections stay partial/incremental even at 10 GB (78 ms worst here). The 479 ms
   is a worst-case forced event, not steady state.

~~The one gate the soak cannot close is **visual wall-clipping**~~ **CLOSED
(2026-07-21): human-client pass** - chase pathing through buildings with forced
rescans + explosions showed normal routing, no through-wall or floating, zero nav
exceptions. P4 is now fully fidelity-validated (bench + soak + human); it stays
default-off only because it has no measured perf win.

**Bench-driver bug found + fixed mid-soak:** the first attempt collapsed at sample 2
(`alive` 282 -> 5). Root cause was **not P4** - `modab.start_bots` hard-codes
`LOADGEN_TIMEOUT=600000` (10 min), so all 32 bots hit `timeout_alive` and disconnected
~11 min in; with no players, spawned zombies despawned. Fixed with a soak-local
`start_bots_long()` (38 min lifetime) + a per-sample `bots/32` guard that flags a
collapse inline instead of misreading it as corruption.

## 3e. Chunk-send throttle (P6, EXPERIMENTAL, 2026-07-20)

`ChunkSendThrottlePatch` (v1.9.0, `WorldTransfer.ChunkPackagesPerObserverPerTick`,
default 3 = vanilla) transpiles the batch-cap constant in
`ChunkManager.SendChunksToClients` to spread a mass-join chunk transfer across more
ticks. Built + smoke-verified (`rerouted 1 chunk batch-cap constant -> patched
ChunkManager:SendChunksToClients()`, matched methods=8, no exception), tests cover the
clamp + deadlock guard. **Kept as an opt-in experimental knob; NOT validated.**

Motivation was the observed "other players lag when someone joins/transfers." RE
(bottlenecks §3) flagged the chunk pipeline as ~56-60% of *instrumented sections* - but
that is section-relative, not tick-relative; in absolute terms it is ~1-2% of the tick
wall at reachable loads. Three A/Bs tried to size the prize:

| test | method | result |
|---|---|---|
| clustered join | 40 bots join at spawn (share chunks) | `SendChunks` +559 ms (~1.2% tick); bots survive; too small to show a throttle win |
| simultaneous spread | 40 bots teleported to distinct unexplored regions | multi-minute **load/gen freeze**, synthetic bots time out and disconnect (0 players); the freeze is region **load/gen**, not send |
| staggered spread | teleport one region every 4 s | trivial - `SendChunks` +13 ms (noise), stall even dropped; top riser was `UpdateGraphs` |

**Findings:** (1) `SendChunksToClients` (the P6 target) is modest and downstream in
every *survivable* test. (2) The catastrophic join stall is **synchronous region
load/generation on the sim thread** (`RegionFileManager` + chunk gen), which P6 does
not throttle. (3) **Measurement wall:** the regime that actually hurts (a wave landing
in distinct unexplored regions at once) stalls the server hard enough to kill the
synthetic bots - real clients ride it out as lag, bots disconnect - so it cannot be
cleanly A/B'd with the current harness.

**Verdict: P6 is mechanically sound, low-risk, default-inert, but unproven and likely
mis-targeted.** Kept as an experiment. The real join-lag lever is the sim-thread chunk
load/gen (a big, *risky* structural target: players need those chunks to not fall
through the world, and moving gen off-thread races the sim). Next honest step if
pursued: a load/gen profile with a bot harness that survives the freeze (raised
keepalive tolerance), to size the real cost before touching the gen path.

## 3f. Explosion cost anatomy + particles skip (v1.10.0, 2026-07-20)

At the blood-moon standard load (64 players + ~550 endgame zombies, GS250; see
`7dtd-loadgen/BLOODMOON.md`), `GameManager.explode` was a top-3 per-frame cost
(~10 ms/explosion, ~220 explosions per window: exploding cops + demolishers).
Sub-split via four new bridge sections (`Explosion:AttackBlocks`,
`Explosion:AttackEntites`, `GameManager:ExplosionClient`, `GameManager:ChangeBlocks`):

| stage | avg/explosion | nature |
|---|---|---|
| `Explosion.AttackBlocks` (damage sphere) | 1.3 ms | gameplay |
| `Explosion.AttackEntites` (OverlapSphere + LOS + DamageEntity) | 0.2 ms | gameplay |
| `GameManager.ExplosionClient` | 9.0 ms | mixed, see below |
| - of which block-destruction application (`ChangeBlocks`: SetBlock + chunk dirty + stability + broadcast to 64 clients) | ~7.9 ms | **gameplay, the true bulk** |
| - of which `Object.Instantiate` of the visual explosion prefab | ~1.1 ms | **pure waste on a headless server** |

**A/B (vanilla vs `SkipOnDedicated.ExplosionParticles`, matched ~550z arms):**
explode 10.57 -> 9.42 ms/explosion (-11%), ExplosionClient 9.00 -> 7.87 ms. The
patch (`ExplosionParticlesPatch`, default on) keeps every gameplay side effect
(physics push, block changes, quest event; all vanilla-gated) and skips only the
prefab Instantiate.

**Honest verdict:** a real but small win (~1.1 ms/explosion, ~10%). The initial
hypothesis (Instantiate = 85%) was WRONG - the bulk is `ChangeBlocks`, i.e. applying
and broadcasting the block destruction, which is gameplay and irreducible by a skip.
The remaining explosion-cost levers are ops knobs with gameplay tradeoffs
(`BlockDamageAIBM` server config scales AI blood-moon block damage down, directly
shrinking the ChangeBlocks batches) - not code.

## 3g. Entity-replication stride (v1.11.0, A/B 2026-07-20)

`EntityDistributionStridePatch` (config `Network.EntityDistributionEveryTicks`,
default 1 = vanilla, clamp [1,4]) prefixes `NetEntityDistribution.OnUpdateEntities`
to run the replication pass every Nth tick. Safety basis (IL): the pass is a
**state-driven scan** - interest is recomputed from current positions each visit and
change flags persist on entries until sent - so a skipped tick *delays* replication
by 50 ms, it cannot *lose* state. Clients interpolate motion; 10 Hz entity
replication is the console-game norm.

**A/B at the blood-moon standard (64 players + ~580 endgame zombies, stride 1 vs 2):**

| metric | stride 1 | stride 2 | delta |
|---|---|---|---|
| OnUpdateEntities avg | 7.69 ms | 4.25 ms | **-45%** |
| OnUpdateEntities total/window | 38.5 s | 21.2 s | **-45%** |
| GameManager.UpdateTick avg | 17.2 ms | 14.1 ms | -18% |
| frame time | 230 ms | 175 ms | -24% (mild zombie-count confound, 594 vs 572) |
| players / alive | 64, stable | 64, stable | connections + entity counts clean |

**The largest single lever measured since P1** - it halves one of the two O(N^2)
player-axis walls with a one-line skip. The bridge times the method wrapper, so
"calls" stay ~equal in both arms; the halved *avg* is the skip signature (half the
visits do full work, half return immediately).

**Ships default OFF (stride 1) - human-pass CONFIRMED (2026-07-21).** A live A/B
with a human client (identical feral waves at stride 2 then stride 1) found stride 2
**visibly less smooth** - the verdict is final: never a static base, governor-only
(under overload, where staleness beats collapse). Baseline note: some rubber-banding
exists even at stride 1 when zombies collide with each other - that is vanilla's
server-side collision correction, untouched by the mod (and why stride 2 amplified
it: corrections arrived at half rate).

**Full curve (2026-07-21, matched ~562-zombie arms):** stride 1/2/3/4 =
7.69 / 4.25 / 2.97 / 2.34 ms avg (-0 / -45 / -61 / -70%). Textbook `cost/N + ~1 ms
fixed`; returns diminish hard past stride 2 (2->3 buys 1.3 ms, 3->4 only 0.6 ms)
while staleness rises linearly (+100/+150 ms). **Stride 2 is the recommended
throttle point**; 3-4 exist for headroom experiments, not production.

## 3h. Capacity ceiling + zero dark matter (2026-07-20)

**Capacity sweep** (64 players, everything-on + replication stride 2, endgame mix
stepped +40/round until frame > 55 ms twice): **64 players sustain ~147 endgame
zombies at 20 TPS; sustained break by ~245** (coarse: the spawn overshot 147 -> 244,
so the true edge is between). This is the operator number for the blood-moon regime.
Curve + full section dumps: `~/.local/share/7dtd-server-apm/capacity_{curve,sections_*}.json`.

**Re-swept under the v1.13.0 SHIPPING defaults (2026-07-21, governor managing the
levers dynamically instead of a static stride): 64 players sustain ~232 endgame
zombies at 20 TPS, first sustained break ~279-378.** The governor stack raised
sustained capacity **+58%** over the static-stride sweep (147 -> 232): it absorbs
spawn spikes (a transient 65 ms round at 93z recovered instead of ending the sweep)
and holds 51 ms at 232z. Curve:
93@50 / 185@50 / 232@51 / 279@78(OVER) / 378@106(OVER).

**Dark-matter attribution: ZERO.** Seven previously-untimed UpdateTick/OnUpdateTick
callees were added to the bridge (`GameStateManager:OnUpdateTick`,
`ChunkManager:GetActiveChunkSet`, `MainThreadCacheProtectedPositions`,
`MultiBlockManager:MainThreadUpdate`, `updateChunksToUncull`, `checkPOIUnculling`,
`Conductor:Update`). With the correct main-thread-only child list, UpdateTick is
**fully attributed**: 95,811 ms parent vs 95,424 ms children (0.4% residual) at the
ceiling. No hidden lever exists. Composition at the ceiling: **TickEntities 63%**,
OnUpdateEntities 30% (already stride-halved), SendChunksToClients 5%, all else < 2%.

Caveat on naive parent-minus-children: `TickEntitiesSlice`/`Flush` (~58.7 s each)
must be excluded because they are **nested**, not parallel - IL proves
`TickEntitiesFlush` = `TickEntitiesSlice(list.Count)` and `Slice` is called from
inside the `TickEntities` path, so all three sections time the *same* work (that
made the first-pass residual read "-122%").

**Slice-mechanism RE (2026-07-21, corrects an earlier claim):** the entity tick is
**100% serial on the main thread**. "Slices" spread entity ticks across *frames*
(amortization: `UpdateTick` either runs one bounded `TickEntitiesSlice()` + `Flush`
per frame or the full `TickEntities`), never across cores. There is no worker pool,
no sync barrier, and no thread count to raise - the hoped-for "widen the slice
workers" lever does not exist. Parallelizing the entity tick would be NEW threading
into shared mutable world state (the SIM_PARALLELISM minefield), not a tweak of
existing parallelism.

**Mono JIT `-O=all` (env, EAC-safe): ~5% win, single-pair evidence.** A/B at the
blood-moon standard: UpdateTick 17.05 -> 16.19 ms (-5.0%), TickEntities -4.4%,
OnUpdateEntities -6.8%, explode -1.4% - direction-consistent across every timed
section, with the `-O=all` arm carrying *more* zombies (562 vs 549). One matched
pair, so not noise-proof, but free: shipped as the `run_server.sh` default
(`MONO_ENV_OPTIONS=-O=all`, overridable).

**Unity PhysX share: negligible.** From the all-thread perf stacks of the heavy
vanilla session (`053013`, ~320 zombies): physics symbols are 5 of 55,367 samples
(**0.0%**) - zombies move via the character controller / nav path, not rigidbody
simulation, so engine physics is not a hidden cost even at horde scale.

**Conclusion: the optimization campaign is complete.** Every millisecond of the tick
at the ceiling is attributed to a known, measured cost; the two remaining masses
(entity tick, replication) are the engine walls, one of which the stride already
halves. Further gains are ops config (spawn caps at ~147, `BlockDamageAIBM`,
ViewDistance) or the custom-server long game.

## 3i. Adaptive load governor (v1.12.0, validated live 2026-07-21)

`GovernorPatch` (config `Governor.*`; shipped default-off at v1.12.0, flipped to
**default-on** in v1.13.0 under the defaults policy - inert while healthy) closes the loop on the proven
throttle levers: a `GameManager.UpdateTick` postfix tracks the tick-interval EMA
(over ~32 ticks) and moves between two states:
- **vanilla** (replication 20 Hz, configured graph cadence) while healthy, and
- **throttled** (replication stride 2 = 10 Hz, graph cadence x2) under sustained
  overload,
with hysteresis (`OverBudgetMs=57` / `HealthyMs=52`), a transition window
(`WindowTicks=100` ~ 5 s) and a cooldown (`CooldownTicks`). Every transition is
logged with the EMA that caused it. It introduces no new behavior - it schedules
the individually-A/B'd levers (RESULTS 3g, 1).

**Live validation (48 players, horde pushed to ~435 endgame zombies, then killed):**
- `Governor: tick EMA 59.8ms > 57ms - THROTTLED (replication 10 Hz, graph /8)` -
  engaged autonomously during the spawn climb.
- Under overload the throttled server ran **128 ms/frame vs 299 ms unthrottled** at
  comparable zombie counts (test 1 vs test 2) - the cushion is real.
- After `killall`: `Governor: tick EMA 50.2ms < 52ms - restored vanilla`. Full cycle
  PASS.

**Design bug caught by the first live test:** a healthy 20 TPS loop *idles at
exactly ~50 ms interval* - it never goes lower - so the original recovery threshold
(45 ms) was unreachable and the governor never stepped down. `Normalize` now
enforces the hysteresis gap instead of a fixed 51 floor: `HealthyMs` is clamped to
`OverBudgetMs - 5` (regression-tested) and defaults to 52, so a high-fps tune can
legitimately sit below 50 while the 20 fps tune still cannot.

## 3g-bis. Parallel interest scan: audited and REJECTED (2026-07-21)

The proposed follow-up to the stride (fan the OnUpdateEntities interest compute
across workers, enqueue serially) fails the read-safety audit on three counts:

1. **The per-pair work is not math, it is side effects.** `updatePlayerEntity`
   (IL 222) is dominated by 8x `ConnectionManager.SendPackage` + 7x package
   `Setup` + `HashSet` Add/Remove - all serial by nature. The parallelizable
   compute is one distSq + a set lookup.
2. **The reads cannot leave the main thread.** The outer scan does 8 Unity
   `transform.position` reads - main-thread-only API - so workers would need a
   main-thread snapshot pass first, adding the very work being saved.
3. **Amdahl.** With the stride already cutting the pass to 4.25 ms (governor
   engages it dynamically), the parallel-safe minority caps the win under
   ~1.5 ms/frame - against reimplementing a version-fragile method with
   thread-ordering semantics on the wire.

Verdict: not worth building at any realistic load. The replication wall's
practical management is the stride curve (§3g) + the governor (§3i).

## 3j. TickGuard emergency load-shedding (v1.13.0, validated live 2026-07-21)

`TickGuardPatch` (config `TickGuard.*`, **default off - it removes entities, a real
gameplay impact**) is the last defense layer above the governor: when the tick EMA
stays over `ShedAboveMs` (70, a level throttling could not fix), it despawns the
`ShedBatch` enemies FARTHEST from any player via the game's silent despawn
(`RemoveEntity(Despawned)` - vanilla's distance-despawn path: no loot, no XP), one
batch per cooldown, never below `MinEnemiesKept`.

**Live validation (48 players, horde pushed to ~522 endgame zombies = 3.5x the
capacity ceiling):** the full production stack engaged in order - governor first
(`EMA 61.8ms -> THROTTLED`), then TickGuard shed 15-at-a-time (every transition
logged with counts), driving the horde 522 -> 279 and the frame **167 -> 56 ms**:
a server that would have sat at ~3 TPS recovered to essentially 20 TPS with no
external intervention. VERDICT: PASS.

Also in v1.13.0 (defaults policy: ON when perf-positive with zero gameplay impact):
- `Network.FastSingleTargetSend` default **true** (provably equivalent).
- `Governor.Enabled` default **true** (inert while healthy).
- SkipOnDedicated keys renamed to say what is skipped:
  `DynamicMusicSystem`, `WaterSplashParticles`, `EnvironmentAudioUpdates`,
  `ClothAndJiggleBoneSimulation` (no back-compat by design).
- Full per-option reference: [`CONFIG.md`](CONFIG.md).

## 3k. Frame rate vs tick rate: measured architecture (2026-07-21)

Three live measurements on a running server (settargetfps via telnet, bridge data),
which corrected each other in sequence - recorded in full because the middle step is
a trap others will hit:

1. **The bridge's "tick interval" follows fps** (50/25/16.7 ms at fps 20/40/60).
   Misleading: that metric times `GameManager.UpdateTick` CALLS, and UpdateTick runs
   once per Unity FRAME.
2. **World-clock speed is fps-invariant** (21.4 vs 21.5 game-min/real-min at 20 vs
   60) - so no game-speed breakage either way.
3. **The decisive one - per-section call rates at fps 20 vs 60:**
   `UpdateTick` 19.9 -> 59.7 calls/s (per frame), but `World.TickEntities` and
   `NetEntityDistribution.OnUpdateEntities` stayed at **19.9 calls/s at BOTH** - the
   full entity-sim + replication tick is gated internally at ~20 Hz regardless of
   frame rate.

**Architecture:** frame loop (targetfps, default 20) runs UpdateTick every frame for
housekeeping, work slices, and the network pump; inside it, the FULL tick (entity
sim, replication, block falls) fires on a fixed ~20 Hz timer. Raising fps does NOT
raise TPS, does not change ms_per_tick, and leaves every capacity number in this
ledger untouched.

**What higher fps buys: nothing measurable - refuted three ways.**
1. Inter-sendto gap distributions at fps 20 vs 60 (light load, proper arm control
   after the enforcement patch invalidated the first attempt) are statistically
   identical - send pacing follows tick-produced data, not frames.
2. Under production load (24 clients + 150 zombies): **recv 1,200 calls/s and send
   1,642 calls/s with 86-96% of inter-call gaps under 2 ms** - both directions run
   on dedicated network threads (LiteNetLib receiver, per-connection writers) at
   wire speed, so the frame loop cannot pace wire timing in EITHER direction. This
   also kills the input-latency variant of the hypothesis.
3. The sim tick is locked at 20 Hz regardless of fps (this section).
The human "somewhat smoother" observation at fps 40 is unbacked by any wire- or
sim-level measurement; placebo is the leading explanation. Cost is real (per-frame
loop overhead ~15 -> ~17 ms-CPU/s at 20 -> 60 idle). **Recommendation: leave
`Server.TargetFps` at 0.**

**`Server.TargetFps` (v1.14.0/1, default 0 = vanilla):** persistent knob for the
frame rate (vanilla `settargetfps` does not survive restarts; v1.14.1 re-enforces
against vanilla's post-start reset). Measured: no effect on send timing, tick rate,
or capacity - keep 0 unless experimenting.
Governor note: the governor's EMA watches FRAME intervals (UpdateTick postfix), so
its idle floor equals the frame target - thresholds calibrate to targetfps (clamps
widened in v1.14.0; defaults assume fps 20).

## 3l. Real blood-moon event test (2026-07-21)

Three actual in-game blood-moon nights (scheduled day 7/14 via `BloodMoon SetDay`,
triggered by settime jumps; 8 then ~29 bots at gamestage 250, MaxSpawnedZombies 120)
under the full shipping stack:

- **Event compatibility: clean.** The AIDirector spawner ran its nights with the mod
  active - zero game/nav/mod exceptions, frame healthy throughout, governor
  correctly silent (never needed).
- **The real event cannot stress the capacity ceiling with clustered players:** its
  per-party concurrency cap (`BloodMoonEnemyCount` = 8) held the horde at ~18
  concurrent zombies despite ~29 GS-250 players in one cluster - authentic vanilla
  pacing, not a mod effect. Capacity/stress work therefore stays on the synthetic
  blood-moon standard (`7dtd-loadgen/BLOODMOON.md`), which bypasses the pacing.
- Config note: a `BloodMoonFrequency=1` edit in the loadgen serverconfig was not
  honored (game kept freq 7); scheduled-day time jumps were used instead.

## 3m. New RE: zombie animators run fully on the headless server (2026-07-21)

Deep RE of the per-entity cost paths found the first genuinely new target since the
campaign concluded:

**Every zombie runs a full Unity Animator on the dedicated server.** `EModelBase.Init`
HAS a dedicated strip path (`AvatarControllerDummy` + disabled animators) but
deliberately bypasses it for `RootMotion || HasRagdoll` entities - which is ALL
zombies (`zombieTemplateMale`: both true). Server zombies get the real
`AvatarZombieController`, enabled animators, `cullingMode = AlwaysAnimate`, and a
forced `SetVisible(true)` to defeat the invisible-culling early-out. Per zombie per
frame: engine-side animator evaluation (state machines, bone transforms, root-motion
solve) + ~1000 IL of Update/LateUpdate with 6-8 `GetCurrentAnimatorStateInfo` calls.

**Why a naive skip breaks the game (three hard gameplay dependencies):**
1. Root motion: server-authoritative zombie displacement folds `Animator.deltaPosition`
   into `Entity.motion` (walk cycles, lunges, stagger movement).
2. Attack cadence: `IsAnimationAttackPlaying` mixes a wall-clock timer with the live
   animator tag-hash; the damage gate reads it.
3. Stuns: with a dummy controller every stun clears next tick - stagger/knockdown
   vanish from combat.
TFP built exactly this strip and excluded zombies on purpose.

**MEASURED (es animoff A/B, 24 bots + ~379 endgame zombies, compute-bound 71.7 ms
frames): the animator slice is 19.9 ms/frame = 28% of the loaded frame** - frame
71.7 -> 51.8 ms with animators off, engineGap 67.4 -> 47.0 confirming attribution.
~51 us per zombie per frame of engine-side animation nobody renders. **The single
largest headless-waste finding of the campaign** - larger than every shipped lever
except P1's breaking-load result. The lever is **animator LOD**: disable + manually
pump `Animator.Update(accumulatedDt)` every Nth frame for calm, distant zombies
(exempt attacking/stunned/ragdolling - root motion, attack cadence, and stuns read
animator state; a plain permanent skip breaks combat, RESULTS above). Probe note:
`es animon` restore is imperfect (plain `enabled=true` does not fully revive rigs -
the frame stayed low after restore at near-constant zombie count); restart clears
it, bench-only tool.

**Buff/effect system: NOT VIABLE** - already throttled at every layer (radiated regen
effect fires once per 50 ticks; stats on a 10-tick decade; netsync ~100 ticks). The
per-tick residual is ~1-2 ms per SECOND at 60 zombies. Only micro-fix: a cached list
in `EffectManager.GetValuesAndSources` (2 allocs/s/NPC), not worth it alone.

## 3m-bis. Animator LOD built + A/B: prize is population-shape-dependent (v1.15.0)

`AnimatorLodPatch` (config `AnimatorLod.{Enabled(false), FullRateDistSq(400),
FarStride(4)}`) implements the lever: for calm, distant zombies the Animator
component is disabled (stopping the engine's per-frame evaluation - the measured
20 ms) and manually pumped via `Animator.Update(stride x dt)` on the entity's slot
frame, so root motion aggregates and state reads lag by at most the stride. Always
full-rate: near players, attacking, stunned, dead. Re-enable pumps `Update(0)`
(fixing the stale-rig revival the bench probe exposed).

**A/B at the blood-moon standard (64 players + ~420-457 endgame zombies):**

| arm | frame samples | verdict |
|---|---|---|
| lod_off | 119.5 / 124.8 / 159.6 ms | baseline |
| lod_on (20 m band) | 119.9 / 120.9 / 118.0 ms | no win - nearly all zombies within 20 m of 64 players = exempt |
| lod_tight (5 m band) | 138.9 / 109.1 / 160.5 ms | no resolvable win - melee zombies cycle `attackPlayingTime` (~2 s/swing) = exempt anyway |

**The honest mechanism:** the correctness exemptions (near/attacking/stunned) fire
for almost the entire horde during a siege - exactly the regime where the 20 ms
prize lives. Server-side animation is client-invisible (params never netsynced), so
the exemptions exist purely for combat correctness, and combat is precisely what a
horde does. **The lever therefore pays only for DISPERSED populations** (wandering
hordes, far roamers, screamer trains) where coverage approaches 100% and the full
~50 us/zombie/frame is recoverable. Ships default OFF as a situational knob; the
clustered blood-moon ceiling is NOT moved by it. (Also noted: frame variance at
this saturation is 109-160 ms within an arm - 3-sample A/Bs cannot resolve effects
under ~15 ms; a longer capture is needed for any future refinement.)

## 3n. Client-only-code sweep (2026-07-21)

Systematic RE hunt for further headless waste beyond the six shipped skips. The
dedicated binary is a separate STRIPPED build (empty `Audio.Manager.FrameUpdate`,
empty `createWeatherEffects`) and TFP's guards consistently sit AFTER
gameplay-coupled preludes (`SignalAI` before the audio guard, `PlaySoundInServer`
before the particle guard, `UpdateSunMoonAngles` before the sky guard) - the
recurring trap for naive prefix-skips.

**Found and actioned:**
- **`WorldEnvironment.AmbientSpectrumFrameUpdate` skip (v1.14.3, default on):**
  ~650 IL of per-frame ambient-spectrum lerp ending in `RenderSettings` color writes;
  the consumer chain (LightManager light level -> stealth) is client-computed.
  `SkipOnDedicated.AmbientLightSpectrumUpdates`.
- **Entity-rig visual MonoBehaviours (NEEDS MEASUREMENT, `es rigoff/rigon` probe in
  v1.14.3):** unguarded per-entity per-frame components instantiated by
  `SDCSUtils.setupBase` (zero IsDedicatedServer references): `EyeLidController`
  (blink state machine + 4 bone writes), `CharacterGazeController`, `FeatherFlutter`
  (vultures), **`LightLODHeld` (a Physics.Raycast per held light per frame)**, drone
  lights. Patch shape if the probe shows real cost: destroy/disable these components
  at model init on dedicated. `RagdollWhenHit` deliberately excluded (physics).
- **`SkyManager.Update` pre-guard half (parked):** quaternion + Light/Material writes
  run before the mid-method dedicated guard, but `sunDirV` from that math feeds the
  SERVER weather simulation (`CalcGlobalTemperature`) every frame - a skip must
  preserve the math and drop only the render-object writes. Transpiler-shaped, small
  prize (~tens of us/frame); parked.

**Ruled out (well-guarded or absent headless):** audio one-shots (primary-player
gate; and `SignalAI` fires BEFORE the guard - prefix-skipping `Play` would break
zombie hearing), particle spawns (central `ParticleEffect` guard; ExplosionClient was
the genuine anomaly), chunk/terrain mesh streams (client payload, not rendering),
occlusion/LOD (guarded or never instantiated), XUi (guarded), wind/flicker/decals
(absent or empty headless).

## 3o. Instrumented saturation session: the 64-player frame is WAIT-bound (2026-07-21)

Full-stack capture (perf + GC probes + bridge, symbolized) at 64 players + ~385
endgame zombies, frames 87-172 ms (bimodal). Sessions `050646` (steady) and
`051240` (animators force-disabled). Findings:

1. **GC exonerated for the frame mass:** bt-measured stop-the-world was 178.9 ms
   TOTAL across the 120 s window (3 pauses, worst 63 ms) - ~0.15%. The saturated
   frame is not collection stalls. (Note: these bench boots run WITHOUT the
   GC_FREE_SPACE_DIVISOR env - only run_server.sh sets it - so even default-GC
   STW is not the mass here.)
2. **The main thread is only ~52% BUSY at saturation** (51 of 99 perf samples/s)
   while frames run 166 ms: roughly half the frame is main-thread WAITING, not
   compute. The scheduler probe shows ~550 voluntary switch-outs per second in
   4-64 us blocks - the signature of engine job-fence ping-pong (main schedules
   worker jobs and blocks on their fences).
3. **With animators force-disabled the main thread jumps to 95% busy** - the waits
   largely vanish, consistent with animation jobs (worker-evaluated, main-fenced)
   being the dominant fence source at 64p. All-thread CPU shares stay flat
   (UnityPlayer.so ~15.5%, libc ~30%) because the cost moves between waiting and
   working, not between subsystems.
4. `UnityPlayer.so` is ~59% of main-thread BUSY samples in both states; the next
   largest attributed native cost is `GC_dirty_inner` (~13% of main busy - the
   Boehm write barrier, the price of allocation churn even between collections).

**Fence check (the missing number, measured):** at 64 players + ~430 zombies,
frame 208/142/119/119 ms with animators on -> **94/81/81/84 ms with animators
off**: **~60 ms/frame recovered, ~40% of the saturated 64p frame** (vs 20 ms at
24 players - fence contention amplifies the animator burden as player-driven work
multiplies sync points). Confirmed: the animator path (worker compute + main-thread
job fences) is the dominant single component of the 64p wall.

**Shipped as governor tier 2 (v1.16.0, `Governor.AnimatorEmergency`, default
off):** when throttling has not recovered the tick and the EMA exceeds
`EmergencyOverMs` (80), the governor disables ALL zombie animators (with periodic
sweeps for mid-emergency spawns), stepping back down one tier at a time on
recovery with a proper pump-on-restore. Live validation: the full chain fired
autonomously - `THROTTLED (63.0 > 57)` -> `ANIMATOR EMERGENCY (86.1 > 80)` ->
step-down 2 -> 1 -> 0 with EXIT restore. VERDICT PASS. While active, combat
timing degrades in the known ways (timer-only attack cadence, no stagger,
supplementary movement) but nothing despawns and clients see no visual change -
gentler than TickGuard, and worth ~40% of the frame exactly when it is needed.

## 3p. Job-worker-pool sweep: NULL - wait-bound is closed to the limit of modding (v1.16.1)

`Server.JobWorkerCount` (0 = vanilla, runtime-settable, applied at start and on
`es reload`) was added to test the last open variable in the wait-bound equation:
whether Unity's job-worker pool size (measured vanilla default: **31** on the
32-thread host) affects the fence-wait share of the saturated frame.

**Sweep at 48 players + ~429 endgame zombies (live reloads, 4 samples/arm):**
default(31) 92.3 / w4 74.8 / w8 103.3 / w16 278.5 / w24 76.6 ms median - pure
saturation noise (the 278 was a burst window), no worker-count signal. Consistent
with the serial-dependency model: the main thread's ~550 fences/s are
schedule-then-wait ping-pong, where pool size is irrelevant.

**Wait-bound conclusion (final):** of the three possible fixes - (1) remove the
wait's cause, (2) resize the worker pool, (3) restructure the frame to overlap
waits - (1) is shipped (governor tier 2 / animator LOD), (2) is measured null,
and (3) is engine-internal, reachable only by the custom-server long game. The
knob ships default 0 for experimenters. Adjacent main-busy item still open:
`GC_dirty_inner` (write barrier) at ~13% of main busy - the allocation-source
levers are its only reducer.

## 3q. 8-player scaling + the OnUpdateLive interior split (2026-07-21)

**8 players + zombies: trivially easy.** The sweep (session `120304`) never found a
CPU ceiling: frame stayed pinned at 50.0 ms through ~250 standing zombies with
**93.7% compute headroom** (avg compute 3.1 ms/frame). The standing horde capped at
~250 by SPAWN EQUILIBRIUM (the endgame mix's exploder chains kill as fast as spawns
land around 8 clustered anchors), not by the server. Extrapolating the ~near-linear
entity cost: 8p + 500 zombies would use ~7 ms of the 50 ms budget. **The quadratic
player-axis terms collapse at 8p exactly as the scaling model predicts** - capacity
at low player counts is bounded by the game's own spawn dynamics, not CPU.

**The per-zombie constant, fully attributed** (interior split via the new deep
sections, at 8p + ~224z; OnUpdateLive = 22.1 us/zombie/tick here vs 36 us at 64p -
the difference is the player-linked fence share):

| component | us/zombie/tick | share |
|---|---|---|
| **MoveEntityHeaded** (movement + collision integration) | **~12.0** | **54%** |
| updateTasks (incl. EAI, path follow) | ~6.1 | 27% |
| CanSee (throttled LOS) | ~1.4 | 6% |
| updateCurrentBlockPosAndValue | ~1.3 | 6% |
| EntityStats.Tick | ~0.9 | 4% |
| UpdateJump + rest | ~0.4 | 2% |

Sum ~= the whole (fully attributed). **The entity tick's biggest reducible piece is
`MoveEntityHeaded` - movement/collision integration - at 54%**, confirming the
crowd-collision suspicion (dense packs pay per neighbor pair; also the mechanism
behind the visually observed zombie-collision rubber-banding). Next-lever ranking
for the entity tick: (1) crowd-collision LOD inside MoveEntityHeaded's pair
resolution, (2) engagement-cap director (fewer zombies paying full AI), (3) nothing
else - the remainder is already throttled or small.

## 3r. Crowd-collision LOD A/B: NULL - the movement constant is world-collision (v1.17.0)

The lever (broadphase-staggered zombie-vs-zombie collision, 3n/3q design) was
A/B'd on the ideal test bed: ~291 radiated zombies (non-exploder pile, no
chain-kills) packed around 8 immortal bots (`es benchgod`, v1.16.2). Symmetric
arms via live `es reload`:

| arm | MoveEntityHeaded | TickEntity | frame |
|---|---|---|---|
| lod_off | 11.2 us | 19.3 us | 50.0 ms |
| lod_on (resolve every 4th tick) | 10.7 us | 18.1 us | 50.0 ms |
| lod_off2 | 11.2 us | 18.2 us | 50.0 ms |

**The per-neighbor share of the movement cost is ~4-6%** - skipping 3/4 of all
entity-vs-entity resolution bought 0.5 us of 11.2. The 54% movement mass (3q) is
the **neighbor-INDEPENDENT world-collision constant**: 2-3 OverlapCapsule queries
(paid even when empty), capsule-cast sweeps, the ground probe, and
`CheckCollisionWithBlocks`' per-AABB block loop, every zombie, every tick.

**Verdict:** the lever ships as an experimental default-off knob (harmless,
finalizer-safe), but it is NOT a win. Reducing the movement constant further
means striding the whole `ccEntityCollision` for far zombies or caching block
collision - both real movement-fidelity changes, unjustified while the animator
mass (3m) and the fence mass (3o) dominate at scale. **The per-zombie tick is
now fully understood: ~54% irreducible world-collision physics, 27% AI (already
LOD'd), the rest small.** The one remaining unbuilt idea for the entity axis is
the engagement-cap director (fewer zombies running full pursuit AI), whose
ceiling is bounded by the 27% AI share.

## 4. Config reference (every knob, all independently toggleable)

```
Enabled, DedicatedOnly
AiLod.{Enabled, FullAiDistSq, MediumAiDistSq, FullScale, MediumScale, FarScale,
       SkipTasksFarDistSq, SkipTasksUnlessAlerted}
SkipOnDedicated.{DynamicMusicSystem, WaterSplashParticles, EnvironmentAudioUpdates, ClothAndJiggleBoneSimulation,
    ExplosionParticles (true=skip visual spawn; gameplay preserved, see §3f)}
DynamicMesh.{Enabled, OnlyPlayerAreas, PlayerAreaChunkBuffer, MaxRegionLoadMsPerFrame, MaxActiveSyncs}
Gc.{Enabled, SkipForcedCollect, SafetyCollectAboveMB (0=auto), SafetyCollectRamFraction,
    Incremental, IncrementalPauseTargetMs}
Pathfinding.{GraphUpdateEveryTicks (1=vanilla), MoveRescanThresholdSq (100=vanilla),
    PoolInitScanNodes (false=vanilla; UNSAFE, external-DLL transpiler, see §3c)}
Network.{FastSingleTargetSend,
    EntityDistributionEveryTicks (1=vanilla; 2=10 Hz replication, -45% on the wall,
    needs human-eye pass, see §3g)}
WorldTransfer.{ChunkPackagesPerObserverPerTick (3=vanilla; EXPERIMENTAL, see §3e)}
Governor.{Enabled (true since v1.13.0), OverBudgetMs (57), HealthyMs (52, floored >51: the loop
    idles at 50ms), WindowTicks (100), CooldownTicks (400)}   # closed-loop, see §3i
Diagnostics.{GcMegapauseTest, WarmupSeconds, GrowSeconds}   # removed after v1.19.0: a
    # config still carrying them parses, nothing reads them
```
Init log tags each matched patch `(matched but config-disabled)` when its toggle is
off; numeric fields are clamped + logged by `Normalize()`.

This block is the v1.13-era snapshot kept for its section links; it does not list
knobs added since (`AiLod.MidTickStride`, `SkipOnDedicated.AmbientLightSpectrumUpdates`,
`Pathfinding.MaxPathEnqueuesPerTick`/`DropPathWhenFarDistSq`, `Server.*`,
`AnimatorLod.*`, `CrowdCollisionLod.*`, `TickGuard.*`, tier-2 governor fields) or
removed ones. [`CONFIG.md`](CONFIG.md) is the canonical per-option reference.

---

## 5. Next: biggest-gain unshipped levers (in progress)

**Two "big" levers turned out already-done by the game (RE 2026-07-20):**
- **#5 buffer presize/retain** - `PooledExpandableMemoryStream.Reset()` = `SetLength(0)`
  already retains the buffer. Non-issue.
- **L1 serialize-once (build layer)** - `updatePlayerList` already builds each package
  once + broadcasts via `SendToPlayers` + change-gates the player-independent ones.
  The only residual re-serialization is per-connection in the **writer threads**
  (`taskSerialize`), which is off the main tick, feeds only the #4 allocator, and
  needs a risky shared-buffer rewrite. Deprioritized.

**Entity-axis is largely irreducible (RE 2026-07-20):** the standard-load CPU is
dominated by **close-combat AI** (near zombies must run full-rate `updateTasks` /
`UpdateMoveHelper` for combat), the far band is already skipped, and mid-band
striding showed no win (thin shell). So the entity axis has no safe Harmony lever
left - the cost is combat-fidelity-bound.

**Remaining genuine biggest-gain levers (all large/risky projects):**
1. **Spatial interest grid** - the highest ceiling: collapses the O(N^2.26/2.27)
   player-axis walls (450-500p death-spiral) toward linear. New subsystem; rewires
   `NetEntityDistribution` all-pairs interest + `GetClosestPlayer`; desync risk.
2. **Off-sim `Chunk.write` encode** - the chunk pipeline is 56-60% of tick, but moving
   the 605-IL encode (V3.5.0 b16, V3.4.0 b10 and b18; 601 in the build this section was measured on) off the sim
   thread races world state.

**P4 `InitScan` array reuse left this list on 2026-07-20:** it shipped that day as
`InitScanPoolPatch` (v1.8.0, `Pathfinding.PoolInitScanNodes`, unsafe, default off)
and is fully fidelity-validated (§3c, §3d): the alloc is eliminated, with no
tick-time win.

**Honest status:** the safe implementable win (#1) is shipped + validated. The rest
are project-scale with real corruption/desync risk; the responsible path is one
careful phased build with a full fidelity gate, not rushed patches. The game is also
more optimized than early RE assumed (#5, L1-build already done).

**Main-thread profiling confirms no single big safe target left (2026-07-20).** The
APM's `cpu_hot_paths.main_thread` view (perf `--tid` on the sim thread) ranks the hot
game code *for the tick itself*: `GameManager.Update` self 4.6%, then `SendToPlayers`
1.5%, per-entity `OnUpdateLive`/`EntityAlive.Update` ~2.3%, `EntitySeeCache.CanSee`
(AI vision) 0.6%, `EAITaskList` 0.5%, `KinematicCharacterMotor` (physics) 0.4%,
`AstarVoxelGrid.CalcBlockingFlags`/`CalculateConnections` (nav scan) 0.4%,
`GetClosestPlayer` 0.3%. **No single dominant frame** - the tick is fanned across
replication + per-entity AI (update/vision/EAI) + character physics + nav scan. So
the remaining safe Harmony levers are small (each < 1% of tick); the real gains are
the O(N^2) network wall (spatial grid, risky) and the allocation floor (~30% of
aggregate CPU is GC + array-init). The APM now auto-discovers hot paths
(`bottlenecks.md` §5b), so future targets are data-driven, not guessed.

## 3s. Human eval of tier-2 (animators off): feel OK while active, exit path WEDGED (2026-07-23)

Live-client eyeball of the animator-emergency trade (one player, benchgod,
waves of ferals/radiated, `es animoff`/`es animon` cycles):

- **While active:** combat feel acceptable ("seems ok") - zombies chase, hit,
  die; the known degradations (timer attack cadence, supplementary movement)
  did not read as broken to a human at 12-zombie scale.
- **Exit is broken, three bugs deep.** (1) Restore replayed a saved `Animator`
  list whose refs go Unity-null as zombies die/pool-recycle - restored 0; fixed
  by sweeping live entities. (2) The sweep then revived CORPSE animators -
  dead bodies stood up as idle-pose statues; fixed by `IsDead()` skip. (3) The
  real wall: after any `enabled=false -> true` cycle the animator EVALUATES but
  emits `deltaPosition = 0` forever (verified with the new `es animstate`
  probe: state hash advancing, `applyRootMotion=true`, `AvatarRootMotion`
  forwarder enabled, dp=0.0000 vs healthy 0.17-0.28) - server zombies are
  root-motion-driven, so they crawl at supplementary-path speed until death.
  Refuted revival attempts: bare enable+pump; +`Rebind()`; +re-pushing the
  one-shot spawn params (`SetAlive`, `SetWalkType`/`TurnIntoCrawler` - the
  params themselves survive fine, delta stays dead).
- **Bonus RE fact:** healthy server zombies run at `cullingMode =
  CullUpdateTransforms` (not the documented forced AlwaysAnimate) and the wight
  class moves with `applyRootMotion=false` entirely.

Consequence: `Governor.AnimatorEmergency` stays **default-false** and `es
animoff` is a bench-only probe with a known-degraded exit (restart the server
to fully recover). Designed next lever (built since, see §3t): flip
`cullingMode` to
`CullCompletely` instead of touching `enabled` - a headless server culls every
renderer, so evaluation should stop for the same win while the root-motion
binding survives; needs a perf re-validation (does it reproduce 147->85 ms?)
plus one more human cycle. Tracked in TODO.

Superseded: `CullCompletely` shipped in mod 1.17.0. §3t below records the live
gate for it, and TODO.md 'Open: animator revival wedge' carries the 2026-08-03
stress run and the 2026-08-09 harness re-runs; the human combat soak is still
open, so `Governor.AnimatorEmergency` remains default-false.

## 3t. CullCompletely animator emergency + path admission live gate (2026-08-02)

Harness: `scripts/validate_anim_path_admission.py` (loadgen bots + telnet).
Session report: `server/logs/validate_anim_path_20260802_141640.json`.

**Load:** 8 bots + ~98 endgame zombies, Navezgane, EfficientServer shipping defaults
(path knobs 0). Frame stayed at the healthy ~50 ms idle floor (not a stress ceiling).

| Check | Result | Evidence |
|---|---|---|
| Join | PASS | 8/8 bots |
| `es animoff` CullCompletely | **PASS** | log: ENTER CullCompletely on **97** rigs; animstate off cull=`CullCompletely` n=97 |
| `es animon` restore | **PASS** | log: EXIT restored cullingMode on **97** rigs |
| Root-motion after restore | **PASS** | animstate: **96** moving (vel>0.05), **34** with `dp>0` (e.g. 0.0958 / 0.0521). Not every mover has non-zero dp (idle/supplementary motion still present) |
| Frame win under stress | **SKIP_light_load** | baseline frame ~50 ms; no over-budget win claim at this load |
| Path admission fidelity | **PASS** | cap=64, dropFarSq=2500 via `es reload`; alive stayed 98; no entity collapse |
| Path frame | PASS_or_noise | tickAvg ~20.7 -> 21.3 ms at light load (noise; not a claim) |

**Honest takeaways:**
1. CullCompletely enter/exit is **mechanically live-validated** (rig counts match).
2. Exit is **better than enabled=false** (non-zero dp on many movers); residual dp=0 on
   some walkers remains - not a full green light for default-on `AnimatorEmergency`.
3. Path admission knobs reload live and do not collapse the horde at this load.
4. Stress A/B (64p + 200+z over budget) still needed for a frame-ms prize claim.

**Follow-up (2026-08-03 and 2026-08-09), closing takeaway 4 and part of 2:** the
stress arm ran at 24 bots + ~273 endgame with the frame already over budget:
85 -> 76 ms, 209/271 movers with `dp>0` after restore (`TODO.md` 'Open: animator
revival wedge'). Three harness re-runs at 8p/144z, 32p/250z and 64p/300-450z
all reported overall PASS, with the first measured tick-bound animator frame win
at 64p (117.61 -> 99.53 ms, -15.4%, reversible with root motion intact); path
admission showed no win at any load. Human combat soak is the one item still
open, so `Governor.AnimatorEmergency` stays default-false. Source of record:
`docs/plans/animator-cull-and-path-admission.md` §D.

## Gameplay-correctness smoke (V3.1.0 b14, ES 1.17.0, 2026-08-09)

Baseline correctness gate: boot the V3.1.0 dedicated server with EfficientServer
installed and drive a stock loadgen client through real gameplay actions. The
mod's wire- and sim-facing patches (FastSend, EntityDistributionStride,
AiLod, Governor, GcGuard, ChunkSendThrottle) are all live during the run.

- **Join + handshake:** `challengesOk=1`, `logins=1` (pre-auth challenge and
  login answer both PASS).
- **Gameplay actions over the wire:** `joined entity=102`, `walks=44`,
  `jumps=5`, `deaths=2`, `respawns=1` - movement, death, and respawn
  replication all intact with the optimizer active.
- **Patch health:** all 18 patch groups IL-matched real V3.1.0 methods,
  0 `MISSING TARGET`; default-off features correctly `config-disabled`.

This is the gameplay-correctness floor for any ES-on regression: if a future
change breaks this loadgen self-test-join, it broke gameplay replication, not
just a perf number. Command: `7dtd-loadgen --self-test-join --actions 6`.

## Blood-moon path-admission profile (2026-08-09, partial)
Harness: `scripts/validate_bloodmoon_path.py` + loadgen
`bloodmoon_profile.spawn_bloodmoon()` (new). V3.1.0 b14, ES 1.17.0.
Reports in `server/logs/bloodmoon_path_*.json`.

**Trigger verified working:** there is no `bloodmoon` console command in
V3.1.0 (RE aidirector.md); the blood moon is driven by GameStats[58]
BloodMoonDay. `spawn_bloodmoon()` runs `settime <day> 22 0` +
`setgamestat BloodMoonDay <day>`, and the server log confirms the director
path engages: `BloodMoon SetDay ... BloodMoon starting for day 1`. The
AIDirectorBloodMoonComponent is the spawner, not telnet spawns.

**First run (12 bots, GS 250):** join PASS, path A/B completed
(baseline 50.0 ms / 7 alive -> path-on 50.0 ms / 7 alive, verdict
`no_win`), but the horde stayed tiny: `Party of 12, GS 1, enemy max 2`
- the party game stage was 1, not 250, because no `setgamestage` command
exists (gamestage is read-only) and the old loadgen fallback silently
no-op'd. Blood-moon horde size scales with party GS + member count.

**Committed fixes:** loadgen `set_gamestage` now uses `givexp <id> 5M`
(level-derived gameStage, progression.md); the optimizer harness now
clusters bots via `teleportplayer` so they form ONE party (party join is
within 80 m) instead of 12 parties of 1.

**Blocker (repeated):** the stock LiteNetLib join flake (Collection was
modified in CreateEvent, see the whole-mod section) has degraded - later
runs at 8-12 bots oscillated 0-7 joined and failed the join gate, so the
clustered party-scaled horde could not be re-observed. The trigger and
path A/B are verified; the party-GS and clustering fixes are committed
and ready, but a stable >4-bot cohort is required to measure the
party-scaled horde, which the current host cannot sustain.

**Re-observation COMPLETED (2026-08-10):** the join flake root cause was
closed in 7dtd-engine-research (`docs/network.md` §4.0: receive-thread
`ConnectionRequestCheck` races `Clients.List`; `--ramp-ms` pacing avoids it).
`validate_bloodmoon_path.py` (12 bots, GS 250, ramp) then completed:
join **PASS** (12/12), genuine blood moon triggered (`BloodMoon starting for
day 1`), path A/B: baseline 50.0 ms / 7 alive -> path-on 50.0 ms / 5 alive,
verdict **no_win** (consistent with the 3-tick path-admission finding).
Report: `server/logs/bloodmoon_path_20260810_213824.json`. Caveat: the
party-scaled horde still stayed small (5-7 alive) - the `givexp` gamestage
fix and bot clustering were active, but horde build-up toward a siege needs
a longer hold or higher party GS; the A/B itself is valid and reproducible.

## Whole-mod EfficientServer on/off APM (2026-08-09)

Harness: `scripts/measure_es_onoff.py` (loadgen bots + telnet + APM-bridge
log reads), V3.1.0 b14 dedicated, ES 1.17.0. Report:
`server/logs/es_onoff_20260809_144736.json`.

Load: 24 players (13 held after bot churn, above the join gate), ~194
endgame zombies, gamestage 250. Same load sampled with ES `Enabled=true`
vs `Enabled=false` (config rewrite + `es reload`), using the APM bridge's
**windowed** gmUpdateAvg/tickAvg (the bridge reports cumulative averages
since boot, so the per-window delta of the weighted sums is the valid
metric; window ~35 s each).

| Metric | ES ON | ES OFF | Delta |
|---|---:|---:|---:|
| gmUpdateAvg | **9.49 ms** | 11.24 ms | **-1.74 ms (-15%)** |
| tickAvg | 51.05 ms | 50.90 ms | +0.16 ms (noise) |
| spikes | 32 | 33 | flat |

Verdict: **ON_faster** on gmUpdate with no tick or spike regression at this
moderate load. Honest caveat: the OFF window sampled fewer updates (592 vs
1175 - the load settled), but the direction and magnitude are consistent
with the measured GC-pause and net-stride wins. This is the live APM
perf-budget data point for the Phase 2 regression-budget item; a full
matched-arm 64p canonical comparison (fresh server per arm) remains the
gold standard.

**Matched-arm runs (2026-08-09, `ES_ARM=on|off`, 12 bots / ~150-170
zombies):** `es_onoff_20260809_150804.json` (ON) and
`es_onoff_20260809_151828.json` (OFF). Fresh server per arm, one windowed
sample each. ON gmUpdateAvg **10.387 ms** vs OFF **10.273 ms** = +0.11 ms
(**within noise**). At 12 bots the server is far from tick-bound, so the
optimizer has little to win - consistent with the stronger -15% signal at
24p in the single-session toggle. Verdict on the matched pair:
**load-dependent, no measurable effect at 12p**.

**Flake confirmation at minimal cohort (2026-08-09):** a 4-bot matched-arm
attempt confirmed the join flake is now intermittent even at 4 players -
the ON arm succeeded (`es_onoff_20260809_182910.json`, gmUpdateAvg
2.965 ms, joined 3) but the OFF arm failed the join gate (1/4,
`es_onoff_20260809_183324.json`). A reliable matched pair (and the 64p
canonical) therefore cannot complete on this host until the stock
LiteNetLib join flake is fixed or a stable host is used.

**Test-infra finding (LiteNetLib join flake):** repeated bot join attempts
under this harness trigger a stock-game `LiteNetLib.NetManager.CreateEvent:
Collection was modified` exception in the socket-receive thread, dropping
connected clients (`RemoteConnectionClose`). It affects all loadgen-based
testing on this machine (3 failed runs at 24-32 bots); a 12-bot cohort
gets through. Not an EfficientServer defect - the mod loads and patches
fine in every run; the flake is in vanilla LiteNetLib under connect
churn. Workaround: small bot cohorts (<=12) or a longer join settle.

## Live animator-emergency + path-admission validation (2026-08-09)

Harness: `scripts/validate_anim_path_admission.py` (loadgen bots + telnet),
V3.1.0 b14 dedicated, ES 1.17.0. Reports in `server/logs/`.

**Run 1 (light, 8 players / ~120-144 zombies / gamestage 200):**
`validate_anim_path_20260809_135113.json`.

| Verdict | Result |
|---|---|
| join | **PASS** (8/8 bots) |
| anim_cull_mode | **PASS** - `es animoff` entered CullCompletely on 123 rigs, `es animon` restored all 123 (no stranded rigs) |
| anim_root_motion | **PASS** - moving zombies report `dp>0` after restore (root motion intact) |
| anim_frame_win | **SKIP_light_load** - at 8 players the frame is fixed at 50 ms (not tick-bound), so no frame win is claimable; honest skip |
| path_fidelity | **PASS** - cap=64 / dropFarSq=2500 reloaded live, horde intact (alive grew 141->144, no collapse) |
| path_frame | **PASS_or_noise** - frame fixed at 50 ms under this light load |
| overall | **PASS** |

**Run 2 (heavier, 32 players / ~250 zombies / gamestage 250):**
`validate_anim_path_20260809_140229.json`. 32/32 bots joined; alive climbed
132 -> 161 -> 198 -> 224 -> 246 across the phases. Verdicts identical
(overall **PASS**; animator enter/exit restored 159 rigs with root motion
intact; path knobs reloaded live with the horde intact). Frame data moved
off the 50 ms floor once the load built: anim baseline 50.0 -> off 50.0 ->
restored 58.28 -> path baseline 58.63 -> path-on 66.88 ms. Neither lever
produced a frame *win* at this load (frame tracks zombie count; consistent
with the earlier 3t finding that path admission does not help moderate
loads), and the harness's `anim_frame_win=SKIP_light_load` label is its
fixed string for the non-win case - read the frame column, not the label.

**Run 3 (stress, 64 players / ~300-450 zombies / gamestage 250):**
`validate_anim_path_20260809_141235.json`. 64/64 bots joined; alive climbed
319 -> 337 -> 378 -> 412 -> 447 across the phases. **First measured frame-win
for the animator emergency:** baseline **117.61 ms** (tick-bound, over the
harness's 55 ms verdict threshold) -> animoff **99.53 ms** = **-15.4% frame**
(`anim_frame_win=PASS`, below the 95% bar); `animon` restored to 114.66 ms
with root motion intact (reversible, no strand). Path admission at this load:
154.03 -> 168.48 ms but alive grew 412 -> 447 (load imbalance; verdict
`PASS_or_noise` honest - consistent with 3t that path knobs do not help).

This is the live counterpart to the static AI-LOD audit: the animator-emergency
exit path (the combat-fidelity concern) is mechanically validated - every rig it
disabled was restored, and root motion survived. Runs 1-3 (8p/144z, 32p/250z,
64p/300-450z) all pass, and Run 3 delivers the first measured frame-win claim
for the animator emergency at tick-bound load (-15.4% frame, reversible).
Path admission shows no win at any load (consistent with 3t), so it stays a
default-off candidate pending a blood-moon-specific horde profile.

## DynamicMesh-enabled stock server observation (2026-08-11)

Attempted the streaming A/B (TODO Phase 1 dynamic-mesh item) on a stock
V3.1.0 b14 dedicated server with DynamicMesh enabled.

- **Bug found + fixed first:** `7dtd-loadgen/scripts/start_dedicated_prefab.sh`
  wrote `DynamicMeshEnabled` with the raw `RE_DYNAMIC_MESH` value, so
  `RE_DYNAMIC_MESH=1` produced `value="1"`, which stock V3.1.0
  `GamePrefs.ParseBool` rejects (`EXC Value is not equivalent to either
  TrueString or FalseString`) and the server aborted at startup. The script now
  normalizes truthy inputs (1/yes/on/true) to `"true"` (loadgen 06ddc9b).
- **Live (fixed script, 4k RWG seed=botpoi4k):** server boots with
  `DynamicMeshEnabled=true`; `DynamicMeshManager.Update` ticks on the headless
  server (ScriptOrder stamps, ~3 s cadence); `Started thread ChunkRegeneration`
  fires; loadgen demolition bots join and throw dynamite (`dynamite=3` per
  bot) before the join churn cuts them off.
- **Still blocked:** the stable-cohort streaming A/B (mesh regen at a distant
  player) needs bots to stay connected; the stock join churn
  (`server_disconnect`, network.md 4.0 root cause) hit even a 6-bot cohort
  with a 3 s ramp (rejoin attempts 8-9, bot life ~1.3 s). Consistent with the
  documented residual; not closable on this host without the ramp mitigation
  holding at full cohort.

## Related docs

| Doc | Role |
|---|---|
| [FEATURES.md](FEATURES.md) | Feature groups these results validate |
| [PRODUCTION.md](PRODUCTION.md) | Deploy + operate |
| [aggressive-optimizations.md](aggressive-optimizations.md) | Unsafe levers' risk/gain |
| [CONFIG.md](CONFIG.md) | Per-option reference |
| [V310_APM_BASELINE.md](V310_APM_BASELINE.md) | V3.1.0 APM evidence |
