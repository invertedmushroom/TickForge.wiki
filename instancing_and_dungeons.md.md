# Instancing & Dungeons

## Purpose & Role

The instance system partitions the game world into isolated spatial layers. Layer 0 is the open world — an unbounded region-cell grid shared by all players. Layers 100+ are dynamic instances created on demand for dungeons, arenas, or scripted encounters. Each instance gets its own physics colliders, entity population, and lifecycle, with expiry handled through coordinated server + worker teardown.

Dungeons are the first consumer of the instance system. A **dungeon template** is a RON data file describing static geometry (walls, floors, pillars) and interactables (gates, switches, boss spawns). The `create_instance` reducer performs a two-pass spawn that turns a template into live DB rows. The simulation worker picks these up via subscription and materialises the geometry as Rapier colliders on the instance's layer.

## Architecture

The system spans four crates:

```
game_schema/src/dungeon.rs     ← RON-deserializable template types (shared vocabulary)
game_core/src/dungeon.rs       ← DungeonRegistry, linked-entity resolution
server_module/src/tables.rs    ← Instance, InstanceMembership, EntityLayer, InteractableConfig tables
server_module/src/reducers.rs  ← create/join/leave/expire_instances reducers; entity_layer mirror writes
simulation_worker/src/
  coordinator.rs               ← entity_layer subscription bridge, instance.on_insert → geometry spawn, on_update → teardown
  tick_pipeline/controller.rs  ← handle_interact (switch/gate/chest logic)
data/dungeons.ron              ← Shipped dungeon templates
```

```mermaid
sequenceDiagram
    participant Admin as Admin / GM
    participant SM as server_module
    participant DB as SpacetimeDB
    participant Worker as simulation_worker

    Admin->>SM: create_instance("test_dungeon_01")
    SM->>SM: load_dungeon_template() → parse RON
    SM->>SM: allocate layer (next_instance_layer++)
    SM->>DB: INSERT Instance (state=Active, layer=100)
    SM->>SM: Pass 1: spawn interactable-backed entity rows
    SM->>DB: INSERT Entity, EntityTransform, EntityHealth, EntityRegion, EntityLayer per prop
    SM->>SM: Pass 2: resolve linked_to → real entity IDs
    SM->>DB: INSERT InteractableConfig per interactable
    DB-->>Worker: instance.on_insert subscription fires
    Worker->>Worker: lookup DungeonRegistry → get template geometry
    Worker->>Worker: add_environment_collider_on_layer() per wall/floor/pillar
    DB-->>Worker: interactable_config.on_insert → set_interactable()
```

## Dungeon Templates

### RON Schema

Templates are defined in `data/dungeons.ron` and parsed via `game_schema::dungeon`:

| Type | Fields | Purpose |
|---|---|---|
| `DungeonFile` | `templates: Vec<DungeonTemplate>` | Top-level RON container |
| `DungeonTemplate` | `template_id`, `name`, `max_players`, `spawn_point`, `geometry`, `interactables`, `terrain_set: Option<String>`, `collision_policy` | Blueprint for one dungeon |
| `GeometryDef` | `shape: ShapeDef`, `position: [f32; 3]` | Static wall/floor/pillar/heightfield/trimesh |
| `ShapeDef` | `Cuboid { half_x, half_y, half_z }` \| `Cylinder { half_height, radius }` \| `Heightfield { nrows, ncols, scale_x, scale_y, scale_z, heights }` \| `TriMesh { vertices: Vec<f32>, indices: Vec<u32> }` | Collider primitive |
| `InteractableDef` | `local_id`, `kind`, `position`, `linked_to`, `required_buff`, `required_item`, `interact_range` | Interactive prop blueprint |
| `InteractKindDef` | `Gate` \| `Switch` \| `BossSpawn { npc_name }` \| `NpcSpawn { npc_name }` \| `Chest` | Interactable type tag |

The shipped file contains one template: `"test_dungeon_01"` ("Training Grounds") with 6 geometry pieces (floor, 4 walls, center pillar) and 3 interactables (gate, switch linked to the gate, boss spawn).

### DungeonRegistry

`game_core::dungeon::DungeonRegistry` caches parsed templates in a `HashMap<String, DungeonTemplate>`. The worker loads it once at startup from `data/dungeons.ron` via `load_dungeons()` in `coordinator.rs`. The server module re-parses the RON on each `create_instance` call (cold path — instance creation is infrequent).

### Two-Pass Spawn

The `create_instance` reducer turns a template into live entities:

