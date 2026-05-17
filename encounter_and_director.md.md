# Encounter & Director

## Purpose & Role

The encounter and director systems are the simulation's **world orchestration layer** — they decide *when* to spawn NPCs, *how* to scale difficulty, and *how* boss fights progress through phases. Both run during **Phase 7.5** of the [tick pipeline](simulation_worker_tick_pipeline.md), after AI decisions and before the commit stage.

| System | Scope | Driven By |
|---|---|---|
| **Director** | Open-world dynamic events (mob waves, ambient spawns) | Player density, tick timers, world phase state |
| **Encounter** | Instanced boss fights (phase transitions, mechanics) | Boss HP thresholds, timers, one-shot triggers |

Source: `crates/game_core/src/director.rs`, `crates/game_core/src/encounter/mod.rs`, `crates/simulation_worker/src/tick_pipeline/ai.rs` (Phase 7.5), `data/encounters.ron`.

---

## Director System

### Core Types

```rust
struct DirectorState {
    events: HashMap<EventId, EventRuntime>,
    next_event_id: u32,
}

struct DynamicEvent {
    region: (i32, i32, u32),        // (region_x, region_z, layer)
    trigger: DirectorTrigger,        // condition to fire
    spawns: Vec<SpawnDirective>,     // entities to create
    cooldown_ticks: u64,             // minimum ticks between activations
    max_activations: u32,            // 0 = unlimited
    scaling: Option<SpawnScaling>,   // per-event override; falls back to ScalingFactor when None
}

struct SpawnDirective {
    kind: EntityKind,
    max_hp: f32,
    offset: [f32; 3],               // relative to region center
}
```

`EventRuntime` wraps a `DynamicEvent` with `last_fired: Option<TickId>` and `activation_count: u32` for cooldown and cap tracking.

### Triggers

```rust
enum DirectorTrigger {
    PlayerCountAtLeast { threshold: u32 },          // region has ≥ N players
    AfterTick { tick: u64 },                        // current_tick ≥ value
    WorldPhase { zone_id: u32, phase_name: String },// world_phases map match
    And(Box<DirectorTrigger>, Box<DirectorTrigger>),// composite: both must be true
}
```

`And` enables composite conditions — e.g., "at least 3 players **and** world phase is `night`". Evaluation is recursive.

### Scaling

```rust
impl ScalingFactor {
    fn from_player_count(count: u32) -> Self {
        // 0–2 players → 1.0×
        // +0.25 per additional player (linear ramp)
        // Capped at 3.0×
    }
}
```

| Players | Spawn Rate |
|---|---|
| 0–2 | 1.0× |
| 3 | 1.25× |
| 4 | 1.5× |
| 6 | 2.0× |
| 10+ | 3.0× (cap) |

Scaling multiplies the spawn count in each `SpawnDirective`: `(count × spawn_rate).round().max(1)`.

**Per-event override (`SpawnScaling`):** when `DynamicEvent.scaling` is `Some`, it replaces `ScalingFactor`:

| Field | Effect |
|---|---|
| `per_player_count` | `count = (1.0 + per_player_count × (n − 1)).round().max(1)` |
| `per_player_hp_mult` | `max_hp *= 1.0 + per_player_hp_mult × (n − 1)` |
| `per_level_hp_mult` / `level_source` | Parsed but inert — no player-level system in sim state yet |

where `n` is the player count in the event's region.

### Evaluation (Phase 7.5)

```rust
fn phase_world_orchestration(&mut self) -> Vec<DirectorSpawn> {
    // 1. Build region → player-count map from entity_regions
    // 2. director.evaluate(region_player_counts, current_tick, world_phases)
    // 3. Return Vec<DirectorSpawn> for coordinator to commit
}
```

For each registered event:
1. Check `max_activations` limit (skip if reached).
2. Check cooldown (skip if `last_fired + cooldown_ticks > current_tick`).
3. Look up player count for the event's target region.
4. Evaluate trigger → if true, scale spawn count and compute world positions from `region_center + offset`.

