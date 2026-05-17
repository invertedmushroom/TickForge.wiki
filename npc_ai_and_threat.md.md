# NPC AI & Threat System

## Purpose & Role

The NPC AI system governs all autonomous entity behavior — movement, target selection, ability usage, and state transitions for NPCs and bosses. It runs as **Phase 7 (AI Decisions)** in the tick pipeline, after combat resolution (Phase 6) so that AI reacts to the current tick's damage and CC outcomes rather than preempting them.

The system is built around two interlocking mechanisms:

1. **A 6-state finite state machine** (`NpcAiState`) that determines what an NPC is doing at any moment.
2. **A per-entity threat table** (`ThreatTable`) that determines *who* it does it to.

Buff-carried `AiOverride` values can temporarily hijack the state machine for CC effects like taunt and fear, and per-NPC config flags (`passive`, `no_chase`, `leash_radius`, `aggro_radius`) shape behavior without code changes.

Source: `crates/simulation_worker/src/tick_pipeline/ai.rs` (Phase 7), `crates/game_core/src/combat/status.rs` (ThreatTable, AiOverride).

## State Machine

```
NpcAiState { Idle, Patrol, Combat, Flee, Scripted, Evade }
```

```mermaid
stateDiagram-v2
    [*] --> Idle : spawn
    Idle --> Combat : threat table non-empty OR proximity aggro
    Patrol --> Combat : threat table non-empty OR proximity aggro
    Combat --> Idle : threat table empty
    Combat --> Evade : exceeds leash_radius from home
    Evade --> Idle : arrived at home position
    Flee --> Idle : threat table empty
    Scripted --> Idle : npc_goal "go_idle"

    note right of Combat : Buff AiOverride can force\nFlee, Idle, or Combat (ForceFocus)
```

### State Descriptions

| State | Entry Condition | Movement | Casting | Exit Condition |
|---|---|---|---|---|
| **Idle** | Spawn default, or return from Combat/Flee/Evade/Scripted | None | No | Threat table non-empty → Combat; proximity aggro → Combat |
| **Patrol** | Set externally (encounter scripts) | Walk toward `home_position` | No | Same as Idle |
| **Combat** | Threat exists or proximity aggro triggered | Chase `top_threat()` target (unless `no_chase`) | Yes — iterates `npc_ability_ids`, one cast per tick | Threat table empty → Idle; distance from home > `leash_radius` → Evade |
| **Flee** | `AiOverride::ForceFlee` from a buff | Move away from `top_threat()` source | No | Threat table empty → Idle |
| **Scripted** | Set externally (encounter/director) | Controlled by `npc_goals` directives | Controlled by directives | `goal_kind == "go_idle"` → Idle |
| **Evade** | Leash radius exceeded during Combat | Walk toward `home_position` | No | Arrived within `EVADE_ARRIVE_RADIUS` (0.5 m) → clear threat, full heal, → Idle |

### Per-NPC Configuration

These SparseSet components are set at spawn and read by Phase 7:

| Field | Type | Default | Effect |
|---|---|---|---|
| `npc_passive` | `bool` | `false` | Training dummies — entire Phase 7 loop skipped |
| `npc_no_chase` | `bool` | `false` | Fights back (casts abilities) but does not move toward the target |
| `npc_leash_radius` | `f32` | `0.0` | Max XZ distance from `home_position` before entering Evade. `0` = no leash |
| `npc_aggro_radius` | `f32` | `0.0` | Proximity aggro scan radius. `0` = disabled (only reactive aggro from damage) |
| `npc_ability_ids` | `Vec<u32>` | `[1]` | Ability IDs the NPC attempts in combat. First castable wins (one per tick) |

These live in `AiState` on `SimState` — see [Game Core Simulation Model](game_core_simulation_model.md).

## Threat Table

### Data Structure

```rust
struct ThreatTable {
    entries: Vec<ThreatEntry>,  // unsorted, scanned linearly
}

struct ThreatEntry {
    source: EntityId,
    threat: f32,
}
```