**Pass 1 — Entity creation.** For each `InteractableDef`: insert `Entity` (kind determined by the interactable definition; most rows are `Prop`, while `BossSpawn` currently produces a `Boss`), `EntityTransform`, `EntityHealth`, `EntityRegion` (on the instance layer), and `EntityLayer` (mirroring the layer). Build a `local_to_entity: HashMap<u32, u64>` mapping each `local_id` to its real `entity_id`.

**Pass 2 — Link resolution.** For each `InteractableDef`: resolve `linked_to` via `local_to_entity` (e.g. switch `local_id: 2` → gate `entity_id: 47`). Map `InteractKindDef` → `InteractKind` (`BossSpawn`/`NpcSpawn` map to `Switch` for now). Resolve `body_shape` (authored override or kind default) and insert `InteractableConfig` row with `state: Idle`, default `interact_range: 3.0`, and `body_shape` discriminant.

`game_core::dungeon::resolve_linked_entities()` is the pure function that performs the link mapping. It is unit-tested for basic, dangling-reference, chained, and parsed-RON scenarios.

## Layer System

### Allocation

| Range | Purpose |
|---|---|
| 0 | Open world — the default layer for all entities |
| 1–99 | Reserved (future: static zones, PvP arenas) |
| 100+ | Dynamic instances — allocated sequentially from `ModuleConfig.next_instance_layer` |

`ModuleConfig.next_instance_layer` starts at 100 and is incremented by `create_instance` each time a new instance is created.

### Physics Isolation

Geometry colliders are tagged with their instance layer via `PhysicsBackend::add_environment_collider_on_layer()`. The layer is stamped into the collider's `user_data` (bits 0–31) at insertion. This allows bulk cleanup: when an instance expires, a single call to `remove_environment_colliders_by_layer(layer)` destroys all walls, floors, and pillars.

**Strict layer isolation.** Every Rapier scene query (movement, raycast, line-of-sight, sensor intersection) filters with a strict `col_layer == caller_layer` predicate. There is no cross-layer fallthrough — geometry on layer A is invisible to entities on layer B. Concretely: every layer must author its own floor; there is no shared layer-0 fallback. The open-world layer (0) gets a placeholder cuboid floor from `PhysicsWorld::new` stamped `layer = 0`, visible only to layer-0 entities; `materialize_layer` from `data/layers.ron` transparently replaces it on worker startup. Dungeon templates that previously relied on the open-world floor must include a floor in their `geometry` list (`test_dungeon_01` does).

Interactables (gates, switches, chests) are `Prop` entities with their own physics bodies. Gates use `set_collider_enabled(entity_id, enabled)` for open/close toggling — a disabled collider lets characters walk through.

### Region Cells

Position-to-region mapping uses `RegionCell { region_x, region_z, layer }` with `CELL_SIZE = 50.0`. The `layer` field is never derived from position — it is set by `join_instance`/`leave_instance` and preserved across position updates by `from_position_with_hysteresis()`.

```
region_x = floor(pos.x / 50.0)
region_z = floor(pos.z / 50.0)
```

A `HYSTERESIS_BAND` of 5.0 units prevents oscillation at cell boundaries. Entity region changes are collected every tick by `collect_region_updates()` and committed to DB.

## DB Tables

### Instance

```
Instance (public)
  instance_id: u64     PK, auto_inc
  template_id: String
  layer: u32
  layer_group: u32
  state: InstanceState  {Pending, Active, Completed, Expired}
  created_at: i64
  expires_at: i64
  max_players: u32
```

### InstanceMembership

```
InstanceMembership (public)
  entity_id: u64        PK
  instance_id: u64      btree index
  disconnect_at: Option<i64>   grace window timestamp
```

### EntityLayer

```
EntityLayer (public)
  entity_id: u64        PK
  layer: u32
```

Public projection of `EntityRegion.layer`. Written alongside every `EntityRegion` insert or update that changes layer. The simulation worker subscribes to this table (not `EntityRegion`, which is private) to track layer assignments for all entity types — players, NPCs, props, and bosses. This replaced an earlier design where the worker derived layer from `InstanceMembership` + `Instance.layer` lookups, which only covered players.

### InteractableConfig

```
InteractableConfig (public)
  entity_id: u64        PK
  interact_kind: InteractKind  {Switch, Gate, Grab, Chest}
  linked_entity: Option<u64>
  required_buff: Option<u32>
  required_item: Option<u32>
  interact_range: f32          default 3.0
  body_shape: u8               BodyShape discriminant (authoritative prop collider shape)
  state: InteractState         {Idle, Active, Cooldown}
```

