# Hitbox & Sensor System

## Purpose & Role

The hitbox system governs how ability damage reaches targets. It connects the ability timeline (Phase 3 — scheduled actions) to the combat resolution pipeline (Phase 6 — damage application) through Rapier sensor colliders. The system must handle:

- **Instant melee/AoE** — entity-parented sensors resolved via Rapier contact events.
- **Projectiles** — world-space sensors moved each tick, resolved via manual Parry swept collision to prevent tunneling.
- **Lag-compensated hits** — body-attached sensors tested against historical target positions from the `TransformHistory` ring buffer.
- **Persistent area effects** — periodic re-damage for lingering hazards, with live sensor overlap queries to catch stationary targets.

Source: `crates/game_core/src/combat/hitbox.rs` (ActiveHitbox, HitboxStore), `crates/simulation_worker/src/tick_pipeline/combat.rs` (Phase 6 resolution), `crates/simulation_worker/src/tick_pipeline/skill_dispatch.rs` (sensor creation in Phase 3).

Encounter gameplay volumes also use world sensors, but they are not damaging hitboxes. They sync occupancy in Phase 7.5a and feed encounter rules/mechanics in Phase 7.5b. In addition to filled sphere/capsule volumes, encounter volumes support `Ring { inner_radius, outer_radius, half_height }` for distance-band mechanics such as Manaya's Core; the physics sensor uses the outer radius and the worker filters out too-close occupants before emitting volume edges.

Encounter volumes are authoritative sampling surfaces, not client visuals. If players need to see an incoming ring, author an `EncounterCue` alongside the volume. The cue can share the same ring dimensions, while the volume remains the server-side occupancy source used by rules such as `OccupancyCmp` and `VolumeOccupantsExactlyOneOf`.

## Core Types

### ActiveHitbox

Each accepted `UseAbility` cast produces an `AbilityExecutionId` (monotonically increasing `u64`) and eventually an `ActiveHitbox` stored in the `HitboxStore`:

```rust
struct ActiveHitbox {
    // ── Identity ──
    execution_id: AbilityExecutionId,    // unique cast ID (mirrors map key)
    owner: EntityId,                      // caster for attribution
    ability_id: u32,                      // for damage lookup
    spawned_at: TickId,                   // creation tick

    // ── Geometry ──
    shape: SkillShape,                    // collision shape type
    offset: Vec3f,                        // entity-local offset for sensor origin

    // ── Sensor lifecycle ──
    armed: bool,                          // true once Rapier sensor exists
    sensor_handle: Option<u64>,           // opaque physics handle (None until armed)

    // ── Hit tracking ──
    already_hit: HashSet<EntityId>,       // single-hit dedup set
    allow_reentry: bool,                  // if true, exiting clears already_hit entry
    overlapping: HashSet<EntityId>,       // current occupants (for periodic damage)

    // ── Lag compensation ──
    rewind_ticks: u32,                    // ticks to rewind (0 = none)
    max_rewind_ticks: Option<u32>,        // per-ability cap (falls back to global)

    // ── Periodic damage ──
    damage_interval_ticks: u32,           // 0 = single-hit, >0 = periodic re-damage
    last_damage_tick: TickId,             // initialized to arm tick

    // ── World sensor flags ──
    world_sensor: bool,                   // true = detached world-space sensor
    projectile: Option<ProjectileState>,  // travel state for moving projectiles
    pierce: bool,                         // true = pass through (hit all in path)
}
```

### ProjectileState

```rust
struct ProjectileState {
    position: Vec3f,       // current world position
    prev_position: Vec3f,  // position before this tick's movement (for swept collision)
    direction: Vec3f,      // normalized XZ travel direction
    speed: f32,            // units per tick
    max_range_sq: f32,     // squared distance cap from origin
    origin: Vec3f,         // spawn point for range check
}
```

### SkillShape

```rust
enum SkillShape {
    Sphere,       // point-blank AoE
    Cone,         // frontal attacks, blocks
    CapsuleSweep, // melee slashes
    Projectile,   // ranged skills
    LineSweep,    // line-based attacks
    HazardZone,   // persistent ground effects
}
```

### AbilityExecutionId

Globally monotonic within a worker session. Two casts of the same ability by the same entity produce **distinct** IDs and can coexist simultaneously in the `HitboxStore`.

## Hitbox Lifecycle

A hitbox progresses through three stages, driven by ability timeline actions in Phase 3:

```mermaid
flowchart LR
    A[SpawnHitbox] -->|"logical only\n(no Rapier sensor)"| B[Unarmed]
    B --> C[ApplyDamageFrame]
    C -->|"Rapier sensor created\n(armed=true)"| D[Armed]
    D --> E[RemoveHitbox]
    E -->|"sensor destroyed\n(emit SkillObjectRemoved)"| F[Removed]
```

| Stage | `armed` | `sensor_handle` | In Physics? | Resolves Hits? |
|---|---|---|---|---|
| **Unarmed** | `false` | `None` | No | No |
| **Armed** | `true` | `Some(handle)` | Yes | Yes |
| **Removed** | — | — | No | No |

