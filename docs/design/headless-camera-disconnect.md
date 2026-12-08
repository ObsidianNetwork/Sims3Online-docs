# Design: headless server and camera disconnect

**Status: design synthesis plus engine-seam findings.** This page collects what the repository
establishes about running the authoritative game with no player watching it, states the invariant
the design must keep, and records the engine-seam study's findings with an evidence level on each
(see [seam study results](#seam-study-results)). Proposed seams are not implemented, and one
camera-to-level-of-detail question remains not established.

## The problem

The authoritative game is a stock game process that expects a person at its window: a camera, one
"active" lot, one "active" actor, a UI tree that draws every frame and a presented frame. A
dedicated server has none of that, and its clients are many people each looking at their own
household. Any behaviour that is keyed off the server's own camera, active lot, active actor or
frame presentation would make what clients see depend on where nobody is looking.

**Invariant (camera disconnect):** *what the server simulates, and what each client receives,
must be a function of claimed players and their scopes, never of the server game's camera, active
lot, active actor, window or frame presentation.* The server's camera may be anywhere, including
on an empty room (that is the normal state of a dedicated server), without changing any player's
outcome.

This is the same rule as the project's display-client principle: a client plays what the server
recorded; the server does not depend on a viewport ([principles](principles.md),
[presentation ownership](../presentation/presentation-ownership.md)).

## The engine facts the design rests on

From the decompiled managed engine layer (read with `scripts/ts3src.py`); these describe the
shipped game, not this project's code:

| Engine surface | What it does | Consequence |
|---|---|---|
| `LotManager.ActiveLot` | A single static value. Assigning it calls `SetActiveLot(lot, updateCamera: true)`. If the active lot is locked the new value is parked as pending; otherwise it becomes current, the native world is told the lot id (zero for none), and `ActiveLotChanged` fires with the old lot, the new lot and the `updateCamera` flag | There is exactly one active lot per game process. Handlers such as the HUD model and drag helper read it. It cannot represent "one active lot per player" |
| `CameraController` (the managed camera wrapper) | Exposes camera position, target, zoom, a level-of-detail interest position, lot focus and tether, object follow and lock, map-view and photograph modes, and fly-through, all backed by native calls | The camera is a state-bearing singleton that can follow a lot or object by itself; it is a plausible hidden input to level-of-detail and streaming work |
| `Sim.ActiveActor` | One active actor per process | UI and queue-mirroring code that follows the active actor sees one Sim, not each player's |

The mod already treats these as a singleton to be observed, not a per-player channel: the world
seam recorder wraps `IWorld.SetActiveLot`, and the mod's queue-capture code follows the active actor only
as a source of intent to forward through the player command path
([capture input pipeline](../presentation/capture-input-pipeline.md)).

## What is already decoupled

| Layer | Decoupling | Evidence |
|---|---|---|
| Frame presentation | `SIMLINK_NOPRESENT=1` in the server game's environment makes SimLink skip the main loop's UI draw and present. Every main-thread service and the sim clock still run, so simulation time and character builds continue. Off by default, server only, never on a client. A server running it must leave `SIMLINK_NOIDLE` unset or its main thread spins | `SimLink/src/no_present.h`, `SimLink/src/no_present_logic.h`; status reported by `SimsOnlineServerHostMod/SacsNoPresent.cs` (`noPresent=on|off`, install state, rows written) |
| 3D scene draw | The tunable `render.scene-draw-off` turns the renderer's scene flag off. The game re-enables it on state changes and loading screens, so the mod re-asserts the switch from one place (the bridge pump tick), on state change and on a slow backstop | `SimsOnlineServerHostMod/ServerSceneDraw.cs` |
| Camera-dependent walking | The game's native "is this Sim on screen" decision, which changes how a walk is animated, is overridden on every game (server and clients, default on, `SIMLINK_ONSCREEN=0` to disable) so the server's authoritative walk and every copy's walk are the same animated walk whatever each camera looks at | `SimLink/src/onscreen.cpp` |
| Server camera away from players | A scenario runs with the server camera on an empty bedroom while two players act in a household, and checks per-player HUD queues and cancellation | `scenarios/two-hud-server-away.json`; listed as passing in the [scenarios catalog](../repo-reference/scenarios-catalog.md) |
| Per-player scope | Two separate policies, neither derived from a camera. **Simulation scope** (lots from claimed Sims plus all claimed Sim ids) goes to the server through the bridge. **Interest scope** filters what each client receives (claimed Sims, active unclaimed Sims on their lots, those lots' objects). The interest policy is documented as not a camera-frustum system | [authority and ownership](../architecture-deep-dive/authority-and-ownership.md), [scope, interest, LOD and dormancy](../architecture-deep-dive/scope-interest-lod-dormancy.md) |

The first two rows change cost, not behaviour: they remove work nobody sees. The third row
removes a camera-dependent behaviour difference. The last two define who is *entitled* to state,
independent of any viewport.

## The headless resident server

The experimental Rust server (`rust/simlink_headless_server`) is the process that owns
participants, packets and per-player delivery with no window of its own. The three crate
documents define the player-facing half of the invariant; none of them takes a camera input.

| Concern | Rule | Source |
|---|---|---|
| Participants | A claimed participant that the client's loaded save did not instantiate gets the existing description and spawn messages before any presentation baseline. Readiness is per recipient and per object. Claim release retires an obligation and never despawns an actor. Receipts mean the event was queued, not that the client created the Sim | participants (`rust/simlink_headless_server/PARTICIPANTS.md`) |
| Packet partitioning | With an opt-in policy script, packets are split per player and per record family (motion, animation, audio, world). Recipients, authority, movement and routing stay owned by the core; the script only groups records and cannot read payloads or issue commands. IDs are text so 64-bit values never pass through floating point | sync policy (`rust/simlink_headless_server/SYNC_POLICY.md`) |
| Visible state | Motive and buff state for unclaimed Sims on lots occupied by claimed Sims is published to each recipient with per-recipient, per-Sim readiness leases, bounded batches, and a world-generation guard. Nothing there reads the server's view | visible state (`rust/simlink_headless_server/VISIBLE_STATE.md`) |

Taken together: the claimed set decides *which lots and Sims matter*; the recorders at the
engine seams decide *what happened*; the Rust server decides *who receives it and in what order*.
The server camera appears in none of the three decisions.

## Design rules that follow

1. **Never read the server camera or active lot as an input.** Code that needs "the relevant
   lot" derives it from claims (simulation scope) or from the recipient's claims (interest
   scope). A new use of `LotManager.ActiveLot`, `Sim.ActiveActor` or a camera query in sync or
   presentation code is a boundary defect, not a convenience.
2. **Treat the active lot and active actor as outputs the server may park anywhere.** Where the
   engine requires one (UI models, drag helpers, queue mirrors), set it for the engine's own
   benefit; no result a client depends on may change when it moves. The `two-hud-server-away`
   scenario is the regression check for that rule.
3. **Remove, do not repair.** Where the engine's behaviour depends on the camera (the on-screen
   walk is the worked example), override the decision once at the narrowest native seam so all
   producers see the same answer, instead of correcting each client afterwards.
4. **Headless is a mode, not a fork.** `SIMLINK_NOPRESENT`, the scene-draw tunable and the
   on-screen override are server-role-only, opt-in or default-safe, covered by SimLink's
   kill switch and self-test, and reported in the recorder status line so a run shows which of
   them was active.
5. **A viewport is a client concern.** A client's camera may follow its household, a lot or
   nothing. Per-client camera state never travels to the server and never selects what the
   server publishes.

## Seam study results

An engine-seam study of the camera and render loop has reported its findings. Evidence levels are
stated per item: **decompile** means read from the managed engine source and checked against it
for this page; **study** means a runtime or native finding from the seam study, recorded here
without native addresses and not independently re-run for this page; **proposed** means a design
choice, not an observation.

### Managed seams

| Finding | Level | Consequence |
|---|---|---|
| `Camera.StartUp` registers the game's camera object, hooks camera callbacks on the static controller and subscribes `Camera.OnSelectedSimChanged` to the Sim-selected event. That handler moves the camera to the selected Sim (`FocusOnSim`) when the selection crosses households | decompile | Selecting a Sim on the server moves the server camera. A server must not depend on selection for anything a player can observe, and the camera move is wasted work on a headless host |
| The camera surface is `Sims3.SimIFace.ICameraController`, a swappable engine interface like the others the recorders wrap | decompile | **Proposed seam:** wrap it with a recorder-style null implementation (`NullCameraController`) on the server, and swap `Camera.StartUp` and `Camera.OnSelectedSimChanged` so no camera object or selection-driven camera move exists. This is one seam for every producer of a camera request, not a guard at each call site |
| `LotManager.OnActiveLotChanged` reads `Sim.ActiveActor` and household state unguarded when a lot becomes or stops being active | decompile | Clearing the active actor or active lot is not a safe way to "have none": lot and household code dereferences them |
| Nulling the active actor or lot collapses autonomy and motive handling and raises null-reference failures in lot-site code | study | Keep **one sentinel anchor** (one lot, Sim and household) as the engine's required active triple. It is an engine placeholder, not a player's lot, and by the invariant no client-visible result may depend on it |
| Multi-lot level of detail is already expressible without the camera: claimed lots go through the simulation-scope hook (fork) and the world seam's detail priority (`World.LotSetDetailPriority` with the player-Sim priority is already used by the walk code) | decompile (mod and managed API) | **Proposed:** drive per-lot detail and simulation from claims through `SimScopeHook` and the `IWorld` recorder (`WorldRecorder.IsObjectOnScreen` and `WorldRecorder.LotSetDetailPriority`), so the single sentinel lot never limits how many claimed lots run at full fidelity |

### Engine culling and the render loop

| Finding | Level | Consequence |
|---|---|---|
| The route follower's on-screen check and the render-side pose evaluation cull on the camera; the sim-thread rig pose and animation-state updates do not | study | Animation *state* is camera-independent; visible *pose* work is not. This supports recording at the animation seams (state machines, clips) and explains why the on-screen override in the table above is needed for walking |
| `SIMLINK_NOPRESENT=1` with `SIMLINK_NOIDLE=1`, or with a focused window, can leave the main loop without a pacer because the present was the loop's wait | study | **Proposed:** a pacer that is safe in the foreground, owned by the same switch, so skipping the present never turns the main thread into a spin. Until it exists, keep the existing rule: do not combine them |
| `ServerSceneDraw` (`render.scene-draw-off`) stops the 3D draw jobs while the sim service and character builds stay alive | study | Consistent with the existing server scene-draw switch; no change |
| A lost Direct3D 9 device freezes `GameClock` (zero time step, `dt = 0`) | study | A headless host must never present a lost device to the clock; keep the device state healthy or the sim stops advancing |
| The stock headless fake device returns `E_NOTIMPL` for texture, vertex-buffer and render-target creation, which blocks character (`SimBuilder` / CAS) builds | study | A headless host needs either stubs for those creations or a working software/headless-compositor device (see below); the no-present row alone does not make builds work |

### Linux and Wine headless host

For Linux hosts running Wine (unified WoW64), the study found that `gamescope --backend headless`
and DXVK together give the game a working Direct3D 9 device without a physical display, with
`WINEDLLOVERRIDES="wininet=n,b;d3d9=n,b;dxgi=n,b"` so the intended DLLs load cleanly. This is the
environment setting the headless host builder should apply (`HeadlessSims3Host.BuildHostStartInfo`).
It is an environment recipe for supported Linux/Wine hosts, not a change to the simulation, and it
is **study**-level until a Linux/Wine smoke run records it.

### What this settles, and what it does not

Settled by decompile: the camera and active-lot singletons, the selection-driven camera move, the
unguarded active-lot handler, and the existing claim-driven detail call. Proposed, one seam each:
a null camera controller with the two swaps, a sentinel anchor, claim-driven lot detail through
the scope hook and world seam, and a foreground-safe pacer. Still **not established**: that every
engine level-of-detail or streaming decision consults the camera (only the on-screen and render
culling above are reported), and that a long run with the server camera on a different lot from a
claimed Sim's action matches the camera-on-household run. Until a scenario shows the latter, treat
camera-independence of level of detail as a design requirement with its check pending.

## Verification

| Claim | Check that supports it | Not established by it |
|---|---|---|
| Presentation skip keeps the sim running | SimLink self-test for the no-present row; recorder status `noPresent=on` with the clock advancing | That every service tolerates a missing present on every build; only the pinned build is supported |
| Server camera position does not change player outcomes | `two-hud-server-away` plus the other multi-player scenarios with the server camera parked off the household | Behaviour when the server camera is on a different lot from a claimed Sim's action over a long run |
| Delivery is claim-driven | Rust unit and socket tests for participants, sync policy and visible state | Native acceptance on a live game |
| Interest scope ignores any viewport | Policy unit tests in the dedicated server test project | Engine level-of-detail behaviour |

A unit test is not a live-game result ([design index](index.md)). Do not infer live acceptance
from the offline Rust fixtures.

Related pages: [scope, interest, LOD and dormancy](../architecture-deep-dive/scope-interest-lod-dormancy.md),
[authority and ownership](../architecture-deep-dive/authority-and-ownership.md),
[presentation ownership](../presentation/presentation-ownership.md),
[protocol authentication and encryption](protocol-auth-and-encryption.md),
[Rust kernel overview](rust-kernel-overview.md).
