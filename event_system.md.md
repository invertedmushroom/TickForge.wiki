# Event System

## Purpose & Role

The event system is the simulation's broadcast mechanism. Every meaningful outcome — damage dealt, ability cast, entity death, CC applied — is captured as a `SimEvent` during tick execution and delivered to clients via SpacetimeDB subscription tables. Events are the client's only window into what happened on the server.

The system solves three problems:
1. **Total ordering** — events within a tick carry a monotonically increasing `event_sequence` so clients can replay them in the exact order they occurred.
2. **Selective persistence** — only client-relevant events are committed to the database; internal bookkeeping events stay in-memory.
3. **Automatic cleanup** — event tables use the native SpacetimeDB `event` attribute, so the engine garbage-collects rows at the end of each transaction. No manual pruning is needed.

Source: `crates/game_protocol/src/event.rs` (SimEvent, EventPayload), `crates/simulation_worker/src/tick_pipeline/mod.rs` (emit_event), `crates/simulation_worker/src/commit_builder.rs` (event classification), `docs/contracts/event_ordering_contract.md`.

## Core Types

### SimEvent

```rust
struct SimEvent {
    tick_id: TickId,          // which tick produced this event
    event_sequence: u32,      // monotonically increasing within a tick
    entity_id: EntityId,      // the entity this event is about
    payload: EventPayload,    // typed event data
}
```

### Emission

```rust
fn emit_event(&mut self, entity_id: EntityId, payload: EventPayload) {
    self.pending_events.push(SimEvent {
        tick_id: self.current_tick,
        event_sequence: self.event_sequence,
        entity_id,
        payload,
    });
    self.event_sequence += 1;
}
```

Events accumulate in `pending_events: Vec<SimEvent>` during pipeline phases 2–8. The `event_sequence` counter is **reset to 0 at the start of each tick** — it increases monotonically within a tick, guaranteeing per-tick ordering. Combined with `tick_id`, the pair `(tick_id, event_sequence)` is globally unique.

```mermaid
sequenceDiagram
    participant Ph as Pipeline Phase (2–8b)
    participant Buf as pending_events
    participant Cl as classify_events()
    participant DB as SpacetimeDB
    participant Cli as Client

    Ph->>Buf: emit_event(entity, payload)
    Note right of Buf: event_sequence++<br/>all 53 variants land here
    Buf-->>Cl: TickResult.events
    Note over Cl: 10 internal variants silently dropped
    Cl-->>DB: CommitCombatEvent (43 variants)<br/>CommitWorldEvent (3 variants)
    DB-->>Cli: on_insert callback (fires once per row)
    Note right of Cli: never appears in .iter()<br/>receive via on_insert only
```

## EventPayload Variants (53 total)

### Combat Events (43 — committed to DB)

| Category | Variants |
|---|---|
| **Damage & Healing** | `Damage { source, amount, damage_type }`, `Healed { amount, source }` (committed — evade heals, DoT heals), `FallDamage { damage, impact_speed }` (marshalled as self-source `Damage(Physical)`) |
| **Ability Lifecycle** | `CastStart { ability_id, cast_duration_ticks }`, `ChargeStart { ability_id, max_ticks }`, `ChargeTierReached { ability_id, tier }` |
| **Skill Hit** | `SkillHit { skill_id, source }` |
| **Defensive** | `Dodged { source, ability_id }`, `Blocked { source, ability_id, damage_taken, perfect }`, `Covered { blocker, ability_id, damage_taken }`, `BlockStart`, `BlockEnd` |
| **Hitbox Objects** | `ProjectileLaunched { execution_id, ability_id, origin, direction, speed, max_range }`, `HazardSpawned { execution_id, ability_id, position, radius }`, `ContactHitboxSpawned { execution_id, parent_execution_id, ability_id, position, radius, duration_ticks }` (per-hitbox follow-up flash), `SkillObjectRemoved { execution_id }` |
| **CC Applied** | `Knockback { source, force }`, `Launched { source }`, `Stunned { source, duration_ticks }`, `KnockedDown { source, duration_ticks }`, `Pulled { source }`, `Slept { source, duration_ticks }`, `Silenced { source, duration_ticks }`, `Feared { source, duration_ticks }` |
| **CC Counterplay** | `StabilityConsumed { buff_id }`, `CCCleared { cc_effect, source }`, `Cleansed { count, source }`, `Stunbreak`, `CCImmune { cc_effect, source }` |
| **Buff Lifecycle** | `BuffApplied { buff_id, source, duration_ticks }`, `BuffExpired { buff_id }` |
| **Lock-On** | `LockOnSessionStarted { source, ability_id }`, `LockOnCanceled { source, target }`, `LockOnWarning { source, target }` (marshalled as `LockOnAcquired` wire kind), `LockOnFired { source, targets }` |
| **Encounter Presentation** | `EncounterCue { source, target, cue_id, anchor_entity, position, shape, inner_radius, outer_radius, half_height, starts_at_tick, expires_at_tick }` |
| **Misc** | `EntityDied { killer }`, `WeaponSwapped { new_set }`, `TelegraphWarning { source, target, impact_tick }`, `Teleported { entity, from, to }` |

`EncounterCue` is distinct from `EmitEncounterEvent`: encounter events are private rule-bus facts, while cues are committed combat events for presentation. The worker snapshots an anchor entity/position and converts authored `lead_ticks` plus `duration_ticks` into `starts_at_tick` and `expires_at_tick`. Clients can render countdown/pre-positioning VFX from the cue, but the authoritative mechanic result still comes from later server events such as buffs, damage, phase changes, or casts.

### World Events (3 — committed to DB)

