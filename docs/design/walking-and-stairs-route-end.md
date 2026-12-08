# Walking and stairs: the route end, prop visibility, and pre-clip pose

Design pass for the sync/presentation seam fixes that follow the 2026-12-06 Tier 1 `stairs-sit` run and the idle re-entry findings in `conv-save-stale` and `two-lots-late-join`. It is written before the code it covers, per the sync-patch freeze: each change below goes through an engine seam or the one fork choke point, adds no tunable and no corrective layer.

Evidence level: the root causes were established from run artifacts and the decompiled managed source. The fixes are unit- and source-contract tested. A live Tier 1 result on the test rig is reported separately and is not claimed here.

## Seams used

| Seam | What the change records or replays there |
|---|---|
| `ISacsProxy` (`SacsRecorder`) | A late joiner's driver history is the state each actor is in, not every request that led to it; client replay tracks the native per-tick pump boundary (`SacsPumpTrack`) to normalize redundant `0x100\|0x80` flags and coalesce same-tick `A -> B -> A` bridge pairs; an unslotted clip driver's first live state call carries the server's pre-clip `IObjects` position and facing (`ClipEntryPose`). |
| `IWorld` (`WorldRecorder`) | A prop's hidden flags are recorded where the hidden-flag and scene-add calls happen, server-only while the ring is enabled. |
| `RouteCtor` (route recorder and the copy's walk) | A copy's walking leg ends where the stream's route ends. |

## 1. Idle machine re-entry (`ISacsProxy`)

Observed: after a presentation reset, a puppet's standing idle machine was re-created by the repair with the engine's creation state (`standing`) while the stream's own idle later arrived at `standing_idle`; a late join replayed a driver's whole recorded tail, so consecutive requests for one state, carrying both "allow duplicate request" (`0x80`) and "allow request for current state" (`0x100`), each restarted the clip when they landed in different SACS pumps; and under client backlog a single pre-pump frame drained both `standing_idle` and a bridged `kClearQueue \| kInterrupt` return to `standing`, cancelling the un-pumped intermediate state in native SACS while synchronously bumping the recorder's actor sequence.

Design:

- The stream owns a Sim's standing idle (`PresenterHook.StreamOwnsIdle`): the repair never enters the creation state. It enters the state the stream last gave the borrowed server idle driver, or `standing_idle` when none was given or none is borrowed yet (a reset can deliver the Sim's stop line before its driver). `IdleRepairPlan.Decide` carries this for every caller; the earlier special case for one repair label is removed.
- `DriverIntroduction.Snapshot` keeps, per actor, the last plain state call of a driver's tail as an enter (`E`), the reduction the middle-of-history gap already used. A request that hands the Sim to another machine (a bridged request) stays a request, because the next machine waits on it. A gap entry that a later tail entry supersedes is dropped.
- `SacsPumpTrack` tracks each client replay `(driver, actor)` across `Simulator.TicksElapsed()` (the native SACS pump boundary, with zero wall-clock timers):
  - Same-tick `A -> B -> A` preempt/bridge pairs (`kClearQueue \| kInterrupt` targeting the already-pumped state `A` while `B` is still un-pumped on the current tick): strip `0x100 \| 0x80` and preserve `A`'s actor sequence in `SacsRecorder` (without overwriting another active machine) while still invoking `ISacsProxy.RequestState` so native SACS cancels `B` and wakes the bridged machine.
  - Same-tick duplicate requests for the state already pending in this pump: strip `0x100 \| 0x80`, skip the proxy call when unbridged, or preserve sequence while waking the bridge when bridged.
  - Unbridged history `0|R|` targeting the driver's already-pumped state across split batches: strip `0x100 \| 0x80` and skip on any machine.
  - Bridged requests targeting an already-pumped state with `0x100` clear: strip `0x80` and preserve sequence while still waking the bridge.
  - Later-tick live unbridged requests pass through unchanged so genuine server idle loops continue to play.

## 2. The route end (`RouteCtor`)

Observed (stairs-sit): the copy's walking leg was ended with a route kill (`KillRoute(true)`) when the follower's remaining path was shorter than the record's, on what the copy counted as the server's last leg. The count stops at a vehicle marker, so the leg before a car pickup looked like the route's last, the follower was killed metres early, and the walk window then slid the Sim along the record with no route running (`walking=0`, 0.8–1.1 m slides). A later distance limit narrowed the case but kept a heuristic.

