# Vehicle ride single-boundary lifecycle

Design pass for retiring the dual vehicle-sync layer and recording/replaying every vehicle ride strictly through SimIFace seams (`ISimulator`, `IWorld`, `ISlots`, `RouteCtor`, `IObjects`, `ISacsProxy`). Written before code changes per the sync-patch freeze: zero new tunables, zero corrective layers, and net reduction of boundary budget symbols.

Evidence level: root causes were established from Tier 1 `two-lots-late-join`, `two-lots-travel-stability`, and `two-lots-park-meet` run artifacts and decompiled managed sources. The changes are unit- and source-contract tested. Live Tier 1 acceptance results on the test rig are reported separately and are not claimed here.

## Seams used

| Seam | What the change records or replays there |
|---|---|
| `ISimulator` (`SimulatorRecorder`) | Vehicle creation (`O`) and destruction (`Od`) are ordered causally ahead of transforms and slot attachments; destroying a streamed copy releases/unbinds all replay SACS drivers referencing it before `Destroy()`. |
| `IWorld` (`WorldRecorder`) | Records `AddObjectToScene` for Sims (fired inside `GameObject.UnParent`) and `ObjectSetHiddenFlags` for vehicles directly on the seam, replacing client-side unparent/scene heuristics. |
| `ISlots` (`SlotsRecorder`) | Maintains synchronous parent -> children and child -> parent tables on `AttachToSlot`/`DetachFromSlot` so `SacsRecorder.RingSince` scopes vehicle/carried-object lines via live slot ancestry rather than polling gameplay posture state. |
| `RouteCtor` + `IObjects` (`RouteRecorder`, `TransformPlayout`) | `RoutedObjectPoseCapture` (`Ob\|SetTransform:m`) is the sole vehicle motion path; final road-subpath pose flushes cleanly on `sObjectPoses.Finish`; `TransformPlayout` orthonormalizes interpolated poses via `TransformGuard`, owns an object only while its queue is active, and flushes the vehicle track causally at `U\|<sim>`. |
| `ISacsProxy` (`SacsRecorder`, `ServerHostMain`) | Detached-slot posture/vehicle drivers decouple from outer routing interactions once the actor has detached and entered its exit state; `Xe` and `Z` deterministically call `ReleaseReplayDriver` instead of hiding leaked drivers. |

## Root causes of the dual-layer failures

1. **Unordered `O` vs `Ob`/`T` and permanent `sPlayoutDriven`:** `LineDelay.Arrive` offered `Ob|SetTransform:m` to `TransformPlayout.TakeOnArrival` before a same-batch `0|O|<vehicle>` created the client alias, while `AnnounceSpread` could hold `0|O|<vehicle>` behind live lines. Separately, `VehicleRecorder.Observe` polled gameplay posture every ~250 ms, missing vehicle lines emitted during boarding before the first poll tick. On the client, `TransformPlayout.sPlayoutDriven` permanently latched a vehicle ID, fighting `Presentation/Vehicles.cs` and `BoundaryReplay` on later rides.
2. **Cross-lot frame stalls and un-orthonormalized interpolation:** `TransformPlayout.Between` linearly mixed basis axes without orthonormalizing the resulting matrix, and hitting `MaxQueue` under a cross-lot announce burst called `Finish(track)` (jumping the vehicle across the entire buffered queue at once).
3. **Client crash vectors on destroy/detach:**
   - `DropStreamObject` destroyed a streamed vehicle or prop copy (`copy.Destroy()`) while `sReplayDrivers` still held native SACS drivers referencing that `ObjectGuid` as an actor or host.
   - `PromoteSimAndLotDetail` ran synchronously inside `ApplyReplayBatchBody` / `DetachFromSlotForSim`, mutating lot/LOD state (`InternalOnSetLotCurrent`, `OnAutonomyLODChanged`) while replay was mid-detach.
   - `RouteSlotCoordinator.Replay` called sticky `mOrder.Fault(owner)` on `"first-slot-apply-failed"` when a parent alias was temporarily absent or rejected by the obsolete `CanAttachSimToParent` gate, wedging the Sim until reset.
4. **Stale vehicle state-machine drivers (`enterCar`):** `SittingInVehicle.OnExitPosture` does not dispose its `StateMachineClient`, `SacsRecorder.CheckDriverOwnership` pinned the detached driver to the outer `GoToLot` interaction, and client `Xe`/`Z` replay left replay drivers alive (masking them with `ExitedReplayCopies`).

## Design

### Server seams

- **`SlotsRecorder`:** track live `parent -> children` and `child -> parent` maps on every successful `AttachToSlot`, `AttachToBone`, and `DetachFromSlot`; expose `IsAncestorOfAny(ulong obj, Dictionary<ulong, bool> targets)` and `HasParent(ulong obj)`.
- **`SacsRecorder.RingSince`:** replace `VehicleRecorder.Concerns(obj, targets)` with `SlotsRecorder.IsAncestorOfAny(obj, targets)` plus active SACS actor membership, eliminating the 250 ms posture-polling race.
- **`SacsRecorder.CheckDriverOwnership`:** when a driver has no live slot parenting between its actors after `ISlots.DetachFromSlot` and its actor entered an exit state (e.g. `Exit`), decouple ownership from the outer interaction (`RunningInteractionOf(driver.Host)`) so the driver retires deterministically at disembark.
- **`RouteRecorder`:** remove `VehicleRecorder.Start(this)` (`ArmFollower` dead `Rm`/`Re` lines); keep `WatchRoutedObject()` (`RoutedObjectPoseCapture`) as the sole vehicle motion recorder, flushing one final `Ob|<car>|SetTransform:m` in `sObjectPoses.Finish(this)` when the road subpath finishes.
- **`WorldRecorder`:** record `AddObjectToScene` for Sims and `ObjectSetHiddenFlags` for vehicles directly on `IWorld`.