### Sensor Creation (ApplyDamageFrame)

When `ApplyDamageFrame` fires, the sensor type depends on targeting mode:

| Targeting Mode | Physics Call | Sensor Type | Movement |
|---|---|---|---|
| **Melee / PBAoE** (entity target or none) | `spawn_sensor(entity, shape, offset, kind)` | Entity-parented | Moves with caster |
| **Ground Target** (Position + non-Projectile) | `spawn_world_sensor(point, shape, kind, owner)` | World-space, stationary | Fixed at target position |
| **Caster Offset** (no target position) | `spawn_world_sensor(origin + facing × offset, ...)` | World-space, stationary | Fixed relative to cast-time origin |
| **Projectile** (Projectile shape) | `spawn_world_sensor(origin, shape, kind, owner)` | World-space, moving | Moved via `set_sensor_position` each tick |

### Sensor Cleanup

Sensors are destroyed in three scenarios:
1. **`RemoveHitbox` action** (Phase 3) — normal timeline expiry.
2. **`force_remove_entities`** (Phase 8b) — caster dies or despawns; all owned hitboxes and sensors are batch-removed.
3. **Projectile hit** (Phase 6) — non-pierce projectile consumed on first hit.

**Symmetry invariant:** `spawn_contact_hitbox` writes three stores on the success path (physics sensor, `executions`, `hitboxes`). If `arm_at_tick` returns `false` (missing or already-armed ID), the failure branch cleans all three: `physics.remove_sensor`, `executions.remove`, and `hitboxes.remove`. Without the `hitboxes.remove`, the unarmed `ActiveHitbox` row (armed=false, sensor_handle=None) would leak permanently — it is not reachable via `executions.active_ids()` after the execution context is removed, so `force_remove_entities` would never collect it.

## Phase 6: Four-Pass Hit Resolution

Combat resolution runs four passes in fixed order. All passes share the same `apply_hit_damage` pipeline for damage, threat, events, and CC application.

**Healing branch.** When the resolved `HitEffectSpec.heal_amount > 0` and the target survives the `target_filter` check (`Friendly` requires same non-zero team), `apply_hit_damage` forks before the damage pipeline: it scales `heal_amount` by `charge_mult * damage_out_mult`, calls `HealthStore::apply_healing` (clamped to `max_hp`), emits `Healed { amount, source }` only when the actually-applied amount is > 0, applies any `on_hit_buffs` (so HoT regen still works), emits `SkillHit`, and returns. The heal path skips dodge/block/cover routing, CC application, sleep-break, threat addition, `last_damage_source` updates, and `on_contact` follow-ups. Healer aggro is intentionally deferred (see plan §3.4).

```mermaid
flowchart TD
    A[rebuild_cover_blockers] --> B[Pass 1: resolve_hits]
    B --> C[Pass 2: resolve_projectile_hits]
    C --> D[Pass 3: resolve_compensated_hits]
    D --> E[Pass 4: resolve_periodic_damage]
```

### Pass 1: Instant Hits (`resolve_hits`)

**Source:** Rapier contact events (Started/Stopped) from physics step.

Processes sensor contacts where a `Hitbox` collider overlaps a `Body` or `Hurtbox` collider. Each contact is normalized so the acting (hitbox) collider is always first.

**Filters:**
- Skip self-hits (`attacker == target`)
- Skip cross-layer contacts (instance isolation)
- Skip projectile hitboxes (handled by Pass 2)
- Skip body-attached hitboxes with `rewind_ticks > 0` (handled by Pass 3)
- Dedup via `already_hit` set

**Also processes `Stopped` events:** clears `already_hit` for reentry-capable hitboxes and removes targets from `overlapping` set.

**Periodic sync:** After contact processing, `sync_periodic_hitbox_overlaps()` queries `sensor_intersections(handle)` for all periodic hitboxes to refresh the occupant set. This fixes edge cases where Rapier's edge-triggered events miss:
- Targets spawned inside an existing sensor
- Stationary targets that never generated a transition event

### Pass 2: Projectile Hits (`resolve_projectile_hits`)

**Source:** Manual Parry swept collision (`swept_shapes_intersect`) — not Rapier contacts.

Rapier contacts are unreliable for projectiles because `set_translation` teleports the sensor with no swept volume. A fast projectile could skip past a small hurtbox between ticks. Instead, this pass tests the full displacement from `prev_position` to `position` each tick using Parry `swept_shapes_intersect`.

**Filters:** Same as Pass 1 (self-hit, layer, dedup).

**Pierce behavior:**
- `pierce = false` (default): projectile removed on first hit. Sensor destroyed, `SkillObjectRemoved` + `HitboxRemoved` events emitted.
- `pierce = true`: projectile continues through all targets in path. `already_hit` prevents double-hits on the same target.

### Pass 3: Lag-Compensated Hits (`resolve_compensated_hits`)

**Source:** Manual Parry static intersection (`shapes_intersect`) against historical positions from `TransformHistory`.

