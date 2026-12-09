# Bed posture, curved routes, driver retirement, and lunar scope

Design pass for the sync/presentation seam fixes that follow the Tier 1 `sleep-bed`, `late-join-bed`, `fridge-snack`, and `three-park-meet` findings. It is written before the code it covers, per the sync-patch freeze: every change goes through an engine seam or one single choke point, adds no tunable and no corrective layer, and retires superseded heuristic layers.

Evidence level: the root causes were established from Tier 1 run artifacts and the decompiled managed source. The fixes are unit- and source-contract tested. Live Tier 1 acceptance results on the test rig are reported separately and are not claimed here.

## Seams used

| Seam | What the change records or replays there |
|---|---|
| `ISacsProxy` (`SacsRecorder`, `DriverIntroduction`) | Late-join driver snapshots collapse plain state calls across both the recorded head and tail to one steady-state enter per `(driver, actor)`; first live state calls bind exact server pre-clip position and facing unconditionally on unslotted copies; unowned drivers retire on same-machine supersession, bound prop destruction, or managed idle-queue transitions. |
| `ISimulator` (`SimulatorRecorder`) | Destroying a non-Sim object on the server notifies `SacsRecorder` to retire unowned drivers whose bound actor was that object. |
| `RouteCtor` (`FootRouteGeometry`, `Walks`) | Foot routes sample curved geometry adaptively so tight kitchen and room turns export valid waypoints instead of falling back to truncated segment endpoints; walk root-motion suppression windows close deterministically before released interaction clips replay, and not-laid walk windows play out to completion without premature clip release. |
| One choke point (`MethodSwap` on `LunarCycleManager.IsZombifiable`) | Full-moon lunar zombification respects all claimed multiplayer households (`IsScopeHousehold`) rather than only `Household.ActiveHousehold`, without requiring a gameplay fork. |

## 1. Late-join steady-state driver collapse (`ISacsProxy`)

