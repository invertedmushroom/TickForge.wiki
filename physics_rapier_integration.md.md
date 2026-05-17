# Physics & Rapier Integration

## Purpose & Role

The physics layer bridges the game simulation's abstract rules to concrete spatial queries, collision detection, and character movement using **Rapier 3D 0.32** with **Nalgebra 0.34**. It is not a decorative subsystem — it is the authoritative source for whether a skill hit lands, whether a player is grounded, and whether a projectile has reached its target.

Rapier runs inside the simulation worker's tick pipeline at a fixed **20 Hz** timestep (`dt = 0.05`). It is stepped deterministically as Phase 4 of each tick. No randomness, no frame-rate coupling, and no client-side prediction of physics state.

## Architecture

The physics integration is split across two crates with distinct responsibilities:

```
game_core/
├── physics_backend.rs   ← Trait definition (engine-agnostic interface)
└── physics_constants.rs ← Tuning constants (gravity, capsule dims, thresholds)

simulation_worker/src/physics/
├── mod.rs               ← Module re-exports
├── rapier_world.rs      ← Rapier implementation of PhysicsBackend
├── collision_groups.rs  ← InteractionGroups layer definitions
└── conversions.rs       ← Vec3f/Quatf ↔ Rapier Vector/Rotation
```

`game_core` defines the **contract**. `simulation_worker` provides the **implementation**. This separation allows `game_core` to remain physics-engine-agnostic for testing and replay, while `simulation_worker` binds to the concrete Rapier API.

```mermaid
flowchart TD
  Backend[PhysicsBackend Trait] --> RW[RapierWorld]
  RW --> Pipeline[PhysicsPipeline]
  RW --> Bodies[RigidBodySet]
  RW --> Colliders[ColliderSet]
  RW --> NP[NarrowPhase]
  RW --> BP[BroadPhaseBvh]
  RW --> Events[ChannelEventCollector]
  RW --> KCC[KinematicCharacterController]
  RW --> QP[QueryPipeline]
  Pipeline --> Step[step]
  Events --> Drain[drain_collision_events]
  KCC --> Move[move_character]
  QP --> Ray[raycast / line_of_sight]
```

## Rapier Primitives Used

| Rapier Type | Role in Jump |
|---|---|
| `PhysicsPipeline` | Stepped once per tick; reused across frames |
| `IntegrationParameters` | Carries `dt = 0.05`; no other overrides |
| `RigidBodySet` / `ColliderSet` | Store all simulation bodies and colliders |
| `BroadPhaseBvh` | Spatial partitioning (bounding volume hierarchy) |
| `NarrowPhase` | Contact pair generation |
| `IslandManager` | Activation/deactivation (used but not manually managed) |
| `CCDSolver` | Continuous collision detection for fast-moving dynamic bodies (pushable props) |
| `ChannelEventCollector` | mpsc channel that collects `CollisionEvent` during `step()` |
| `KinematicCharacterController` | Player/NPC movement with slide and snap-to-ground |
| `QueryPipeline` | Raycasts, shape casts, intersection tests |
| `InteractionGroups` | 32-bit membership + 32-bit filter bitmask per collider |

## PhysicsBackend Trait

Defined in `crates/game_core/src/physics_backend.rs`. The trait surface covers four categories:

### Body Lifecycle
| Method | Purpose |
|---|---|
| `spawn_character_body(id, pos, kind)` | Legacy convenience API; spawns the default capsule for the kind |
| `spawn_character_body_shaped(id, pos, shape)` | Kinematic character body from explicit `BodyShape` (capsule variants) |
| `spawn_prop_body(id, pos, half_extents, pushable)` | Legacy cuboid API — dynamic (pushable) or fixed |
| `spawn_prop_body_shaped(id, pos, shape)` | Prop body from explicit `BodyShape` (cuboid variants) |
| `remove_entity(id)` | Remove body + cascade to all attached colliders |
| `disable_entity(id, kind)` | Disable body + colliders and push `(BodyRef, BodyShape)` to reuse pool |
| `reuse_or_spawn_character(id, pos, kind)` | Reuse using kind-default capsule (`BodyShape::default_capsule_for_kind`) |
| `reuse_or_spawn_character_shaped(id, pos, shape)` | Reuse matching shaped body from pool or spawn fresh |