Runs for armed hitboxes where `rewind_ticks > 0` and `world_sensor == false`. World-space sensors (ground targets, hazards) keep their authoritative world pose and are excluded — they resolve through their actual Rapier sensor in Pass 1.

**Rewind depth:**
```
effective_rewind = min(rewind_ticks, max_rewind_ticks.unwrap_or(global_max), global_max)
```

Where `global_max_rewind_ticks = 4` (200 ms at 20 Hz tick rate).

**Process:**
1. Compute hitbox world position from attacker's current transform + offset.
2. Query `transform_history.get_snapshot(current_tick - effective_rewind)`.
3. Test hitbox shape against each entity's **historical** position.
4. Emit `CompensationApplied` event on each confirmed hit.
5. Route through `apply_hit_damage(compensated=true)`.

### Pass 4: Periodic Damage (`resolve_periodic_damage`)

**Source:** `overlapping` set maintained by Pass 1 + periodic sync.

For hitboxes with `damage_interval_ticks > 0`, checks whether enough ticks have elapsed since `last_damage_tick`. If so:
1. Clears `already_hit` for each overlapping target (allows re-damage).
2. Calls `record_hit` + `apply_hit_damage` for each.
3. Updates `last_damage_tick`.

This powers lingering area effects like HazardZone ground fires.

## Hit Dedup: `already_hit` System

Every hit pass checks `already_hit` before applying damage. The behavior depends on hitbox configuration:

| Config | On Contact | On Exit | On Periodic Tick |
|---|---|---|---|
| `allow_reentry=false`, `damage_interval=0` | Insert → damage once | No-op | N/A |
| `allow_reentry=true`, `damage_interval=0` | Insert → damage | Remove → can re-damage on re-entry | N/A |
| `allow_reentry=false`, `damage_interval>0` | Insert → damage | No-op | Clear + re-insert → re-damage at interval |

**Invariant:** No entity is ever damaged twice by the same hitbox in the same tick, regardless of how many passes confirm a hit. The `already_hit` set is shared across all four passes.

## Sensor Categories

| Category | Example | Rapier Object | Movement | Hit Pass |
|---|---|---|---|---|
| **Entity-parented** | Melee slash, PBAoE | Collider attached to kinematic body | Follows caster | Pass 1 (contacts) or Pass 3 (compensated) |
| **World-space stationary** | Ground-target AoE, HazardZone | Parentless sensor collider | Fixed | Pass 1 (contacts) + Pass 4 (periodic) |
| **World-space projectile** | Fireball, arrow | Parentless sensor collider | `set_sensor_position` each tick | Pass 2 (swept collision) |
| **Encounter volume** | Safe zone, arena ring, Manaya distance band | Parentless sensor collider tagged as `Volume` | Fixed or `FollowBoss` | Phase 7.5a occupancy sync, not Phase 6 damage |

Ring volumes classify occupants by horizontal distance from the anchor. A player inside the arena but outside every listed ring fails an exact-one placement rule; a player overlapping multiple authored member volumes also fails. `FollowBoss` volumes are sampled against the boss transform on the boss layer, so instanced dungeon rings do not bleed into layer `0` or another party's layer.

## Constants

| Constant | Value | Location |
|---|---|---|
| `global_max_rewind_ticks` | 4 ticks (200 ms at 20 Hz) | `TickConfig::default()` |
| `DEFAULT_PROJECTILE_SPEED` | 1.0 units/tick (20 units/sec) | `physics_constants.rs` |
| `DEFAULT_ABILITY_MAX_RANGE` | 30.0 units | `physics_constants.rs` |
| `CAPSULE_HALF_HEIGHT` | 0.5 m | `physics_constants.rs` |
| `CAPSULE_RADIUS` | 0.3 m | `physics_constants.rs` |

## Cleanup on Entity Death

When an entity dies (Phase 8b), `force_remove_entities` performs batch cleanup:
1. Collects all `AbilityExecutionId`s owned by the dead caster.
2. Removes scheduled actions from those executions.
3. Takes `sensor_handle` from each hitbox and calls `physics.remove_sensor(handle)`.
4. Removes hitbox and execution context entries.
5. Emits `SkillObjectRemoved` for world-space sensors so clients despawn visuals.

## Testing

Integration tests cover:
- Hit dedup (single-hit, reentry, periodic re-damage intervals)
- Projectile pierce vs. single-target consumption
- Lag-compensated hit detection against historical snapshots
- Sensor lifecycle (arm, remove, cleanup on death)
- Layer isolation (cross-layer hits rejected)
- Cover system interaction with `apply_hit_damage`

See [Testing](testing.md) and `crates/simulation_worker/src/tick_pipeline/tests.rs`.

## See Also

- [Tick Pipeline](simulation_worker_tick_pipeline.md) — Phase ordering (Phase 3 dispatches actions, Phase 6 resolves combat)
- [Lag Compensation](lag_compensation.md) — `TransformHistory`, rewind depth, Parry shape tests
- [Physics & Rapier Integration](physics_rapier_integration.md) — Sensor creation, collision layers, contact events
- [NPC AI & Threat](npc_ai_and_threat.md) — Threat generated from `apply_hit_damage`
