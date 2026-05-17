# Lag Compensation

## Purpose & Role

The `lag_compensation` module solves a specific spatial problem: at 20 Hz with 100ms RTT, the server's current entity positions are ~2 ticks ahead of what the client rendered when the player pressed a button. Without compensation, a hit that looked clean on the client's screen misses on the server because the target has moved since then.

This module provides server-side position rewind. It records entity positions each tick, computes how far back to look based on the client's reported observed tick, and runs standalone shape intersection tests against historical positions. The result is that high-latency players land hits that were visually correct on their screen, within bounded limits.

It does not modify physics state or interact with Rapier's spatial index. It is a read-only query system built on Parry primitives.

## Architecture

The module lives in `simulation_worker/src/lag_compensation.rs` and participates in four pipeline phases without owning any of them:

```
Phase 10 (commit) ──→ TransformHistory.record(tick, all positions)
Phase 2  (controller) ──→ compute_rewind_ticks(current_tick, client_observed_tick, global_max)
Phase 3  (skill dispatch) ──→ ActiveHitbox.rewind_ticks = execution_context.rewind_ticks
Phase 6  (combat) ──→ resolve_compensated_hits(): Parry intersection vs historical positions
```

The data flows in one direction: positions are recorded at the end of each tick, consumed as historical lookups during combat resolution of a later tick. The module exports functions; it does not own pipeline state or hold mutable references to `SimState`.

```mermaid
flowchart TD
  Record["Phase 10: record()"] --> History["TransformHistory\n(ring buffer, 9 snapshots)"]
  Intent["Phase 2: client_observed_tick"] --> Compute["compute_rewind_ticks()"]
  Compute --> ExecCtx["AbilityExecutionContext.rewind_ticks"]
  ExecCtx --> Hitbox["Phase 3: ActiveHitbox.rewind_ticks"]
  Hitbox --> Resolve["Phase 6: resolve_compensated_hits()"]
  History --> Resolve
  Resolve --> Damage["apply_hit_damage()"]
  Resolve --> Event["CompensationApplied event"]
```

## Core Types

### TransformSnapshot

A per-tick position record. Stores `(EntityId, Vec3f)` pairs for every active entity at the time of recording, plus a spatial bin index for broadphase candidate lookup.

Spatial binning uses a 2D XZ grid with `SNAPSHOT_CELL_SIZE = 4.0` meter cells. The `nearby_positions(center, radius)` method returns all entities in cells intersecting the query circle. This avoids iterating all entities when only a few are near the hitbox.

### TransformHistory

A ring buffer of `TransformSnapshot` entries. Capacity is `MAX_HISTORY_TICKS + 1 = 9` snapshots (~400ms at 20 Hz). FIFO eviction on each `record()` call.

`get_snapshot(tick)` walks from newest to oldest and returns the first snapshot with `tick ≤ requested`. This handles the common case where the exact tick is present and gracefully falls back to the nearest older snapshot if one was missed.

`get_position(tick, entity_id)` is a convenience wrapper that looks up a single entity's position in the nearest snapshot. Used outside the hot path (diagnostics, debug).

## Hit Detection Pipeline

Phase 6 runs four hit-resolution passes in order:

| Pass | Method | Shapes | Lag Comp? |
|------|--------|--------|-----------|
| 1 | `resolve_hits()` | Contact events from Rapier (sensor ↔ hurtbox) | Skipped if `rewind_ticks > 0` |
| 2 | `resolve_projectile_hits()` | Parry `cast_shapes` swept sphere | Yes when `effective_rewind > 0` (target rewind only); spatial-bin broadphase always on |
| 3 | `resolve_compensated_hits()` | Parry `intersection_test` vs historical snapshot | Yes |
| 4 | `resolve_periodic_damage()` | Re-hit overlapping entities at interval | No — uses current contacts |

### Projectile pass (pass 2) specifics

`resolve_projectile_hits` shares the same three-layer rewind clamp as the compensated pass (per-intent `rewind_ticks` → `AbilityData.max_rewind_ticks` → `module_config.global_max_rewind_ticks`). When `effective_rewind > 0`, target hurtbox positions are sourced from `transform_history.get_snapshot(current_tick - effective_rewind)`; otherwise an ad-hoc live `TransformSnapshot` is built once for the pass. Either way, broadphase candidate filtering goes through `TransformSnapshot::nearby_positions` (XZ spatial bins), replacing the previous linear `state.entities` scan. The projectile body stays at its live swept segment (`prev_pos → curr_pos`) — only the *target* is rewound, matching the compensated-pass model. `CompensationApplied` is emitted only when `effective_rewind > 0`. Set `max_rewind_ticks: Some(0)` on an ability to opt out of rewind while keeping the broadphase win.