`BodyShape` is defined in `game_core::physics_backend` and is the source of truth for
character/prop collider dimensions (Player/Npc/Boss/LargeBoss capsules and Gate/Switch/Chest/Crate cuboids).

### Sensor Lifecycle
| Method | Purpose |
|---|---|
| `spawn_sensor(id, shape, offset, kind) → Option<u64>` | Attach sensor collider to existing body |
| `spawn_world_sensor(position, shape, kind, owner) → u64` | Parentless sensor at world position |
| `set_sensor_position(handle, pos)` | Move world-space sensor (projectile tick) |
| `remove_sensor(handle)` | Delete sensor collider |

### Movement & Transforms
| Method | Purpose |
|---|---|
| `move_character(id, translation) → Option<MoveResult>` | KCC step with contact resolution |
| `set_kinematic_position(id, pos)` | Teleport (no contacts) |
| `set_kinematic_rotation(id, rot)` | Set facing |
| `set_linear_velocity(id, vel)` | For dynamic bodies (knockback) |
| `teleport_entity(id, pos) → bool` | Teleport with validation |
| `get_transform(id) → Option<Transform>` | Read back current pose |
| `get_all_transforms() → Vec<(EntityId, Transform)>` | Batch snapshot |

### Scene Queries
| Method | Purpose |
|---|---|
| `raycast(origin, direction, max_distance, ignore_entity) → Option<RayHit>` | First-hit ray; optionally ignores one entity (e.g. caster) |
| `line_of_sight(from, to) → bool` | Environment-only unobstructed path check |
| `line_of_sight_on_layer(from, to, layer) → bool` | LoS check restricted to a custom layer mask (default impl: delegates to `line_of_sight`) |
| `cast_to_wall(from, to) → Vec3f` | Returns contact point with environment, or `to` if unobstructed |
| `cast_to_wall_on_layer(from, to, layer) → Vec3f` | Wall cast against a custom layer mask (default impl: delegates to `cast_to_wall`) |

> `intersections_with_sphere(center, radius) → Vec<EntityId>` is a concrete method on `PhysicsWorld` (rapier_world.rs), not part of the `PhysicsBackend` trait. It is used internally for targeted AoE queries and tests.

### Collision Events
| Method | Purpose |
|---|---|
| `step(dt)` | Advance physics, populate event channel |
| `drain_collision_events() → Vec<CollisionEvent>` | Consume mpsc, resolve handles → EntityIds |

### Environment Collider Lifecycle
| Method | Purpose |
|---|---|
| `add_environment_collider_on_layer(shape, pos, layer) → u64` | Insert a static collider (box, cylinder, heightfield, TriMesh) on a given instance layer. Returns an opaque `u64` handle stored in `env_collider_handles`. |
| `remove_environment_colliders_by_layer(layer)` | Bulk-remove all environment colliders on `layer` (called on instance expiry). |
| `remove_environment_collider(handle) → bool` | Remove a single environment collider by its opaque handle (added in §4.8b Phase 5 for per-chunk terrain swaps). Returns `false` if the handle is unknown (idempotent). |
| `remove_layer_policy(layer)` | Drop the stored `LayerCollisionPolicy` for an instance layer. |

`env_collider_handles: HashMap<u64, ColliderHandle>` maps opaque handles to Rapier handles. `env_colliders_by_layer: HashMap<u32, Vec<u64>>` groups handles for bulk removal. `remove_environment_collider` uses swap-remove from the layer bucket and then removes from `ColliderSet` and `collider_kinds`, keeping both maps coherent. The TriMesh shape variant (`EnvironmentShape::TriMesh { vertices: Vec<f32>, indices: Vec<u32> }`) is used by the voxel terrain pipeline (§4.8b) to materialise baked chunks as fixed collision geometry.

## Collision Groups

Defined in `crates/simulation_worker/src/physics/collision_groups.rs`. Every collider is assigned an `InteractionGroups(membership, filter)` bitmask pair that controls what it can contact.

### Layer Assignments

