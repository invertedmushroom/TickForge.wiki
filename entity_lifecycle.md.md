# Entity Lifecycle

## Purpose & Role

The entity lifecycle system governs how entities are born, become active, get marked for removal, and are finally cleaned up. It solves three problems simultaneously:

1. **Deterministic ordering** — spawn, activation, and removal happen at well-defined points in the tick pipeline so that no phase sees a half-initialized or half-destroyed entity.
2. **Memory efficiency** — dense component arrays are bounded by concurrent entity count, not lifetime churn, through slot reuse with generational indexing.
3. **Physics pooling** — Rapier rigid body + collider creation is expensive; character bodies are disabled-and-pooled rather than destroyed, then re-enabled on respawn.

Source: `crates/game_core/src/entity/` (lifecycle model, EntityStore, EntityIndex), `crates/game_core/src/sim_state.rs` (spawn/activate/remove orchestration), `crates/simulation_worker/src/tick_pipeline/finalization.rs` (Phase 8b despawn cascade), `crates/simulation_worker/src/tick_pipeline/mod.rs` (`force_remove_entities`).

## The 4-State Model

```
Spawning  →  Active  →  DespawnPending  →  Removed
```

```rust
enum EntityState {
    Spawning,       // physics body being created; 1-tick initialization window
    Active,         // fully simulated
    DespawnPending, // marked for cleanup at end of tick; inert
    Removed,        // terminal; slot freed for reuse, DB row persists for client
}
```

| State | Simulated? | In Views? | Duration |
|---|---|---|---|
| **Spawning** | No | No | Exactly 1 tick (auto-activated in Phase 8b) |
| **Active** | Yes | Yes | Until death or explicit despawn |
| **DespawnPending** | No | No | Until removed (same tick or staggered) |
| **Removed** | No | No | Terminal — slot recycled immediately |

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Spawning : coordinator on_insert
    Spawning --> Active : Phase 8b\n(1-tick window)
    Active --> DespawnPending : mark_despawn\n(death / force-remove)
    DespawnPending --> Removed : Phase 8b\nforce_remove_entities
    Removed --> [*] : slot → free_list\n(reused on next spawn)
```

### Why a Spawning State?

Physics body creation (`spawn_character_body` or `reuse_or_spawn_character`) happens during the tick that receives the spawn command (from the coordinator's `spawn_entity_from_snapshot`). The entity starts in Spawning so that the current tick's combat, AI, and movement phases do not process it before its physics body exists and its components are fully initialized. Phase 8b at the end of the same tick transitions all Spawning entities to Active. This is a 1-tick initialization window.

### Why DespawnPending Instead of Immediate Removal?

Removing an entity mid-tick would invalidate indices held by later phases. Instead, `mark_despawn` sets the state to DespawnPending — the entity becomes inert (filtered from all views and simulation loops) but its slot remains valid until Phase 8b performs the batch teardown. This also allows the commit builder to include the terminal state update so clients see the entity transition to Removed.

## Entity Kinds

```rust
enum EntityKind {
    Player,
    Npc,
    Projectile,
    Hazard,
    Boss,
    Prop,
}
```

Kind determines:
- **Collision layer assignment** — Player gets `PLAYER_BODY`, NPC/Boss get `NPC_BODY`, etc.
- **AI components** — only NPC/Boss get threat tables, `NpcAiState`, and AI SparseSet fields at spawn.
- **Physics pooling** — Player/NPC/Boss bodies are pooled; Projectile/Hazard/Prop are fully destroyed.
- **Tactical defaults** — Boss entities get `dr_immune = true` (immune to diminishing returns on CC).

## EntityStore & Generational Indexing

### EntityIndex

```rust
struct EntityIndex {
    slot: u32,       // raw offset into dense component arrays
    generation: u32, // incremented on each slot reuse
}
```

All component arrays (health, buffs, tactical, stats, etc.) are indexed by `EntityIndex.slot` for O(1) access. The generation counter prevents stale-index bugs: if code holds an `EntityIndex` from a previous entity that occupied the same slot, the generation mismatch is caught by debug assertions in `activate`, `mark_despawn`, and `mark_removed`.

### EntityStore

```rust
struct EntityStore {
    id_to_index: HashMap<EntityId, EntityIndex>,  // lookup by network ID
    index_to_id: Vec<EntityId>,                    // reverse mapping
    kinds:       Vec<EntityKind>,                  // parallel dense arrays ↓
    states:      Vec<EntityState>,
    spawned_at:  Vec<TickId>,
    generations: Vec<u32>,                         // per-slot generation counter
    free_list:   Vec<u32>,                         // recycled slot indices
}
```

**Slot allocation** (`spawn`):
1. Pop from `free_list` if available → increment generation, overwrite arrays at that slot. Returns `(idx, reused: true)`.
2. Otherwise append to all vectors → generation starts at 0. Returns `(idx, reused: false)`.

**State transitions** are single methods with generation guards:
- `activate(idx)` — Spawning → Active
- `mark_despawn(idx)` — Active → DespawnPending
- `mark_removed(idx)` — DespawnPending → Removed, drops `id_to_index` entry, pushes slot to `free_list`

## Spawn Flow

`SimState::spawn_entity(id, kind, tick, max_hp) -> EntityIndex`:

```mermaid
flowchart TD
    A[spawn_entity called] --> B{Slot reused?}
    B -->|Yes| C[Clear all sparse components from previous occupant]
    B -->|No| D[Push new slots to all component arrays]
    C --> E[Reset health, status, tactical to defaults]
    D --> E
    E --> F{NPC or Boss?}
    F -->|Yes| G[Insert ThreatTable, npc_ai=Idle, ability_ids=1]
    F -->|No| H[No AI components]
    G --> I[Compute initial StatBlock]
    H --> I
    I --> J[Return EntityIndex]
