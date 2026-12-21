# 7 Days to Die Dedicated Server - reverse engineering notes

**Hub:** [`README.md`](../README.md).  
**Owns:** EfficientServer-oriented map of the dedicated hot path (optim context).  
**Not:** full generic RE narratives ([research loop](../../7dtd-engine-research/docs/loop/loop.md)), feature behavior ([FEATURES](FEATURES.md)), host topology ([HOST_TUNING](HOST_TUNING.md)).

**Target:** Steam dedicated server **V 3.5.0 (b16)**  
**Engine:** Unity **2022.3.62f2** (Mono, not IL2CPP)  
**Main game assembly:** `7DaysToDieServer_Data/Managed/Assembly-CSharp.dll` (~11 MB, ~4400 types)  
**Networking stack:** LiteNetLib (+ optional SteamNetworking, disabled by default on dedicated)  
**Mod hooks:** Official `Mods/0_TFP_Harmony` (HarmonyX)

This document maps the **real hot path** of the official dedicated process. It is research for performance work, not a redistribution of game source.

**Complete loop map (peers, all subsystem families, open gaps):**
[`../../7dtd-engine-research/docs/loop/loop.md`](../../7dtd-engine-research/docs/loop/loop.md)  
**Stock ceilings (sim, net, AI, GC):**
[`../../7dtd-engine-research/docs/meta/engine-limitations.md`](../../7dtd-engine-research/docs/meta/engine-limitations.md)  
**Dump index:** [`../../7dtd-engine-research/docs/INDEX.md`](../../7dtd-engine-research/docs/INDEX.md)

## V3.5.0 b16 target re-verification (2026-12-21)

The game pin moved to V3.5.0 b16. Every Harmony target was re-checked against the
V3.5.0 IL tables (`../../7dtd-engine-research/il/*-v3.5.0/`, plus Cecil dumps of
`Assembly-CSharp.dll` and `AstarPathfindingProject.dll`), and each target body was
hash-compared with its V3.4.0 body. All 19 optimization targets and the tick
clock resolve with the same declarations: `gmUpdate` IL 638 (the single
parameterless `GC.Collect` call is still present), `SendPackage` IL 100,
`UpdateGraphs` IL 185, `UpdateGraphPos` IL 60, `FindPath` IL 49,
`SendChunksToClients` IL 216, `updateTasks` IL 125,
`AvatarZombieController.Update`/`LateUpdate` IL 197/157, `ccEntityCollision`
IL 12, `OnUpdateEntities` IL 322, `ExplosionClient` IL 51, `DamageEntity` IL 15,
`ConnectionRequestCheck` IL 86, `UpdateTick` IL 150, and the external
`LayerGridGraph.ScanInternal` iterator `MoveNext` IL 274 with its
`newarr LevelGridNode` site intact. Bodies are hash-identical to V3.4.0 for all
of those except `World.EntityActivityUpdate` (IL 229): its hash differs only in
compiler-generated lambda field numbering (`<EntityActivityUpdate>b__212_0` to
`b__214_0`), and the postfix reads the same `EntityAlives`,
`aiClosestPlayerDistSq`, `aiActiveScale` and `emodel` members. The transpiler
anchors keep their exact sites: `GC.Collect` in `gmUpdate`, `ldc.i4.3 ; bge` in
`SendChunksToClients`, `ldc.r4 100` in `UpdateGraphPos`,
`Clients.List.GetEnumerator` in `ConnectionRequestCheck`, and `newarr
LevelGridNode` in the LayerGridGraph iterator. The four resolution-only optional
skips keep their bodies; `EnvironmentAudioManager.Update` and `.LateUpdate` are
still absent, the same fail-soft pair as before.

Three documented bodies outside the patch set: `Chunk.write` stays IL 605,
`SaveAndCleanupWorld` stays IL 501 (still no
`DynamicMeshManager.OnWorldUnload()` call), while
`ChunkManager.DetermineChunksToLoad` shrank 448 -> 427 IL because V3.5.0 removed
the per-chunk generation timestamp dictionary writes from the server streaming
tick path. It is not a patch target; the B4 candidate note in
[bottlenecks.md](bottlenecks.md) and
[OPTIMIZATION_CANDIDATES.md](OPTIMIZATION_CANDIDATES.md) carries the lower body
size. The chunk regeneration diagnostics rework touches `ChunkCluster`:
`RegenerateChunk` shrank 149 -> 126 IL, `UpdateRegenerationDiagnostic` was
added, `LogCurrentChunkRegenerationState` lost its Int64 parameter, and the
`ChunkState` enum is gone. No EfficientServer patch targets `ChunkCluster`, so no
lever changes there. The dynamic-mesh group stays inert on a stock server: the
methods and bodies are unchanged (IL 404 / 452) and V3.5.0 still has no
server-side call site.

## V3.4.0 b10 target re-verification (2026-11-05)

