# 🔥 Crucible (EfficientServer)

> **Part of [HordeForge](https://github.com/hordeforge)**: High-Performance Systems Engineering for 7 Days to Die.

![CI](https://github.com/hordeforge/7dtd-server-optimizer/actions/workflows/ci.yml/badge.svg)
![coverage](https://raw.githubusercontent.com/hordeforge/7dtd-server-optimizer/badges/coverage.svg)
![license](https://img.shields.io/github/license/hordeforge/7dtd-server-optimizer)
![release](https://img.shields.io/github/v/release/hordeforge/7dtd-server-optimizer)
![languages](https://img.shields.io/github/languages/count/hordeforge/7dtd-server-optimizer)
![top language](https://img.shields.io/github/languages/top/hordeforge/7dtd-server-optimizer)

**EfficientServer** is an adaptive overload governor and Harmony optimization mod for 7 Days to Die dedicated servers. It owns reviewed runtime performance changes: AI level-of-detail, distant task throttling, dedicated-only work suppression, bounded dynamic mesh behavior, pathfinding/network throttles, and emergency load shedding.

> **Workspace context:** this repo is part of a private `7dtd` workspace.
> Docs link to sibling repos (`7dtd-engine-research`, `7dtd-server-apm`, `7dtd-loadgen`)
> and workspace files that are not public. Those links resolve only inside
> the workspace; on the public GitHub page they 404.

It intentionally contains no profiler and no load generator. Install the
standalone bridge from sibling `7dtd-server-apm` for managed instrumentation, and use
sibling `7dtd-loadgen` for repeatable clients.

## Modding best practices

See the canonical **[HordeForge 7DTD Modding Best Practices Guide](https://github.com/hordeforge/.github/blob/main/MODDING_BEST_PRACTICES.md)** for engine load order rules, EAC-off requirements, `ModInfo.xml` specifications, and V3.5.0 compatibility notes.

```bash
make help        # every target, grouped: contributor loop vs game-backed
make build
make install DS="/path/to/7 Days to Die Dedicated Server"
make run DS="/path/to/7 Days to Die Dedicated Server"
```

Contributing: [`CONTRIBUTING.md`](CONTRIBUTING.md) (PR gates are `make test`,
the same command CI runs; `make lint`, `make unit` and `make check-scripts` are
its three parts, for a narrower loop).

Configuration is in [`config/efficientserver.json`](config/efficientserver.json).
Change one feature group at a time and validate it with the same loadgen
manifest and compatible APM capture. Optimizations can change simulation
fidelity, so lower CPU time alone is not sufficient acceptance evidence.

Source is under `Source/EfficientServer`; packaging and server launch helpers
are under `scripts`. Rebuild and revalidate exact Harmony targets after every
game update.

Packaged builds are attached to GitHub releases (see the Releases page;
`make package` produces `dist/EfficientServer-<version>.zip`, where
`<version>` is the tag without its leading `v` (`git describe`, or a `-dirty`
suffix on a modified tree) and must match the `Version` in
[`Source/EfficientServer/ModInfo.xml`](Source/EfficientServer/ModInfo.xml),
since the game reads the mod version from the manifest. A tree past the newest
tag names no release, so it falls back to the short commit id and skips that
check; what changed per
release: [`CHANGELOG.md`](CHANGELOG.md)). Packaging is
reproducible on the `dotnet` backend: sorted entries, normalized
mtimes/permissions, no owner data; timestamps honor `SOURCE_DATE_EPOCH`
(falling back to the last commit time), so two builds of the same tree zip
byte-identically. (The `mcs` fallback backend for SDK-less hosts stamps a
random MVID and cannot reproduce; it is not used for releases.)
`make verify-reproducible`
proves it by rebuilding from scratch at a second path and comparing hashes.
CI runs `make test` on every PR and on pushes to main.

## Measured impact (through v1.19.0)

- **Eliminates the GC megapause:** worst stop-the-world **274 ms -> 0**, full
  collections **3 -> 0** in the aggregate A/B window (vanilla lost 5.5 ticks at once
  to one freeze). Tick-stall total **-28%**; pathfinding graph work **-27%**.
- **At a breaking load** (vanilla tick-starved), the pathfinding throttle alone is
  **-28.5% ms/tick**, pulling the server from failing back to healthy.
- **Adaptive governor** (default on, inert while healthy): under overload it engages
  the measured throttles (each lever doubled from its configured baseline: stride 2
  = -45% on that wall, doubled graph cadence), cushioning a 435-zombie overload at
  128 vs 299 ms/frame and
  self-restoring. **Raises sustained blood-moon capacity from ~147 to ~232 endgame
  zombies at 64 players (+58%).**
- **TickGuard** (opt-in): last-resort shedding of the farthest zombies: a 522-zombie
  overload (3.5x the ceiling) recovered from 167 to 56 ms/frame autonomously.
- **Governor tier 2 (opt-in):** during extreme overload, zombie animators culled
  (`cullingMode = CullCompletely`) =
  **~40% of the saturated 64-player frame** recovered (the frame is half main-thread
  job-fence waiting; animation jobs are the dominant fence source). Client-invisible;
  combat timing degrades; nothing despawns.
- **Per-tick compute is flat by design:** the entity tick (close-combat AI, fully
  serial, frame-amortized) and network replication (O(N^2.26), 20 Hz-locked) are the
  measured engine walls; every remaining millisecond of the tick is attributed
  (zero dark matter, RESULTS 3h), and the engine-side masses are named (RESULTS
  3m-3p).

Full ledger with session IDs, per-lever numbers, and honest negative results
(what was tried and refuted): [`docs/RESULTS.md`](docs/RESULTS.md). Per-option
reference: [`docs/CONFIG.md`](docs/CONFIG.md). Deploying:
[`docs/PRODUCTION.md`](docs/PRODUCTION.md).

Docs: [`docs/INDEX.md`](docs/INDEX.md) indexes every document with its role.
Sibling-repo research (private workspace, not on the public GitHub page):

- OSS tools survey: [`../7dtd-engine-research/oss-tools/NOTES.md`](../7dtd-engine-research/oss-tools/NOTES.md)
- Dedicated game loop RE map: [`../7dtd-engine-research/docs/loop/loop.md`](../7dtd-engine-research/docs/loop/loop.md)
- RE dump index: [`../7dtd-engine-research/docs/INDEX.md`](../7dtd-engine-research/docs/INDEX.md)
- Backlog: [`TODO.md`](TODO.md)

## Supported versions and troubleshooting

**Game pin:** 7 Days to Die **V3.5.0 (b16)** dedicated. Built against the live
`Assembly-CSharp.dll` at build time (dedicated `7DaysToDieServer_Data/Managed`
first, client fallback), so a Steam update that changes the assembly is a
supported retarget: rebuild with `make build` and reinstall. The V3.5.0 retarget
re-checked every patch target against the V3.5.0 IL tables: all 19 declarations
and all five transpiler anchors resolve. Every patch target body hash matches
V3.4.0 except `World.EntityActivityUpdate`, whose IL 229 body differs only in
compiler-generated lambda field numbering (`b__212_0` -> `b__214_0`).
`ChunkManager.DetermineChunksToLoad` shrank from 448 to 427 IL instructions
(not a patch target) because V3.5.0 removed the per-chunk generation timestamp
writes from the server tick path. `Chunk.write` stays IL 605 and
`SaveAndCleanupWorld` stays IL 501 (it still has no server-side dynamic-mesh
call). The mod builds clean against the V3.5.0 assembly and was loaded live on a
stock V3.5.0 server on 2026-12-21: `init OK. matched methods=22`, no MISSING
TARGET, and `es status` reported the live counters. The dynamic-mesh budget
group still has no effect on this build: the subsystem has no server-side call
site, so the probe reports `updates=0` and the mod logs `mesh budgets are inert`
after 1200 frames instead of claiming the lever applied. The 120 s idle APM pair
and the loaded-play campaigns were not re-run on V3.5.0, so the b18 idle pair
and the b14-era RESULTS and V310_APM_BASELINE numbers stay historical (see
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) -> V3.5.0 b16 target
re-verification and [`docs/RESULTS.md`](docs/RESULTS.md) -> V3.5.0 application
check).

**Toolchain:**
- .NET SDK pinned by [`global.json`](global.json) (8.0.4xx band,
  `rollForward: latestPatch`; CI installs exactly that), target framework
  `net48`; `build.sh` prefers `DOTNET_ROOT` or `~/.cache/dotnet-sdk`
- Fallback backend `SEVENDTD_BUILD_BACKEND=mcs` (Mono `mcs`) when no SDK is present
- Host OS: the build/run/package tooling targets **Linux** hosts (Steam library
  paths, GNU coreutils, `taskset`); the packaged DLL itself is OS-neutral
  managed code loaded by the game's own runtime on any dedicated-server host.
  CI runs the game-type-free harness (`Source/EfficientServer.Tests`, config
  load/normalize and config-path discovery) on a Windows runner as well as
  Linux, so the OS-neutral claim is exercised, not just asserted; the
  Harmony patches themselves need a game install and are covered on Linux
- `make test` additionally needs `shellcheck`, `ruff` (pinned install:
  `uv tool install ruff=="$(make -s ruff-version)"`; config in `ruff.toml`),
  `uv` (`uv check` runs the pinned `ty`; config in `ty.toml`), and Python 3
  (CI installs the pinned linters itself; the SDK comes from `global.json`)
- Requires `0_TFP_Harmony` installed in the game's `Mods/` (the Harmony runtime
  the patches load through)
- Game refs (Assembly-CSharp, UnityEngine.*, 0Harmony, Newtonsoft.Json,
  LogLibrary, AstarPathfindingProject) resolve from the installed game; a
  missing managed DLL fails the build with a clear reference error
- Both package graphs are hash-pinned in committed `packages.lock.json` files
  and restored in locked mode: `make test` restores the test project and the
  mod project, and `make build` restores the mod project locked too. The mod
  project fetches only the net48 reference assemblies the SDK would otherwise
  pull in implicitly, both declared there with an exact version range, so
  neither floats. That pair is version-pinned and its hashes are recorded in a
  committed `Source/EfficientServer/packages.lock.json`, and the hashes are
  enforced: both `make build` and `make test` restore the mod project in
  locked mode, so a drifting lock file fails the gate (the residual is in R7 of
  [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md)). The restore source list is
  pinned in-repo by [`NuGet.config`](NuGet.config) (nuget.org only, inherited
  machine/user feeds cleared)
- `make coverage` additionally fetches the `dotnet-coverage` local tool pinned
  by version in [`.config/dotnet-tools.json`](.config/dotnet-tools.json); that
  restore is not hash-locked (the .NET 8 SDK the repo pins has no tool lock
  file), so it needs the network and a reviewed version bump. `make test` does
  not use it
- The lint gate fetches ruff and ty at the exact `RUFF_VERSION` /
  `TY_VERSION` in the [Makefile](Makefile), and `make lint` refuses any
  other version, but their transitive dependencies resolve from PyPI at install
  time and are not hash-pinned. They lint the source only; nothing they produce
  ships

**Troubleshooting (from the mod's own log lines):**
- `MISSING TARGET: <Patch> matched no game method (version drift?) - this
  optimization is INACTIVE`: the patch could not IL-match its target. Almost
  always a game update moved/renamed the method: rebuild against the current
  `Assembly-CSharp.dll`, and if it persists, open an issue with the patch name.
- `InitMod failed:` / `patch <name> failed: <ex>`: an exception during mod init
  or Harmony patching. Check the full stack in the server log; common causes are
  a missing Harmony install or a partial game update.
- Config edits not taking effect: `es reload` (console/telnet) re-reads
  `Config/efficientserver.json` and applies it live, no restart needed. A
  restart applies the same file if console access is unavailable. Reinstall
  preserves a user-edited `efficientserver.json` across upgrades (differs from
  the shipped default), so edits survive. If the log says
  `config file present but NOT read: <path>`, the file you edited lost the
  precedence chain: `$ES_CONFIG_PATH` (if set) beats `Config/` beside the mod
  DLL, which beats a legacy sibling file. The init line `config: <path>` names
  the one in effect.
- EAC: C# mods (and therefore this one) need EAC disabled on the server.

See [`docs/PRODUCTION.md`](docs/PRODUCTION.md) for the full deploy/operate
runbook and [`docs/CONFIG.md`](docs/CONFIG.md) for every option.
