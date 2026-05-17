# Game Core Simulation Model

## Purpose & Role

`game_core` is the shared domain library that ensures the game’s rules are authoritative and deterministic. Instead of re-implementing combat logic in multiple places, the **Simulation Worker** runs this single model to resolve player intent into world state.

**Why this matters:** The worker doesn't just move data; it calculates outcomes. `game_core` provides the structure to do this without ambiguity, using dense indices for speed, scheduled timelines for reproducibility, and explicit state tracking for every combat variable.

## Public API

The crate root (`lib.rs`) exposes the primary domains used for simulation:

* **`combat`**: Rules for skills, hitboxes, status effects, and tactical control.
* **`entity`**: Dense generational indexing and lifecycle management.
* **`sim_state`**: Per-tick bookkeeping and mutation auditing.
* **`stats`**: Attribute and calculation systems.
* **`physics_backend`** / **`physics_constants`**: Physics engine bridge and shared constants (standalone files, not a module directory).

## Architecture

The core principle is that **simulation state must be explicit, compact, and stable.** 

The system uses dense storage (arrays) rather than hash maps to ensure that the CPU can iterate through game objects quickly and predictably.

```mermaid
flowchart TD
  Core[Game Core] --> Entity[Entity Store]
  Core --> Combat[Combat Rules]
  Core --> State[Sim State]
  Combat --> Skill[Skill Timeline]
  Combat --> Hitbox[Hitbox Store]
  Combat --> Status[Buff and Threat]
  Combat --> Tactical[CC and DR]
  Combat --> Loadout[Weapon Sets]
  Entity --> Index[Dense Index]
  Entity --> Lifecycle[Entity State]
  State --> Audit[Mutation Audit]
```

## Key Abstractions

### 1. Entity Indexing (`entity`)
* **`EntityIndex`**: A generational handle (`slot` + `generation`). This prevents "dangling pointers" where a system tries to access an entity that has already been despawned and replaced in the same slot.
* **`EntityStore`**: Manages the mapping between the network-facing `EntityId` and the internal dense `EntityIndex`.

### 2. Ability Timelines (`combat/skill.rs`)
Combat is modeled as a **Timeline**, not a script. An `AbilityTimeline` contains `ScheduledAbilityAction` entries with specific `tick_offsets`. 
* **Example Actions**: `SpawnHitbox`, `SpawnConfiguredHitbox`, `ApplyDamageFrame`, `CooldownStart`, `Teleport`.
The worker doesn't "guess" when a hit happens; it reads the timeline and executes the action at the exact tick defined.

### 3. Hitbox & Projectile Logic (`combat/hitbox.rs`)
An `ActiveHitbox` is a simulation object with memory. It tracks:
* `already_hit`: Prevents a single swing from hitting the same target multiple times in one tick.
* `last_damage_tick`: Handles periodic damage (DoTs).
* `rewind_ticks`: Supports lag-compensated hit detection.

Additional runtime fields (present in the source) include `ability_id`, `offset`, `sensor_handle`,
`world_sensor`, `projectile` / `ProjectileState`, the per-hitbox payload snapshot (`effect: Option<HitEffectSpec>` and `rules: HitboxRules` — carrying `pierce`, `allow_reentry`, `damage_interval_ticks`, `max_rewind_ticks`, `target_filter`, and the `on_contact` follow-up list),
`overlapping`, and `last_damage_tick` which is anchored when a hitbox is armed (not only when spawned).
The `HitboxStore` is keyed by `AbilityExecutionId` so multiple casts of the same ability can coexist
without collision.

### 4. Status & Tactical State (`combat/status.rs` & `tactical.rs`)
* **`BuffRegistry`**: Definitions for status effects.
* **`TacticalState`**: Tracks immediate state like blocking, dodging, or being stunned.
* **`DRTracker`**: Implements **Diminishing Returns**. It tracks crowd-control categories over a 300-tick window to ensure players eventually become immune to repeated CC.

Note: `TacticalState` uses a `MovementConditions` bitflag to compose movement restrictions from
multiple sources. Runtime fields you will find in the source include `block_start_tick`, `block_grace`,
`arc_recovery_ticks`, `arc_recovery_effect`, `arc_attacker`, `dr_immune`, `arc_state`, and per-category DR bookkeeping. (`launch_recovery_ticks` is authored on `AbilityData`, not TacticalState — the pipeline copies the DR-reduced value into `arc_recovery_ticks` at hit time.) These are important
for correctly understanding block timing, launch recovery, and DR composition.

