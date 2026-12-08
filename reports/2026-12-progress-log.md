# Exilia: Dark Ages — December 2026 Progress Log

- **Document type:** Working record for the December progress report
- **Reporting boundary:** Work recorded after the November report closed on 26 November 2026
- **Current through:** 8 December 2026
- **Repositories:** `exilia-protocol`, `exilia-client` (game), `exilia-server`, `exilia-documentation`, and `exilia-progress-records`

## Purpose and update rule

This is the single working source for the December 2026 progress record. Progress records close on the **26th of each month**. Work completed after a report closes belongs in the following month’s record, even when it occurs during the same calendar month as the closing date. This log therefore starts with changes made after the November report closed on 26 November 2026, then continues with subsequent work for the December record. Prepare the December PDF from this log at the end of December, using the 26 December close as its reporting boundary; work after that close belongs to the next record. Do not treat this working document as a public announcement or a claim that the game is ready to play.

Keep completed, verified, in-progress and deferred work distinct. Record the date, repository or milestone, change, evidence, and any important limitation. Add new December entries under [December work log](#december-work-log). Preserve earlier entries as the audit trail.

## Executive summary

Since the November report cutoff, the project completed M03 movement, M04 continuous border crossing, M05 AOI/snapshot recovery, M06 first humanoid presentation and a locally validated M07 character-entry/persistence path. Those milestones remain prototypes with the limits recorded below; the server is still loopback-only and no public service or supported player-cap claim is established.

From 2–8 December, world-content work moved from the 64 m Grass/Dirt fixture toward an editor-led authoring and export workflow. The client branch now contains the unified Worldforge window, schema-driven catalog/property editing, object placement and collision metadata, terrain authoring/import work for Britannia, oak assets, and developer altitude/GOD-speed diagnostics. The server branch adds schema-2 object presentation-scale compatibility, server-side authored-blocker collision, saved-spawn fallback, and local GOD movement-speed controls. The owner used Worldforge to prepare a 512 m region and produced a one-region candidate; a subsequent server launch could not find the configured `world.manifest.json`, so the end-to-end candidate-to-server path still needs correction and another smoke. Multi-region loading, persistent mutable region state, server/client map streaming, and full-map validation are not implemented.

The current development branches are unmerged. `exilia-protocol` has no matching feature branch and no wire-contract change is included; a reviewed protocol change will be needed for later region delivery if the measured design requires one. The Worldforge work and the Regions implementation are intentionally separate delivery stages: close the current authoring/export foundation first, then implement and validate region streaming and persistence from that base.

The runtime implementation spans three repositories; its architecture and monthly evidence are recorded separately:

| Area | Repository | Current state at this log’s cutoff |
|---|---|---|
| Shared wire contracts and codecs | `exilia-protocol` | M06 developer-peer wander mode and M07 protocol 1.4 are merged on `main`; local tag `v0.1.0-alpha.6` is present. No wire change is part of the current Worldforge branch set. Region-delivery semantics remain a future protocol decision. |
| Unity game client | `exilia-client` | `feature/unified-world-content-editor` is unmerged and includes Worldforge, Britannia terrain and oak content, scene/world authoring changes, authored-blocker prediction, altitude and GOD-speed diagnostics, and a Unity quality-settings migration. Unity EditMode passed 23/23 on 4 December before the latest branch work; the final branch tip has not been revalidated as a whole. |
| Authoritative world simulation | `exilia-server` | `feature/unified-world-content-editor` is unmerged and includes schema-2 presentation-scale compatibility, authored static blockers in movement collision, fallback from unsupported saved spawns, and configurable loopback GOD speed. The 55/55 Release suite passed on 3 December before the latest branch work. On 8 December the owner reported startup stopping because the configured hash-addressed build directory did not contain the expected `world.manifest.json`; the final branch tip still needs a successful integrated startup check. |
| Cross-repository architecture | `exilia-documentation` | `feature/unified-world-content-editor` contains implementation guidance, a staged Britannia regions plan, seasonal vegetation design, and internal monetization documents. The monetization files are explicitly internal and must not be exposed as player-facing material; repository visibility must be checked before opening a PR that includes them. |
| Monthly evidence | `exilia-progress-records` | This working December report is being updated through 8 December. |

## Work completed after the November cutoff

### M03 — Server-authoritative movement

**Completed: 26 November 2026**

The project moved from a connected, replicated world to its first integrated authoritative movement loop across protocol, client and server.

| Repository | Work recorded |
|---|---|
| Protocol | Added the M03 movement-intent and local-movement-state wire contract, bounded codecs and golden fixtures. Released protocol package `v0.1.0-alpha.4`. |
| Game client | Added responsive local movement prediction, input acknowledgement handling and reconciliation against authoritative server states. The client manifest and lockfile were validated against the immutable alpha.4 package. |
| Server | Added authoritative movement simulation, input validation/expiry, state publication and movement diagnostics. |

**Validation recorded:** protocol package and malformed-frame checks passed; server Release tests passed; Unity EditMode reported 10/10 passing; headless peer integration passed. The aligned MOV-200 and MOV-500 workloads completed with zero owner-tick overruns, and all peers received movement acknowledgements. The integrated result verified that movement input, authoritative state and client presentation worked together. It was not a public-server capacity claim.

Camera angle, zoom and visual tuning remained follow-up work at this point.

### Camera, viewport and visible-player density direction

**Recorded: 26 November 2026; prototype measurements continued during M05**

The project clarified that the number of players visible at once must emerge from the camera view, zoom, scene geometry and character spacing. The earlier figure of 70 visible players was only a provisional test number, not a design limit or player cap. Actors should not visually overlap in the intended view. The appropriate count must be measured at representative camera settings and scene conditions.

The client gained a locked oblique camera prototype with adjustable pitch, focus, zoom and smoothing, along with tools to inspect its ground footprint and a graybox settlement scene for viewport checks. The server’s M05 interest region was later shaped around the measured 16:9 camera footprint. These are prototype measurements; final occupancy remains open until representative character silhouettes, terrain, props and target resolutions are available.

### M04 — Continuous border crossing, collision and reconciliation

**Completed and integrated: 27 November 2026**

M04 added spatial contact and region ownership transfer while preserving continuous movement across region boundaries.

| Repository | Work recorded |
|---|---|
| Protocol | Added M04 border-crossing fixtures and a persistent headless contact peer. The alpha.4 wire package remained in use. |
| Game client | Added collision presentation and smoother movement reconciliation. Corrected a regression that caused stutter during sustained movement/contact and restored standalone materials for the diagnostic scene. |
| Server | Added spatial collision and transfer of entity ownership between neighboring regions. Region transfer keeps movement continuous instead of treating a boundary as a teleport or stop. |

**Validation recorded:** 18/18 Unity EditMode tests passed after the reconciliation fix; the user confirmed the live movement/contact retest. The cross-repository M04 gate was validated on 27 November with protocol alpha.4. A client profiler sample was collected for diagnosis, not as a release-performance result.

### M05 — AOI, snapshot recovery and viewport rendering

**Prototype accepted: 30 November 2026**

M05 added the first scalable replication and viewport-visibility prototype. The server decides which entities belong to each observer’s network interest set; the client can hide an off-screen rendering proxy without deleting the entity from its network replica set.

#### Protocol

- Added the protocol 1.3 snapshot contract and bounded codec for chunked full snapshots, masked delta snapshots, acknowledgement and resynchronization messages.
- Added golden fixtures and malformed-input checks for chunk ordering/completeness, masks, values, duplicate identifiers and size bounds.
- Added a headless peer capable of acknowledging a full snapshot and waiting for lifecycle enters.
- M05 implementation is merged on `main`; local tag `v0.1.0-alpha.5` points to protocol commit `b6f71b859d07d9ea7baed08bbea204c9d4d66b91`. The 30 November project notes say remote tag publication still needs confirmation.

#### Game client

- Added a bounded snapshot assembler. It applies a full or delta wave only after all required chunks and lifecycle enters are available, acknowledges the applied baseline, and requests recovery when chunks are missing or the baseline does not match.
- Separated the network entity set from the camera-visible RenderSet. Off-screen network entities remain known to the client; a rendering proxy can be culled independently.
- Added a locked isometric camera prototype, camera-footprint diagnostics, viewport-density controls and a separate 16:9 graybox blockout with roads, buildings, walls and scale markers.
- Added matching opt-in graybox collision presentation and corrected proxy height/ground placement. Kept proxies active while their projected ground shadows can still affect the visible screen edge.
- User-confirmed Play Mode behavior: 70 network-backed graybox actors moved, shadows remained stable, and actors left the tested viewport smoothly. Unity `6000.3.29f1` EditMode tests passed **23/23**.

#### Server

- Added opt-in hybrid AOI selection, per-observer enter/leave behavior and hysteresis, chunked full/delta replication, acknowledgement-based baselines, full resynchronization, skipped-wave coalescing and bounded per-peer egress.
- Replaced a production rectangular interest shape with the measured 16:9 camera trapezoid, retaining the spatial grid as broadphase. Comparison runs showed fewer selected entities and replicated bytes for the tested workload; results are diagnostic and do not establish a general capacity claim.
- Added deterministic recovery and distributed AOI load diagnostics, owner-tick reporting, counters and validation scripts.
- Added matching opt-in static collision footprints for the M05 graybox so server movement and client prediction use the same test obstacles.

#### M05 validation and limits

- Protocol M01–M05 fixtures, package smoke and malformed-frame checks passed.
- Server AOI validation passed **47/47** tests. The deterministic application-frame recovery run passed with **70/70** peers, zero partial snapshot applies, zero invalid snapshots/frames, zero disconnects and zero egress overloads. It injected a dropped full-snapshot chunk, a suppressed acknowledgement and reordered chunks. This tests recovery logic at the application-frame boundary, not real UDP packet loss or jitter.
- A five-run, separate-process AOI-1000 profile recorded owner-tick p99 values of **27.872, 11.469, 9.718, 13.670 and 10.468 ms**, below the provisional 40 ms target for those runs. In-process load-generator samples were slower and are diagnostic only. These tests do not establish a supported 1,000-player server capacity.
- Unity EditMode passed **23/23**. The user accepted a local two-player replication smoke and a 70-peer graybox Play Mode run. The visual density tool can display up to 1,000 local-only placeholder proxies; it creates no network traffic and is not a player stress test.
- **Deferred:** production-character non-overlap counts, final camera/zoom values, crowd frame/GPU profiling with production art, real network loss/jitter testing and capacity claims. No production player cap has been set. The server remains loopback-only.

### Main-repository implementation references

The M03–M05 implementation changes are on each repository’s `main` branch as of the recorded local checkout. These short hashes identify the merged implementation commits, not every validation/documentation commit:

| Milestone | Protocol | Game client | Server |
|---|---|---|---|
| M03 | `5c3c0c2` | `2a3c748` | `ad7b0b1` |
| M04 | `f14b0c5` | `df199d5` | `202efbd` |
| M05 | `85fb8e4` (merge; release tag points to `b6f71b8`) | `cb85c36` | `af892e2` |
| M06 | `4285c50` (developer peer only) | `bc105da` | `3620638` (documentation only; server code remains at `af892e2`) |

M06 implementation pull requests were squash-merged on 30 November. The main-branch revisions are recorded below; M07 is the current local development branch.

## Open items to carry into December

- Publish and pin protocol tag `v0.1.0-alpha.6` in both client and server; remove the temporary local sibling-package reference and repeat the consumer checks against the immutable artifact.
- Before any public release, review framework request-log verbosity and define structured authentication/security event policy. Keep the broader M00–M06 error/log audit as separately tracked future work. M07's localhost API failure handling, safe client message, matching TraceId and recovery path are validated below; never log tickets or other secrets.
- If playtime milestones are introduced, track server-authoritative accumulated play time and one-time milestone grants separately from `state_revision`; that revision remains a persisted-state version, not an online-hours counter.
- Continue milestone work only after its scope and acceptance checks are recorded. Add its changes and evidence here under the relevant repository/area.
- Revisit camera footprint and visible non-overlap measurements when representative character, terrain and prop assets exist. Record camera distance/zoom, resolution/aspect ratio, counts, and what was considered overlap.
- Profile a moving crowd in the graybox and again with representative art before making frame-time, GPU or supported-population claims.
- Keep loss/jitter validation distinct from deterministic application-frame recovery. Do not describe the latter as a network impairment test.
- Keep the service-status wording accurate: the current server is a local/loopback development prototype, not a public game server.

## December work log

Append dated entries here for work after the 26 November close and through the 26 December close. The completed work above records the initial carryover through 30 November. For each new entry, identify the milestone or task, repository, change, validation evidence, and limitations. If work is still being tested, label it **In progress** and do not present it as completed.

### December updates

#### 2026-11-29 — M06 character presentation started

**Status: In progress.** After the 26 November reporting close, the owner started M06 with the first visible 3D player character and idle/walk presentation. This replaces the earlier M06 performance-stabilization scope; animated-crowd profiling is deferred until representative character and world art exist.

| Repository | Work recorded | Evidence and limits |
|---|---|---|
| `exilia-client` | Added the transform-driven idle/walk motion component, session/remote tunic appearance, character-aware pooled views, an Editor builder for the grounded early-medieval prefab and animation assets, and a short Play Mode smoke recipe. | Unity 6.3 Roslyn runtime and Editor source compilation passed. Unity AssetDatabase generation and Play Mode were not completed because the batch Editor could not use the project lock/licensing client in this environment. The character prefab and scene references are still pending generation. No M05 EditMode/crowd/load suite was repeated. |
| `exilia-protocol` | Updated the shared M06 scope; retained alpha.5 / protocol 1.3 without schema or codec changes. | No protocol code changed; no package or fixture rerun was needed. |
| `exilia-server` | Updated the shared M06 scope; retained existing M03 movement and M05 replication behavior. | No server code changed; no server tests or load profile were rerun. |

At the time of this 29 November entry, the remaining M06 gate was prefab generation and a focused Play Mode check. That gate was completed on 30 November and is recorded below. This remains a presentation prototype, not final character art or a crowd-capacity result.

#### 2026-11-30 — M06 first humanoid presentation validated

**Status: Prototype gate passed; PRs squash-merged on 30 November.** The first rigged humanoid now replaces the network actors' capsule-only presentation in the unified `ExiliaWorld` scene. Idle and Walk are selected from rendered transform movement, while the server remains authoritative for position and collision.

| Repository | Work recorded | Evidence and limits |
|---|---|---|
| `exilia-client` | Added the project-owned `ExiliaCharacter_Male` prefab, `ExiliaHumanoid` Idle/Walk controller, transform-driven motion component, and assigned the prefab in the single `ExiliaWorld` scene. The same scene now contains the checkerboard floor and M05 graybox collision objects. Improved the PC preview shadow settings. | In Unity `6000.3.29f1`, the owner reports local stationary Idle, cardinal WASD movement, stop-to-Idle, grounded placement, and continuing movement acknowledgements. The owner also reports an idle remote peer and seeded wandering peers used the same Humanoid prefab and switched independently between Idle and Walk. The shadow-quality adjustment was visually confirmed improved. No standalone player build was produced: the Unity CLI in this execution environment could not access the Licensing Client. |
| `exilia-protocol` | Added optional `--wander --seed <int>` behavior to the developer headless peer, using existing `MovementIntent` messages. Protocol 1.3, package `v0.1.0-alpha.5`, its message schemas, codecs and fixtures did not change. | Release build of `Exilia.Protocol.HeadlessPeer` passed with 0 warnings and 0 errors. Owner-reported multi-peer Play Mode check passed. No new protocol package version or wire-contract test run was needed. |
| `exilia-server` | No server code change. Existing authoritative movement and M05 replication continue to supply local/remote transforms to the client presentation. | Existing M05 server validation remains the server evidence; no M05 load suite was rerun for this client-only milestone. Server source remains `af892e2fa3e398320a50fc722d6dc1cc0d05dc0c`; protocol alpha.5 source remains `b6f71b859d07d9ea7baed08bbea204c9d4d66b91`. |

M06 implementation changes are merged on `main`: client `e6143b1`, protocol `284394c`, and server closeout `42cef77`. The server implementation itself remains at `af892e2fa3e398320a50fc722d6dc1cc0d05dc0c` because M06 required no server code change.

The imported **Human Character Dummy** and **Human Basic Motions FREE** packages remain in the developer's local Unity project but are excluded from Git; a fresh checkout must import them from the owner's Asset Store account. The M06 model is temporary male prototype art. Female hookup, final Tripo models/animations, creatures, combat/equipment animation and production crowd/rendering budgets remain deferred. The M06 pull requests have been squash-merged; no M07 branch has been pushed and no M07 pull request has been opened.

#### 2026-11-30 — M07 character persistence started

**Status: In progress; acceptance gate open.** M07 now targets the smallest useful relog save: a stable character ID, unique name, world key, authoritative X/Y/Z position and heading. Skills, inventory, attributes, account IDs and roles are deferred. The prototype resolves an existing character by name or creates a new one; this name-only path is restricted to loopback and is not proof of ownership.

| Repository | Work recorded | Evidence and limits |
|---|---|---|
| `exilia-protocol` | Proposed protocol 1.4 / alpha.6 `SelectCharacter` and `CharacterSessionReady` messages and a bounded fixed-size character-ID/ticket codec. The fixture and ADR use character-session names; M07 remains in milestone records. | The alpha.6 package was built locally before this log entry. Character-session fixtures have not been validated, the package is untagged, and the client/server consumers are not yet pinned to the same immutable package. |
| `exilia-client` | Added the loopback character-entry flow and later renamed its components to `CharacterEntryClient` and `WorldNetworkClient`, so permanent runtime names describe their roles. It sends a character name to the local API and the returned one-time ticket through the network adapter. Movement stays disabled until the server activates the character session. | Unity has not imported the alpha.6 package or run Play Mode for this work. The package manifest requests alpha.6 while the lockfile still points at alpha.5. Existing user-edited material files are preserved. |
| `exilia-server` | Added character identity and PostgreSQL persistence modules, local name-based create/resume, hashed single-use tickets with expired-ticket cleanup, one-session leases, periodic position checkpoints, and final save/release on disconnect. The durable tables are isolated in the `exilia` schema; ordered migrations are checksum-verified and documented as append-only. Database work runs asynchronously outside the owner tick. | The current identity module build passed with 0 warnings and 0 errors. The persistence host has not built because Npgsql restore is unavailable in this environment. The latest schema/migration changes have not been applied to PostgreSQL. No tests or runtime relog checks were run. |

The release-oriented follow-up renamed M07 runtime components, ADR files and protocol fixture files by domain/version, while keeping M07 in milestone tracking. It also added a shared release-oriented implementation rule to the three repository instruction files and documented migration naming, immutability, checksum verification and restore expectations. No new build, Unity import, database migration or test run was performed for this follow-up; the M07 acceptance gate remains open.

Account ownership and role/status policy are deferred. The name-only flow means another local process or user with machine access can enter a known character name; it must not be exposed to another machine. The proposed protocol and server ADRs, server build, database restore/outage drill, duplicate-session and replay checks, Unity import, and end-to-end relog verification remain open. No M07 tests were added or run, and the global gate has not passed. The three local branches are named `m07/character-persistence`; they have not been pushed and no M07 pull request has been opened.

#### 2026-12-01 — M07 localhost persistence prototype validated

**Status: Local prototype validation passed; coordinated release gate remains open.** The M07 scope was aligned across the three implementation roadmaps with the work actually built: a loopback-only character-persistence prototype. Name-based character entry is a development selector, not account authentication or proof of character ownership. Account credentials, roles, public authentication, non-loopback deployment and production retry/idempotency policy remain deferred.

| Repository | Work recorded | Evidence and limits |
|---|---|---|
| `exilia-protocol` | Added protocol 1.4 character-session messages `SelectCharacter` and `CharacterSessionReady`, the fixed-size UUID/ticket codec, malformed-input validation and alpha.6 package metadata. | `bash scripts/verify-package.sh` passed on the local `0.1.0-alpha.6` candidate. It verified package consumption, valid/malformed character-session fixtures, ticket size, UUID network byte order and frame bounds. No immutable alpha.6 tag has been published or confirmed. |
| `exilia-server` | Added loopback character entry, stable character identity, PostgreSQL persistence, one-time hashed tickets, single-session reservation, asynchronous checkpoints and disconnect save/release. Added bounded validation/API errors and operational logging that omits request and ticket values. | `dotnet test Exilia.Server.slnx --configuration Release --no-restore -m:1` passed **51/51**. The suite includes expired/replayed ticket and duplicate live-session reservation cases. The separate server Release build completed with 0 warnings and 0 errors. The suite verifies the reservation rule; no second Unity client or forced-kick behavior is claimed. |
| `exilia-client` | Added the local character-entry panel, transient ticket handoff, safe API/session failure messages, bounded diagnostic logs and the `WorldNetworkClient` runtime name. | Unity `6000.3.29f1` Test Runner EditMode passed **23/23** after the trace-reference sanitizer fix. Owner-run Play Mode verified create/resume, movement and saved-location relog, API connection refusal, database outage messaging and recovery. The client still uses a local sibling-package reference pending the immutable tag. |

**Persistence and failure evidence:** Against the disposable `exilia_m07` database, the owner verified invalid-name HTTP 400, character creation, authoritative movement checkpoints, disconnect/relog, `pg_dump`/`pg_restore` into `exilia_m07_restore`, and re-entry at the restored position. During the isolated database outage, PostgreSQL returned SQLSTATE `55000`; WorldServer logged TraceId `0HNQFTVV21COG:00000001` and Unity displayed the same reference with the bounded HTTP 500 `character_entry_unavailable` message. After connections were restored, character entry returned HTTP 200 and WorldServer activated the existing character at saved revision 41. The restored-database Unity position (`X/Z` approximately `-6.13/-6.67`) matched the database record.

The implementation was subsequently squash-merged through PR #7 in each of `exilia-protocol`, `exilia-server`, and `exilia-client`; the current `main` histories contain those PR commits. The local protocol repository has tag `v0.1.0-alpha.6`. The client manifest still points to the sibling package path, so same-tag consumer validation remains open. The local validation does not establish public authentication or authorize non-loopback deployment.

#### 2026-12-01 — Roslyn startup configuration in progress

**Status: In progress; implementation has not been built or tested.** The server is being given a typed `config.csx` startup contract so an operator can change local server and PostgreSQL settings, stop the process, and restart without rebuilding server code. This is server configuration work and has not been assigned a milestone. It does not add gameplay scripting, runtime hot reload, quests, NPC behavior, or persistent key/value features.

| Repository | Work recorded | Evidence and limits |
|---|---|---|
| `exilia-server` | Added the pinned `Microsoft.CodeAnalysis.CSharp.Scripting` dependency, a typed `ServerRuntimeConfiguration` contract, startup script loader, PostgreSQL field-based connection setup, an ignored local `config.csx`, and a shareable `config.csx.example`. Existing environment and command-line settings remain higher-precedence overrides. Documentation now describes setup, precedence, full-trust script behavior and secret-safe startup diagnostics. | Work is on the local `feature/roslyn-server-configuration` branch and remains uncommitted. The local config copy has placeholder database values and an empty password that must be supplied by the owner. No build, restore, tests or runtime startup was run; Roslyn/.NET 10 compatibility and the config load path remain unverified. |
| `exilia-protocol` | No changes. | No protocol contract or package change. |
| `exilia-client` | No changes. | No Unity change or client validation. |

`config.csx` is executable trusted C# with the server process's operating-system permissions; it is not a sandbox. Configuration is read once at startup, so edits require a server restart. The current work must not be reported as a completed or verified feature until restore/build and focused config loading/error-path validation pass.

#### 2026-12-02 — World-content architecture documented

**Status: Architecture baseline and implementation plan documented; no Exilia exporter, `.world` reader, streamed map presentation, or production terrain solver is implemented.** The Master’s Handbook and the client, server, and protocol repositories now describe a shared world-content direction.

The server owns the complete authoritative world layout in versioned region files and loads only the active working set into memory. The client does not bundle the full static placement layout; it receives bounded nearby terrain and authorized object-presentation data from the server, while reusable visual assets remain separate. Unity Terrain is the initial authoring source, Gaia may be added as an optional editor tool, and a new Editor-only exporter will generate server `.world` region files and release metadata. Server movement must resolve against that server-owned terrain and collision data; local Unity physics remains prediction only.

The current M03 server already integrates sequenced movement intent, but static collision remains a hard-coded graybox prototype and does not read authored world content. Export, loading, world-content delivery, terrain/surface queries, and map collision integration are future implementation work. The construction checklist starts with one small Unity region and requires safe failure behavior, server-side blocker validation, bounded region streaming, and repeatable performance measurements. No feature pass, protocol change, or production anti-cheat guarantee is claimed.

**Documentation review follow-up:** The world-content documents across `exilia-documentation`, `exilia-client`, `exilia-server`, `exilia-protocol`, and this progress-records repository were checked for cross-repository consistency and references to other games. No other-game references were found in the reviewed world-content documents; Gaia appears only as an optional authoring tool. The review distinguishes server gameplay definitions from public client presentation keys, clarifies that integrity digests are not release authentication, ties region delivery to an authorized session, adds bounded movement-input validation requirements, and limits acceptance claims to explicitly supported test geometry. The canonical roadmap now places the unnumbered world-foundation track before M08; M08's combat outline remains provisional pending decisions on combat mode, action timing, latency fairness, and PvP. These are documentation changes only; no world implementation or tests were run.

#### 2026-12-03 — World-authoring prototype scoped

**Status: Planning; no world-authoring scene or exporter has been implemented.** The owner approved a small first world-content prototype and selected Unity Terrain with Inspector-based authoring. The first pass will use a separate test scene and a minimal set of terrain and static geometry. A complete item catalog and custom Object Editor are not prerequisites. Server export, `.world` loading, authoritative terrain queries, and world streaming remain future work.

#### 2026-12-03 — Roslyn configuration verification status

The server's Roslyn startup-configuration change was subsequently squash-merged as PR #8 and is present on `main`. The owner reported a `dotnet test` attempt that failed to compile `Program.cs` with CS0161. Later `dotnet run --no-build` and HTTP smoke requests returned the expected invalid-name `400` and valid-entry `200` responses on the active listener. Because `--no-build` does not compile the current source, those requests do not establish a clean post-change build or passing test suite. Record a successful build and test run before marking Roslyn verified.

#### 2026-12-03 — World-content authoring and one-region runtime smoke

**Status: First local world-content slice passed the owner-run export and Play Mode smoke; the complete world-authority gate remains open.** The test fixture has reusable Grass/Dirt surface profiles, typed movement-property values, and a hash-addressed `.world` candidate. The server loads the configured single region and uses the authored surface multiplier for movement. This is a 64 m test fixture, not the production island scale.

| Repository | Work recorded | Evidence and limits |
|---|---|---|
| `exilia-client` | Added catalog-driven authoring assets, TerrainLayer-to-surface/presentation bindings, placement metadata, a build profile/exporter, and Play Mode diagnostics for server-selected effective speed and actual velocity. The owner brought the Grass/Dirt presentation into `ExiliaWorld` for the connected check. | The owner ran the exporter, repeated the unchanged build, and confirmed the same hash-addressed candidate was reused. An unsupported extra collider was rejected without replacing the previous candidate. The owner reports that the Play Mode speed display worked across the terrain. The existing Unity EditMode suite passed 23/23 on 2026-12-04; it has no world-content-specific tests. The exporter remains limited to one Terrain, one support height per X/Z, no holes, a small collider subset, and explicit prototype size caps. |
| `exilia-server` | Added an optional startup reader for one trusted immutable candidate, support-height/surface queries, spawn/movement support checks, and use of typed surface movement multipliers. The fixture uses Dirt `0.75`, Grass `1.0`, and base speed `4 m/s`. | The initial test run failed 16 tests because the hosted-service test helper lacked the new reader registration. After registering it with world loading disabled by default, `dotnet test Exilia.Server.slnx --configuration Release --no-restore -m:1` passed 55/55. Owner-provided logs confirm the region loaded before UDP startup and character activation on Dirt reported `3 m/s`; the owner reports the Unity diagnostic showed the speed change during Play Mode. Targeted reader parsing/source-sample tests remain open. Authored wall boxes are loaded/validated but are not used by the movement collision solver. Multi-region loading, authored blocker collision, and performance measurements remain open. |
| `exilia-protocol` | No source, wire-contract, package, opcode, fixture, or tag change. Existing local movement state already transports the server-selected speed used by client prediction and diagnostics. | No protocol build or package verification was needed for the Editor-only authoring/export flow. A protocol change is required only if a later feature sends or negotiates world-region data over the network. |
The broader world-content gate remains open: the authored wall is not used by server movement collision, no client world-region stream/renderer exists, and no large-world sizing, memory, throughput, or production performance result has been measured.

#### 2026-12-04 — Unified World Content workspace proposed

**Status: Design documented; no unified editor implemented.** After the owner verified the first Grass/Dirt export and speed display, the project recorded a proposal to reduce the current multi-Inspector workflow to one Editor-only workspace.

The proposed window centralizes world/catalog/source selection; reusable surface and object definition creation; property editing from typed catalog schemas, with defaults used when overrides are absent; TerrainLayer bindings and painting; scene object placement; source validation; and the existing deterministic exporter. It edits the same Unity assets and scenes rather than creating a parallel database. Stable gameplay IDs remain separate from public presentation keys, and names such as Dirt or Grass must not have hard-coded code paths. New gameplay meanings still require an authoritative server consumer.

The layout is specified as a dockable Unity `EditorWindow` with Unity-native tab docking and draggable, resizable panes: content/workflow list, in-context Terrain/scene viewport, selection inspector, and collapsible validation/build report. Divider sizes should persist when the workspace is reopened. Selecting a surface changes the labeled paint target without replacing the world view; object prefabs get a separate rotatable inspector preview. Typed properties are added from the catalog schema, with Boolean checkboxes and type-appropriate value fields, visible defaults/constraints, and a way to clear overrides. This is design documentation only; no unified editor UI has been implemented.

The workspace's build action produces an immutable local candidate, displays validation issues and build identity, and opens the output folder. Moving a candidate into trusted server storage remains a separate deployment action; the editor does not live-edit a running server. A custom brush is deferred while the first UI can guide the native Terrain painter. The proposal does not change the `.world` contract or require a protocol change. Future protocol work is limited to a separately reviewed network region-delivery/compatibility contract.

| Repository | Documentation change | Status |
|---|---|---|
| `exilia-client` | Recorded the proposed visual workflow, single-source-of-truth rule, editor-only boundary, staged implementation slices, and authoring/export acceptance checks. | Design only; the existing inspectors/exporter remain the current implementation. |
| `exilia-server` | Recorded the candidate-to-trusted-build boundary and the requirement that only implemented server consumers give typed properties gameplay meaning. | Runtime implementation remains server-authoritative; authored wall collision and multi-region loading remain open. |
| `exilia-protocol` | Recorded that local authoring/export does not change the wire contract; existing movement state already carries effective speed. | Documentation only; no source, schema, opcode, fixture, package, or tag change. |
| `exilia-documentation` | Updated the cross-repository architecture and build plan with the current smoke evidence and the proposed workspace design. | Maintained on `main`, as requested. |
| `exilia-progress-records` | Added the implementation evidence and this proposal to the December working log. | Working report only; no public release claim. |

This design remains separate from the open authority gate: the server has not yet integrated authored wall boxes into movement collision, streamed map presentation to clients, validated multiple regions, or measured production-scale performance.

#### 2026-12-05–08 — Worldforge implementation, Britannia terrain, and region plan

**Status: Editor/server foundation implemented on unmerged feature branches; full-world regions remain planned work.** The 4 December workspace proposal was implemented as the current Unity Worldforge authoring tool. Work also moved the imported Britannia terrain and oak content into the Exilia world workflow, extended server handling for authored world data, and expanded the region plan. No PR has been opened or merged for these feature branches as of 8 December.

| Repository | Work recorded | Evidence and limits |
|---|---|---|
| `exilia-client` | Added the unified Worldforge Editor window over the existing Exilia catalog, build profile, source scene, validators, and exporter. It provides catalog/object/surface authoring, typed property controls and defaults, placement overrides, contextual previews, object list organization/deletion, source-linked validation, candidate build reporting, and cropped-region export. Added Britannia heightmap/Terrain data, oak assets and scene placements, canopy presentation code, authored-blocker prediction, altitude telemetry, and a numeric GOD movement-speed control/display. The branch also includes a cosmetic humanoid model switch, test placements/restoration tooling, and Unity quality-settings changes. | The owner prepared a 512 m region at `(0, 0)` through Worldforge and reported a successful candidate build. The generated candidate was reported as 5,951,430 bytes with a 941-byte manifest. The earlier 23/23 Unity EditMode result is from 4 December, before this branch tip; no final-tip Unity suite result is recorded. The imported 4097 × 4097 heightmap showed spiky terrain during initial Unity inspection, so height calibration and source-to-output fidelity remain unresolved. A 513 × 513 output region is resampled from the much coarser Britannia source and does not create new source detail. |
| `exilia-server` | Added schema-2 object presentation scale while retaining schema-1 compatibility (legacy objects resolve to scale `1`); expanded property parsing; integrated immutable authored rectangular blockers into spatial collision with bounded spatial indexing; and added fallback spawn selection when a persisted location is unsupported or blocked. Added opt-in, configurable local GOD speed by absolute metres-per-second value, constrained by validated multiplier limits. | The server suite passed 55/55 on 3 December before these later changes. On 8 December, the owner ran the updated server and startup stopped because the configured build-hash directory did not contain the expected `world.manifest.json`. Treat the current end-to-end world-load path as blocked until the actual candidate location/configuration is reconciled and startup succeeds. The branch has not yet recorded a final Release test run. |
| `exilia-documentation` | Updated the implementation plan to match Worldforge, added a staged Britannia regions/persistence plan, documented seasonal vegetation rendering, and added English and Brazilian Portuguese monetization strategy files in the Masters Handbook's internal business section. The region plan keeps 512 m content regions distinct from the existing 16 m simulation/AOI cells and 2 m collision broadphase; it covers persistent mutable state, activation causes, scheduled events, bounded async loading, handoff, recovery, client presentation, and measurement gates. | This is architecture/planning documentation; it does not implement multi-region loading, persistence overlays, scheduled-event execution, or client map streaming. The region-size/resolution and memory figures are hypotheses for measurement. The internal monetization documents are not player-facing; confirm repository visibility and intended disclosure before opening a PR containing them. |
| `exilia-protocol` | No feature branch or wire-contract implementation change. | Current local Worldforge export does not require wire messages. Region streaming still needs a separate reviewed protocol decision before implementation if data is to be delivered over the network. |
| `exilia-progress-records` | Updated the December log through 8 December. | Working report only; no public game-release claim. |

**Region implementation direction:** the owner selected a Worldforge PR first, followed by a separate Regions PR based on the merged authoring/export foundation. The map must load and persist durable state independently of whether a region is currently resident: a player entering an unloaded region, an active raid, or a scheduled event may require preloading it. Dropped items and other mutable objects therefore need durable identities/state and recovery semantics; unloading a region cannot delete gameplay state. The detailed plan calls for bounded active working sets, asynchronous load/prepare work away from simulation ticks, single-writer ownership, admission only after required region readiness, explicit event-driven activation, and workload-based performance gates before expanding coverage.

**Memory-estimate clarification:** the earlier roughly 44.7 GB figure was a naive extrapolation of serialized JSON candidate size across all 7,520 possible 512 m region addresses in the Britannia bounds; it is a disk-size illustration, not RAM consumption. A separate rough estimate of about 22 GiB for decoded height/surface arrays across every address is also not a target or measured requirement. The design keeps only the active working set resident, and final budgets depend on measured encoding, density, caching, and gameplay workload. Neither estimate is a commitment to allocate that amount of memory.

**Current gate:** Worldforge can produce a local one-region candidate, but the owner-observed server startup failure means the current candidate-to-runtime integration is not yet closed. The imported terrain's vertical calibration, verified blocker behavior in Play Mode, persistent dynamic-region state, multi-region loading, client region rendering, whole-map traversal, and representative memory/CPU/network measurements remain open. The two PR stages are not evidence that the entire Britannia map is already playable or streamed.

### Next reporting boundary

Work completed after the 26 December close belongs in the January 2027 progress record.

## Source records

This log consolidates the November progress PDF cutoff and the project’s existing repository records. Use these as the evidence source when updating the December PDF:

- `exilia-progress-records/reports/2026-11-progress-records.pdf` — November report; record current through 26 November 2026.
- `exilia-protocol/docs/validation.md` and `exilia-protocol/PROJECT_STATUS.md` — wire-contract, fixtures, package and M05 closeout evidence.
- `exilia-client/docs/validation.md` and `exilia-client/PROJECT_STATUS.md` — Unity tests, Play Mode observations, camera/viewport and M05 client records.
- `exilia-server/docs/validation.md` and `exilia-server/PROJECT_STATUS.md` — server tests, AOI/recovery workloads, performance limits and M05 closeout.
- `exilia-client/docs/guides/world_content_editor.md` and `exilia-client/docs/architecture/world_export_pipeline.md` — current Worldforge workflow and exporter behavior.
- `exilia-server/docs/architecture/world_map_runtime.md` — server world-content loading and runtime boundaries.
- `exilia-documentation/masters-handbook/system-architecture/world_content_build_plan.md` and `britannia_regions_implementation_plan.md` — world-content implementation gates and staged region plan.
- `exilia-documentation/masters-handbook/system-architecture/seasonal_vegetation_rendering.md` — planned seasonal vegetation presentation.