| Layer | Membership Bit | Contacts With |
|---|---|---|
| `PLAYER_BODY` | 0x0001 | NPC_BODY, PROJECTILE, SKILL_HITBOX, ENVIRONMENT, TRIGGER, FLIGHT_BLOCKER, PROP_BODY |
| `NPC_BODY` | 0x0002 | PLAYER_BODY, PROJECTILE, SKILL_HITBOX, ENVIRONMENT, FLIGHT_BLOCKER, PROP_BODY |
| `PROJECTILE` | 0x0004 | PLAYER_BODY, NPC_BODY, ENVIRONMENT, PROP_BODY |
| `SKILL_HITBOX` | 0x0008 | PLAYER_BODY, NPC_BODY, SKILL_HURTBOX |
| `SKILL_HURTBOX` | 0x0010 | SKILL_HITBOX only |
| `ENVIRONMENT` | 0x0020 | PLAYER_BODY, NPC_BODY, PROJECTILE, PROP_BODY |
| `TRIGGER` | 0x0040 | PLAYER_BODY only |
| `FLIGHT_BLOCKER` | 0x0080 | PLAYER_BODY, NPC_BODY |
| `PROP_BODY` | 0x0100 | PLAYER_BODY, NPC_BODY, PROJECTILE, ENVIRONMENT, PROP_BODY |

### Specialized Filter Sets

**KCC Movement Groups**: Character controller movement queries see only `ENVIRONMENT + PROP_BODY + FLIGHT_BLOCKER`. Explicitly excludes `PLAYER_BODY` and `NPC_BODY` to prevent capsule stacking (characters standing on heads).

**Targeting Ray Groups**: Rays cast for ability targeting use membership `PLAYER_BODY | NPC_BODY | PROJECTILE | SKILL_HITBOX` and filter against `SKILL_HURTBOX | ENVIRONMENT | PROP_BODY | FLIGHT_BLOCKER`. This means targeting rays pass through character body capsules and hit hurtbox sensors or walls.

### Design Rationale

The hitbox→hurtbox isolation (`SKILL_HITBOX` only contacts `SKILL_HURTBOX`) is the core collision design decision. It means:
- Ability hitboxes never collide with terrain, props, or character capsules.
- All combat damage flows through the sensor overlap path, not through rigid body contacts.
- The `PROJECTILE` collision layer (0x0004) is defined with filter masks covering character bodies, environment, and props — the infrastructure for projectile rigid bodies that collide with walls is present. However, no method to create a projectile body is currently exposed on `PhysicsBackend`. Projectiles in the current implementation use `spawn_world_sensor` and are advanced manually via `set_sensor_position` each tick, bypassing the Rapier integrator entirely.

## PhysicsWorld (RapierWorld)

Implemented in `crates/simulation_worker/src/physics/rapier_world.rs`. This struct owns the full Rapier state and maintains bidirectional entity↔handle mappings.

### Internal State

```
PhysicsWorld {
    pipeline:           PhysicsPipeline,
    params:             IntegrationParameters { dt: 0.05 },
    gravity:            Vector(0.0, -9.81, 0.0),
    islands:            IslandManager,
    broad_phase:        BroadPhaseBvh,
    narrow_phase:       NarrowPhase,
    bodies:             RigidBodySet,
    colliders:          ColliderSet,
    impulse_joints:     ImpulseJointSet,
    multibody_joints:   MultibodyJointSet,
    ccd_solver:         CCDSolver,

    // Game ↔ Rapier handle maps
    entity_to_body:     HashMap<EntityId, RigidBodyHandle>,
    body_to_entity:     HashMap<RigidBodyHandle, EntityId>,
    collider_kinds:     HashMap<ColliderHandle, ColliderKind>,
    sensor_handles:     HashMap<u64, ColliderHandle>,
    world_sensor_owners: HashMap<ColliderHandle, EntityId>,

    // Instance-layer environment colliders (dungeon geometry)
    env_collider_handles:  HashMap<u64, ColliderHandle>,
    env_colliders_by_layer: HashMap<u32, Vec<u64>>,

    // Character body pool — disabled bodies for reuse
    disabled_pool:      Vec<(RigidBodyHandle, EntityKind)>,

    // Per-entity instance layer (mirrors entity_regions[id].layer)
    entity_layers:      HashMap<EntityId, u32>,
    // Per-layer collision policies (dungeon-specific rules)
    layer_policies:     HashMap<u32, LayerCollisionPolicy>,

    // Event collection
    collision_send:     Sender<CollisionEvent>,
    collision_recv:     Receiver<CollisionEvent>,
}
```