### 5. Mutation Audit (`sim_state.rs`)
The `MutationAudit` tracks how many times each domain was modified during a tick. This is a vital debugging tool for spotting "illegal" writes or state drift in a deterministic system.

Implementation detail: `SimState` retains a `MutationAudit` instance and the pipeline resets it each tick
so per-tick write counts and optional detailed records are cleared at the start of processing.

## Extension Points

* **New Skills**: Add new variants to the `AbilityAction` enum and define their timeline.
* **New Status Effects**: Add templates to the `BuffRegistry` and define how they modify the combat pipeline (e.g., speed multipliers or damage reduction).
* **State Extensions**: If a new gameplay concept is added, it should be stored in the dense `EntityStore` to maintain cache efficiency.

## Dependencies & Constraints

* **Determinism**: Everything in this crate must be safe to replay. This excludes use of system time, random number generators (unless seeded), or pointer-based identity.
* **Separation**: `game_core` defines the **rules**, but it does not know how to connect to a database or render a 3D model. 

## Usage Example: The Life of a "Hit"

1.  **Worker** reads an `AbilityAction::SpawnHitbox` (or `SpawnConfiguredHitbox`) from a timeline.
2.  **Worker** creates an `ActiveHitbox` in the `HitboxStore`, snapshotting the resolved `HitEffectSpec` / `HitboxRules` so Phase 6 never re-resolves overrides per target.
3.  **Physics** detects a collision.
4.  **Worker** checks the hitbox’s `already_hit` list.
5.  **Worker** calculates damage and applies it via `TacticalState`.
6.  **SimState** audits the change to the entity's health.

This ensures that the same "hit" results in the exact same outcome on every machine running the simulation.

## Dense Storage Layout

`SimState` uses parallel `Vec` arrays indexed by `EntityIndex` for cache-friendly iteration. All dense arrays (`entities`, `health.hp`, `health.max_hp`, `combat.tactical`, `status.buffs`) maintain identical length. A `debug_assert_coherent()` check validates this in debug builds.

### Dense Arrays (all indexed by `EntityIndex`)

| Sub-struct | Array | Contents |
|---|---|---|
| `entities` | `index_to_id`, `kinds`, `states`, `spawned_at` | Entity lifecycle |
| `combat.health` | `hp`, `max_hp`, `last_damage_source` | Health tracking |
| `combat.tactical` | `Vec<TacticalState>` | Per-tick blocking, dodge stacks |
| `status.buffs` | `Vec<Vec<ActiveBuff>>` | Active buffs/debuffs |
| `ai.npc_ai` | `SparseSet<NpcAiState>` | NPC behavior state (Idle, Patrol, Combat, Flee, Scripted, Evade) |
| `ai.home_positions` | `SparseSet<Vec3f>` | Patrol home points (also evade return target) |
| `stats` | `StatsStore` | Cached `StatBlock` per entity |

### Sparse Structures (keyed by entity or ability identity)

| Sub-struct | Key | Contents |
|---|---|---|
| `combat.hitboxes` | `AbilityExecutionId` | `ActiveHitbox` (sensor handles, hit dedup, overlap set) |
| `combat.active_windows` | `(EntityId, ability_id)` | `(next_ability_id, expiry_tick)` |
| `combat.charging` | `EntityId` | `ChargingState` |
| `combat.threat_tables` | `SparseSet<ThreatTable>` | Per-entity threat list (NPC/Boss only) |
| `combat.loadouts` | `SparseSet<WeaponLoadout>` | Weapon sets (Player only) |
| `interactables` | `HashMap<EntityId, InteractableInfo>` | World-object interaction state |

### Interactable Runtime State

`SimState.interactables` stores per-entity interaction metadata for objects like switches, gates, and chests. Populated by the coordinator from `interactable_config` DB subscriptions.

**`SimInteractKind`**: `Switch`, `Gate`, `Grab` (future), `Chest`.

**`SimInteractState`**: `Idle`, `Active`, `Cooldown` (unused — no code path transitions here yet).