**Region center:** `center_x = (region_x + 0.5) × REGION_CELL_SIZE` where `REGION_CELL_SIZE = 50.0` world units.

### Deferred Spawning

Director outputs are **not immediately materialized**. The coordinator commits `DirectorSpawn` entries to the database via the `commit_tick_results` reducer. Entities appear in the simulation when the DB broadcasts `entity.on_insert` and the coordinator re-materializes them through `EntitySync::sync_insert`.

---

## Encounter System

### Boss Phases

```rust
enum BossPhase {
    Phase1,
    Phase2,
    Phase3,
    Enrage,
    Custom(String),
}
```

Each phase maps to a numeric value for DB storage (`Phase1→1`, `Phase2→2`, `Phase3→3`, `Enrage→99`, `Custom→100`).

### Rules, Triggers, And Effects

```rust
struct Rule {
    id: String,
    when: Trigger,
    cond: Cond,
    effects: Vec<Effect>,
    repeat: RepeatPolicy,
}
```

Triggers include HP, time, phase-entry, periodic, event bus, add death, counter, mechanic-ended, and volume enter/exit edges:

| Trigger | Fires when |
|---|---|
| `OnEnter { phase }` | The encounter enters a phase |
| `OnHpBelow { percent }` | Boss HP crosses a threshold |
| `OnAfter { ticks }` | N ticks elapsed since phase entry |
| `OnEvery { ticks }` | Periodic cadence |
| `OnEvent { event_name }` | Named event exists on the encounter bus |
| `OnEntityDied { tag }` | Boss or registered add with matching tag died |
| `OnCounter { name, op, value }` | Encounter counter comparison flips true |
| `OnMechanicEnded { name }` | A mechanic finishes or is cancelled |
| `OnVolumeEnter` / `OnVolumeExit` | Entity crosses a tagged encounter volume boundary |

Conditions (`Cond`) gate triggered rules: `Always`, `PhaseIs`, HP/counter comparisons, boolean `All`/`Any`/`Not`, `OccupancyCmp`, `VolumeOccupantsExactlyOneOf`, and `AllVolumeOccupantsHaveBuff` for rule-visible volume/buff checks.

Effects are the action surface:

| Effect | Runtime behavior |
|---|---|
| `ChangePhase` | Updates encounter phase and queues `boss_phase` secondary commit |
| `CastSkill` | Schedules a boss ability cast through the normal ability path |
| `ReplaceAbilityList` | Replaces the boss AI ability set |
| `StartMechanic` / `StopMechanic` | Starts or cancels mechanics by registry name |
| `ApplyBuff` / `RemoveBuffs` | Applies or removes status effects through the worker status pipeline |
| `SpawnAdds { archetype, count, tags }` | Queues add spawns plus DB-backed `encounter_add` memberships |
| `Telegraph` | Emits `TelegraphWarning` events |
| `EncounterCue` | Emits client-visible mechanic presentation cues with target, anchor, shape, lead, and lifetime |
| `IncrementCounter` | Mutates encounter-local counters |
| `IncrementZoneCounter` | Queues a `zone_counter` secondary commit |
| `EmitEncounterEvent` | Pushes a named event onto the encounter bus |
| `SpawnVolume` / `DespawnVolume` | Creates/removes gameplay sensors for occupancy rules |
| `Sequence` / `Wait` / `Parallel` | Composes multi-tick or same-tick effect chains |

### EncounterState

```rust
struct EncounterState {
    boss_entity: EntityId,
    phase: BossPhase,
    rules: Vec<Rule>,
    active_mechanics: Vec<Box<dyn Mechanic>>,
    phase_start_tick: TickId,
    counters: BTreeMap<String, i64>,
    bus: EncounterBus,
    pending_continuations: Vec<Continuation>,
}
```

### Evaluation (Phase 7.5b)