```

**Components cleared on slot reuse** (9 sparse + 4 dense/resets):
- `threat_tables`, `loadouts`, `npc_ai`, `home_positions`, `npc_ability_ids`, `npc_passive`, `npc_no_chase`, `npc_leash_radius`, `npc_aggro_radius` (all SparseSet removes)
- `tactical` reset to `TacticalState::default()`
- `health` reset via `reset(idx, max_hp)`
- `status` cleared and marked dirty
- `stats` recomputed via `StatBlock::compute`

This ensures no data from a previous entity leaks into a reused slot — verified by integration tests (`slot_reuse_clears_all_sparse_components`, `slot_reuse_npc_to_npc_resets_sparse_to_defaults`).

## Despawn & Removal Flow

### Phase 8b Finalization

The despawn cascade runs in Phase 8b (`phase_state_finalization`), after all combat, AI, and status effects have resolved:

```mermaid
flowchart TD
    A[Phase 8b starts] --> B[Drain pending_heals from Phase 7]
    B --> C["Find dead entities: Active + hp ≤ 0 + not Prop"]
    C --> D[mark_despawn each dead entity]
    D --> E[Emit EntityDied + forward to encounter bus]
    E --> E2["push_death_zone_counter per Npc/Boss death"]
    E2 --> E3["push_player_death_state per Player death"]
    E3 --> F[Collect all DespawnPending entities]
    F --> G{Count > MAX_REMOVALS_PER_TICK?}
    G -->|Yes| H[Take first 500, rest stay DespawnPending]
    G -->|No| I[Take all]
    H --> J[Emit EntityDespawned events]
    I --> J
    J --> K[force_remove_entities batch]
    K --> K2[Expire buffs + clear CC flags for expired debuffs]
    K2 --> K3[DoT damage pass — apply all ticked DoT buffs]
    K3 --> K4["Second death check: entities killed by DoT this tick"]
    K4 --> K5[force_remove_entities for DoT-killed entities]
    K5 --> K6[Decay threat tables x0.98]
    K6 --> K7[Expire stale lock-on sessions]
    K7 --> L[Activate all Spawning entities → Active]
    L --> M[Shrink HashMaps if bulk > 100]