**`InteractableInfo`** fields:

| Field | Type | Purpose |
|-------|------|---------|
| `kind` | `SimInteractKind` | Object classification |
| `linked_entity` | `Option<EntityId>` | Related entity (e.g. switch → gate) |
| `state` | `SimInteractState` | Current interaction state |

Design gap: `required_buff`, `required_item`, and `interact_range` exist on the DB-side `InteractableConfig` but are not carried into `InteractableInfo`. Gated interactions are not enforced by the sim.

Cleanup: `remove_entity()` removes the entity's entry from `self.interactables` to prevent ghost interactions and memory leaks.

### Tombstone Policy

Despawned entity slots are never compacted. The `Vec` length only grows. `id_to_index` removes the key on despawn, so `EntityId` lookups return `None` for dead entities. The slot itself becomes a tombstone — still occupying space in every parallel array but unreachable by external identity. This avoids invalidating indices held by other systems (scheduled actions, cooldowns) mid-tick.

`remove_entity()` cleans up all sparse/keyed state for the departing entity: threat tables, loadouts, AI state, home positions, ability IDs, passive/no-chase flags, and interactable info.

## Stats Pipeline (Phase 1.5)

`StatBlock` is a cached per-entity aggregate of equipment modifiers and active buff effects. Computed once per recalc, then read by Phases 2, 3, 6, and 7.

### Dirty Queue

Two sources mark an entity for recalculation:
- **Equipment changes** (`player_equipment.on_update` in coordinator) → `queue_stat_recalc(entity_id)` → `stats_dirty: HashSet<usize>`.
- **Buff mutations** (Phase 3 apply, Phase 8 expiry) → `StatusState::dirty_entities` → copied to `stats_dirty` during Phase 10.

### StatBlock Fields

| Field | Formula | Consumers |
|---|---|---|
| `max_hp` | `spawn_max_hp + equip.max_hp` | Phase 6 heal clamp |
| `movement_speed` | `(base_speed(kind) + equip.speed) × (1 + Σ speed_pct)`, clamped ≥ 0 | Phase 2, Phase 7 |
| `damage_out_mult` | `(1.0 + equip.damage_out + Σ damage_out_pct)`, clamped ≥ 0.05 | Phase 6 |
| `damage_in_mult` | `(1.0 + equip.damage_in + Σ damage_in_pct)`, clamped ≥ 0.05 | Phase 6 |
| `cooldown_reduce_pct` | `(Σ cooldown_reduce_pct + equip.cooldown_reduce)`, clamped [0, 0.99] | Phase 3 |
| `attack_power` | `base_attack_power(kind) + equip.attack_power` | Phase 6 |
| `cc_duration_reduce` | `(Σ cc_duration_reduce_pct + equip.cc_duration_reduce)`, clamped [0, 0.75] | Phase 6 CC application |

### One-Tick Delay

Buffs applied in Phase 3 of tick N are reflected in `StatBlock` at Phase 1.5 of tick N+1. This avoids intra-tick ordering hazards and is acceptable at 20 Hz (50 ms latency).

## Charge Skill Model (`combat/skill.rs`)

Hold-to-charge abilities with discrete tiers. Modeled after TERA / Monster Hunter charge attacks.

### Data Definition

`AbilityData` carries an optional `charge_tiers: Option<Vec<ChargeTierDef>>`. When present, the ability is chargeable. Each tier defines:

| Field | Type | Purpose |
|---|---|---|
| `min_ticks` | `u32` | Minimum hold duration to reach this tier |
| `damage_mult` | `f32` | Damage multiplier at this tier (1.0 = base) |

Tiers must be sorted ascending by `min_ticks`. The last tier's `min_ticks` is the auto-release threshold.

`AbilityData.charge_roots_while_charging` (default `true`) controls whether the caster is movement-locked during charge.

### Runtime State

`CombatState::charging: HashMap<EntityId, ChargingState>` holds in-flight charge state:

| Field | Type | Purpose |
|---|---|---|
| `ability_id` | `u32` | Which ability is being charged |
| `started_at` | `TickId` | Tick when charge began |
| `targeting` | `ResolvedTargeting` | Targeting snapshot from cast time |
| `rewind_ticks` | `u32` | Lag compensation offset |
| `max_rewind_ticks` | `Option<u32>` | Per-ability rewind cap (falls back to `TickConfig.global_max_rewind_ticks`) |
| `notified_tier` | `u8` | Highest tier communicated to client (event dedup) |

### Lifecycle

1. **Phase 2**: `UseAbility` intent for a chargeable ability → create `ChargingState`, apply root if `charge_roots_while_charging`.
2. **Phase 2 (each subsequent tick)**: Compute `elapsed = current_tick - started_at`. Determine achieved tier. Emit `ChargeTierReached` event if tier advanced beyond `notified_tier`. Re-assert root.
3. **Phase 2 (release)**: `ReleaseAbility` intent or auto-release at max tier → remove root, fire `cast_ability(charge_level = achieved_tier)`. Final damage = `base_damage × tier.damage_mult`.
4. **Despawn**: `force_remove_entities` (batch) cleans up any active `ChargingState`.

## Encounter System (`encounter/`)

Boss encounter framework separate from the Director (Phase 7.5 region/density scaling). Encounter-scoped orchestration for per-boss instance fights.

### Three-Layer Model

**Phases**: `BossPhase` enum — `Phase1`, `Phase2`, `Phase3`, `Enrage`, `Custom(String)`. Phases are explicit state identifiers, not timers.

**Triggers**: `Trigger` — edges that make a rule eligible to fire:

| Variant | Semantics |
|---|---|
| `OnEnter { phase }` | Boss enters a phase |
| `OnHpBelow { percent }` | Boss HP crosses threshold |
| `OnAfter { ticks }` / `OnEvery { ticks }` | One-shot or periodic time triggers |
| `OnEvent { event_name }` | Named encounter bus event |
| `OnEntityDied { tag }` | Boss/add with matching tag died |
| `OnCounter { name, op, value }` | Encounter counter comparison flips true |
| `OnMechanicEnded { name }` | Mechanic completed or was cancelled |
| `OnVolumeEnter` / `OnVolumeExit` | Entity crossed a tagged volume |

**Effects**: `Effect` — responses to trigger activation:

| Variant | Effect |
|---|---|
| `ChangePhase { phase }` | Advance boss phase (fires `OnEnter`) |
| `CastSkill { skill_id, target }` | Boss uses an ability |
| `ReplaceAbilityList { ability_ids }` | Swap the boss AI ability set |
| `StartMechanic { name, params }` / `StopMechanic { name }` | Activate or cancel a scripted mechanic |
| `SpawnAdds { archetype, count, tags }` | Summon tagged adds through `encounter_add` membership |
| `Telegraph`, `SpawnVolume`, `DespawnVolume` | Encounter presentation and sensor primitives |
| `Sequence`, `Wait`, `Parallel` | Multi-tick and same-tick composition |

### Runtime State

`EncounterState` owns `boss_entity`, `phase`, `rules: Vec<Rule>`, `active_mechanics: Vec<Box<dyn Mechanic>>`, `phase_start_tick`, counters, an event bus, and parked sequence continuations. `RepeatPolicy` controls once-only, per-phase, or periodic firing.

### Mechanic Trait

Mechanics implement `start(ctx)`, `tick(ctx)`, `on_event(ctx, name)`, and `is_finished() → bool`. `MechanicCtx::emit_effect` routes mechanic output through the same effect dispatcher as rules; the built-in `marker` mechanic completes one tick after start and emits `MechanicEnded`.

### Encounter vs Director

| Concern | Director (Phase 7.5) | Encounter System |
|---|---|---|
| Scope | Per-region density | Per-boss instance |
| Triggers | Player count, tick | HP threshold, timer, phase, events |
| Actions | Spawn NPCs (scaled) | Cast skills, spawn adds, change phase, start mechanics |
| Lifecycle | Persistent, always evaluating | Active during boss fight only |

## Lock-On Targeting (`TargetingMode::LockOn`)

TERA-style two-phase multi-target accumulation. Not a persistent camera-lock — a server-side selection session with an open phase, tag phase, and fire phase.

### Activation Flow (Phase 2)