### Compensated pass eligibility

A hitbox enters the compensated pass if all four conditions are true:

```rust
hb.armed && hb.rewind_ticks > 0 && !hb.world_sensor && hb.projectile.is_none()
```

- **Armed**: sensor has been materialized by `ApplyDamageFrame`.
- **Rewind > 0**: the caster's client reported a tick delta (nonzero latency).
- **Not world sensor**: ground-placed hitboxes (HazardZone, CasterOffset) have fixed world positions. The compensated pass reconstructs position from `caster_pos + rotated(offset)`, which doesn't apply to world sensors.
- **Not projectile**: projectiles have their own swept detection path.

Eligible shapes: Sphere, Cone, CapsuleSweep, LineSweep — when entity-attached.

### Hitbox position reconstruction

The compensated pass does not look up the hitbox's own historical position. It computes the hitbox's world position from the **caster's current** position and facing:

```
hitbox_pos = attacker_pos + rotate_y(offset, facing_yaw)
```

This means compensation only rewinds the *target*, not the attacker. The attacker's hitbox is tested at its live position; the target's hurtbox is tested at where they were when the attacker's client saw them.

This is the standard "favor the shooter" model used by most competitive action games. Rewinding the attacker as well (testing from the cast-time position) would cause hits to land from positions that don't match any player's current visual state.

### Rewind capping

The effective rewind applied to each hitbox is clamped three ways:

```rust
let effective_rewind = rewind_ticks
    .min(max_rewind_override.unwrap_or(global_max))
    .min(global_max);
```

1. **`TickConfig.global_max_rewind_ticks`** (default 4 = 200ms): server-wide ceiling, tunable without recompile.
2. **`AbilityData.max_rewind_ticks: Option<u32>`**: optional per-ability override. Sniper-type skills can rewind further; melee AoE can rewind less.
3. **`compute_rewind_ticks` clamp**: the initial computation from `client_observed_tick` already clamps to `global_max`.

If `effective_rewind` is 0 after capping, the hitbox is skipped entirely.

### Candidate filtering

For each compensated hitbox, the pass:

1. Computes `rewind_tick = current_tick - effective_rewind`.
2. Looks up the snapshot closest to `rewind_tick` via `TransformHistory.get_snapshot()`.
3. Queries spatial bins via `snapshot.nearby_positions(hitbox_pos, candidate_radius)`.
4. Tests each candidate with `shapes_intersect(hitbox_shape, hitbox_pos, historical_pos)`.
5. Checks dedup via `HitboxStore::has_hit` and `record_hit` (shared with contact and projectile passes).
6. On confirmed hit: pushes to `confirmed_hits` for deferred damage application.

Damage is applied in a second loop to avoid borrow conflicts. Each confirmed hit emits a `CompensationApplied { source, ability_id, rewind_ticks }` event before `apply_hit_damage`, providing observability for replay debugging and latency analytics.

## Why Not Rewind Rapier Bodies?

Rapier's broad-phase BVH is not incrementally updated when a kinematic body is teleported. Calling `set_translation()` moves the collider, but the spatial partition remains stale until the next `step()` call. Rebuilding the BVH is O(N) — prohibitive when multiple compensated hitboxes are live in the same tick.

Parry's standalone `intersection_test` takes two positioned shapes and returns a bool in O(1). For ≤200 entities and ≤10 compensated hitboxes per tick, the total cost is ~50µs — negligible against the 50ms tick budget.

This also means the compensated pass has **zero side effects** on the physics world. No body positions are perturbed, no contacts are generated, and no state needs to be restored after the pass.

## Constants

| Constant | Value | Meaning |
|----------|-------|---------|
| `MAX_REWIND_TICKS` | 4 | Hard ceiling: 200ms at 20 Hz |
| `MAX_HISTORY_TICKS` | 8 | Ring buffer depth: ~400ms retention |
| `SNAPSHOT_CELL_SIZE` | 4.0 | Spatial bin grid size (meters) |
| `HURTBOX_HALF_HEIGHT` | 0.5 | Legacy fallback capsule half-height |
| `HURTBOX_RADIUS` | 0.3 | Legacy fallback capsule radius |