```rust
fn phase_encounter_execution(&mut self)
  -> (Vec<EncounterOutput>, Vec<DirectorSpawn>, Vec<PendingAddMembership>)
{
    // tick mechanics, evaluate rules from synced inputs, dispatch outputs
}
```

Phase 7.5a has already refreshed tagged volume occupants and queued volume enter/exit events before this function runs.

For each active boss:
1. Active mechanics tick with `WorkerMechanicCtx`; any emitted effects are routed through the same rule dispatcher.
2. Rules evaluate against HP percentage, phase timers, counters, bus events, volume inputs, and relevant active-buff snapshots.
3. Outputs are dispatched. Runtime outputs mutate worker state immediately; commit-owned outputs are carried forward in `TickResult`.

`ChangeBossPhase` and `IncrementZoneCounter` still land through ack-triggered secondary reducers after the main `commit_tick_results` succeeds. `SpawnAdds` is part of the main commit package: the worker sends `director_spawns` plus sparse `encounter_memberships`, and the reducer inserts `encounter_add` rows in the same transaction as the add entities.

### Encounter Outputs

```rust
enum EncounterOutput {
    ChangeBossPhase { ... },
    IncrementZoneCounter { ... },
    CastSkill { ... },
    ReplaceAbilityList { ... },
    StartMechanic { ... },
    StopMechanic { ... },
    SpawnAdds { boss_entity_id, archetype, count, tags },
    Telegraph { ... },
    EncounterCue { ... },
    ApplyBuff { ... },
    RemoveBuffs { ... },
    SpawnVolume { ... },
    DespawnVolume { ... },
}
```

### Mechanic Trait

```rust
trait Mechanic: Send {
    fn start(&mut self, ctx: &mut dyn MechanicCtx);
    fn tick(&mut self, ctx: &mut dyn MechanicCtx);
    fn on_event(&mut self, ctx: &mut dyn MechanicCtx, event_name: &str);
    fn is_finished(&self) -> bool;
    fn name(&self) -> &str;
    fn outcome(&self) -> Option<MechanicOutcome>;
}
```

`MechanicCtx` exposes `current_tick`, `boss_entity_id`, live volume occupants, buff presence checks, and `emit_effect`, plus convenience wrappers such as `cast_boss_skill`, `spawn_volume`, `spawn_adds`, `increment_counter`, and `telegraph`. The built-in registry ships `marker`, a minimal mechanic that completes one tick after start, and `timed_volume_pulse`, a reusable pulse/volume owner.

### Manaya's Core

Manaya's Core is a three-player composition example, not a hardcoded mechanic. The shipped `manayas_core_demo` starts `timed_volume_pulse`, whose only jobs are to spawn mechanic-owned arena/ring volumes, wait for an authored pulse tick, emit a named event, and despawn its owned volumes when stopped.

The shipped timing is deliberately readable in RON:

1. `start_core` fires in Phase2 on its periodic cadence.
2. The boss receives buff `802` (`Core Boss Lock`), a mechanic-locked boon with `ai_override: ForceIdle` and `root: true`.
3. Three boss-anchored `EncounterCue` rings are emitted for near, mid, and far bands.
4. `timed_volume_pulse` spawns the arena plus near/mid/far `FollowBoss` volumes and waits `initial_delay_ticks`.
5. On `core_pulse`, rules resolve the mechanic instantly from the last Phase 7.5a volume snapshot.
6. `core_pulse_cleanup` stops the pulse mechanic and removes the boss lock.

That means the mechanic is not "instant" from the player's point of view: the start rule creates the prep window, and the pulse rule is the resolution point. To give players more time, tune `initial_delay_ticks` and the cue `duration_ticks` together. To run a continuous multi-pulse mechanic inside one lock window, leave `timed_volume_pulse` running and use `pulse_interval_ticks` plus success rules that emit the next cue.