### Client seams

- **Causal `O`-before-`Ob`/`T` (`LineDelay`, `AnnounceSpread`):** `LineDelay.Arrive` never lets `TakeOnArrival` consume or drop an `Ob` ahead of an unapplied same-batch `0|O|<obj>` (leaving `Ob` behind `O` in the batch when the alias is not yet bound), and `AnnounceSpread.Take` treats any object named by a batch `Ob`/`T`/`Tx`/`B`/`U`/`A`/`As`/`Wd` line as hot so `0|O|<obj>` is never deferred behind lines that depend on it.
- **`TransformPlayout`:**
  - Remove the permanent `sPlayoutDriven` latch (`OwnsObject` / `IsPlayoutDriven` reflect only an active queued track, cleared on drain or `DropStreamObject`).
  - Pass every interpolated `SetTransform:m` through `TransformGuard` orthonormalization before `IObjects.SetTransform`.
  - Flush a vehicle's playout track causally when `U|<sim>` detaches `<sim>` from that vehicle (`BarrierForObject`), instead of snapping from a separate `Ve` handler.
  - When a track reaches `MaxQueue` during a cross-lot frame stall, advance the playout cursor smoothly rather than jumping the entire queue with `Finish(track)` (bounded by `CatchUpMostMs`).
- **Deterministic replay driver teardown and deferred lot promotion (`ServerHostMain`):**
  - On `Xe`: after any optional exit-state transition, call `ReleaseReplayDriver(proxy, serverDriver, driver)`; remove `ExitedReplayCopies`.
  - On `Z`: release non-borrowed `sReplayDrivers` hosted on `target` so persistent clients do not accumulate drivers across scenarios.
  - In `DropStreamObject`: before `copy.Destroy()`, release and unbind every `sReplayDrivers` entry referencing `copyId` (as host or bound actor) and remove any `TransformPlayout` track for `copyId`.
  - Remove the `CanAttachSimToParent` / `IsParentVehicle` rejection gate in `ReplayProp` and delete `DetachStrandedSimParent` and `replay.unparent-scene` (scene re-entry now comes directly from `IWorld.AddObjectToScene`).
  - Defer `PromoteSimAndLotDetail` out of synchronous `ApplyReplayBatchBody` / `DetachFromSlotForSim` into a post-batch tick queue.
- **`RouteSlotCoordinator`:** do not permanently `mOrder.Fault(owner)` on a transient first-slot apply refusal; retire the fence cleanly when an alias is missing or allow the slot replay to apply once the parent alias exists.

### Retired dual-layer code

- Remove `VehicleRecorder.cs` (`Vh`/`Vs`/`Ve` polling & `ArmFollower`) and its `BoundaryState` / `SacsRecorder` / `ServerHostMain` calls.
- Remove `Presentation/Vehicles.cs` (`Vh`/`Vs`/`Ve` client state machine, `EscapeStrandedForSim`, `ReleaseIfStale`, `HoldsPosition`); `Walks.cs` and `Presentation/Module.cs` inspect `Slots.GetParentId(sim).IsValid` and `TransformPlayout` tracks directly.
- Remove obsolete heuristic methods from `VehicleTravel.cs` (`CanAttachSimToParent`, `IsStrandedParent`, `ShouldReleaseStaleRide`, `ShouldSkipReattachAfterDetach`, `ShouldDeferVehicleSlotAttach`, `ShouldDetachChildSimOnParentHide`, `Apply`/`Vh`/`Vs`/`Ve` state), retaining only shared geometry/lot helpers (`IsOutOfWorldPosition`, `NormalizeHeading`, `NeedsPositionCorrection`, `NeedsFacingCorrection`, `IsRealLotId`, `ShouldPromoteLotDetail`, `ShouldReassignSimLot`).

## Checks

- Unit and source-contract tests in `DedicatedServer.Tests` for `SlotsRecorder` ancestry, `LineDelay`/`AnnounceSpread` causal `O`-before-`Ob`/`T`, `TransformPlayout` orthonormalization + `U|<sim>` barrier + no permanent `sPlayoutDriven`, `Xe`/`Z`/`DropStreamObject` driver release, deferred `PromoteSimAndLotDetail`, and retirement of `VehicleRecorder` / `Presentation/Vehicles.cs`.
- `python scripts/boundary_check.py`: zero new tunables, zero new patch-named methods, zero new gameplay-name literals, net shrinkage of `scripts/boundary_budget.json`.
- Live: Tier 1 `two-lots-late-join`, `two-lots-travel-stability`, and `two-lots-park-meet` on the test rig.

Related: [bed posture, curved routes, driver retirement, and lunar scope](bed-posture-and-curved-route-seams.md), [walking and stairs: the route end, prop visibility, and pre-clip pose](walking-and-stairs-route-end.md), [playout stall own pace](playout-stall-own-pace.md).