## Shape Intersection Functions

| Function | Purpose |
|----------|---------|
| `shapes_intersect(hitbox_shape, hitbox_world_pos, hurtbox_shape, hurtbox_world_pos)` | Static Parry intersection test. Used by compensated and projectile passes. |
| `swept_shapes_intersect(hitbox_shape, prev_pos, curr_pos, hurtbox_shape, hurtbox_world_pos)` | Parry `cast_shapes` linear sweep. Used by projectile pass to prevent tunneling. |
| `hitbox_world_position(attacker_pos, facing, offset)` | Facing-rotated entity-local offset → world position. |
| `hitbox_sensor_shape(SkillShape)` | Convert ability shape enum to Parry sensor shape. Mirrors `skill_shape_to_sensor`. |
| `hitbox_candidate_radius(SensorShape)` | Conservative broadphase radius for spatial bin query (includes `BodyShape::max_hurtbox_radius()`). |
| `hurtbox_sensor_shape()` | Legacy default hurtbox capsule for untracked entities/tests. |
| `BodyShape::hurtbox_sensor_shape()` | Per-entity hurtbox shape mapping used by runtime lag-comp call sites. |
| `compute_rewind_ticks(current, observed, global_max)` | Intent tick delta → clamped rewind depth. Returns 0 for legacy/local clients (`observed == 0`). |

## Exclusions and Their Rationale

| Hitbox type | Lag comp? | Why |
|-------------|-----------|-----|
| Entity-attached (melee, cone, line) | Yes | Hitbox position is caster-relative; reconstruction works |
| Projectile | Yes (target rewind only) | Swept segment stays live; targets sampled from `TransformHistory` when `effective_rewind > 0` |
| World sensor (GroundTarget) | No | Fixed world position; `caster_pos + offset` reconstruction is meaningless |
| World sensor (CasterOffset) | No | Spawned at cast-time world position; doesn't track caster |
| HazardZone | No | Persistent ground AoE; targets walk into it over many ticks |

If ground-target lag comp becomes necessary (fast snap-placement abilities), the path is straightforward: skip the `hitbox_world_position` call, use the sensor's stored world position directly, and test targets against historical snapshot positions. The rest of the pipeline (snapshot lookup, Parry intersection, dedup) works unchanged. Orbital skills (future) similarly don't need compensation — their multi-tick lifetime means targets are hit within half a revolution regardless of latency.

## Testing

The module carries 18 unit tests in `lag_compensation.rs`:

- **Rewind computation** (5 tests): zero observed, normal delta, clamped to max, future observed, custom global max.
- **TransformHistory lifecycle** (4 tests): record and retrieve, nearest-older fallback, FIFO eviction, empty buffer.
- **Spatial binning** (1 test): cross-cell candidate lookup.
- **Shape intersection** (3 tests): sphere-capsule overlap, miss at distance, capsule-capsule.
- **Hitbox world position** (3 tests): zero offset passthrough, forward offset rotation, diagonal offset.
- **Swept projectile collision** (2 tests): tunneling detection, near-miss.

Integration coverage for the compensated pass is in `tick_pipeline/tests.rs` — abilities with nonzero `rewind_ticks` are tested end-to-end through the full pipeline.

## Dependencies & Constraints

- Depends on `rapier3d::parry` for shape intersection and swept cast primitives.
- Depends on `game_core` for `SkillShape` and `SensorShape`.
- Depends on `game_protocol` for `EntityId`, `TickId`, and `Vec3f`.
- Must stay in sync with `skill_shape_to_sensor` in `tick_pipeline/mod.rs` — the shape mapping is duplicated to avoid a circular dependency.
- Runtime call sites should pass per-target hurtbox shapes derived from tracked `BodyShape`; `HURTBOX_*` constants are legacy fallback values (matching the default Npc/Player capsule).
- The module is deterministic: given the same history buffer and the same hitbox parameters, it produces the same intersection results. No randomness, no frame-rate coupling.

---

## See also

- [Tick Pipeline](simulation_worker_tick_pipeline.md) — Phase 6 invokes the lag compensation pass
- [Physics & Rapier Integration](physics_rapier_integration.md) — the Rapier/Parry primitives used for shape intersection
- [Game Core Simulation Model](game_core_simulation_model.md) — `SkillShape` and `SensorShape` definitions
