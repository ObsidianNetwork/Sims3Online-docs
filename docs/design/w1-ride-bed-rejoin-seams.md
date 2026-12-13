# Ride Playout, Locomotion Sampling, and Rejoin Seam Polish

This note records the boundary-level design for closing the residual motion discontinuities observed across vehicle travel, multi-leg walks, posture entry during server pauses, and warm-rejoin animation snapshots. Every change targets an existing SimIFace boundary (`ISlots`, `IObjects`, `IWorld`, `RouteCtor`, `ISacsProxy`) or the bridge transport layer, adds zero new tunables, and removes obsolete vehicle-record parsing.

## Boundaries

| Boundary | Components | Invariant Restored |
|---|---|---|
| Transport | `AuthoritativeSession`, `PresentationStream`, `ServerHostMain` | Polling `dump` uses bulk host-slot paging (`page:<chars>`) and non-blocking fresh-target gathers so busy multi-actor streams never starve live delivery. |
| `ISlots` | `VehicleReplayOccupancy`, `MirrorCoordinator`, `LineDelayQueue`, `PresentationStream`, `VehicleTravel` | Moving carrier pose preservation across all backlog coalescers is driven directly by `ISlots` attach/detach (`T`/`Tx`/`B`/`U`) and object destroy (`Od`) records; obsolete `Vh`/`Vs`/`Ve` branches are deleted. |
| `IObjects` | `LineClock`, `PlayoutClock`, `TransformPlayout`, `LineDelay` | Stamped server poses preserve exact inter-sample spacing via monotonic offset rebasing (no wall-clock clobbering), share a unified `128`-pose playout queue without snap-on-backlog jumps, and enter `TransformPlayout` cleanly after `O` announcements. |
| `RouteCtor` | `Walks` | Each recorded leg end (`Re`) captures the server path count in wire order before subsequent leg starts overwrite it; collapsed single-path door routes apply incoming walk-style updates to the active leg; arrived walks close `TrackWindow` cleanly. |
| `IWorld` | `RouteMotionRecorder`, `ServerHostMain` | Server-side 30 Hz `RouteMotionRecorder.Sample()` runs on a dedicated simulator update task whenever the presentation ring is enabled, independent of push vs. polling `dump` transport. |
| `ISacsProxy` + `IObjects` | `Walks`, `CopyReconcile`, `ServerHostMain`, `SacsPumpTrack`, `DriverIntroduction` | Route-held clip lines wait for stepped arrival turns (`sPendingFacingTurns`, ticked at 30 Hz); `SettleMirror` and `CopyReconcile` pause when simulator ticks stop, respect active non-idle SACS drivers, and guard `Facing` with `OnObject`; borrowed-driver seq-0 `E` entries skip redundant `EnterState` calls; snapshots prune superseded/dead bridged `R` calls. |

## Part 1: Vehicle Travel and Multi-Leg Walk Continuity

### 1.1 Transport: Bulk `dump` Paging and Non-Blocking Fresh-Target Gathers

When the server presentation pump runs in polling `dump` mode, two bottlenecks previously amplified busy multi-actor traffic into multi-second stream silences:

1. `SACS_RECORDER dump` was capped at `1500` chars (`1300` with trace metadata) per bridge round trip, even though `snapshot-driver`, `snapshot-drivers`, and `watch-dump` already transfer up to `BulkReplyMaxChars` (`200000` chars) over a 512 KB host bulk slot via `TrySendBulkReply`.
2. When roadside actors entered sight radius while a Sim travelled across lots, `AuthoritativeSession.PublishPresentationAsync` awaited `StartFreshTargetGatherAsync` inline on the presentation pump loop when `_serverPushOn` was false, stalling live `dump` pages behind `snapshot` and `BoundaryState` round trips.

Fix:

- Support an optional trailing `page:<chars>` argument on `SACS_RECORDER dump`, parsed identically to `snapshot-driver`. When a host bulk slot is available and `pageChars` exceeds the small inline budget, `ServerHostMain` reads up to `Math.Min(pageChars, BulkReplyMaxChars)` chars from `SacsRecorder.RingSince` and sends the reply via `TrySendBulkReply`, falling back cleanly to the small inline budget (`1300`/`1500`) if bulk publication fails.
- `AuthoritativeSession` appends `page:<PresentationStream.DumpBulkChars>` (`100000` chars) on live `dump` calls (after any `posture-entry=...` marker so marker positions stay unchanged) and launches fresh-target history gathers asynchronously on a background task whenever an established audience already exists, holding only the fresh targets' live lines until their gather completes.