### EntityRegion

```
EntityRegion (private)
  entity_id: u64        PK
  region_x: i32
  region_z: i32
  layer: u32            btree index on (layer, region_x, region_z)
```

The composite btree index is layer-first so instance-scoped queries are efficient.

## Instance Lifecycle

### Create

`create_instance(template_id, max_players)` — trusted/admin reducer.

1. Parse RON, find template by `template_id`
2. Allocate layer from `ModuleConfig.next_instance_layer`
3. Set `expires_at` = now + 2 hours
4. Insert `Instance` row (state = `Active`)
5. Two-pass spawn (entities → link resolution → `InteractableConfig` rows)

### Join

`join_instance(instance_id)` — player reducer. Validates:
- Caller is registered (`ClientSequence` exists)
- Instance is `Active` or `Pending`
- Player is not already in an instance
- Player is in a party (`party_member` check)
- Instance is not full

On success: insert `InstanceMembership`, update `EntityRegion.layer` to the instance layer, update `EntityLayer.layer` to match.

### Leave

`leave_instance()` — deletes `InstanceMembership`, resets `EntityRegion.layer` to 0, updates `EntityLayer.layer` to 0.

### Expiry

`expire_instances()` — trusted/admin maintenance reducer. Two expiry triggers:
- **Time-based**: `expires_at < now` for `Active`/`Pending` instances
- **All-disconnected**: every member has `disconnect_at` exceeding the 5-minute grace (`INSTANCE_ALL_DISCONNECT_GRACE_MICROS`)

Cleanup: remove memberships (return members to layer 0 in both `EntityRegion` and `EntityLayer`), set `Instance.state = Expired`, and mark non-player entities on the layer as `DespawnPending`. Geometry collider teardown then follows from the worker's `instance.on_update` callback after the state transition lands.

### Reconnect Grace

On disconnect, `client_disconnected` sets `InstanceMembership.disconnect_at = now`. On reconnect within the 2-minute individual grace (`INSTANCE_DISCONNECT_GRACE_MICROS`), `client_connected` clears `disconnect_at` and restores both `EntityRegion.layer` and `EntityLayer.layer` to the instance layer. The `EntityLayer` update is guarded by the `EntityRegion` existence check to avoid panics on desynced companion tables.

## Worker-Side Wiring

### Entity Layer Bridge

The coordinator subscribes to `entity_layer` and mirrors every row into a dense `Vec<u32>` cache indexed by entity index. Three callbacks handle the lifecycle:

- `on_insert`: sets the entity's layer in the sim cache (skipped during `SubscribeApplied` — handled by bulk seed)
- `on_update`: updates the layer when an entity joins or leaves an instance
- `on_delete`: resets the entity's layer to 0 (entity removed)

During `on_applied`, all `entity_layer` rows are bulk-seeded into the cache via `SimulationRunner::set_entity_layer()`. This covers all entity types — players, dungeon NPCs, props, and bosses — which is why `instance_membership` is not subscribed by the worker.

The layer value is also stamped into Rapier `Collider::user_data` (bits 0–31) so the KCC movement filter can reject cross-layer collisions in O(1).

### Geometry Spawn

Static and dynamic layers funnel through one helper, `coordinator::materialize_layer(physics, layer, geometry, terrain_set, policy)`:

1. `remove_environment_colliders_by_layer(layer)` first (idempotent — replaces any prior colliders, including the layer-0 bootstrap placeholder).
2. For each `GeometryDef`: `shape_def_to_environment(shape)` → `add_environment_collider_on_layer(shape, position, layer)`. All four `ShapeDef` variants (`Cuboid`, `Cylinder`, `Heightfield`, `TriMesh`) are supported.
3. If `terrain_set` is `Some`, the named terrain set is hydrated onto the layer via the `TerrainState` deferred queue (§4.8b Phase 5): `register_binding(layer, set_name)` is called, the SDK cache is scanned for matching `terrain_chunk` rows, and each is enqueued as a `TerrainEdit::Insert`. The queue is drained at the next tick boundary before `run_tick`.
4. `set_layer_policy(layer, policy)` stamps `player_collides_player` etc.

**Static layers (id `0..100`)** are loaded at worker startup from `data/layers.ron` (`WorldLayersFile { layers: Vec<WorldLayerDef> }`); the shipped file declares layer 0 ("open_world") with a 1000×1000 m floor and `terrain_set: None`. **Dynamic instances (id `100+`)** call the same helper from `Instance::on_insert` with the resolved `DungeonTemplate`.