The `entity_to_body` / `body_to_entity` pair provides O(1) lookup in both directions. `collider_kinds` tags each collider with a `ColliderKind` enum (`Body`, `Hurtbox`, `Hitbox(execution_id)`, `BlockCone(slot)`) so that Phase 6 can determine what role a collider plays in a contact pair. `sensor_handles` maps the game-level opaque `u64` handle (used by `HitboxStore`) to the Rapier `ColliderHandle` for lifecycle operations.

### Collider `user_data` Encoding

Every collider's `user_data: u128` is stamped with entity metadata so that scene-query predicates and contact resolution can read identity without HashMap lookups:

```
bits  0..31   — layer_id       (u32)   dungeon/instance isolation
bits 32..47   — (unused)       (16b)   future flags
bits 48..50   — collider_kind  (3b)    Body=0, Hurtbox=1, Hitbox=2, BlockCone=3
bits 51..63   — flags          (13b)   future: phased, stealthed, etc.
bits 64..95   — entity_id.0    (u32)   owning entity (0 = environment)
bits 96..127  — reserved       (u32)   expansion
```

**Helpers:** `ud_layer()`, `ud_set_layer()`, `ud_entity_id()`, `ud_set_entity_id()`, `ud_collider_kind()`, `ud_set_kind()`, `ud_stamp()` — all `#[inline(always)]`. `ud_stamp()` is a convenience that combines `ud_set_entity_id` + `ud_set_kind` in one call.

### Instance Layer Isolation

Layer isolation ensures that dungeon instances and the open world do not interfere with each other in physics queries or collision events. It operates at two levels: collider `user_data` bits (checked by Rapier query predicates) and a dense tick-pipeline cache (checked by game logic).

**Layer semantics (strict, since 2026-04-25):** every collider belongs to exactly one layer. Scene-query predicates (`move_character`, `raycast`, `raycast_surface`, `line_of_sight_on_layer`, `cast_to_wall_on_layer`, `sensor_intersections`) use a strict `col_layer == caller_layer` filter — there is no cross-layer fallthrough. Each layer must author its own floor; the open-world layer 0 carries a placeholder cuboid floor stamped `layer = 0` (visible only to layer-0 entities) until the voxel terrain pipeline (plan §4.8b) replaces it. See plan §1.7 for the migration history.

**Collider stamping:** `set_entity_layer()` updates the `entity_layers` HashMap and rewrites the `layer_id` bits in `user_data` of all colliders attached to the entity's rigid body. Called from coordinator callbacks when `entity_layer` DB rows change.

**Dense cache:** The tick pipeline maintains `entity_layer_cache: Vec<u32>` indexed by entity slot for O(1) layer checks in tight loops — AI aggro scans, threat table sanitization, and aim-assist cone filtering all read this cache instead of the HashMap. Team membership is **not** stamped into `user_data` — it lives only in the separate dense `entity_team_cache`.

### Body Construction Patterns

**Kinematic Capsule** (players, NPCs):
- `RigidBodyBuilder::kinematic_position_based()` — server drives position directly; no impulse response.
- Active collision types include `KINEMATIC_KINEMATIC` so that NPC-vs-NPC hitbox detection works.
- Two colliders at spawn: a **body** collider (for KCC wall contacts) and a **hurtbox** sensor (for damage reception). A third collider — the **hitbox** sensor — is added per-ability cast by `add_sensor_to_entity()` and removed when the timeline fires `RemoveHitbox`.
- Capsule dimensions: `half_height = 0.5`, `radius = 0.3` from `physics_constants.rs`.

**`KINEMATIC_KINEMATIC` requirement**: Rapier's default collision type set excludes kinematic↔kinematic pairs. Because all character bodies are kinematic, every collider attached to a character (body, hurtbox, hitbox) must set `active_collision_types` to include `KINEMATIC_KINEMATIC`. Omitting this flag produces zero sensor events, zero contacts, and zero damage — and the failure is silent because unit tests typically use dynamic bodies where the default type set is sufficient. This is the single most common source of "damage doesn't land" regressions in live testing.

**Dynamic Body** (pushable props):
- `RigidBodyBuilder::dynamic()` with `ccd_enabled(true)` — used for pushable props (`spawn_prop_body(pushable=true)`). CCD prevents fast-moving boxes from tunneling through thin environment geometry.
- Hurtbox sensor automatically attached.