Observed (`late-join-bed`, `late-join-seated`): on a late join, `BoundaryState` delivers `0|Ob|SetTransform:m` (the Sim's post-entry seated or mattress pose) before `SacsRecorder.SnapshotDriver`. Because `DriverIntroduction.Snapshot` emitted `driver.Head` verbatim and collapsed only `driver.Tail`, a short posture driver whose ~10–15 calls all fit in `Head` replayed its entry root motion (`Enter_BedRelax_Route0 -> Relax` or chair entry) a second time from the already-entered pose, shifting the copy ~1.0–1.2 m out of the bed or seat.

Design:

- `DriverIntroduction.Snapshot` collapses every plain (non-bridged) state call across `driver.Head`, `gapStates`, and `driver.Tail` to a single steady-state `E|` (`AsEnter`) for the last plain state of each `(driver, actor)`, preserving `A`, `seedSlot`, `adoptParams`, `S`, `P`, `gapSettings`, and bridged `R` calls in causal order.
- The hardcoded `"sit_template"` special case in `ServerHostMain.ShouldEnterSeatedJoinStateForLine` is removed because `DriverIntroduction.Snapshot` already emits the steady-state `E|` generically for every posture machine.

## 2. Unslotted posture enter/exit and root-motion window ownership (`ISacsProxy`, `RouteCtor`)

Observed (`sleep-bed`): when a Sim walked up to a bed and entered `BedSleep` (an unslotted root-motion posture), three interactions caused the copy to miss the bed by ~1.5 m and trigger `mirror posture snap`:

1. `OpenWindow` turned locomotion root motion off (`PresentationApi.RootMotion(id, true)`), but neither `Walks.ReleaseRouteHold`, `RunClientRoutes` `finally`, nor `NoteClipEntry` closed the window before held interaction clips replayed — suppressing the bed entry clip's root motion.
2. `NoteClipEntry` rejected server-bound `ClipEntryPose` when the copy exceeded a 0.5 m approach radius or while `sim.IsRouting` was still clearing, skipping both the exact pre-clip pose and `PresentationModules.ClipEntry`.
3. `Walks.StepPendingFacings` was neither cleared on clip entry nor gated on recent posture/animation stream activity, so multi-tick `facing settle` could turn the copy away from the bed immediately after the entry clip started.

Design:

- `Walks.ReleaseRouteHold` closes any open `TrackWindow` synchronously (`CloseWindow(id, entry, "route-release")`), and `RunClientRoutes` `finally` closes any open window when releasing, ensuring native root-motion suppression is cleared before held SACS clips execute.
- `NoteClipEntry` applies the server's recorded `ClipEntryPose` (`position` and unit horizontal `forward`) unconditionally on unslotted copies (retiring `ClipEntryPose.WithinApproach` / `MaxApproachMetres`), and clears any pending multi-tick facing turn on clip entry.
- `Walks.StepPendingFacings` yields and drops its pending turn whenever `ServerSimRecentlyPostured(id)` or `WalkTrack.RecordYieldsToClip(...)` holds.
- With exact pre-clip pose and unblocked clip root motion at the seams, the `mirror.posture-snap` tunable and `mirror posture snap` teleport block are retired.

## 3. Adaptive curved foot-route geometry and not-laid walk windows (`RouteCtor`)

Observed (`fridge-snack`): curved kitchen walks failed `FootRouteGeometry.Sample` with `"short geometry"` because a fixed 2 m sampling stride cut chords across turns until total chord length dropped below 95% of path length, falling back to truncated segment endpoints 2.5 m off-goal. On the client, when a foot route failed to lay, `OpenWindow` refused to open `TrackWindow` if optional native `RootMotion(id, true)` returned non-zero for a non-routing copy, `ApplyRouteEnd` released held clips before the `TrackWindow` finished draining buffered `Rm` points, and `TrackStep` closed the not-laid window mid-walk on non-moving overlay clips.

Design:

- `FootRouteGeometry.Sample` chooses an adaptive step size (targeting <= 0.5 m spacing while capping total samples at `MaxPoints = 64`) and always appends the exact endpoint at `length`, keeping curved path chords accurate within the 95% invariant without increasing wire limits.
- When `!entry.Running`, `OpenWindow` opens `entry.TrackWindow = true` even if optional native `RootMotion(id, true)` reports no active route (a non-routing copy has no locomotion root motion to suppress).
- `ApplyRouteEnd` waits until `!entry.Running && !entry.TrackWindow` before calling `ReleaseRouteHold`, so buffered `Rm` playout completes before post-walk interaction clips release.
- `TrackStep` does not close a not-laid `TrackWindow` via `WindowYieldsToClip` while unconsumed `Rm` walk points remain in the buffer.

## 4. Deterministic unowned driver retirement (`ISacsProxy`, `ISimulator`)

Observed (`fridge-snack`, multi-scenario `rig` runs): some gameplay scripts leave unowned `StateMachineClient` drivers undisposed (`Dispose()` only runs from the finalizer), causing stale prop actors (such as cutting boards) to remain active in late-join snapshots. On Linux/Wine environments where the optional native liveness probe reports version 0, `DriverLiveness.Finished` never received `noPending = 1`.

Design:

- **Same-machine supersession (`SacsRecorder.SetActor`):** when a Sim is bound to a newly acquired driver for machine `M`, any older unowned (`!owned && !ownedLayer`) driver of the same machine `M` on that Sim actor is marked exited and emitted as `Xe`.
- **Prop destruction (`SimulatorRecorder.DestroyObject` -> `SacsRecorder.OnObjectDestroyed`):** when the server destroys a non-Sim object that is bound as an actor on an unowned driver, that driver is retired with `Xe`.
- **Managed idle fallback (`SacsRecorder.RecordEvent` + `DriverFinished`):** `Driver` tracks `BecameIdle` from managed `EventQueue` idle transitions (`leaderType == 11u`, cleared on state entry or pending event `subType == 3u`); when the native liveness probe is unavailable (`NativeVersion < 16`) and `queueValid && driver.BecameIdle`, `DriverFinished` supplies `noPending = 1` to `DriverLiveness.Finished`.

## 5. Multiplayer lunar zombification scope (`MethodSwap`)

Observed (`three-park-meet`): on a Full Moon, `LunarCycleManager.TriggerLunarEvents` checks `sim.Household != Household.ActiveHousehold && IsZombifiable(sim)`, which zombifies claimed non-active player Sims and sets `ShowSocialsOnSim = false`, blocking social interactions.

Design:

- Install a startup `MethodSwap` on `LunarCycleManager.IsZombifiable(SimDescription)` (active in both forked and un-forked server builds, zero tunables). If `simdesc != null && simdesc.Household != null && ServerHostMain.IsScopeHousehold(simdesc.Household)`, return `false`; otherwise delegate to the original stub.

## Checks

- Unit and source-contract tests in `DedicatedServer.Tests` covering `DriverIntroduction` head+tail collapse, `FootRouteGeometry` curved path sampling, `ClipEntryPose` unconditional entry, `Walks` window lifecycle, `SacsRecorder`/`SimulatorRecorder` driver retirement, and `MethodSwap` lunar household scope.
- `python scripts/boundary_check.py`: zero new tunables, zero new patch-named methods, zero new gameplay-name literals, budget shrinks as `mirror.posture-snap` is retired.
- Live: Tier 1 `sleep-bed`, `late-join-bed`, `fridge-snack`, and `three-park-meet` on the test rig.

Related: [walking and stairs: the route end, prop visibility, and pre-clip pose](walking-and-stairs-route-end.md), [vehicle ride single-boundary lifecycle](vehicle-ride-single-boundary.md), [late-join posture and vehicle authority](late-join-posture-and-vehicle-authority.md).