Design:

- The copy's route is not killed ahead of the stream's route end. A walk ends through the recorded end and the drain that already follow the server's end line. The cost is the case the kill was added for: a follower that arrives up to a fraction of a metre ahead of the record on a very short last leg. That case is an arrival at the same place the server's route ends, early, and it is what the live run must confirm.
- `RouteMotionRecorder` forwards the native `EventAtDestination` routing callback to `RouteRecorder.NoteArrived` on the route's final foot leg so `RouteRecorder.PublishEnds` and `RouteRecorder.Dispose` emit `Rx` with `by=arrived` rather than `by=inactive` when the native route goes inactive or disposes before the next publish tick. That keeps `WalkTrack.ServerCutEndsCopyWalk` restricted to genuinely cut routes instead of hard-killing normal walks mid-stride on clients.

## 3. Prop visibility (`IWorld`)

Observed: every few ticks the server read back the hidden flags of every tracked prop and wrote an `H` line on a difference, while the same change had already been recorded as a world call at the seam. Two paths described one fact.

Design: `WorldRecorder` notes the flags the engine holds after each hidden-flag and scene-add call (`ObjectSetHiddenFlags`, `ObjectSetHiddenFlagsWithWorldFootprint`, `ObjectResetParentVisibilityFlags`, `AddObjectToScene`) through `SacsRecorder.NotePropHidden`, gated on `RingEnabled` so clients never write to `BoundaryState` or `PropHidden` and replayed lines never re-record visibility. Dead props are pruned from `PropHidden` alongside `Props`. The poll introduces a prop it has not seen yet and no longer compares every prop on each pass.

## 4. Pre-clip pose and facing (`ISacsProxy`)

Observed: a posture or interaction driver with no `ISlots` parent plays a root-motion enter clip that steps and turns the Sim from the position and heading it starts with. One client received the clip's lines held behind a route that a late end line had stopped hard, so the clip began before the copy had taken the walk end's pose and facing, finishing 0.6 m and about 180 degrees off the server's Sim. The other client got the facing first, by timing.

Design: on the server, `SacsRecorder.RecordState` captures the Sim's exact `IObjects` position and forward vector (`ClipEntryPose`) for the first live state call of each stationary (`!sim.IsRouting`), unslotted Sim actor on a multi-actor non-idle driver (`driver.Actors.Count >= 2`, excluding single-actor walking overlays) and appends it only to the live `Ring` `E` (field 7) or `R` (field 11) line — never to `Remember` late-join snapshots (`seq 0`), so late-join `0|Ob|SetTransform:m` placements are never overwritten. On client replay, `NoteClipEntry` gates on the driver's first live state and verifies the unslotted, non-routing puppet Sim is within the approach radius (`ClipEntryPose.WithinApproach`) before applying that exact position (when delta exceeds 5 mm) and unit horizontal forward vector (when heading differs) right before `ISacsProxy.EnterState`/`RequestState` runs. When a live line carries no pose field (older stream), `NoteClipEntry` falls back to `PresentationModules.ClipEntry` (`Walks.BindPreClipFacing`), which takes the presentation track's recorded heading only.

## Checks

- Unit and source-contract tests in `DedicatedServer.Tests` for each change above (`SeamReq0001Tests`, `SeamReq0002Tests`, `IdleRepairPlanTests`, `WalkLastLegHandOffTests`, `StateResendJoinOnlyTests`, `WaveW1LateJoinVehicleTests`).
- `python scripts/boundary_check.py`: zero new tunables, zero new patch-named methods, zero new gameplay-name literals, zero ledger entries.
- Live: Tier 1 `stairs-sit`, `conv-save-stale` and `two-lots-late-join` on the test rig.

Related: [WalkTrack own-pace and replay cost](walktrack-own-pace-and-replay-cost.md), [copy walk door hand-off](copy-walk-door-handoff.md), [state resend is join-only](state-resend-join-only.md), [late-join posture and vehicle authority](late-join-posture-and-vehicle-authority.md).