> **Projectiles do not use dynamic rigid bodies.** They are created as world-space sensor colliders via `spawn_world_sensor` and advanced manually each tick via `set_sensor_position`, bypassing the Rapier integrator entirely. The `PROJECTILE` collision layer is defined and its filter masks cover character bodies, environment, and props — the infrastructure for projectile rigid bodies exists — but no body-creation path for projectiles is currently exposed on `PhysicsBackend`.

**Prop Body** (crates, barrels):
- `RigidBodyBuilder::dynamic()` if pushable, `::fixed()` otherwise.
- `linear_damping(0.5)`, `angular_damping(0.8)` for smooth deceleration.
- Cuboid shape with `PROP_BODY` collision group.

### Character Controller

Player and NPC movement uses Rapier's `KinematicCharacterController` with these settings:

| Parameter | Value | Effect |
|---|---|---|
| `offset` | `0.02` | Skin distance separating capsule from contacts |
| `autostep.max_height` | `0.15` | Maximum step-up height |
| `autostep.min_width` | `0.2` | Minimum ledge width for step-up |
| `autostep.include_dynamic_bodies` | `false` | No stepping onto props |
| `snap_to_ground` | `0.2` (relative) | Snap distance for slopes/stairs |
| `movement filter` | KCC groups | ENVIRONMENT + PROP_BODY + FLIGHT_BLOCKER only |

The KCC runs in `move_character()`, which returns a `MoveResult { position, grounded }`. Phase 2 (controller update) uses the grounded flag to gate jump state transitions.

### Physics Step Sequence

```rust
// ChannelEventCollector captures events during step
let event_handler = ChannelEventCollector::new(collision_send, contact_force_send);
pipeline.step(
    gravity, &params,
    &mut islands, &mut broad_phase, &mut narrow_phase,
    &mut bodies, &mut colliders,
    &mut impulse_joints, &mut multibody_joints,
    &mut ccd_solver,
    &(),              // no query pipeline update hooks
    &event_handler,   // events → mpsc channel
);
```

After `step()`, the collision events sit in the mpsc channel until `drain_collision_events()` consumes them. Each raw `rapier3d::pipeline::CollisionEvent` is resolved:
1. `collider1` / `collider2` → `ColliderHandle`
2. Handle → parent `RigidBodyHandle` → `EntityId` (or world-sensor owner lookup)
3. Handle → `ColliderKind` metadata
4. Emitted as `game_core::CollisionEvent { entity1, entity2, kind1, kind2, started, is_sensor }`

Events where either entity cannot be resolved are silently discarded (handles from despawned entities).

## Sensor Lifecycle (Hitbox Pipeline)

This is the path most relevant to skill system modifications. Sensors are the detection mechanism for all ability damage.

### Phase 3: Spawn (Logical Declaration)

`skill_dispatch.rs` processes `AbilityAction::SpawnHitbox` from the ability timeline:
```
hitboxes.spawn(execution_id, owner, ability_id, tick, shape, offset, ...)
```
This creates an `ActiveHitbox` record in `HitboxStore` but does **not** create a Rapier collider. The hitbox is `armed = false`.

### Phase 3: Arm (Rapier Sensor Materialization)

When `AbilityAction::ApplyDamageFrame` fires, the dispatch code materializes a Rapier sensor based on targeting mode:

| Targeting Mode | Sensor Type | Rapier Call |
|---|---|---|
| **Ground-target** (Position, non-projectile) | World sensor at target point | `spawn_world_sensor(owner, target_pos, shape)` |
| **Caster-offset** (CasterOffset) | World sensor at caster + facing × offset | `spawn_world_sensor(owner, offset_pos, shape)` |
| **Projectile** (any shape with ProjectileState) | World sensor at origin, moves each tick | `spawn_world_sensor(owner, origin, shape)` + `ProjectileState` init |
| **Entity-parented** (everything else) | Sensor attached to caster body | `spawn_sensor(owner, shape, offset)` |

After materialization: `hitboxes.arm_at_tick(execution_id, handle, current_tick)` sets `armed = true`, stores the `sensor_handle`, and anchors periodic damage timing.

### Phase 3.5: Projectile Movement