```

### MAX_REMOVALS_PER_TICK = 500

Large encounter wipes (e.g., 1000 NPCs dying simultaneously) could stall a tick if all removals happened at once. DespawnPending entities are inert — they are filtered from views and skipped by all simulation phases — so staggering is safe. Excess entities stay DespawnPending and are cleaned up in subsequent ticks.

### force_remove_entities — 7-Step Cleanup Cascade

When `force_remove_entities(ids)` runs, it performs a single-pass batch cleanup:

| Step | What | Why |
|---|---|---|
| 1 | Collect all `AbilityExecutionId`s owned by removed casters | Dependent objects (actions, sensors, hitboxes) must also be removed |
| 2 | Remove scheduled actions targeting removed entities or from removed executions | Prevents stale ability frames from firing |
| 3 | Drain cooldowns for removed entities | Single-pass `retain` on cooldowns HashMap |
| 4 | Drain `active_windows`, `charging`, threat table entries, fear references | Prevents stale combat state; clears FEARED flag + CC debuff if fear source dies |
| 5 | Remove hitbox sensor handles and execution contexts | Rapier sensors must be explicitly removed |
| 6 | Clear region tracking, layer/team cache slots, transforms, lock-on sessions | Zeroes dense cache slots so reused slots don't inherit stale values |
| 7 | `remove_entity` (SimState) + physics cleanup | Character bodies → `disable_entity` (pooled); others → `remove_entity` (destroyed) |

The batch approach is O(world) instead of O(N × world) — iterating component maps once and filtering against a `HashSet<EntityId>` of removed entities.

### Death Detection

An entity is considered dead when `health.is_dead(idx)` returns true (HP ≤ 0) and the entity is still Active. **Prop entities are excluded** — HP reaching zero on a gate or switch must not trigger the death/despawn lifecycle. Phase 8b runs two separate death sweeps:

**First sweep (direct death — all combat damage):**
1. Scans all active entities for `is_dead` (excluding Prop).
2. Calls `mark_despawn` on each.
3. Determines killer: prefers `last_damage_source`, falls back to `top_threat()`.
4. Emits `EntityDied { killer }` event.
5. Calls `forward_death_to_encounter(id)` — routes the death into the encounter bus for trigger evaluation.
6. Calls `push_death_zone_counter(id, idx)` — enqueues a `kills`/`boss_killed` delta into `pending_zone_counter_deltas` (Npc/Boss only; open-world uses real region cell, dungeon layers normalize to `(0, 0)`).
7. Calls `push_player_death_state(id, idx, killer)` — enqueues a `DeathStateInsertEntry` into `pending_death_state_inserts` (Player-only). Captures killer attribution, layer, and physics position directly from worker state so the reducer does not have to re-derive them.

**Second sweep (DoT death — entities killed by DoT ticked in Phase 8b):**

DoT damage is applied *after* the first sweep. Without a second check, DoT-killed entities would survive one extra tick at 0 HP. The second sweep repeats steps 1–7 for any entities that `is_dead` after DoT processing, then calls its own `force_remove_entities` only for that batch.

## Physics Body Pooling

Creating Rapier kinematic capsules (body + body collider + hurtbox sensor + ActiveCollisionTypes flags) is measurably expensive. The pooling system amortizes this cost for character entities.

### Pool Operations

| Operation | Method | What Happens |
|---|---|---|
| **Disable** | `disable_entity(id, kind)` | Body + colliders set `enabled = false` (removed from broadphase). Metadata cleaned. Shape is resolved from runtime tracking (fallback to kind default), and handle is pushed to `disabled_pool: Vec<(BodyRef, BodyShape)>`. |
| **Reuse** | `reuse_or_spawn_character_shaped(id, pos, shape)` | Search pool for matching `BodyShape` (O(n), pool is small). Re-enable body, reset position/velocity, re-stamp collider `user_data` with new entity ID. Falls back to `add_kinematic_capsule` with shape dims if no match. |
| **Drain** | `drain_pool(max_idle)` | After bulk despawn (>100 removals in one tick), trim pool to 200 idle bodies. Excess are fully destroyed via Rapier's `bodies.remove()`. |

### Which Kinds Are Pooled?

| Kind | On Removal | On Spawn |
|---|---|---|
| Player, NPC, Boss | `disable_entity` → pool | `reuse_or_spawn_character_shaped` → pool or fresh |
| Projectile, Hazard, Prop | `remove_entity` → destroyed | `spawn_world_sensor` or `spawn_prop_body` → always fresh |

Characters are pooled by explicit `BodyShape`, not by a single shared capsule geometry. This allows standard NPC/player capsules and larger boss capsules to coexist without incorrect collider reuse.

## Tick Pipeline Integration

| Phase | Entity Lifecycle Involvement |
|---|---|
| **Coordinator** (pre-tick) | Calls `spawn_entity_from_snapshot` for newly committed entities → enters Spawning |
| **All phases (1–8a)** | Only process Active entities (Spawning and DespawnPending are filtered) |
| **Phase 8b** | Death detection → `mark_despawn` → `force_remove_entities` batch → activate Spawning entities |
| **Commit** | `EntityStateUpdate` carries state transitions to DB; Removed rows persist so clients receive the terminal event |

## Testing

- `crates/simulation_worker/tests/evade_heal_and_slot_reuse.rs`:
  - `slot_reuse_clears_all_sparse_components` — NPC→Player reuse has no AI data leakage
  - `slot_reuse_npc_to_npc_resets_sparse_to_defaults` — NPC→NPC reuse gets fresh Idle + empty threat table
  - `evade_arrival_heals_and_emits_event` — evade lifecycle test (covers death-adjacent heal path)
- `crates/simulation_worker/src/tick_pipeline/tests.rs`:
  - Death → despawn → removal pipeline tests

## See Also

- [NPC AI & Threat](npc_ai_and_threat.md) — AI state initialization on spawn, evade-home lifecycle
- [Tick Pipeline](simulation_worker_tick_pipeline.md) — Phase ordering, Phase 8b context
- [Physics & Rapier Integration](physics_rapier_integration.md) — Body types, pooling implementation detail
- [Hitbox & Sensor System](hitbox_and_sensor_system.md) — Sensor cleanup in force_remove_entities