Rules own the fight logic. On the first pulse, `core_first_application` requires exactly one player in each of `manaya_core_near`, `manaya_core_mid`, and `manaya_core_far`, and requires every `manaya_core_arena` occupant to be in exactly one of those bands. It then applies marks `800` near, `803` mid, and `801` far with `ReplaceAny([800, 801, 803])`.

On later pulses, `core_swap_success` repeats the same placement checks and additionally requires each ring occupant to have a previous mark different from that ring's current mark. In other words, a player standing near may have the old mid or far mark, but not the old near mark. Success reapplies the current ring marks and increments `core_mechanic_count`; failure emits `manaya_core_failed`.

Core player marks are `Condition` buffs with `removal_policy: MechanicLocked`. Cleanses and stunbreak skip them, so the next swap can validate previous marks. The authored failure response changes to the wipe phase, force-removes player marks, emits a failure cue, composes the wipe with normal `Sequence`/`Wait`/`CastSkill`, and force-removes the boss-control buff after the scripted wipe cast.

### Spawn-Add Membership

Scripted adds use a DB roundtrip because `commit_tick_results` assigns their canonical `EntityId`s. The worker emits each add as a `DirectorSpawn` and pairs it with `PendingAddMembership { spawn_index, boss_entity, archetype, tags }`. The reducer validates the index, inserts the add entity, then inserts `encounter_add { add_entity, boss_entity, tags, archetype, spawned_at_tick }`.

The worker subscribes to `encounter_add.on_insert` and calls `register_encounter_add_with_tags`, rebuilding `add_to_boss` and `entity_tags` on live commits and subscription replay. Both membership registration and death forwarding reject cross-layer boss/add pairs, preserving dungeon instance isolation.

---

## Data Pipeline

### Encounter Definitions

Encounters load from `data/encounters.ron` at worker startup:

```ron
(
    encounters: [
        (
            name: "default",
            rules: [
                (
                    id: "phase2_at_50",
                    when: OnHpBelow(percent: 0.5),
                    cond: Always,
                    effects: [ChangePhase(phase: Phase2)],
                    repeat: Once,
                ),
            ],
        ),
    ],
)
```

The `EncounterRegistry` maps encounter `name → Vec<Rule>`. When a boss entity is spawned, the coordinator reads `npc_config.encounter_name`, falls back to `"default"` when the configured key is missing or unset, and registers an `EncounterState`.

### Spawn Rules (Director authoring)

Director events are authored in `data/spawn_rules.ron`, loaded at worker startup by `SpawnRulesRegistry` (in `game_core::spawn_rules`). Schema lives in `game_schema::spawn`:

```ron
(
    rules: [
        (
            rule_id: "open_world_origin_boss",
            scope: OpenWorldAny(rx_min: -1, rx_max: 1, rz_min: -1, rz_max: 1),
            trigger: WorldPhase(phase_name: "boss_ready"),
            spawns: [ (kind: Boss, max_hp: 500.0, offset: (0.0, 1.0, 0.0)) ],
            cooldown_ticks: 100,
            max_activations: 1,
        ),
    ],
)
```

**Scope → registration:**

| `SpawnScope` | When registered | Cleared |
|---|---|---|
| `OpenWorldCell(rx, rz)` | `on_applied` (once at startup) | Never |
| `OpenWorldAny(rx_min, rx_max, rz_min, rz_max)` | `on_applied` — one event per cell in the inclusive box | Never |
| `Dungeon(template_id)` | `instance.on_insert` when the instance's template matches | `instance.on_update` on transition to `Expired`, via `SimulationRunner::clear_director_for_layer(layer)` |

`SpawnTrigger::WorldPhase(phase_name)` is resolved against the canonical `zone_id` for the rule's region (`layer=0` → `(0, rx, rz)`; `layer>0` → `(layer, 0, 0)`), matching the key written by the `world_clock` reducer. `SpawnTrigger::OnEvent` is reserved and currently skipped. Hot-reload is not supported.

### Boss Spawn Flow