For armed projectile hitboxes:
1. Record `prev_position`
2. `position += direction × speed`
3. Check `dist_sq` against `max_range_sq`; remove sensor if exceeded
4. Call `physics.set_sensor_position(handle, new_position)` to update the Rapier collider

### Phase 4: Physics Step

Rapier integrates. Sensors generate `CollisionEvent::Started` / `Stopped` for HITBOX↔HURTBOX overlaps.

### Phase 5: Contact Collection

`drain_collision_events()` → `sim_state.physics.contacts` vector.

### Phase 6: Combat Resolution

Four resolution passes consume the contacts:
1. **`resolve_hits()`** — entity-parented sensors vs hurtboxes
2. **`resolve_projectile_hits()`** — projectile sensors with swept detection
3. **`resolve_compensated_hits()`** — rewind using `TransformHistory` from `lag_compensation.rs`
4. **`resolve_periodic_damage()`** — timed re-damage for DoTs and lingering zones

Each hit passes through `apply_hit_damage()`: tactical state checks (dodge, block, cover), damage multipliers, CC application, threat updates, event emission.

### Phase 3 (Later Timeline Tick): Remove

`AbilityAction::RemoveHitbox` → takes `sensor_handle` from the hitbox record, calls `physics.remove_sensor(handle)`, emits `SkillObjectRemoved` for client cleanup.

## Entity Body Lifecycle

### Spawn

1. Coordinator receives entity insert from SpacetimeDB
2. Entity enters `EntityState::Spawning`
3. `spawn_entity_from_snapshot_with_shape` resolves a `BodyShape` from snapshot/config data and spawns physics immediately (`reuse_or_spawn_character_shaped` for Player/NPC/Boss, `spawn_prop_body_shaped` for Prop)
4. Phase 8 transitions `Spawning → Active`; collision group assignment still follows `EntityKind` (Player → `PLAYER_BODY`, Npc/Boss → `NPC_BODY`)

#### Cave-Aware Y Snap (`resolve_spawn_position`, §4.8b Phase 6)

Before physics spawn, the coordinator calls `SimulationRunner::resolve_spawn_position(advisory, layer)` to find the authoritative Y on the layer's terrain. The algorithm is cave-aware:

1. **Upward probe** — cast up from `advisory` by up to 50 m. A hit means the advisory point is inside an enclosed volume (cave, tunnel, dungeon interior).
2. **Cave path** — if a ceiling is detected above, cast **downward from `advisory`** directly. This bypasses the ceiling and finds the actual floor beneath the spawn point.
3. **Open-terrain path** — if no ceiling is detected, cast downward from `advisory + 200 m` (the "sky cast"). The extra lift forgives imprecise authored Y values on open terrain.
4. **No-hit fallback** — if the ray misses entirely (no terrain on this layer), the advisory position is returned unchanged.

For `resolve_spawn_position`, the resolved Y positions the capsule center at `hit.y + CAPSULE_HALF_HEIGHT + CAPSULE_RADIUS` (standard capsule). For layer-change reconcile paths (`reconcile_entity_to_position`), the runner now uses per-entity capsule dimensions from tracked `BodyShape` when available.

**Design note:** There is no global minimum-Y floor clamp in `move_character` or `set_kinematic_position`. Entities on layers without authored geometry fall indefinitely — each layer owns its own floor.

### Tick-to-Tick Movement

Phase 2 processes movement intents:
- **Standard movement**: `physics.move_character(entity, desired_translation)` → KCC contact resolution → corrected position + grounded flag
- **Teleport abilities**: `physics.set_kinematic_position(entity, target)` or `physics.teleport_entity(entity, target)` — bypasses KCC; no global Y floor clamp. Each layer's authored geometry is the only constraint.
- **Knockback / launch / pull**: arc displacement via `arc_state` on `TacticalState`, integrated by `drive_arc_movement()` through the KCC — same mechanism as jump arcs (`gravity_only: false`)

### Despawn

`force_remove_entities()` (batch) cleanup sequence per entity:
1. Collect all `AbilityExecutionId`s for the entity
2. Remove scheduled timeline actions and cooldowns
3. Remove each hitbox sensor via `physics.remove_sensor(handle)`
4. Clear threat tables, fear references, tactical state
5. `state.remove_entity(idx)` — clears all component arrays including loadout and interactable info
6. For Player/NPC/Boss: `physics.disable_entity(id, kind)` — disables body + colliders, pushes to `disabled_pool` for shaped reuse (shape resolved from tracked runtime metadata)
   For other kinds: `physics.remove_entity(id)` — removes body, cascades to all attached colliders, cleans all handle maps
