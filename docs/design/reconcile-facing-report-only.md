# Reconcile: facing is report-only

Date: 2026-12-06. Status: draft (merges after a clean suite 15).

## Change
The copy reconcile (`CopyReconcile`, piece 4 of the sync rework) compares nine fields between the server's Sim and each client's copy. A field that stays outside its tolerance for its window is counted, then climbs the ladder: rung 1 Reapply, rung 2 Resync, or rung 3 Rebaseline when a live native run holds it.

For Facing (the angle between the two forwards, both at rest, 30° for 2.5 s), rung 1 was `Walks.ReconcileFace`: the module turned the copy to the server's facing with `SetForward`. That repairs the copy after it has diverged.

The record now puts the copy's facing in place. The server's facing calls replay on the copy at the seam (433, 438), the same way position comes from the record (432, 437). Suite 20261206-123506 had no "reconcile facing" placement in 62 motion folders.

So Facing becomes report-only, like Existence and Description:
- It is still measured. A facing outside 30° for 2.5 s is still counted ("reconcile counted facing"). Then it is Diverged, with no rung.
- A divergence is evidence of a gap in the record, and it stays visible in `reconcile=` and the motion notes. It is never turned back after the fact.

## Why not remove the field
Deleting `ReconcileFace` alone would leave rung 1 with nothing to run. The ladder would then climb to rung 2, Resync, which is a full local rebuild of the copy for a facing difference. That is worse than the repair it replaces.

Deleting the field from the enum would renumber Outfit, Existence and Description. It would also drop the measurement that shows the record holds facing.

## Removed
- `Walks.ReconcileFace` and the module's facing branch in `RunReconcileStep`.
- `PresentationApi.ReconcileFieldFacing`, which nothing else uses.

## Kept
- `ReconcileField.Facing`, its tolerance (30°), its window (2.5 s) and its compare exclusions (walking, parented, seated, posture clip).
- The gap and excuse rules that name it.

## What would show it was wrong
A suite where "reconcile counted facing" and then "reconcile diverged facing" appear on a scenario's copies. Each one means a facing call the record does not carry. The fix for that goes at the seam that misses it, not back into the ladder.
