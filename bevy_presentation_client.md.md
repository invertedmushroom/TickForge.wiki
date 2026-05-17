# Bevy Presentation Client

## Purpose & Role

`bevy_presentation_client` is the native 3D front end for the game. Its job is not to decide game rules or own authoritative state, but to turn **server truth** into something a player can see and control. 

The crate is split into two distinct functional areas:
1.  **Presentation Shell**: `camera.rs`, `hud.rs`, `vfx.rs`, and `combat_log.rs` handle the "look and feel."
2.  **Runtime Bridge**: `spacetime.rs`, `sync.rs`, and `input.rs` consume SpacetimeDB views and translate player actions into validated intents.

## Component Hierarchy

The app is assembled in `main.rs`, using a layered approach to separate the UI shell from the networked gameplay loop.



* **Always Active**: Camera, HUD, Diagnostics, and Ability Bar.
* **Feature Gated (`connected`)**: SpacetimeDB sync, Input handling, Combat Log, VFX, Inspector, Admin tools, Inventory UI, and the Instance Panel.

```mermaid
flowchart TD
  App[Main App] --> Scene[Scene Setup]
  App --> Camera[Camera Plugin]
  App --> Hud[HUD Plugin]
  App --> Bar[Ability Bar]
  App --> Net{Connected?}
  Net -->|yes| Space[Spacetime]
  Net -->|yes| Sync[Entity Sync]
  Net -->|yes| Input[Input]
  Net -->|yes| Log[Combat Log]
  Net -->|yes| Vfx[VFX]
  Net -->|yes| Inspect[Inspector]
  Net -->|yes| Admin[Admin]
  Net -->|yes| Inv[Inventory]
  Net -->|yes| Inst[Instance Panel]
  Space --> Sync
  Sync --> Hud
  Sync --> Inst
  Input --> Space
  Log --> Vfx
```

## Key Modules

### Camera & HUD
* **`camera.rs`**: Manages the `OrbitState` and `follow_player` logic. It handles cursor capture (locking the mouse to the game window) and user-driven rotation/zoom.
* **`hud.rs`**: Creates the debug text, buff bar, and a dynamic crosshair that changes color based on lock-on state. The same reticle anchor is also used by `input.rs` for aim sampling, so the rendered crosshair and the targeting ray stay aligned.

### Ability Bar (`ability_bar.rs`)
More than just UI, this module defines the **client-side ability catalog** via `ALL_ABILITIES`. It participates in how abilities are interpreted (targeting modes) before an intent is ever sent to the server.

### Synchronization (`sync.rs`)
This is where **server truth becomes a scene graph**.
* Identifies the local player entity.
* Spawns/despawns world entities based on `nearby_entities` views.
* Resolves per-entity body shape from `npc_config.body_shape` / `interactable_config.body_shape` and selects the matching `Capsule3d`/`Cuboid` mesh (with kind-based fallback when absent).
* Maps server data (health, NPC state) to visual cues (health bars, name tags, NPC state colors).
* Adds facing-indicator meshes for the local player and for NPC/boss characters to make authoritative yaw easy to inspect during playtests.

### Smoothing & Reconcile Telemetry (`sync.rs`)

Remote entities are interpolated from a `MAX_SNAPSHOT_HISTORY = 12` ring buffer with `REMOTE_BUFFER_TICKS = 2.0` of presentation lag and at most `MAX_EXTRAPOLATION_SECS = 0.15` of velocity-based extrapolation when the buffer runs dry. The local player runs through `reconcile_translation` with `LOCAL_RECONCILE_RATE = 8.0` lerp per second and a `LOCAL_SNAP_DISTANCE = 3.0` hard-clamp threshold.

The `NetSmoothingTelemetry` resource records: extrapolation events / total seconds / max seconds; reconcile-error EWMA (α=0.05) + max + snap-correction count for the local player (`|authoritative − predicted|` measured pre-lerp); and inter-snapshot tick gap EWMA + max. These metrics surface live in the F3 diagnostics panel and are the **primary tuning signal** for `REMOTE_BUFFER_TICKS` / `MAX_EXTRAPOLATION_SECS` / `LOCAL_RECONCILE_RATE` because the client carries no local Rapier — the only feedback signal for prediction divergence comes from observing how far server reconciliations diverge from the local extrapolated transform.

### No Local Rapier (Pure-Presentation Client)

By design the Bevy client carries **no client-side physics**: no movement prediction with environment collision, no camera-vs-walls, no client-side aim raycasts. The `dungeon_geometry.rs` and `terrain.rs` plugins render meshes only — they do **not** build a parallel Rapier world. The server-resolved targeting Y (`raycast_surface` + CPU heightfield bilinear sampler in `dungeon_geometry::sample_terrain_y`) covers ground-target aim without a client physics world.

This is intentional for development simplicity and for keeping the SpacetimeDB binding language-agnostic — TypeScript / C# / Godot clients can hit the same correctness guarantees without porting Rapier. **Netcode contracts are server-authoritative and unaffected** by the absence of client physics; the gap is feel/responsiveness (AimAssist crosshair feedback is approximate, no client-side wall slide). A future production client may opt into local Rapier behind a feature flag — see `docs/plan/plan.md` §5.