1. **First press** (`UseAbility` with a `LockOn { max_targets }` ability) — opens a `LockOnSession`. No cooldown consumed, no cast starts. Emits `LockOnSessionStarted`.
2. **Tag inputs** (`IntentAction::TagTarget(entity_id)`) — each validated tag adds a target to the session. Allowed even while CC-disabled (selection is conceptually pre-cast).
3. **Second press** (same ability) — closes the session, packages `tagged` targets into `ResolvedTargeting::MultiLockOn { targets }`, calls `cast_ability()`. Cooldown consumed.
4. **Different-ability press** — cancels the existing session (`LockOnCanceled` per target), opens a new session for the new ability.

### Tag Validation

| Check | Detail |
|---|---|
| Active session | Must have an open `LockOnSession` for this caster |
| Duplicate tag | Same entity cannot be tagged twice |
| Max targets | `session.tagged.len() >= session.max_targets` → silently dropped |
| Range | 3-D Euclidean distance ≤ `ability.max_range` (default `DEFAULT_ABILITY_MAX_RANGE = 30.0 m`) |
| Line-of-sight | `physics.line_of_sight(caster_pos, target_pos)` — environment-only raycast |

No cone/dot-product check. Cone checks are exclusive to `AimAssist`.

### Fire-Time Re-Validation

Each tagged target is re-checked at `ApplyDamageFrame` dispatch:
- Entity must still be `Active`.
- 3-D range from caster's **cast-time origin** (not current position).
- Line-of-sight from cast-time origin.

Invalid targets at fire time emit `LockOnCanceled`; valid ones receive `apply_hit_damage()`. `LockOnFired` lists all targets (hit and skipped).

### Session State

```
LockOnSession {
    ability_id: u32,
    tagged: Vec<EntityId>,
    max_targets: u32,
    timeout_at: TickId,       // auto-expire tick
}
```

Storage: `active_lock_on_sessions: HashMap<EntityId, LockOnSession>` — keyed by caster, at most one session per entity. Lives in `TickPipeline` runtime only (not committed to SpacetimeDB).

### Session Termination

| Condition | Cooldown consumed? |
|---|---|
| Player fires (second press) | Yes |
| `ReleaseAbility` cancel | No |
| Timeout (`LOCK_ON_SESSION_TIMEOUT_TICKS = 400`, 20 s) | No |
| Different-ability override | No (old cancelled, new opens) |
| Caster death/despawn (`force_remove_entities`) | N/A |

### MultiLockOn Damage Path

`ApplyDamageFrame` has an explicit `MultiLockOn` branch that **bypasses the hitbox/sensor system entirely**. Damage is applied directly to each valid target via `apply_hit_damage()` — no Rapier collider spawned. Caster faces the first tagged target.

### AimAssist (Soft-Lock) — Separate System

`AimAssist` is a distinct `TargetingMode` for single-target action-combat abilities. Client sends direction + optional `target_hint`.

| Condition | Cone half-angle |
|---|---|
| With `target_hint` | ~10° (cos threshold `AIM_ASSIST_DOT_WITH_HINT = 0.985`) |
| Without `target_hint` | ~15° (cos threshold `AIM_ASSIST_DOT_NO_HINT = 0.966`) |

Pipeline: server raycast first → on miss, iterate entities by range + cone dot product → prefer `target_hint` if valid → else closest. `target_hint` is advisory only — never an authoritative override.

### Constants

| Constant | Value |
|---|---|
| `LOCK_ON_SESSION_TIMEOUT_TICKS` | 400 (20 s at 20 Hz) |
| `DEFAULT_ABILITY_MAX_RANGE` | 30.0 m |
| `AIM_ASSIST_DOT_WITH_HINT` | 0.985 (~10°) |
| `AIM_ASSIST_DOT_NO_HINT` | 0.966 (~15°) |

## Tactical Defense System (`combat/tactical.rs`)

Active hold-to-block with directional validation, a parry window, a team cover system, and timeline-driven dodge iframes. No stamina resource.

### TacticalState

Per-entity struct carried in `combat.tactical: Vec<TacticalState>`, indexed by `EntityIndex`.