The game pin moved to V3.4.0 b10. Every Harmony target was re-checked against the
V3.4.0 IL tables (`../../7dtd-engine-research/il/*-v3.4.0/`, plus a Cecil dump of
`AstarPathfindingProject.dll`), and each target body was hash-compared with its
b18 body. Declaration and body are unchanged for the 19 optimization targets and
the tick clock: `gmUpdate` IL 638 (the single parameterless `GC.Collect` call the
transpiler rewires is still present), `SendPackage` IL 100, `UpdateGraphs` IL 185,
`UpdateGraphPos` IL 60, `FindPath` IL 49, `SendChunksToClients` IL 216,
`EntityActivityUpdate` IL 229, `updateTasks` IL 125,
`AvatarZombieController.Update`/`LateUpdate` IL 197/157, `ccEntityCollision` IL 12,
`OnUpdateEntities` IL 322, `ExplosionClient` IL 51, `DamageEntity` IL 15,
`ConnectionRequestCheck` IL 86, `UpdateTick` IL 150, and the external
`LayerGridGraph.ScanInternal` iterator `MoveNext` IL 274 with its
`newarr LevelGridNode` site intact. The four resolution-only optional skips keep
their bodies; `EnvironmentAudioManager.Update` and `.LateUpdate` are still absent,
the same fail-soft pair as b18.

Two other documented bodies: `Chunk.write` stays IL 605, and
`SaveAndCleanupWorld` moves 502 -> 501. The latter is not a patch target, but it
loses the stock `DynamicMeshManager.OnWorldUnload()` call, which is the save-path
half of the V3.4.0 dynamic-mesh removal.

**Dynamic mesh is now inert on a stock server.** The `DynamicMeshManager.Update`
and `DynamicMeshServer.Update` methods still exist with unchanged bodies (IL 404
and 452), but V3.4.0 deleted every server-side call site and starts the subsystem
only from the console. `DynamicMeshBudgetPatch` writes stock statics, so it would
have kept logging "mesh budgets" while changing nothing. 1.22.0 adds
`DynamicMeshProbePatch`, two postfix counters on those updates, and reports the
result: `es status` prints `updates=N` and `inert=no-server-call-site` when the
count is still zero after the budgets apply, and the liveness check logs
`mesh budgets are inert` after 1200 UpdateTick frames. The lever stays applied
because a console-started subsystem would still read the budgets; it is just no
longer silent.

## V3.3.0 b18 target re-verification (2026-10-24)

The game pin moved to V3.3.0 b18; this repo was still on V3.1.0 b14 and jumps the
whole delta. Every Harmony target was re-checked against the b18 IL dump
(`../../7dtd-engine-research/il/full-v3.3.0/`, plus a Cecil dump of
`AstarPathfindingProject.dll`), and the mod builds clean against the b18
`Assembly-CSharp.dll`. Status words below: **verified target** means the
declaration and the body the patch depends on were checked in the b18 dump;
**applied live** means a stock b18 server loaded the patch (2026-11-05).
In-game acceptance with players is still **unverified**: the live run had no
client, and the entity path is observer-gated (see the section after the table).

| Patch | Target | b18 status |
|---|---|---|
| GcGuardPatch | `GameManager.gmUpdate` | verified target; body 631 -> 638 (adds `AssetLoaderManager.Update` and `SignDataManager.Update`), and the single parameterless `GC.Collect` call the transpiler rewires is still present |
| FastSendPatch | `ConnectionManager.SendPackage(NetPackage, ...)` | verified target; body IL=100 unchanged |
| AstarMoveThresholdPatch | `AstarManager.UpdateGraphPos` | verified target; body IL=60 unchanged |
| AstarGraphThrottlePatch | `AstarManager.UpdateGraphs` | verified target; body IL=185 unchanged |
| PathAdmissionPatch | `EntityAlive.FindPath` | verified target; body IL=49 unchanged |
| ChunkSendThrottlePatch | `ChunkManager.SendChunksToClients` | verified target; body IL=216 unchanged; the `Chunk.write` encode it feeds moved 601 -> 605 |
| InitScanPoolPatch | `LayerGridGraph.ScanInternal` iterator | verified target; iterator `MoveNext` IL=274 byte-identical in `AstarPathfindingProject.dll` |
| ClientListSnapshotPatch | nested `LiteNetLibAuthWrapperServer.ConnectionRequestCheck` | verified target; body IL=86 unchanged |
| AiLodPatch | `World.EntityActivityUpdate` | verified target; body IL=229 unchanged |
| UpdateTasksLodPatch | `EntityAlive.updateTasks` | verified target; body IL=125 unchanged |
| AnimatorLodPatch | `AvatarZombieController.Update` / `LateUpdate` | verified target; bodies IL=197 / 157 unchanged |
| CrowdCollisionLodPatch | `Entity.ccEntityCollision` | verified target; body IL=12 unchanged |
| EntityDistributionStridePatch | `NetEntityDistribution.OnUpdateEntities` | verified target; body IL=322 unchanged |
| ExplosionParticlesPatch | `GameManager.ExplosionClient` | verified target; declaration and body IL=51 unchanged |
| DynamicMeshBudgetPatch | `DynamicMeshServer.Update` / `DynamicMeshManager.Update` | verified target; bodies IL=452 / 404 unchanged |
| GovernorPatch, TickClockPatch, TickGuardPatch, TargetFpsPatch | `GameManager.UpdateTick` | verified target; body IL=150 unchanged |
| BenchGodPatch | `EntityPlayer.DamageEntity` | verified target; body IL=15 unchanged |
| DedicatedSkipPatch, GameStartPatch | ModEvents plus optional string targets | no IL patching on the startup path; `DynamicMusic.Conductor.Update`, `WaterSplashCubes.Update`, `WorldEnvironment.AmbientSpectrumFrameUpdate` and `EnvironmentAudioManager.FixedUpdate` resolve in b18. `EnvironmentAudioManager.Update` / `LateUpdate` do not exist in b10 or b18, so those two optional skips stay fail-soft disabled as before |