7. After bulk despawn (>100 entities): `shrink_to_fit()` on HashMaps + `physics.drain_pool(200)` to cap idle pooled bodies

On spawn, `spawn_entity_from_snapshot_with_shape` calls `physics.reuse_or_spawn_character_shaped()` for Player/NPC/Boss. Pool reuse matches on `BodyShape`; if no compatible body is available, it falls back to fresh `add_kinematic_capsule` with that shape's dimensions.

## Tuning Constants

Defined in `crates/game_core/src/physics_constants.rs`:

| Constant | Value | Domain |
|---|---|---|
| `GRAVITY` | `20.0` m/s² | Jump arcs (higher than real-world for game feel) |
| `JUMP_SPEED` | `10.0` m/s | Initial upward velocity |
| `GROUND_PULL` | `4.0` m/s | KCC downward pull when airborne |
| `CAPSULE_HALF_HEIGHT` | `0.5` | Character capsule half-extent |
| `CAPSULE_RADIUS` | `0.3` | Character capsule width |
| `DEFAULT_ABILITY_MAX_RANGE` | `30.0` | Fallback range for abilities without explicit range |
| `DEFAULT_PROJECTILE_SPEED` | `1.0` | Units per tick |
| `INTERACT_RADIUS` | `3.0` | Proximity interaction range (meters) |
| `EVADE_ARRIVE_RADIUS` | `0.5` | NPC evade arrival threshold (meters) |
| `FALL_DAMAGE_THRESHOLD` | `15.0` | Impact speed threshold (m/s) |
| `FALL_DAMAGE_FACTOR` | `5.0` | HP per m/s over threshold |
| `WEAPON_SWAP_COOLDOWN_TICKS` | `20` | ~1 s at 20 Hz |
| `AIM_ASSIST_DOT_WITH_HINT` | `0.985` | cos(~10°) |
| `AIM_ASSIST_DOT_NO_HINT` | `0.966` | cos(~15°) |

Note: Rapier's internal gravity is set to `(0, -9.81, 0)` for dynamic bodies. The `GRAVITY = 20.0` constant is used by the **game-level** jump arc calculation in the controller, not by Rapier's integrator directly.

## Modification Guide

When modifying the skill system or player-world interaction, these are the contact surfaces:

| Change | Files to Touch |
|---|---|
| New hitbox shape (e.g., cone) | `physics_backend.rs` (`SensorShape` enum), `rapier_world.rs` (shape construction in `spawn_sensor` / `spawn_world_sensor`) |
| New collision layer | `collision_groups.rs` (bit assignment + filter updates for all affected layers) |
| New body type | `physics_backend.rs` (trait method), `rapier_world.rs` (implementation) |
| Change character dimensions | `physics_constants.rs` (`CAPSULE_*`), verify KCC autostep still works |
| New scene query (e.g., sphere overlap) | `physics_backend.rs` (trait method), `rapier_world.rs` (Rapier `QueryPipeline` call) |
| New ability targeting mode | `skill_dispatch.rs` (sensor materialization branch), possibly `collision_groups.rs` if new layers needed |
| Change projectile behavior | `tick_pipeline/combat.rs` (`phase_projectile_movement`), `hitbox.rs` (`ProjectileState`) |
| Add environmental interaction | `collision_groups.rs` (ensure `ENVIRONMENT` or `PROP_BODY` filter includes new layer), `rapier_world.rs` (body construction) |
| Toggle gate collider (interactable) | Controller Phase 2 calls `physics.set_collider_enabled(gate_handle, enabled)` via the `PhysicsBackend` trait to open/close dungeon gates when a linked switch is toggled |

---

## See also

- [Lag Compensation](lag_compensation.md) — server-side position rewind using Parry primitives
- [Tick Pipeline](simulation_worker_tick_pipeline.md) — phase execution model that drives physics
- [Instancing & Dungeons](instancing_and_dungeons.md) — environment collider lifecycle for dungeon geometry
- [Glossary — Rapier & Parry](glossary.md#rapier--parry) — quick term definitions