| Variant | Purpose |
|---|---|
| `EntityDespawned` | Entity removed from simulation |
| `PickupCollected { item_id }` | Item pickup |
| `InteractTriggered { target }` | Interactable used (switch, chest) |

### Internal-Only Events (10 — NOT committed)

| Variant | Used For |
|---|---|
| `EntitySpawned` | Internal spawn tracking |
| `Jumped` | Client-side animation trigger |
| `HitboxSpawned { ability_id }` | Internal hitbox lifecycle |
| `DamageFrame { ability_id }` | Internal damage frame marker |
| `HitboxRemoved { ability_id }` | Internal hitbox lifecycle |
| `CooldownReady { ability_id }` | Internal cooldown expiry |
| `TickBoundary` | Internal tick delimiter |
| `CompensationApplied { source, ability_id, rewind_ticks }` | Internal lag-compensation audit trail |
| `VolumeEnter { volume_id, entity }` | Internal encounter bus trigger (player enters volume zone) |
| `VolumeExit { volume_id, entity }` | Internal encounter bus trigger (player leaves volume zone) |

Internal events are consumed by the pipeline for logging and auditing but are never inserted into DB tables.

## Event Ordering Contract

The ordering contract (`docs/contracts/event_ordering_contract.md`) guarantees:

1. **Within one tick:** events are ordered by strictly increasing `event_sequence`. A `Damage` event from Phase 6 will have a lower sequence number than the `EntityDied` event from Phase 8b for the same entity.
2. **Across ticks:** commit order follows DB transaction order. Tick N's events are always visible before tick N+1's.
3. **Subscription visibility:** clients see events after the transaction commits, in the order the worker emitted them.

**Invariant:** The coordinator preserves worker-provided `event_sequence` values during marshalling — verified by `crates/simulation_worker/tests/event_sequence_preservation.rs`.

## Commit Path

```mermaid
flowchart LR
    A["emit_event()"] -->|"pending_events"| B[TickResult]
    B -->|"classify_events()"| C[CommitPackage]
    C -->|"wire_combat_events()\nwire_world_events()"| D["CombatEventInput\nWorldEventInput"]
    D -->|"commit_tick_results"| E["CombatEvent table\nWorldEvent table"]
    E -->|"subscription"| F[Clients]
```

### DB Tables

```
CombatEvent {
    event_id: u64 (auto_inc, primary key),
    tick_id: u64 (btree index),
    event_sequence: u32,
    source_entity: u64,
    target_entity: u64,
    event_kind: CombatEventKind,
}

WorldEvent {
    event_id: u64 (auto_inc, primary key),
    tick_id: u64 (btree index),
    event_sequence: u32,
    entity_id: u64,
    event_kind: WorldEventKind,
}
```

Both tables are `public` (subscribable) and carry the `event` attribute — they are **native SpacetimeDB event tables**.

## Event Lifecycle

Both `combat_event` and `world_event` carry the `#[table(..., event)]` attribute. This makes them **native SpacetimeDB event tables**:

- Rows are automatically garbage-collected at the end of each transaction by the engine — no manual pruning is needed.
- Rows bypass the client-side cache; they will never appear in `.iter()` calls.
- Clients receive them exclusively through `on_insert` callbacks, which fire exactly once per event.

The coordinator no longer calls `clear_events`. The Bevy client registers `on_insert` callbacks inside `spacetime.rs` during `on_connect` and pipes each row into a `crossbeam-channel` `Sender`. `combat_log.rs` drains those channels each frame via `try_recv()` rather than iterating the table cache.

The smoke test (`game_client`) also uses an `on_insert` callback with an `AtomicU64` hit counter to verify combat events, since the table is not iterable.

## Event Sources by Phase

| Phase | Events Emitted |
|---|---|
| **2** (Controller) | `CastStart`, `ChargeStart`, `ChargeTierReached`, `BlockStart`, `WeaponSwapped`, `Jumped`, `LockOnSessionStarted` |
| **3** (Skill Dispatch) | `HitboxSpawned`, `DamageFrame`, `HitboxRemoved`, `ProjectileLaunched`, `HazardSpawned`, `SkillObjectRemoved`, `BuffApplied`, `TelegraphWarning` |
| **6** (Combat) | `Damage`, `Healed`, `SkillHit`, `Dodged`, `Blocked`, `Covered`, `Knockback`, `Launched`, `Stunned`, `KnockedDown`, `Pulled`, `Slept`, `Silenced`, `Feared`, `StabilityConsumed`, `CCImmune`, `CompensationApplied` (internal) |
| **7** (AI) | *(no direct events — AI actions trigger Phase 3/6 events indirectly)* |
| **7.5b** (Encounter) | `EncounterCue`, `TelegraphWarning`, `AreaTelegraph`, `BuffApplied`, `BuffExpired`, `CastStart` from encounter outputs |
| **8b** (Finalization) | `EntityDied`, `EntityDespawned`, `Healed`, `BuffExpired`, `CooldownReady`, `CCCleared`, `Cleansed`, `Stunbreak`, `BlockEnd`, `LockOnCanceled` |

## Promotion Rules

Events default to in-memory only. They are promoted to committed events when:
- Subscribed clients need them (damage numbers, CC notifications, ability visuals).
- External tooling requires them (combat logs, replay).
- They carry resolved authoritative data (server-validated positions, confirmed targets).

To promote an internal event: add it to the `classify_events` match in `commit_builder.rs` and add a corresponding `CombatEventKind` or `WorldEventKind` variant.

## See Also

- [Tick Pipeline](simulation_worker_tick_pipeline.md) — Phase ordering determines event emission order
- [Server Module](server_module.md) — `commit_tick_results` reducer, event table definitions
- [Lag Compensation](lag_compensation.md) — `CompensationApplied` event on rewound hits