Colliders are parentless Rapier bodies on the `ENVIRONMENT` collision layer — no entity overhead, no per-tick processing cost.

### Geometry Teardown

When `Instance.state` transitions to `Expired`, the coordinator calls `remove_environment_colliders_by_layer(layer)` to bulk-destroy all environment colliders for that instance. It also calls `terrain.unbind_layer(layer)` to remove the terrain binding so future edits to the same set name are not routed to the freed layer.

### Interactable Sync

`interactable_config.on_insert`, `on_update`, and `on_delete` callbacks keep the runtime `SimState.interactables` map in sync via `SimulationRunner::set_interactable()` / `remove_interactable()`. This allows `handle_interact` to branch by kind and toggle gate colliders without hitting the DB each tick.

## Interaction Handling

When a player submits `IntentAction::Interact(target_id)`, the tick pipeline's Phase 2 (controller) calls `handle_interact`:

1. **Range check**: actor-to-target distance must be ≤ `INTERACT_RADIUS` (3.0m). Per-row `interact_range` is stored in DB but is not yet enforced by the Phase 2 runtime path.
2. **Face target**: rotate actor body toward the interactable
3. **Emit event**: `EventPayload::InteractTriggered { target }`
4. **Look up** `SimState.interactables` for the target — if absent, the interaction is event-only (no state change)
5. **Branch by kind**:

| Kind | Behavior |
|---|---|
| `Switch` | Toggle `Idle ↔ Active` (skip if `Cooldown`). If `linked_entity` is a gate: toggle `set_collider_enabled` (`Active` → gate open/disabled, `Idle` → gate closed/enabled). Push updates for both switch and gate to `pending_interactable_updates`. |
| `Chest` | If `Idle` → set `Active`. Push update. |
| `Gate` | No-op — gates are controlled by switches, not directly interacted with. |
| `Grab` | No-op — future implementation. |

Interactable state changes are committed to DB atomically as part of `commit_tick_results`.

## Client Rendering

V1: the client loads the same `dungeons.ron` file and uses `Instance.template_id` to look up geometry for local rendering. Wall/floor visuals are non-authoritative presentation — the server's Rapier colliders are the source of truth for collision.

## Known TODOs

| Area | Note |
|---|---|
| `sim_state.rs` | `InteractableInfo` does not carry `required_buff`, `required_item`, or per-row `interact_range` — gated interactions are not enforced and Phase 2 still uses the global `INTERACT_RADIUS` |
| `sim_state.rs` | `SimInteractState::Cooldown` — no code path transitions to it |
| `reducers.rs` | `BossSpawn` / `NpcSpawn` defs map to `Switch` — actual NPC spawning from interactable triggers not implemented |
| `reducers.rs` | `join_instance` does not teleport player to `DungeonTemplate.spawn_point` — only changes layer |
| `controller.rs` | `Chest` interaction emits no loot event yet |
| `controller.rs` | `Grab` kind has no implementation |

## Test Coverage

| Test area | Location | Count |
|---|---|---|
| RON parsing (shapes, interactables, shipped file) | `game_core/src/dungeon.rs` | 5 |
| DungeonRegistry CRUD | `game_core/src/dungeon.rs` | 1 |
| Linked-entity resolution (basic, dangling, chain, parsed) | `game_core/src/dungeon.rs` | 4 |
| Interact handling (switch toggle, gate toggle, chest) | `simulation_worker/src/tick_pipeline/tests.rs` | covered by intent integration tests |
| Encounter pipeline (phase transitions, mechanics, tagged adds, layer propagation) | `simulation_worker/tests/encounter_pipeline.rs` | 23 |
| Instance lifecycle (create, join, leave, expire) | — | **not tested** — reducers require SpacetimeDB runtime |
| Debug join (bypass party check) | `server_module/src/reducers.rs` | `debug_join_instance` reducer (manual/CLI testing only) |

---

## See also

- [Server Module](server_module.md) — reducer definitions for `create_instance`, `join_instance`, `expire_instances`
- [Physics & Rapier Integration](physics_rapier_integration.md) — environment collider lifecycle for dungeon geometry
- [Simulation Worker Coordinator](simulation_worker_coordinator.md) — worker-side `on_insert` wiring for instance spawning
- [Game Core Simulation Model](game_core_simulation_model.md) — `DungeonRegistry` and interactable runtime types