| Field | Type | Purpose |
|---|---|---|
| `blocking` | `bool` | Hold-to-block active this tick |
| `block_start_tick` | `Option<TickId>` | When block sequence began (perfect-block window anchor) |
| `block_grace` | `bool` | 1-tick grace period absorbing intent timing gaps |
| `dodge_stacks` | `u8` | Saturating refcount for overlapping iframe windows |
| `movement_conditions` | `MovementConditions` | Bitflags: `ROOTED`, `INPUT_LOCK`, `STUNNED`, `KNOCKED_DOWN`, `FLOATING`, `SLEEPING`, `SILENCED`, `FEARED`. Single source of truth for all CC gate checks. |
| `rooted_until_tick` | `Option<TickId>` | Timed root from `RootForTicks` |
| `arc_state` | `Option<ArcState>` | Kinematic arc (vault, leap, launch, knockback, pull) |
| `is_grounded` | `bool` | Ground contact tracking |
| `arc_recovery_ticks` | `u32` | Timed CC duration to apply on arc landing (DR-reduced at authoring time) |
| `arc_recovery_effect` | `Option<CCEffect>` | Which CC to apply on arc landing (Stun, Knockdown, etc.) |
| `arc_attacker` | `Option<EntityId>` | Original attacker for arc-recovery debuff attribution |
| `fear_source` | `Option<EntityId>` | Fear flee-from target |
| `dr_tracker` | `DRTracker` | Diminishing returns per CC category |
| `dr_immune` | `bool` | Bosses skip DR (use breakbar instead) |

### Blocking (Phase 2 → Phase 6 → Phase 8)

**Phase 2 — Initiation**: `IntentAction::Block(BlockData)` rotates the entity to face `look_dir`, sets `blocking = true`. On first block tick, sets `block_start_tick = current_tick`, emits `BlockStart`. CC-disabled entities cannot initiate. Silenced entities can.

**Phase 6 — Damage Resolution**: Blocking is directional and tiered:

| Check | Rule |
|---|---|
| Dodge iframe | `dodge_stacks > 0` → full evasion, zero damage, no CC. Emit `Dodged`. |
| True damage | `DamageType::True` bypasses block entirely. |
| Directional check | `dot(blocker_facing, direction_to_attacker) ≥ BLOCK_DOT_THRESHOLD (0.0)` → front 180° arc. |
| Perfect block | `current_tick - block_start_tick < PERFECT_BLOCK_TICKS (3)` → **0% damage** (factor 0.0). 150 ms window. |
| Normal block | Otherwise → **50% damage** (factor 0.5). |
| Knockback immunity | Blocked hits do not apply knockback. |
| CC immunity | Blocked hits do not apply crowd control. |

Damage formula: `effective = base_damage × damage_out_mult × damage_in_mult × block_factor`

**Phase 8 — Clearing**: Block uses a state machine with 1-tick grace:
1. If `blocking` was true → reset `blocking` to false (re-assertion needed next tick).
2. If `blocking` missed but `block_start_tick` exists → first miss sets `block_grace = true` (mitigation continues). Second consecutive miss → clear `block_start_tick`, `block_grace`, emit `BlockEnd`.

Blocking implies rooted — `is_rooted()` returns true when `blocking || block_grace`.

### Cover System (Phase 6)

When a target is not self-blocking, the system scans all blocking entities of the **same team** for interposition.

| Constant | Value | Meaning |
|---|---|---|
| `COVER_RADIUS_SQ` | 16.0 | 4-unit radius around target |
| `COVER_DOT_THRESHOLD` | −0.3 | ~110° rear arc behind blocker |
| `COVER_FACTOR` | 0.7 | 30% damage reduction for covered ally |

Cover is bypassed by `DamageType::True`. Emits `Covered { blocker, ability_id, damage_taken }`.

### Dodge / Iframe System (Phase 3)

Dodge is **timeline-driven**, not resource-gated. No stamina or dodge charges.

Ability timelines schedule `StanceBegin { dodge_active: true, rooted }` and `StanceEnd` at specific tick offsets:
- `StanceBegin(dodge_active: true)` → `dodge_stacks.saturating_add(1)`
- `StanceEnd` → `dodge_stacks.saturating_sub(1)`

Saturating refcount allows overlapping iframe windows (e.g. dodge-roll + stoneskin buff) without clobbering. Phase 8 does **not** clear `dodge_stacks` — lifecycle is exclusively managed by Phase 3.