### 1.2 `ISlots`: Slot-Driven Carrier Occupancy and Obsolete Record Removal

After moving vehicle pose streaming onto `IObjects` (`Ob|SetTransform:m`) and `ISlots` (`T`/`U`), `VehicleReplayOccupancy` still only activated on legacy `Vh` records. Consequently, `HasRiders` stayed `false` and all three backlog coalescers (`MirrorCoordinator`, `Program`, and `LineDelayQueue`) folded intermediate moving-carrier `Ob|SetTransform:m` poses during bursts.

Fix:

- Drive `VehicleReplayOccupancy` directly from `ISlots` (`T`, `Tx`, `B` with full wire field counts to add/transfer `child -> parent`; `U` to release `child`; `Od` to clear a destroyed carrier and its riders).
- Remove dead `Vh`/`Vs`/`Ve` branches from `VehicleReplayOccupancy`, `PresentationStream`, `LineDelayQueue`, and `VehicleTravel`.

### 1.3 `IObjects`: Monotonic Clock Rebasing, Unified Queue Depth, and Post-`O` Playout

Three `IObjects` playout defects turned bursty delivery into teleports:

1. `LineClock.Effective` fell back to wall-clock `nowMs` whenever `nowMs - (stamp + offset) > 2000 ms`, collapsing dozens of distinct 33 ms server `Ck` timestamps onto one millisecond so `TransformPlayout` overwrote them into a single queue entry.
2. `PlayoutClock.MaxQueue` remained `48` while `TransformPlayout.MaxQueue` was `128`, triggering `RestartBacklog -> Finish(track)` teleports after 1.6 s of buffered poses; `CatchUpMostMs` similarly triggered `LimitJump` teleports.
3. `LineDelay.Arrive` skipped `TransformPlayout.TakeOnArrival` for `Ob|SetTransform:m` poses arriving in the same batch as `O|<obj>`, then `LineDelay.ApplyDue` set `sDelayed = true`, causing `TransformPlayout.Take` to reject those poses permanently.

Fix:

- Replace the `StaleMs` wall-clock overwrite in `LineClock.Effective` with a monotonic offset rebase when a stamped burst arrives stale, preserving exact relative `serverMs` spacing between poses so `TransformPlayout` never clobbers distinct server timestamps.
- Reference one unified `PlayoutClock.MaxQueue = 128` across `PlayoutClock` and `TransformPlayout`. Keep active moving tracks advancing smoothly along their queued trajectory without `Finish` or `LimitJump` teleports, trimming only oldest expired entries if a queue exceeds `MaxQueue`.
- Remove the blanket `sDelayed` gate in `TransformPlayout.Take`: `LineDelay.Arrive` drops a line from the delay queue only when `TransformPlayout.TakeOnArrival` returns `true`, so poses queued behind `O|<obj>` enter `TransformPlayout` once `ApplyDue` creates the object.

### 1.4 `RouteCtor`: Per-Leg `PathsLeft` Snapshot on `Re` and Clean Window Close

On multi-leg routes that combine indoor walking, a door portal, and an outdoor walk (`CopyRoutePath.DoorsAsWalks` merges them into one client `SimPath`), the next leg's `Rs` arrives live and overwrites scalar `entry.ServerPathsLeft` to `1` before the prior leg's delayed `Re` reaches `TrackRecordedEnd`. `TrackRecordedEnd` then misclassifies the intermediate door-exit `Re` as the final leg end and calls `kStop_Hard` metres short of the destination.

Fix:

- Capture `entry.TrackEndPathsLeft = entry.ServerPathsLeft` when `Re` arrives in `RouteMotionEnd`, and when a subsequent `NextLeg` `Rs` arrives while an earlier `TrackEnd` is still pending, ensure that pending `TrackEnd` cannot terminate the walk (`TrackEndPathsLeft >= 2`).
- When `RunClientRoutes` returns `done == true` (the copy's route arrived at its destination), close `TrackWindow` so `WindowStep` cannot pull an arrived copy backward to an older buffer sample before a posture clip starts.

## Part 2: Locomotion Sampling, Arrival Alignment, Pause Safety, and Warm Rejoin

### 2.1 `IWorld`: Transport-Independent 30 Hz `RouteMotionRecorder.Sample()`

`RouteMotionRecorder.OnRoutingEvent` delegates mid-walk `Rm` sampling to `RouteMotionRecorder.Sample()`, which was only invoked from `ServerPushUpdate()` (gated on `sPushEnabled`). Polling `dump` sessions therefore emitted zero mid-walk `Rm` samples between `Rs` and `Re`, causing `walk track gave up` on long walks and catch-up overshoot bursts on short walks.

Fix:

- Run `RouteMotionRecorder.Sample()` from a lightweight simulator `EveryUpdateTask` whenever `sCurrentRole == "server" && SacsRecorder.RingEnabled` (independent of `sPushEnabled`), while avoiding duplicate sampling on updates where `ServerPushUpdate` already runs.

### 2.2 `RouteCtor` + `ISacsProxy`: Collapsed-Leg Walk Style and Smooth Arrival Turn Handoff

1. When `CopyRoutePath.DoorsAsWalks` merges multiple server paths into a single client `SimPath`, `entry.CopyLeg` stays `0` while `entry.LegStyles` grows past index `0`. Checking `entry.CopyLeg >= entry.LegStyles.Count - 1` left leg `0` stuck in the opening leg's style (e.g., `FastWalk` after switching to `Walk`).
2. When a walk ends off the destination heading, `ReleaseRouteHold` queues a multi-tick turn in `sPendingFacingTurns`, but `ReleaseHeldLines` released the held posture clip lines immediately, letting `BindPreClipFacing` cancel `sPendingFacingTurns` and snap the remaining angle in one tick; `StepPendingFacings` also only ran on replay batch ticks instead of the 30 Hz simulator update task.

Fix:

- When a `NextLeg` `Rs` updates walk style and the laid client route has fewer sub-paths than `entry.LegStyles.Count`, apply the updated style directly to the active leg (`entry.SpecApplied = false`) through the existing style-change gate.
- Tick `StepPendingFacings()` inside the 30 Hz `TrackUpdate` loop (keeping `TrackTask` alive while `sPendingFacingTurns.Count > 0`) and keep route-held lines held in `Walks.State` (`WalkRunning`) until `sPendingFacingTurns` completes (bounded by `ClientRouteMaxHold`), releasing held lines on the tick the arrival turn finishes.

### 2.3 `ISacsProxy` + `IObjects`: Pause-Safe Root Ownership and `OnObject` Facing Parity

During a mid-clip server pause (e.g. a bed entry clip running before the gameplay posture switches from `StandingPosture` to `RelaxingPosture`), wall-clock `MirrorAnimHold` expired while `Simulator.TicksElapsed()` was frozen, letting `SettleMirror` and `CopyReconcile` overwrite the copy's root pose mid-clip. Separately, `CopyReconcile` guarded `ReconcileField.Position` with `copy.OnObject`, but omitted `copy.OnObject` from `ReconcileField.Facing` and `Walks.ReconcileFace`, allowing a facing-only snap while on an object.

Fix:

- Gate `SettleMirror` and `ReconcileCopies` root-pose mutations on advancing `Simulator.TicksElapsed()` so paused clients never expire wall-clock animation holds.
- Report active non-idle replayed SACS drivers on a copy as owning root motion (`postureClip = true`) even before `Po` flips.
- Add `copy.OnObject` to `CopyReconcile`'s `ReconcileField.Facing` check, add `ServerSimOnObject` / posture-clip guards to `Walks.ReconcileFace`, and route `ReconcileFace` through stepped `ApplyFacing`.

### 2.4 `ISacsProxy`: Borrowed-Driver Seq-0 `E` Idempotency and Dead Bridged `R` Pruning

When join history splits `0|Z|` (triggering `RepairStandingIdle`, which enters the steady idle state and records it in `sReplayPump`) from a later batch's `0|A|` (borrowing that driver) and collapsed `0|E|`, `case 'E':` called `proxy.EnterState` unconditionally without consulting `sReplayPump`, restarting the idle animation. In addition, historical bridged `0|R|` calls superseded by a later plain state on the same `(driver, actor)` lingered in snapshots and parked indefinitely in `sBridgeParked`.

Fix:

- Add `SacsPumpTrack.IsInState(uint clientDriver, uint actorHash, uint stateHash, long ticks)` and skip redundant `proxy.EnterState` calls in `case 'E':` when `f[0] == "0"`, the driver is borrowed (`sReplayBorrowed`), `f` carries no overriding `ClipEntryPose`, and `sReplayPump.IsInState(...)` is already true.
- In `DriverIntroduction.Snapshot`, prune bridged `R` calls that are superseded by a later plain state call on the same `(driver, actor)` (or whose bridge target handle is absent from the snapshot set when known).