Two changed bodies matter to docs, not to a patch: `SaveAndCleanupWorld`
499 -> 502 (adds `AssetLoaderManager.Cleanup`; `SignDataManager.Cleanup`
already existed there) and `Chunk.write` 601 -> 605 (entity and tile-entity
records switch to `StreamModeWrite`). The save path flushes pending async
sign-store writes, so a b18 world save can stall behind the 60 s per-library
debounce. Registration ids and the inventory/equipment serializer rework do not
touch these patches: none parses a NetPackage body, and none reads an inventory
grid.

## b18 live application (2026-11-05)

Stock V3.3.0 b18 dedicated server with EfficientServer 1.21.0 installed by
`SEVENDTD_DS_DIR=... ./scripts/install.sh`, built by `scripts/build.sh` in
Release (`net48`, no debug output). The server log records
`versions: mod=1.21.0.0 Assembly-CSharp=0.0.0.0 game=V 3.3.0 (b18)`,
`init OK. matched methods=20 dedicatedOnly=True`, no MISSING TARGET, and
`mesh budgets: OnlyPlayerAreas=True buf=2 loadMs=2 syncs=2`. The two optional
audio skips (`EnvironmentAudioManager.Update` / `.LateUpdate`) logged
"method not found (skip disabled)", the known b10/b18 absence, not a retarget
failure. `es status` after 182 s reported `tickEmaMs=50.0`,
`graphUpdatesSkipped=1006`, `tasksSkippedFar=0`, and the same two skip
degradations.

A matched pair used the same Navezgane world, the same server config, 120 s per
arm, no player, and the same APM bridge in both arms as measurement only:

| Metric | stock | EfficientServer |
|---|---:|---:|
| full collections in window | 1 | 0 |
| worst STW pause ms | 174.1 | 0.0 |
| late ticks | 10 | 4 |
| tick stall total ms | 306.4 | 60.0 |
| gmUpdate avg ms | 0.405 | 0.335 |

The graph-throttle counter proves that lever ran; the GC guard removed the one
forced collection the window would have taken. The entity levers (AI LOD, task
skip, replication stride) could not fire: entity simulation is observer-gated,
and with no client the counters stayed at `tasksSkippedFar=0`. Their b18
in-game acceptance remains unverified. Evidence (git-ignored):
`.scratch/live-b18/evidence/server-es.log` sha256
`3c8f225812152596c23f74e9bbfe1635d065de4959cdcc74e99ee2c80003ded7`,
`compare.md` sha256 `c99356b57f793a7ea6fa352dd454fa6cef043dcdadc70a16619c9200b9b7f146`,
`es-status.txt` sha256 `e29444bad6ddbf45782a2dfe55c87748d00c07112434ce2af38121d58421833b`,
`session-stock/summary.json` sha256
`ccbdb4b7cfbe54a44a25f15a65ded3e0cd345ce408aeade767d5e06488a37d25`,
`session-es/summary.json` sha256
`8c504af14c71facb44e46dbd0851f8e3318941300cef87eac83d189dc723492c`.
Command: `uv run 7dtd-server-apm capture --seconds 120 --pid <pid> --telnet-port 8086 --only all --reset-bridge`.

## Why a full reimplementation is the wrong first move

A wire-compatible replacement server would need to reimplement:

- full world / chunk voxel simulation and save format
- all entity classes, AI packages, combat, inventory, quests
- hundreds of `NetPackage*` types and encryption handshake
- sleeper volumes, AIDirector, pathfinding graphs, block physics

That is years of work for a team. Client lag on a dedicated host is almost always **server simulation budget**, not missing protocol features.

**Practical path:** keep the official binary, reverse its frame loop, and cut work that does not matter on headless multiplayer.

## Concurrency model (audit-pinned V3.3.0, target bodies unchanged at V3.5.0)

Every EfficientServer patch surface runs on the Unity main thread except the
one receive-thread surface named below. The confinement rules are the
invariant new patches must preserve:

- **Main-thread confined:** `GameManager.UpdateTick` postfixes (Governor,
  TickGuard, TargetFps) and the `TickClock` prefix on the same method, the
  GcGuard transpile callback inside `gmUpdate`,
  `World.EntityActivityUpdate`,
  `EntityAlive.updateTasks`, every `EntityAlive.FindPath` caller (all EAI/UAI
  task leaves), `NetEntityDistribution.OnUpdateEntities` (from UpdateTick),
  `ChunkManager.SendChunksToClients`, `Entity.ccEntityCollision`,
  `AvatarZombieController.Update/LateUpdate`, `AstarManager.UpdateGraphs`
  (driven by the `Start` coroutine) and `AstarManager.UpdateGraphPos`,
  `EntityPlayer.DamageEntity` (bench god), `ConnectionManager.SendPackage`,
  and `GameManager.ExplosionClient`. The one exception is the
  `LayerGridGraph.ScanInternal` iterator, which AstarPath runs on a path
  worker under its own work-item lock (see `InitScanPoolPatch`). Path COMPUTE is also main-thread here:
  `ASPPathFinderThread.FindPaths` is a Unity coroutine (`StartCoroutine`), not
  an OS thread.
- **Console commands** (`es ...`) execute on the main thread too: telnet/stdin/web
  go through `SdtdConsole.ExecuteAsync` (Monitor-locked queue drained one command
  per frame by `SdtdConsole.Update`), and the game-connection path
  (`ServerConsoleCommand` -> `ExecuteSync`) runs where packages are processed,
  i.e. the main-thread `ConnectionManager.Update` pump. So config reload and
  governor transitions can interleave only at main-thread frame boundaries.