Each NPC/Boss entity gets a `ThreatTable` in `CombatState.threat_tables: SparseSet<ThreatTable>`, created at spawn.

### Threat Sources

| Source | Phase | Formula | Notes |
|---|---|---|---|
| **Damage dealt** | Phase 6 (combat resolution) | `actual_damage × ability.threat_mult` | Only if attacker is still alive (dead casters from delayed projectiles/DoTs don't re-insert) |
| **Proximity aggro** | Phase 7 (AI decisions) | Flat `1.0` per player | First player within `aggro_radius` triggers Combat; XZ distance only |
| **Taunt / ForceFocus** | Phase 7 (AI override) | `max(other_threats) + 10.0` | Guarantees focus target tops the table; refreshed each tick while buff active |

**Threat multiplier examples** (from `data/abilities.ron`):
- Base attack: `1.0` (threat = damage dealt)
- Heavy attack: `1.5`
- Tank taunt ability: `2.0`
- Heal: `0.0` (generates no threat)

### Threat Decay

Threat decays multiplicatively every tick in **Phase 8b (State Finalization)**:

```
THREAT_DECAY_FACTOR = 0.98   // per tick
noise_floor         = 0.001  // entries below this are pruned
```

`table.decay(0.98)` multiplies every entry by the factor and removes entries below the noise floor. This means:
- A threat value of 100 decays to ~13.3 after 100 ticks (~3.3 s at 30 Hz).
- Near-equal entries decay proportionally, preventing runaway target-switching.
- Large accumulated threat bleeds down gradually, rewarding sustained DPS.

### Target Selection

`top_threat()` returns the `EntityId` with the highest `threat` value. The table is scanned linearly (no pre-sorting). This is the NPC's active target for chase movement and ability casting.

### Threat Table Sanitization

At the start of Combat action execution (Phase 7), the threat table is sanitized:
- **Dead entities** are naturally pruned by decay (dead entities stop generating threat, entries decay to noise floor).
- **Cross-layer entries** are removed: entries for entities on a different instance layer than the NPC are filtered via `table.entries.retain(...)` using the `entity_layer_cache`.

## AI Override System

Buffs can carry an `AiOverride` in their `BuffModifiers`:

```rust
enum AiOverride {
    ForceFlee,                      // fear effect
    ForceIdle,                      // mesmerize / freeze
    ForceFocus { target: EntityId }, // taunt
}
```

Override processing runs **before** standard state transitions in Phase 7. The first active buff with a non-`None` `ai_override` wins.

| Override | AI State Set To | Additional Effect |
|---|---|---|
| `ForceFlee` | `Flee` | NPC moves away from `top_threat()` |
| `ForceIdle` | `Idle` | All movement and casting suppressed |
| `ForceFocus { target }` | `Combat` | Threat entry for `target` set to `max(others) + 10.0`; if `target` is dead, override is skipped and standard transitions run |

The dead-target fallthrough for `ForceFocus` prevents NPCs from freezing when a taunt buff outlives the taunting player.

## Movement Helpers

All NPC movement uses Rapier KCC (`move_character`) through shared helpers:

| Helper | Used By | Arrive Radius | Notes |
|---|---|---|---|
| `npc_move_toward` | Combat (chase) | `CHASE_ARRIVE_RADIUS` = 1.0 m | Stops at melee range to prevent jitter |
| `npc_move_away` | Flee | — | Mirrors direction vector away from threat source |
| `npc_move_toward_pos` | Patrol, Evade | `PATROL_ARRIVE_RADIUS` = 0.5 m | Used for world-position targets |
| `npc_step_toward` | All of the above | — | Shared step: reads `StatBlock.movement_speed`, clamps to remaining distance, applies `GROUND_PULL` |

**Movement gating:**
- `is_rooted(idx)` checked inside `npc_step_toward` — any root source (CC, timeline, buff) blocks movement.
- `is_cc_disabled(idx)` checked at the top of Phase 7 action execution — stunned/knocked/launched/sleeping/feared NPCs skip the entire movement+cast block.
- `is_silenced(idx)` — silenced NPCs can still move but cannot cast.
- **Layer isolation:** flee movement checks that the threat source is on the same instance layer before computing a flee vector.

## Ability Casting

In Combat state, if the NPC is not silenced:

1. Read `npc_ability_ids` (defaults to `[1]` if not configured).
2. Resolve targeting as `ResolvedTargeting::Entity { target: top_threat }`.
3. Iterate ability IDs and call `cast_ability(npc_id, aid, targeting, 0, 0)`.
4. **First successful cast wins** — one ability per NPC per tick.

The `0, 0` arguments are `rewind_ticks` and `charge_level` — NPCs use no lag compensation and no charge mechanics.

## Evade Lifecycle

The evade mechanic is the NPC's reset button — it prevents players from kiting NPCs indefinitely:

1. **Trigger:** Combat state + XZ distance from `home_position` exceeds `leash_radius`.
2. **Each tick while evading:** threat table cleared (prevents re-aggro mid-walk).
3. **Walk home** via `npc_move_toward_pos`.
4. **Arrival** (within `EVADE_ARRIVE_RADIUS` = 0.5 m):
   - Clear threat table.
   - Queue full heal (`max_hp - current_hp`) into `pending_heals` — applied in Phase 8b.
   - Transition to Idle.
5. **No home recorded:** immediately snap to Idle.

## Scripted State & NPC Goals

The `Scripted` state is a bridge between the encounter/director system and the AI FSM:

- `npc_goals: HashMap<EntityId, (String, u32)>` on `TickPipeline` holds directives keyed by entity ID.
- The coordinator mirrors `npc_goal` DB rows into this map via `SimulationRunner::set_npc_goal` / `clear_npc_goal`.
- Currently only `goal_kind == "go_idle"` is interpreted; other goal kinds are stored but ignored (logged at trace level).
- Priority field (`u32`) is stored but not yet used for goal arbitration.

## Phase Integration Summary

| Phase | AI Involvement |
|---|---|
| **1.5** (Stat Recalc) | Recalculates `movement_speed` used by `npc_step_toward` |
| **6** (Combat Resolution) | `apply_hit_damage` adds threat: `table.add_threat(attacker, damage × threat_mult)` |
| **7** (AI Decisions) | State transitions → override check → proximity aggro → movement → casting |
| **7.5a** (Encounter Evaluate) | No direct AI FSM mutations. `forward_death_to_encounter` (called in 8b) routes EntityDied notifications into the encounter bus, which can trigger phase transitions and mechanic spawns that affect subsequent ticks. |
| **7.5b** (Director World) | Director outputs from encounter rules (e.g. `SpawnAdds`) produce NPC spawn commands. Spawned adds enter `NpcAiState::Idle` with home positions set — AI FSM starts from Idle on their first active tick. |
| **8b** (State Finalization) | Threat decay (`×0.98`), evade-arrival heal application, CC flag clearing on buff expiry |

## Testing

Integration tests for the AI system live in:

- `crates/simulation_worker/tests/evade_heal_and_slot_reuse.rs`:
  - `evade_arrival_heals_and_emits_event` — verifies heal amount, event emission, Evade → Idle transition.
  - `slot_reuse_clears_all_sparse_components` — verifies NPC→Player reuse clears all 8 sparse AI components.
  - `slot_reuse_npc_to_npc_resets_sparse_to_defaults` — verifies NPC→NPC reuse gets fresh Idle state and empty threat table.
- `crates/simulation_worker/src/tick_pipeline/tests.rs`:
  - AI override tests (ForceFlee, ForceFocus with dead target fallthrough).
  - Proximity aggro layer isolation tests.

## See Also

- [Tick Pipeline](simulation_worker_tick_pipeline.md) — Phase ordering and pipeline architecture
- [Game Core Simulation Model](game_core_simulation_model.md) — `SimState` sub-structs including `AiState`
- [Encounter & Director](encounter_and_director.md) — NPC spawning, scripted goals, dynamic events
- [Entity Lifecycle](entity_lifecycle.md) — Spawn/despawn flow and slot reuse