```
dungeon.ron: BossSpawn(npc_name: "TrainingDummy", encounter_name: Some("runtime_actions_demo"))
  → server reducer creates entity (kind = Boss)
    → npc_config.encounter_name is written from the BossSpawn definition
    → coordinator receives entity.on_insert
      → encounters.rules_for(encounter_name).or(default)
        → EncounterState registered for boss EntityId
```

Director-spawned bosses without `npc_config.encounter_name` use the `"default"` encounter.

---

## Implementation Status

| Component | Status | Notes |
|---|---|---|
| `BossPhase` enum | Done | 5 variants with numeric mapping |
| `EncounterRule` triggers | Done | HP/timer/phase-enter, plus `OnEvent`, `OnEntityDied`, `OnMechanicEnded`, `OnVolumeEnter`/`Exit` driven by `EncounterBus` |
| `ChangePhase` action | Done | Full pipeline: evaluate → output → commit → DB → broadcast |
| `CastSkill` / `SpawnAdds` / `Telegraph` | Done | `Telegraph` emits real `EventPayload::TelegraphWarning` |
| `EncounterCue` | Done | Boss-anchored mechanic cues commit as `CombatEventKind::EncounterCue` for client VFX/UI |
| `SpawnVolume` / `DespawnVolume` | Done | Includes `VolumeAnchor::FollowBoss` for boss-tracking volumes and `EntityKindFilter` for occupant gating |
| `Sequence` / `Wait` / `Parallel` composers | Done | Continuations (max 32/encounter) park `Sequence` tails across ticks |
| `Mechanic` trait | Done | Built-in `MarkerMechanic` and `timed_volume_pulse`; `MechanicCtx` exposes live volume/buff reads plus `emit_effect`; `MechanicEnded` fans out to the bus |
| Encounter buff effects | Done | `ApplyBuff` and `RemoveBuffs` route mechanic marks through status updates and buff events |
| `SpawnAdds` production membership | Done | `encounter_add` table + `EncounterAddMembershipInput` wire ties DB-assigned add IDs back to boss/tags |
| Dungeon layer propagation for adds/volumes | Done | Adds/volumes inherit boss layer; cross-layer registration and death forwarding are warn-dropped |
| `DirectorState` with triggers | Done | Registration, cooldown, max_activations |
| `DirectorTrigger::WorldPhase` | Done | Evaluates against `world_phases` map; zone_id uses instance-normalized `(layer, 0, 0)` for dungeon layers |
| `ScalingFactor` | Done | Linear ramp 1.0–3.0× based on player count |
| `EncounterRegistry` from RON | Done | Loaded at startup, keyed by encounter name |
| `npc_config.encounter_name → encounter rules` | Done | Missing/unset names fall back to `"default"` |

---

## Tests

Integration tests in `crates/simulation_worker/tests/encounter_pipeline.rs` validate:

- Phase transitions fire on HP thresholds.
- One-shot semantics (triggers fire only once).
- Multiple thresholds fire in sequence across ticks.
- Both thresholds can fire in a single tick.
- Encounter cleanup when boss entity is removed.
- Timer-based triggers fire after threshold.
- Encounters coexist with normal entities without interference.
- Spawn-add membership roundtrip, tagged add deaths, cross-layer guards, and dungeon layer propagation.
- Sequence/Wait/Parallel continuations, volume occupancy triggers, mechanic start/end/cancel paths, and the `crucible_warden` data fixture.

---

## See Also

- [Tick Pipeline](simulation_worker_tick_pipeline.md) — Phase 7.5 placement
- [NPC AI & Threat](npc_ai_and_threat.md) — AI state machine that drives boss behavior between phases
- [Data-Driven Content Pipeline](data_driven_content_pipeline.md) — RON loading for encounter definitions
- [Entity Lifecycle](entity_lifecycle.md) — Boss entity spawn and despawn
- [Instancing & Dungeons](instancing_and_dungeons.md) — Layer isolation, dungeon templates with BossSpawn interactables