- **Cross-thread reads are reference/int atomic only:** patches snapshot
  `ModApi.Config` per call; `ReloadConfig` swaps the whole object rather than
  mutating fields, so readers see one consistent snapshot (no torn state).
  The swap is *published*, not merely stored: `ModApi.Config` and `ModApi.Active`
  live behind `volatile` storage (`ConfigPublication.Current` and the
  `_active` field), which gives the write release and the read acquire, so a
  reader that sees a config also sees a fully built one (a plain static field
  would let the reference store overtake the constructor's field stores).
  Nothing mutates a published object. The governor derives no cached state from
  it: the throttled lever values are computed per read from the configured ones
  plus the current tier, so `OnConfigReloaded()` only has to settle the TIER
  (release a standing emergency the new config no longer authorizes).
- **The host-type answer is resolved once, from any thread:** `ShouldRun` gates
  every patch prefix on "is this a dedicated server", so the answer is resolved
  on first use and cached for the process in `DedicatedHostGate`. It is a single
  volatile int (unresolved / not dedicated / dedicated), so no reader sees a
  torn pair, and a lock around the publish makes the resolution
  first-writer-wins. That last part is the requirement, not a nicety: the
  LiteNetLib receive thread reaches the same gate, and the window where the
  answer is still unresolved is the boot window, where a thread that read the
  engine flag before the game published it could otherwise publish "client
  host" over the main thread's "dedicated" and silently deactivate the whole
  mod. The probe (a read of `GameManager.IsDedicatedServer`) runs outside the
  lock and a probe that throws leaves the answer unresolved, so the gate fails
  closed and retries instead of caching a wrong answer. The lock is reachable
  only while the answer is unresolved, so no hot path ever enters it.
- **Rule for new patches:** static mutable fields are only safe if the patched
  method is proven main-thread (trace callers in the game IL first); anything
  reached from A* workers, DynamicMesh threads, LiteNet reader/writer threads,
  or Unity job workers needs its own synchronization. The striping gates
  (`AstarGraphThrottlePatch`, `EntityDistributionStridePatch`,
  `UpdateTasksLodPatch` mid band, `PathAdmissionPatch` budget window,
  `CrowdCollisionLodPatch` resolve stagger, `AnimatorLodPatch` far stride) read
  slot ownership from the shared `TickClock` counter, which advances once per
  GameManager.UpdateTick invocation on the main loop.
- **The one intentional receive-thread surface:** `ClientListSnapshotPatch`
  transpiles the connection-request duplicate-IP scan, which LiteNetLib dispatches
  inline on the socket-receive thread (`UnsyncedEvents=true`). Its helper is
  stateless and touches shared state only through the sanctioned cross-thread read
  set (`ModApi.Config` published reference read, `ShouldRun`'s volatile publication)
  plus an exception-free `ICollection.CopyTo` snapshot of `Clients.List`, so no lock
  is needed and nothing main-owned is mutated. It fixes a stock race: the vanilla
  code enumerates that live list on the receive thread while the main thread
  mutates it (network.md 4.0).
- **One config generation per call:** almost every patch prefix reads
  `ModApi.Config` into a local and passes that reference to `ShouldRun(cfg)`,
  so the knob it
  acts on and the gate that decided to act are the same object.
  `TargetFpsPatch` and `BenchGodPatch` use the no-arg overload instead, and
  `BenchGodPatch` then re-reads `ModApi.Config` for its arm gate. Reading the
  published field separately for each use costs a second volatile acquire on
  per-entity-per-tick paths and could straddle a `ReloadConfig` swap, pairing a
  gate decision from one generation with a knob value from the next.

## Process model

```
7DaysToDieServer.x86_64
 └─ UnityPlayer.so (player loop, physics, threads)
 └─ Mono
 └─ Assembly-CSharp
 GameManager.Update → gmUpdate() # orchestration (638 IL)
 └─ UpdateTick() # sim core (150 IL)
 ConnectionManager.Update # LiteNetLib I/O (215 IL) - peer MonoBehaviour
 DynamicMeshManager.Update # mesh pipeline (404 IL) - peer MonoBehaviour
 GameManager.LateUpdate # ThreadManager + MeshDataManager
 PathFinderThread / other workers # off main
```

Launch flags used by stock `startserver.sh`:

```
-quit -batchmode -nographics -dedicated -configfile=serverconfig.xml
```

`get_IsDedicatedServer()` gates some client-only work, but **not everything**. Several systems still run on dedicated.

**Critical RE fact (V3.3.0, unchanged at V3.5.0; same as earlier builds):** `ConnectionManager.Update` and `DynamicMeshManager.Update` are **not** called from `gmUpdate`. They are separate `MonoBehaviour` updates on the same Unity frame. Hijacking only `gmUpdate` does not own net or mesh.

Deep dump + phase map: [`../../7dtd-engine-research/docs/loop/loop-gmupdate.md`](../../7dtd-engine-research/docs/loop/loop-gmupdate.md) (regenerate with `../7dtd-engine-research/tools/` (legacy/DumpGmUpdate or src/DumpMethod)).

---

## Frame orchestration

### Unity entry

| Method | IL | Role |
|---|---:|---|
| `GameManager.Update` | 3 | Only calls `gmUpdate()` |
| `GameManager.gmUpdate` | **638** | Managers, timer, calls `UpdateTick`, save/GC side paths |
| `GameManager.UpdateTick` | **150** | World tick, entities, fall, server entity/chunk distribute |
| `GameManager.FixedUpdate` | 5 | `fixedUpdateCount++` only |
| `GameManager.LateUpdate` | 18 | `ThreadManager.LateUpdate`, platform, AIDirector debug, `MeshDataManager.LateUpdate` |
| `ConnectionManager.Update` | 215 | Protocol + `ProcessPackages` + flush + pings |
| `DynamicMeshManager.Update` | 404 | Region/mesh queues, coroutines, `DynamicMeshServer.Update` if server |

```text
Unity frame
 ├─ GameManager.Update → gmUpdate
 │ └─ UpdateTick → World / entities / fall / net distribute
 ├─ ConnectionManager.Update (packages) ← parallel peer, not child of gmUpdate
 ├─ DynamicMeshManager.Update (mesh) ← parallel peer
 └─ GameManager.LateUpdate
```

### `gmUpdate` phases (V3.3.0 ordered, body identical at V3.5.0; gmUpdate IL 638)

`IsDedicatedServer` checked **6** times. Exception handler around a destroy-`GameObject` queue (`Monitor.Enter/Exit`).

| Phase | Work | Dedicated notes |
|---|---|---|
| **A Prologue** | `frameCount`/`time`, pause, resolution, **`ModEvents.SUnityUpdate`**, global actions, `Physics.SyncTransforms` if paused, `LoadManager`, **`AssetLoaderManager.Update`**, `SignDataManager.Update`, `PlatformManager`, invite/lock, FPS, liquid time | Resolution/UI noise mostly harmless if short; the asset handle update is O(0) until a mesh handle is acquired, the sign update only drives the 60 s library write debounce |
| **B Manager chain** | Quest, Trigger, **Twitch vote/manager**, GameEvent, **PowerManager**, Party, **Vehicle/Drone**, Dismemberment, **TurretTracker**, RaycastPath, Token, Trajectory, Faction, NavObject, BlockedPlayerList, PrefabEdit, TriggerEffect, SpeedTree, **`ThreadManager.UpdateMainThreadTasks`** | Null-instance skips; Twitch/edit/speedtree often waste if present |
| **C Client UI/EAC/cursor** | AntiCheat messages, cursor, FPS cap | **Skipped** when dedicated (`brtrue` over block) |
| **D Destroy queue** | Locked list destroy | Always if queued |
| **E Game started?** | Else `GameTimer.Reset` + **ret** | No sim |
| **F Pre-sim** | **`EntityAsyncManager.Update`** (async spawn completes), `GameTimer.updateTimer`, block particles, TOD, audio, water, signs, evaporation; chunk determine/load; optional idle `ClearCaches` | Zero-player idle branches; timer uses player count on dedicated |
| **G Sim** | **`UpdateTick()`** | See below |
| **H Post** | Ground align; **`CopyChunksToUnity`** budget loop | **CopyChunks skipped** on dedicated |
| **I Save/GC/net extras** | Provider update, save world/name maps, optional **persistent player positions package**, dedicated **`GC.Collect`** under dt gate, client unload assets | GC.Collect is an explicit hitch risk; `SaveAndCleanupWorld` (IL 499 -> 502) now also flushes pending async sign-store writes, so a save can stall behind the 60 s per-library debounce |
| **J Epilogue** | StabilityViewer?, **`ModEvents.SGameUpdate`**, `GameObjectPool.FrameUpdate` | Late mod hook after sim |

### `UpdateTick` (sim core)

Entity work is **sliced across Unity frames** between game ticks:

```text
if game timer not ready for full tick && players > 0:
 World.TickEntitiesSlice() // continue prior list
 return
else:
 TickEntitiesFlush() // finish remainder
 OnUpdateTick(dt, activeChunks)
 [server] GameStateManager.OnUpdateTick // may abort
 TickEntities(dt) // rebuild list + activity; often only sets slice budget
 LetBlocksFall()
 [not dedi] SetEntitiesVisibleNearToLocalPlayer
 [server] NetEntityDistribution.OnUpdateEntities
 [server] ChunkManager.SendChunksToClients
 [server] optional SaveRandomChunks / SaveDecorations / EventPrefabs
```

---

## World tick (`World.OnUpdateTick`, 189 IL)

**Always** (before server gate):

1. Chunk add/remove callbacks, world event time
2. `WaterSplashCubes.Update`
3. `DecoManager.UpdateTick`
4. `MultiBlockManager.MainThreadUpdate`
5. `DynamicMusic.Conductor.Update` (if not editor)
6. POI uncull bookkeeping

If `!ConnectionManager.IsServer` → **return**.

**Server:**

7. `WorldBlockTicker.Tick` - scheduled blocks
8. Every **20** game ticks: walk **area-master** chunks in the active set → biome spawn data → `SpawnManagerAbstract.Update`
9. Optional prefs-driven second spawn manager update
10. `AIDirector.Tick`
11. `TickSleeperVolumes`

**Lag lever:** deco, music, splash, wide area-master spawn walk, sleepers, block ticker. Scale with loaded chunks and player spread.

---

## Entity pipeline

```text
TickEntities(dt) // on full game tick
 clear tickEntityList
 copy Entities.list except primary local player
 TickEntity(localPlayer) if any
 EntityActivityUpdate() // aiActiveScale + cloth/jiggle
 compute tickEntitySliceCount from EMA(frame gaps) + list size
 often RETURN without ticking the list

TickEntitiesSlice / Flush // this and following Unity frames
 for slice of tickEntityList:
 TickEntity(e, partialTicks)
 OnUpdatePosition / chunk membership
 OnUpdateEntity → live/AI → updateTasks (uses aiActiveScale)
```

Slice math (IL): maintains `tickEntityFrameCountAverage` (EMA 0.8/0.2). Spreads entities beyond a small base (~25 accounting) over estimated frames; `TickEntitiesFlush` forces the remainder. **Do not assume every entity runs every Unity frame.**

### Dual entity paths (authority vs Unity MB)

| Path | Driver | Content |
|---|---|---|
| **A. Authority** | `World.TickEntity` from UpdateTick slices | OnUpdateEntity → OnUpdateLive → **updateTasks (AI/path)** |
| **B. Unity Update** | `Entity`/`EntityAlive` MonoBehaviour Update if GO active | Transform, network stats, model fade; **not** primary AI |

AI/path requests are on path A. Path B may still cost main-thread time on dedicated if entity GameObjects stay enabled (no IsDedicated early-out in Entity.Update IL).

### Built-in AI LOD (`EntityActivityUpdate`, 229 IL)

Stock distance bands from IL constants (squared metres):

| Condition | `aiActiveScale` |
|-----------|-----------------|
| closest dist² **&lt; 64** (~8 m) | **1.0** full AI |
| else dist² **&lt; 225** (~15 m) | **0.3** or **0.1** (branch) |
| farther | lower scale via same stores |

Also toggles cloth/jiggle at larger radii (IL uses constants including **625** / **3025** among others).

`EntityAlive.updateTasks` subtracts `aiActiveScale` from delay and only runs full EAI when delay hits zero.

**EfficientServer** tightens bands / far skip further (config).

### Pathfinding (V3.5.0 production; targets identical at V3.4.0 and V3.3.0)

`AstarManager.Init` installs **`ASPPathFinderThread`** as `PathFinderThread.Instance` and `StartWorkerThreads()` → **`StartCoroutine(FindPaths)`** (not the OS-thread `AStarPathFinderThread`, which still exists in the binary).

| Step | Where |
|---|---|
| Request | EAI/UAI → `EntityAlive.FindPath` → `PathFinderThread.FindPath` |
| Queue | `entityWaitQueue` + `finishedPaths[entityId] = PathInfo` (per-id replace coalesces) |
| Compute | ASP coroutine **≤8/yield** → `ASPPathNavigate.GetPathTo` → `ASPPathFinder.Calculate` → **`AstarPath.StartPath`** (Pathfinding.* AB/X/Multi/Flee/Random paths) |
| Apply | `updateTasks` → `GetPath` → `PathNavigate.SetPath` / `UpdateNavigation` / pathFollow |

Blood moons spike queue depth (unbounded enqueue vs fixed drain of 8). **Admission** belongs on enqueue.
**GameTimer.ticksPerSecond = 20** (stock). AIDirector always installs BM + wandering + chunk scouts + airdrop + player/marker mgmt.

Separate from path *compute* above, `AstarManager.UpdateGraphs` runs the player-following nav-graph maintenance every tick and is the top managed section under load; EfficientServer rate-limits it via `AstarGraphThrottlePatch`. Plan and levers: [`PATHFINDING_OPTIMIZATION.md`](PATHFINDING_OPTIMIZATION.md).

### `updateTasks` vs stock AI LOD (important)

```text
aiActiveDelay -= aiActiveScale
if delay elapsed → EAIManager.Update() or UAIBase.Update() // decisions + FindPath
// ALWAYS when updateTasks runs:
GetPath → SetPath → UpdateNavigation → MoveHelper → LookHelper
```

Stock scale **throttles decision AI**, not path-follow/move helpers. EfficientServer far **skip of whole `updateTasks`** is stronger (also stops nav follow that frame).

Deep chain dump: [`../../7dtd-engine-research/docs/entities/entity-ai.md`](../../7dtd-engine-research/docs/entities/entity-ai.md).
Optim candidates (graded): [`OPTIMIZATION_CANDIDATES.md`](OPTIMIZATION_CANDIDATES.md).
RE dump index: [`../../7dtd-engine-research/docs/INDEX.md`](../../7dtd-engine-research/docs/INDEX.md).

### Async entity create

`EntityAsyncManager.Update` (called from `gmUpdate`) drains a queue of completed create handles on the main thread. Small IL; shows stock already uses async **creation**, not async AI.

---

## Networking (`NetPackage*`)

Hundreds of packages. High frequency:

- `NetPackageEntityPosAndRot` / `RelPosAndRot` / `EntityVelocity`
- `NetPackageChunk` / map packages
- `NetPackageSetBlock`, damage, inventory, player stats
- Dynamic mesh packages

**Per-frame pump:** `ConnectionManager.Update` (~215 IL): `ProtocolManager.Update`, per-client `ProcessPackages`, `FlushClientSendQueues`, periodic pings / `NetPackageClientInfo`.

**From `UpdateTick` (server, after entities):** `NetEntityDistribution.OnUpdateEntities`, `ChunkManager.SendChunksToClients`.

**From `gmUpdate` (server, gated):** occasional `NetPackagePersistentPlayerPositions`.

---

## Dynamic mesh

`DynamicMeshManager.Update` (~404 IL) still runs on dedicated as its **own** behaviour:

- concurrent region/item queues
- coroutines for mesh generation / region load
- `DynamicMeshServer.Update` when `IsServer`
- observer tracking; drains `DynamicMeshThread` ready collections

`MeshDataManager.LateUpdate` runs from `GameManager.LateUpdate`.

Settings knobs the mod lowers on dedicated: `DynamicMeshSettings.{MaxRegionLoadMsPerFrame, OnlyPlayerAreas, PlayerAreaChunkBuffer}` and `DynamicMeshServer.MaxActiveSyncs` (stock 10).

EfficientServer lowers per-frame mesh budget on dedicated and prefers player-area work.

---

## Known lag drivers (ordered)

1. **Entity AI + pathfinding** under high zombie counts / blood moon (slice + `aiActiveScale` already help)
2. **Active chunk volume** (view distance, player spread)
3. **Spawn system** area-master walk every 20 ticks
4. **Dynamic mesh / deco / splash / music** background work
5. **Disk saves** / random chunk save / optional **`GC.Collect`** on dedicated
6. **Mods** that hook terrain or per-chunk generation
7. **Main-thread fan-in** - `gmUpdate` + `ConnectionManager` + `DynamicMeshManager` share one core’s frame; extra cores help secondary threads only

Host **CCD / NUMA / affinity** reduces jitter; it does not parallelize these Updates. Measure-first host checklist: [`HOST_TUNING.md`](HOST_TUNING.md).

### Conductor / hijack targets (from structure)

| Patch surface | Owns | Misses |
|---|---|---|
| Leaf (`updateTasks`, mesh settings, deco) | Local | Global admission |
| `UpdateTick` | Sim + fall + entity/chunk distribute | Manager spam, ConnectionManager, DynamicMesh |
| `gmUpdate` | Managers + timer + UpdateTick + save/GC | **Still misses** ConnectionManager + DynamicMesh peer Updates |
| Full frame | Need all three Update paths + Unity order | High maintenance |

Prefer growing admission at **TickEntities / Slice / TickEntity** over replacing all of `gmUpdate`. Details: [`SIM_PARALLELISM.md`](SIM_PARALLELISM.md) §5.6.1.

**Research (ideas):** [`SIM_PARALLELISM.md`](SIM_PARALLELISM.md), [`OPTIMIZATION_IDEAS.md`](OPTIMIZATION_IDEAS.md), scale fantasy [`SCALE_1000x10000.md`](SCALE_1000x10000.md).

---

## Type index / dumps

Stock-game RE tooling lives in the sibling [`../../7dtd-engine-research/tools/`](../../7dtd-engine-research/tools/)
(general dumpers in `src/`, legacy per-family dumpers in `legacy/`), not in this repo.

V3.5.0 dumps (the current pin; the earlier `*-v3.4.0/`, `*-v3.3.0/` and `*-v3.1.0/` sets stay for history):

- Frame narrative: [`../../7dtd-engine-research/docs/loop/loop-gmupdate.md`](../../7dtd-engine-research/docs/loop/loop-gmupdate.md); dumps: [`../../7dtd-engine-research/il/loop-complete-v3.5.0/`](../../7dtd-engine-research/il/loop-complete-v3.5.0/)
- Entity/AI/path/net/fall: [`../../7dtd-engine-research/docs/entities/entity-ai.md`](../../7dtd-engine-research/docs/entities/entity-ai.md); dumps: [`../../7dtd-engine-research/il/deep-v3.5.0/`](../../7dtd-engine-research/il/deep-v3.5.0/)
- Optim scan dumps: [`../../7dtd-engine-research/il/opt-scan-v3.5.0/`](../../7dtd-engine-research/il/opt-scan-v3.5.0/) (raw only)
- Deeper multi-subsystem dumps: [`../../7dtd-engine-research/il/deeper-v3.5.0/`](../../7dtd-engine-research/il/deeper-v3.5.0/)

Do not commit game IL or `Assembly-CSharp.dll`. Regenerate after every game update ([`DEVELOPMENT.md`](DEVELOPMENT.md)).

```bash
cd ../7dtd-engine-research/tools && ./build.sh
mono bin/legacy/DumpGmUpdate.exe "$DS/7DaysToDieServer_Data/Managed/Assembly-CSharp.dll" ../il/gmUpdate-VERSION
```

## Legal / distribution

- Own a legitimate game copy.
- Do not redistribute decompiled game IL or `Assembly-CSharp.dll`.
- Ship only your mod binaries, configs, and original notes.
- Harmony mods load through the official mod pipeline; EAC policy is the publisher’s.

## Open gaps

See [`../../7dtd-engine-research/docs/loop/loop.md`](../../7dtd-engine-research/docs/loop/loop.md) §14. Several former gaps closed in [`../../7dtd-engine-research/docs/entities/closed-gaps.md`](../../7dtd-engine-research/docs/entities/closed-gaps.md) (timer 20 Hz, AIDirector CreateComponents, net package thresholds, AstarPath). Still open: Unity script order, entity Behaviour.enabled on dedi, region serializers, native LiteNet/EAC.

## Changelog

- **2026-10-24:** Retargeted to V3.3.0 (b18): target re-verification table added, `gmUpdate` IL 631 -> 638, `SaveAndCleanupWorld` 499 -> 502, `Chunk.write` 601 -> 605, dump links repointed to the `*-v3.3.0/` trees.
- **2026-09-28:** Host-type resolution documented and moved into `DedicatedHostGate`: one volatile int for the three states, published under a lock so the main thread and the receive thread cannot each resolve their own answer and leave the loser standing.
- **2026-08-24:** Concurrency-rule example updated: the cadence levers now read slot ownership from the shared `TickClock` counter (advanced once per UpdateTick invocation), replacing the patch-local stride gate.
- **2026-08-23:** Concurrency model section added (main-thread confinement audit: patch surfaces, console drain, the one background thread, reload re-basing rule).
- **2026-08-23:** Stale in-repo `tools/` dump-helper references repointed to `../7dtd-engine-research/tools/`.
- **2026-08-08:** Stale `il/*-v3.0.1/` dump links repointed to current `*-v3.1.0/` dirs (loop-complete, deep, deeper, opt-scan).
- **2026-07-19:** Ownership/related docs polish.
- **2026-07-16:** Optim candidates doc under `docs/OPTIMIZATION_CANDIDATES.md` (not 7dtd-engine-research/il).
- **2026-07-16:** Gap-close: ticks/sec 20, path→AstarPath, AIDirector component list, net bands.
- **2026-07-16:** loop complete map link; dual entity paths; open gaps pointer.
- **2026-07-16:** Link deeper synthesis (path drain ≤8/slice, MoveHelper, EAI rank); RESEARCH_INDEX.
- **2026-07-16:** Deep entity/AI/path: updateTasks always-on nav; ASPPathFinderThread+coroutine; EAITaskList; link entity-ai.
- **2026-07-16:** Deep `gmUpdate` / `UpdateTick` / peer Update RE from V3.0.1 Cecil dump; multi-behaviour frame model; entity slice EMA; dedicated GC.Collect; conductor targets.

## Related docs
| Doc | Role |
|---|---|
| [FEATURES.md](FEATURES.md) | Shipped patches |
| [HOST_TUNING.md](HOST_TUNING.md) | Host ops |
| [loop.md](../../7dtd-engine-research/docs/loop/loop.md) | Full loop narrative |
| [engine-limitations.md](../../7dtd-engine-research/docs/meta/engine-limitations.md) | Stock ceilings (sim, net, AI, GC) |
| [measured-scaling.md](measured-scaling.md) | Live scale |
| [OPTIMIZATION_CANDIDATES.md](OPTIMIZATION_CANDIDATES.md) | Candidates |