### Input & Networking (`input.rs` & `spacetime.rs`)
* **`input.rs`**: Turns keyboard/mouse events into `IntentAction` payloads. It resolves targeting from a canonical crosshair world aim point into concrete `AbilityTarget` values. Lock-on tagging is crosshair-driven: left click tags only the hovered reticle target during an open lock-on session.
* **`spacetime.rs`**: The client's heartbeat. It manages the connection lifecycle, subscribes to views, and keeps the `TickCounter` aligned with the server's `sim_tick`.

### Visual Feedback (`combat_log.rs` & `vfx.rs`)
* **`combat_log.rs`**: Reads server event streams to update the UI feedback.
* **`vfx.rs`**: A purely one-way system. It listens for events (like `DamageNumberEvent`) and renders floating text or particles. It never decides what happened; it only shows what the server already confirmed.
* **Encounter cues**: `CombatEventKind::EncounterCue` rows are the server-authored presentation contract for boss mechanics. The client should render the named cue between `starts_at_tick` and `expires_at_tick`, using `anchor_entity` when present and the snapshot `position` as an immediate fallback. Ring and sphere cue dimensions are presentation hints; mechanic success/failure remains server-authoritative through later buff, cast, damage, and phase events.

### Debug & Runtime Panels (`inspector.rs`, `admin.rs`, `inventory.rs`, `instance_panel.rs`, `encounter_panel.rs`)
* **`inspector.rs`**: Developer-facing scene/debug inspection tools.
* **`admin.rs`**: GM/admin helpers for spawning and runtime debugging.
* **`inventory.rs`**: Client inventory/equipment presentation.
* **`instance_panel.rs`**: Lightweight instance UI. `F5` toggles the panel, `F6` creates the default test instance (`test_dungeon_01`), and `F7` leaves the current instance. The panel reads `instance`, `instance_membership`, and `my_region` to show the local layer and active instances.
* **`encounter_panel.rs`**: Legacy F8 boss/encounter debug display. `F8` toggles a lightweight encounter summary from server tables; this is a good candidate for removal once the Bevy client has a more robust runtime diagnostics surface.

### World Geometry Visuals (`dungeon_geometry.rs`, `terrain.rs`)

Two plugins materialise authoritative world geometry into the scene. Neither participates in collision — physics stays server-side — they only render what the server already simulates.

* **`dungeon_geometry.rs`** (`DungeonGeometryPlugin`): Watches `instance_membership` for the local player. When the player joins an instance, the plugin looks up the matching `DungeonTemplate` in an embedded `dungeons.ron` (via `include_str!`), spawns Bevy meshes for each `GeometryDef` (`Cuboid` / `Cylinder` / `Heightfield` / `TriMesh`), and removes the default ground plane to prevent z-fighting. On instance leave the meshes are despawned and the default ground is restored. The plugin also exposes `sample_terrain_y` so other client systems (crosshair, UI) can bilinearly sample heightfield layers without re-implementing the math.

* **`terrain.rs`** (`TerrainPlugin`): Watches the local player's `entity_layer` row and renders the baked glTF mesh that pairs with each static layer. The plugin embeds `data/layers.ron` (same source the worker uses) and resolves the asset stem in this order: `WorldLayerDef.client_visual` (optional override), else `WorldLayerDef.terrain_set`. The asset server then loads `assets/terrain/{stem}/{stem}.gltf#Scene0`. The `client_visual` override decouples visual fidelity from server collision — you can ship a high-poly artist mesh to clients while the worker keeps a coarser baked `terrain_set`. On layer change the previous scene is despawned and the new one spawned at origin. The default ground plane is hidden whenever a terrain scene is active and shown again on non-terrain static layers; while `ActiveDungeon` is present the plugin yields control to `dungeon_geometry.rs`. Subscriptions added: `entity_layer` (for player layer lookups). Bevy 0.15 ships with `png` enabled by default; the client crate also enables the `jpeg` feature so FAB assets that ship JPEG albedo textures decode without errors.

## State Management

The client’s runtime state is split into two categories:

1.  **Presentation Resources**: `OrbitState`, `CombatLog`, `CursorCaptured`. These are local, ephemeral, and safe to lose.
2.  **Gameplay-Adjacent Resources**: `LocalPlayerEntity`, `TickCounter`, `EntityMap`, `TargetLockState`. These must stay strictly aligned with server identity and timing to prevent input desync.

## API Integration

The Bevy client is a heavy consumer of the generated SpacetimeDB bindings. 
* **Read**: Subscribes to views like `nearby_health`, `active_buff`, and `sim_tick`.
* **Write**: Uses protocol types like `UseAbilityData` and `MoveDir` to construct reducers.

The client never invents its own authoritative state; it derives local targeting decisions from the schema and then asks the server to validate the result.

## Related Flows

**The Input-Response Loop:**
1.  **`spacetime.rs`** syncs the latest world snapshot.
2.  **`sync.rs`** updates the 3D scene.
3.  **`camera.rs`** frames the target.
4.  **`input.rs`** resolves the shared reticle aim point, submits an intent, and optionally supplies `target_hint` from the crosshair hover target for AimAssist.
5.  **`vfx.rs`** shows the result once the server acknowledges the action.

This loop ensures the client feels responsive (via local camera and targeting) while remaining entirely submissive to the server's authority.

---

## See also

- [Lightweight SDK Client](lightweight_sdk_client.md) — the networking layer this client builds on
- [Server Module](server_module.md) — reducers and views consumed by the sync layer
- [Getting Started](getting-started.md) — how to launch the Bevy client locally