Example — Blink (ability 22): `StanceBegin` at tick 0, `TeleportForward(10.0)` at tick 10, `StanceEnd` at tick 10 → 500 ms iframe.

### Diminishing Returns (DR)

| Parameter | Value |
|---|---|
| DR window | 300 ticks (15 s) |
| 1st application | 1.0× duration |
| 2nd application | 0.5× duration |
| 3rd application | 0.25× duration |
| 4th+ application | 0.0× (immune) |

Tracked per CC category via `DRTracker`. Bosses set `dr_immune = true` and use breakbar instead.

DR categories:

| Category | CC Types |
|---|---|
| `HardCC` | Stun, Knockdown, Sleep, Knockback |
| `Soft` | Fear |
| `Root` | (reserved for future root DR) |
| `Silence` | Silence |

DR formula: `final_ticks = raw_ticks × dr_mult × (1.0 - cc_duration_reduce)`. Immune applications do not extend the window timer.

### CC Application Order (Phase 6)

1. **Block check:** if blocking AND facing attacker → skip all CC application.
2. **Stability check:** `try_consume_stability()` scans target buffs for `stability: Some(true)`. If found, decrements one stack, emits `StabilityConsumed`, skips stability-gated CC. Sleep bypasses stability.
3. **Arc selection (exclusive):** Launch > Pull > Knockback — first match wins. Injects `arc_state` (`gravity_only: false`), sets `FLOATING`. Any `stun_ticks`/`knockdown_ticks` stored as `arc_recovery_ticks`/`arc_recovery_effect` with DR + `cc_duration_reduce` pre-applied. Original attacker tracked via `arc_attacker`.
4. **Immediate timed CC:** Stun and Knockdown apply as timed CC *only* if no arc CC fired.
5. **Always-on CCs:** Sleep, Silence, and Fear always apply regardless of arc selection.

### CC Counterplay

- **Cleanse** (`AbilityAction::Cleanse { count }`): removes up to N oldest `Condition`-type buffs. If any had `cc_effect`, the matching bitflag is cleared via `clear_cc_by_effect`.
- **ClearCC** (`AbilityAction::ClearCC { cc_effect }`): removes a specific CC type's debuff + clears its bitflag (e.g., `ClearCC(Knockdown)` = "Arise").
- **Stunbreak** (`AbilityAction::Stunbreak`): self-only; clears 5 CC types (stun, knockdown, sleep, silence, fear), then applies stunbreak stability buff (buff 401, 2 s, 1 stack). Must set `usable_while_cc: true`.
- **CC Duration Resistance:** `StatBlock.cc_duration_reduce` (from buff `cc_duration_reduce_pct` + equipment, clamped [0.0, 0.75]) reduces all timed CC durations, applied after DR.

### Constants

| Constant | Value | Purpose |
|---|---|---|
| `PERFECT_BLOCK_TICKS` | 3 (150 ms) | Parry window |
| `BLOCK_DOT_THRESHOLD` | 0.0 | Front 180° arc |
| Normal block factor | 0.5 | 50% damage taken |
| Perfect block factor | 0.0 | 0% damage taken |
| `COVER_RADIUS_SQ` | 16.0 (4 m radius) | Ally protection range |
| `COVER_DOT_THRESHOLD` | −0.3 (~110° rear arc) | Cover cone |
| `COVER_FACTOR` | 0.7 | 30% reduction |
| `KNOCKBACK_LIFT` | 3.0 | Knockback arc Y velocity |
| `KNOCKBACK_GRAVITY` | 20.0 | Knockback arc gravity |
| DR window | 300 ticks (15 s) | CC diminishing returns |
| DR multipliers | 1.0 / 0.5 / 0.25 / 0.0 | Per successive application |

---

## See also

- [Tick Pipeline](simulation_worker_tick_pipeline.md) — the phased runtime that executes these rules
- [Physics & Rapier Integration](physics_rapier_integration.md) — collision, movement, and scene queries
- [Game Protocol Boundary](game_protocol_boundary.md) — transport types (`TickId`, `EntityId`, `SimEvent`) built on top of the simulation model
- [FAQ — ECS & Simulation Storage](FAQ.md#ecs--simulation-storage) — common questions about `SimState` and component layout
