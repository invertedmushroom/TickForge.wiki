# Data-Driven Content Pipeline

## Purpose & Role

All game content — abilities, buffs, items, encounters, and dungeon layouts — is defined in RON (Rusty Object Notation) data files rather than hardcoded in Rust. This separates content authoring from simulation code: designers edit `.ron` files, and the coordinator loads them at startup into typed registries that the tick pipeline queries at runtime.

Source: `data/*.ron` (content definitions), `crates/simulation_worker/src/coordinator.rs` (loading functions), `crates/game_core/src/combat/skill.rs` (AbilityRegistry), `crates/game_core/src/combat/status.rs` (BuffRegistry), `crates/game_core/src/stats.rs` (ItemRegistry), `crates/game_core/src/encounter/mod.rs` (EncounterRegistry), `crates/game_core/src/dungeon.rs` (DungeonRegistry).

## Data Files

All files live under `data/` relative to the working directory.

| File | Top-Level Wrapper | Content |
|---|---|---|
| `abilities.ron` | `(abilities: [...], timelines: [...])` | Ability stats + tick-offset action timelines |
| `buffs.ron` | `(buffs: [...])` | Buff templates with modifiers |
| `items.ron` | `(items: [...])` | Equipment items with stat modifiers |
| `encounters.ron` | `(encounters: [...])` | Boss encounter phase-transition rules |
| `dungeons.ron` | `(templates: [...])` | Dungeon geometry, interactables, spawn points |
| `layers.ron` | `(layers: [...])` | Static world layers (id `0..100`): geometry + optional `terrain_set` + collision policy |
| `spawn_rules.ron` | `(rules: [...])` | Director spawn rules (open-world cells, bounding boxes, dungeons) |

## Loading Pipeline

```mermaid
flowchart LR
    A["data/*.ron"] -->|"ron::from_str"| B[Wrapper structs]
    B -->|".register()"| C[Registry HashMaps]
    C --> D[CoordinatorState]
    D --> E[TickPipeline]
```

The coordinator calls five `load_*()` functions at startup. Each:
1. Reads the `.ron` file from disk.
2. Deserializes via `ron::from_str` into a wrapper struct (e.g., `AbilityFile`).
3. Iterates entries and calls `registry.register(entry)` to insert into a `HashMap`.
4. Falls back to a hardcoded default registry (or empty) if the file is missing or malformed.
5. Logs the count loaded: `"Loaded {count} ability/abilities from data/abilities.ron"`.

### Registry Storage

| Registry | Stored On | Key Type | Value Type |
|---|---|---|---|
| `AbilityRegistry` | `TickPipeline.abilities` | `u32` (ability_id) | `AbilityData` + `AbilityTimeline` |
| `BuffRegistry` | `TickPipeline.buff_registry` | `u32` (buff_id) | `BuffTemplate` |
| `ItemRegistry` | `CoordinatorState.items` | `u32` (item_id) | `ItemData` |
| `EncounterRegistry` | `CoordinatorState.encounters` | `String` (encounter name) | `Vec<Rule>` |
| `DungeonRegistry` | `CoordinatorState.dungeons` | `String` (template_id) | `DungeonTemplate` |
| `SpawnRulesRegistry` | `CoordinatorState.spawn_rules` | — | `Vec<SpawnRule>` (indexed by scope) |

`AbilityRegistry` and `BuffRegistry` are owned by the tick pipeline because they're accessed every tick. `ItemRegistry`, `EncounterRegistry`, and `DungeonRegistry` are owned by the coordinator because they're accessed only on spawn/setup operations.

## Abilities (`abilities.ron`)

### AbilityData

Each ability defines its combat stats. All fields except `ability_id` and `name` use `#[serde(default)]` so only non-default values need to appear in the RON file:

| Field | Type | Default | Purpose |
|---|---|---|---|
| `ability_id` | `u32` | required | Unique identifier |
| `name` | `String` | required | Display name |
| `base_damage` | `f32` | `0.0` | Raw damage before multipliers |
| `damage_type` | `DamageType` | `Physical` | Physical / Magical / True |
| `shape` | `SkillShape` | — | Sphere / Cone / CapsuleSweep / Projectile / LineSweep / HazardZone |
| `threat_multiplier` | `f32` | `1.0` | Threat generated = damage × this value |
| `on_hit_buffs` | `Vec<u32>` | `[]` | Buff IDs applied to target on hit |
| `knockback_force` | `f32` | `0.0` | Impulse away from attacker |
| `allow_reentry` | `bool` | `false` | Target can be hit again after leaving hitbox |
| `pierce` | `bool` | `false` | Projectile passes through targets |
| `damage_interval_ticks` | `u32` | `0` | Periodic re-damage interval (0 = single-hit) |
| `targeting_mode` | `TargetingMode` | `DirectionTarget` | Server-side targeting validation |
| `cast_facing_policy` | `CastFacingPolicy` | `PreserveBody` | Whether to rotate caster on cast |
| `projectile_speed` | `Option<f32>` | `None` (→ 1.0) | Units per tick |
| `max_range` | `Option<f32>` | `None` (→ 30.0) | Max range for ground target / projectile |
| `max_rewind_ticks` | `Option<u32>` | `None` (→ global 4) | Per-ability lag compensation cap |
| `target_filter` | `TargetFilter` | `Hostile` | Hostile / Friendly / All |
| `heal_amount` | `f32` | `0.0` | Friendly-filter heal per hit. > 0 routes through `HealthStore::apply_healing` in Phase 6 (skips dodge/block/cover/CC/threat) |
| `usable_while_cc` | `bool` | `false` | Can cast while stunned/knocked |
| `require_grounded` | `bool` | `true` | Player gate: cast rejected if airborne when true |
| `charge_roots_while_charging` | `bool` | `true` | Whether charging roots the caster until release |
| `lock_on_timeout_ticks` | `Option<u32>` | `None` (→ 400) | Lock-on session auto-cancel timeout |
| CC fields | `u32` | `0` | `stun_ticks`, `knockdown_ticks`, `sleep_ticks`, `silence_ticks`, `fear_ticks` |
| Arc fields | `f32` | `0.0` | `knockback_force`, `pull_force`, `launch_lift`, `launch_recovery_ticks` |
| Charge | `Option<Vec<ChargeTierDef>>` | `None` | Hold-to-release tiers (min_ticks, damage_mult) |

### AbilityTimeline

Each ability has a timeline of tick-offset actions that drive the hitbox lifecycle, cooldowns, combos, and movement:

```ron
(ability_id: 1, actions: [
    (tick_offset: 0, action: SpawnHitbox(shape: CapsuleSweep, offset: (x: 0.0, y: 0.5, z: 1.5))),
    (tick_offset: 2, action: ApplyDamageFrame),
    (tick_offset: 4, action: RemoveHitbox),
    (tick_offset: 4, action: CooldownStart(duration_ticks: 20)),
])
```

**Available actions:**

| Action | Effect (Phase 3) |
|---|---|
| `SpawnHitbox { shape, offset }` | Create unarmed logical hitbox using ability defaults |
| `SpawnConfiguredHitbox { shape, offset, effect, rules }` | Same as `SpawnHitbox` but with per-hitbox `HitEffectSpec` / `HitboxRules` overrides snapshotted onto the active hitbox |
| `ApplyDamageFrame` | Materialize Rapier sensor, arm hitbox |
| `RemoveHitbox` | Destroy sensor, remove hitbox |
| `CooldownStart { duration_ticks }` | Start ability cooldown |
| `OpenFollowUpWindow { duration_ticks, next_ability_id }` | Open combo window (see Combo Routing below) |
| `ApplyBuff { buff_id }` | Apply self-buff from registry |
| `StanceBegin { dodge_active, rooted }` | Start iframe / root window |
| `StanceEnd` | End iframe |
| `ArcMovement { speed, lift, gravity }` | Kinematic vault/leap |
| `RootForTicks { ticks }` | Timed root |
| `SetMovement { movement }` | Free / InputLocked / Rooted |
| `Telegraph { impact_delay }` | Emit warning to targets |
| `Cleanse { count }` | Remove N oldest Condition debuffs |
| `ClearCC { cc_effect }` | Remove specific CC type |
| `Stunbreak` | Clear all CC + apply stability |
| `TeleportBehindTarget` | Reposition behind target |
| `TeleportForward` | Reposition forward along facing |

### Combo Routing

Abilities can chain into follow-up abilities via `OpenFollowUpWindow`:

1. Timeline fires `OpenFollowUpWindow { duration_ticks: 10, next_ability_id: 4 }`
2. `active_windows` map stores `(caster, ability_id) → (next_ability_id, expiry_tick)`
3. If the player presses the same ability again within the window, Phase 2 `cast_ability()` redirects to the follow-up ability
4. Each combo step is a first-class ability with its own timeline, damage, and cooldown

Example: Slash (1) → Slash Combo (4) — 10-tick (0.5 s) window after Slash hitbox removed. Slash Combo has higher damage (35 vs 25) and its own cooldown.

### Cast-Facing Model

`resolve_cast_snapshot` computes an execution-facing vector from the resolved targeting, then optionally rotates the actor body according to `CastFacingPolicy`:

| Policy | Behavior |
|---|---|
| `PreserveBody` | Actor rotation untouched |
| `FaceAimDirection` | Rotates body to the computed execution-facing vector |
| `FaceResolvedTarget` | Rotates body only when there is a concrete entity/point target |

`DirectionTarget` uses the submitted direction, `EntityTarget`/`GroundTarget`/`LockOn` derive execution-facing from the resolved target, and `SelfCast`/`CasterOffset` keep the current body facing.

Important nuance: execution-facing and body rotation are no longer identical in all cases. The worker preserves full 3-D execution-facing for directional aim and projectile launch, while physical body rotation remains yaw-only when applying facing to the actor transform. In practice this means pitched crosshair aim can launch projectiles upward or downward without tilting the whole character capsule.

### Runtime Access

The `ability_prop` helper provides type-safe access with defaults:

```rust
fn ability_prop<T>(&self, id: u32, f: fn(&AbilityData) -> T, default: T) -> T
```

Used across 16+ call sites in controller, skill_dispatch, and combat modules.

## Buffs (`buffs.ron`)

### BuffTemplate

```ron
(buff_id: 200, name: "PowerUp", buff_kind: Boon,
 duration_ticks: Some(40), max_stacks: 1,
 modifiers: (damage_out_pct: Some(0.25)))
```

| Field | Type | Purpose |
|---|---|---|
| `buff_id` | `u32` | Unique identifier |
| `name` | `String` | Display name |
| `buff_kind` | `BuffKind` | `Boon` (beneficial) or `Condition` (harmful) |
| `duration_ticks` | `Option<u32>` | `None` = permanent |
| `max_stacks` | `u32` | Max concurrent stacks |
| `removal_policy` | `BuffRemovalPolicy` | `Normal` or `MechanicLocked`; locked buffs are skipped by cleanse/stunbreak and removed by forced encounter cleanup |
| `modifiers` | `BuffModifiers` | Phase-specific effect fields (all `Option`) |

### BuffModifiers

Each field is read by a specific pipeline phase:

Boss-control mechanics should prefer authored buffs over bespoke Rust flags. For example, Manaya's Core uses a mechanic-locked boon with `ai_override: Some(ForceIdle)` and `root: Some(true)` to stop normal boss AI and movement while still allowing scripted `CastSkill` effects from encounter rules.

| Field | Phase | Effect |
|---|---|---|
| `damage_out_pct` | 6 | Outgoing damage multiplier delta (+0.25 = +25%) |
| `damage_in_pct` | 6 | Incoming damage multiplier delta |
| `speed_pct` | 2 | Movement speed multiplier delta |
| `cooldown_reduce_pct` | 3 | Cooldown reduction (clamped 0–0.99) |
| `ai_override` | 7 | ForceFlee / ForceIdle / ForceFocus |
| `root` | 2, 7 | Prevents all movement |
| `stability` | 6 | Absorbs one incoming CC per stack |
| `cc_effect` | 8b | Stun / Knockdown / Sleep / Silence / Fear |
| `cc_duration_reduce_pct` | 8b | CC duration reduction |
| `dot_damage` / `dot_interval_ticks` | 8b | Damage-over-time |
| `dot_damage_type` | 8b | DamageType for DoT ticks (defaults to Physical) |
| `stealth` | — | Hides from enemy teams |

At runtime, `ActiveBuff::from_template()` creates an instance from the template, stamping `source`, `target`, `expires_at`, and `last_dot_tick`.

## Items (`items.ron`)

### ItemData & EquipmentModifiers

```ron
(item_id: 2, name: "Leather Vest",
 modifiers: (max_hp: 20.0, damage_in: -0.05))
```

Equipment modifiers are **flat additive** values folded into `StatBlock::compute()`:

| Field | StatBlock Effect |
|---|---|
| `max_hp` | `spawn_max_hp + equip.max_hp` |
| `attack_power` | `base + equip.attack_power` |
| `speed` | `(base + equip.speed) × (1 + buff_speed_pct)` |
| `damage_out` | `(1 + equip.damage_out + buff_dmg_out)`, clamped ≥ 0.05 |
| `damage_in` | `(1 + equip.damage_in + buff_dmg_in)`, clamped ≥ 0.05 |
| `cooldown_reduce` | Clamped [0, 0.99] |
| `cc_duration_reduce` | Clamped [0, 0.75] |

Stats are recomputed in **Phase 1.5** whenever equipment changes or buff dirty flags are set.

## Encounters (`encounters.ron`)

### EncounterDef

```ron
(name: "default", rules: [
    (
        id: "phase2_at_50",
        when: OnHpBelow(percent: 0.5),
        cond: Always,
        effects: [ChangePhase(phase: Phase2)],
        repeat: Once,
    ),
])
```

| Trigger | Fires When |
|---|---|
| `OnEnter { phase }` | Boss enters a specific phase |
| `OnHpBelow { percent }` | Boss HP crosses threshold |
| `OnAfter { ticks }` | Elapsed ticks since phase start |
| `OnEvery { ticks }` | Periodic cadence |
| `OnEvent { event_name }` | Named encounter bus event |
| `OnEntityDied { tag }` | Boss/add with matching tag died |
| `OnCounter { name, op, value }` | Encounter counter comparison flips true |
| `OnMechanicEnded { name }` | Mechanic completes or is cancelled |
| `OnVolumeEnter` / `OnVolumeExit` | Entity crosses tagged volume boundary |

Conditions include scalar gates (`PhaseIs`, `HpPctCmp`, `CounterCmp`), boolean composition (`All`/`Any`/`Not`), volume counts (`OccupancyCmp`), exact zone membership (`VolumeOccupantsExactlyOneOf`), and active mark checks (`AllVolumeOccupantsHaveBuff`).

| Effect | Runtime behavior |
|---|---|
| `ChangePhase { phase }` | Transition boss to Phase1/Phase2/etc. |
| `CastSkill { skill_id, target }` | Cast ability through the normal boss ability path |
| `ReplaceAbilityList { ability_ids }` | Swap the boss AI ability set |
| `StartMechanic { name, params }` / `StopMechanic { name }` | Start or cancel a mechanic from the registry |
| `ApplyBuff` / `RemoveBuffs` | Apply, swap, or remove buffs through the status pipeline |
| `SpawnAdds { archetype, count, tags }` | Spawn tagged adds and create `encounter_add` memberships |
| `Telegraph { skill_id, target, lead_ticks }` | Emit `TelegraphWarning` |
| `EncounterCue { target, cue_id, anchor, shape, lead_ticks, duration_ticks }` | Emit client-visible mechanic presentation data such as boss-anchored rings |
| `IncrementCounter` / `IncrementZoneCounter` | Mutate encounter-local counters or queue world counter commits |
| `EmitEncounterEvent { name }` | Push a private encounter-bus event for other rules |
| `SpawnVolume` / `DespawnVolume` | Create/remove tagged encounter sensors |
| `Sequence` / `Wait` / `Parallel` | Compose multi-tick or same-tick effect chains |

Rules use `RepeatPolicy` (`Once`, `OnEachPhaseEntry`, `EveryNTicks`) rather than an authored `fired` flag. The `EncounterRegistry` is keyed by encounter `name`; `npc_config.encounter_name` on a boss selects the script, with fallback to `"default"`.

`MechanicParams` carries scalar maps (`ints`, `floats`, `strings`) plus `zones: Vec<MechanicZoneParam>`. A zone defines `tag`, `shape`, `anchor`, `priority`, optional `buff_id`, and optional `lifetime_ticks`. `timed_volume_pulse` uses those zones to spawn its own arena/distance bands, then emits authored `first_pulse_event` and `pulse_event` names. Encounter rules own any buff application, boss control, client cues, strict-swap validation, failure event, cleanup, and wipe composition.

### Timed Volume Pulse

`timed_volume_pulse` is the generic "spawn volumes, wait, pulse" mechanic. It has no knowledge of Manaya, marks, wipes, or boss locks.

| Param | Location | Meaning |
|---|---|---|
| `initial_delay_ticks` | `ints` | Ticks from mechanic start to the first pulse event |
| `pulse_interval_ticks` | `ints` | Ticks between later pulse events if the mechanic is left running |
| `first_pulse_event` | `strings` | Encounter bus event emitted by pulse 0 |
| `pulse_event` | `strings` | Encounter bus event emitted by pulse 1+ |
| `zones` | `zones` | Mechanic-owned volumes spawned on start and despawned on stop |

The shipped Manaya demo uses it as a one-pulse window: `start_core` applies the boss lock and cues, `initial_delay_ticks` gives players time to stand in the rings, `core_pulse` resolves marks, and `core_pulse_cleanup` stops the mechanic. A different encounter can keep it running and use `pulse_interval_ticks` for repeated checks.

### Encounter Cues

`EncounterCue` is presentation data for clients, not an internal rule event. `lead_ticks` is converted by the worker into `starts_at_tick = current_tick + lead_ticks`; `duration_ticks` produces `expires_at_tick`. Use `target: Boss` for a single area cue anchored on the boss, `target: AllPlayers` for per-player UI cues, and `anchor: FixedPoint` for static world markers. Shapes are `None`, `Sphere`, or `Ring`; ring cues carry `inner_radius`, `outer_radius`, and `half_height` so the client can render the same bands used by encounter volumes.

### Manaya Authoring Pattern

Manaya's Core is authored from four independent pieces:

1. A boss-control buff (`802`) with `ai_override: Some(ForceIdle)` and `root: Some(true)`.
2. Three mechanic-locked player marks (`800`, `803`, `801`) applied through `ApplyBuff(... ReplaceAny([800, 801, 803]))`.
3. Three `FollowBoss` ring volumes plus an arena volume owned by `timed_volume_pulse`.
4. RON rules that validate exact placement and previous marks with `VolumeOccupantsExactlyOneOf` and `AllVolumeOccupantsHaveBuff`.

The demo expects exactly one player in each ring. A solo test run should fail the placement rule and drive the authored `manaya_core_failed` response; that is a content validation result, not a runtime error.

## Dungeons (`dungeons.ron`)

### DungeonTemplate

```ron
(template_id: "test_dungeon_01", name: "Training Grounds",
 max_players: 4, spawn_point: (0.0, 1.0, 0.0),
 geometry: [
     (shape: Cuboid(half_x: 25.0, half_y: 0.5, half_z: 25.0),
      position: (0.0, -0.5, 0.0)),
 ],
 interactables: [
     (local_id: 1, kind: Gate, position: (0.0, 1.0, -10.0), linked_to: Some(2)),
     (local_id: 2, kind: Switch, position: (5.0, 1.0, -8.0), linked_to: Some(1)),
     (local_id: 3, kind: BossSpawn(npc_name: "TrainingDummy", encounter_name: Some("runtime_actions_demo")), position: (0.0, 1.0, -15.0)),
 ])
```

| Field | Type | Purpose |
|---|---|---|
| `template_id` | `String` | Unique key for the registry |
| `name` | `String` | Display name |
| `max_players` | `u32` | Instance player capacity |
| `spawn_point` | `[f32; 3]` | Player spawn position |
| `geometry` | `Vec<GeometryDef>` | Static colliders (Cuboid / Cylinder / Heightfield / TriMesh) |
| `interactables` | `Vec<InteractableDef>` | Gates, switches, chests, spawn points |
| `collision_policy` | `LayerCollisionPolicy` | Player-player collision toggle |
| `terrain_set` | `Option<String>` | Optional baked-terrain reference (resolved per `docs/plan/plan.md` §4.8b) |

**Interactable kinds:** `Gate`, `Switch`, `Chest`, `BossSpawn(npc_name, encounter_name)`, `NpcSpawn(npc_name)`.
**Linking:** `linked_to: Some(local_id)` connects switches to gates.
**Prerequisites:** `required_buff` / `required_item` gate interaction.
**Body shapes:** `InteractableDef.body_shape: Option<BodyShapeDef>` optionally overrides collider shape. When omitted, the loader assigns kind defaults (Gate→`GateCuboid`, Switch→`SwitchCuboid`, Chest→`ChestCuboid`, BossSpawn→`BossCapsule`, NpcSpawn→`NpcCapsule`).

## glTF Terrain Import (`cargo xtask dev import-terrain`)

Baked terrain meshes referenced by `WorldLayerDef.terrain_set` and `DungeonTemplate.terrain_set` are produced offline by the xtask importer (`xtask/src/main.rs::dev_import_terrain`). The importer is data-pipeline tooling, not a runtime registry: it pushes rows into the SpacetimeDB `terrain_set` / `terrain_chunk` / `terrain_manifest` tables that the worker subscribes to.

Pipeline steps:

1. `gltf::import` validates the source file (`.gltf` or `.glb`).
2. The default-scene root nodes are walked recursively; each primitive's positions are transformed by the accumulated 4×4 column-major node matrix and pushed into a flat triangle pool. The user's `--scale` / `--offset-x/y/z` is applied **after** node transforms (so a glTF that already bakes a unit conversion in its root node should not pass `--scale` again).
3. Triangles are bucketed onto an XZ chunk grid (`--chunk-size`, default 32 m) by centroid.
4. Each non-empty chunk is welded (exact f32 bit-pattern equality) into a flat `vertices: Vec<f32>` + `indices: Vec<u32>` pair. Parry's `MERGE_DUPLICATE_VERTICES` performs the final fuzzy weld server-side when the worker builds the Rapier trimesh.
5. The importer calls the three admin reducers via plain HTTP POST (not `spacetime call`, which hits the Windows command-line length limit on large vertex arrays):
  - `terrain_set_upsert(name, content_hash, version)` once.
  - `terrain_chunk_upsert(set_id, morton, vertices, indices, lod)` per chunk.
  - `terrain_manifest_upsert(set_id, morton, content_hash, version)` per chunk.
6. After `terrain_set_upsert` the importer queries the DB to resolve the auto-incremented `terrain_set_id`. The `--set-id` flag is a fallback only.

Once the rows land, the worker's `terrain_set` / `terrain_chunk` `on_insert` callbacks enqueue `TerrainEdit::Insert` records on the deferred queue and `coordinator::materialize_layer` / `TerrainState::drain` apply them to the matching layer at the next tick boundary (see `wiki/instancing_and_dungeons.md`).

The Bevy client renders the same source asset directly via `terrain.rs` (`TerrainPlugin`) using the `assets/terrain/{set_name}/{set_name}.gltf` convention, so collision (server) and visual (client) come from one authoritative source file.

## Spawn Rules (`spawn_rules.ron`)

Director events are authored here instead of hardcoded in the coordinator. Schema lives in `game_schema::spawn`; loaded into `SpawnRulesRegistry` (in `game_core::spawn_rules`) by `load_spawn_rules()` at startup.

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

| Field | Type | Purpose |
|---|---|---|
| `rule_id` | `String` | Diagnostics label |
| `scope` | `SpawnScope` | `OpenWorldCell(rx, rz)` / `OpenWorldAny(rx_min, rx_max, rz_min, rz_max)` / `Dungeon(template_id)` |
| `trigger` | `SpawnTrigger` | `WorldPhase(phase_name)` / `PlayerCountAtLeast(n)` / `OnEvent(event_name)` (reserved) |
| `spawns` | `Vec<SpawnEntityDef>` | `kind`, `max_hp`, `offset` (relative to region center) |
| `cooldown_ticks` | `u64` | Minimum ticks between firings |
| `max_activations` | `u32` | `0` = unlimited |
| `scaling` | `Option<SpawnScaling>` | Optional per-event scaling override (see [Encounter & Director](encounter_and_director.md)) |

**Registration lifecycle** (coordinator):

| Scope | Registered | Cleared |
|---|---|---|
| `OpenWorldCell` / `OpenWorldAny` | `on_applied` at startup (bounding box expands into one event per cell) | Never |
| `Dungeon(template_id)` | `instance.on_insert` when the instance's template matches | `instance.on_update` → `Expired`, via `SimulationRunner::clear_director_for_layer(layer)` |

**Deferred:** `SpawnTrigger::OnEvent` is schema-only and skipped. `SpawnScaling::per_level_hp_mult` / `level_source` are parsed but inert (no player-level system in sim state yet). Hot-reload is not supported — restart the worker after editing.

## Authoring Workflow

1. Edit the appropriate `data/*.ron` file.
2. Restart the simulation worker (registries are loaded at startup, not hot-reloaded).
3. RON syntax errors are caught at `ron::from_str` — the coordinator logs the error and falls back to the hardcoded default registry (abilities, items) or an empty registry (buffs, encounters, dungeons).

**Adding a new ability:**
1. Add an `AbilityData` entry to `data/abilities.ron` under `abilities:`.
2. Add a matching `AbilityTimeline` entry under `timelines:` with the same `ability_id`.
3. Reference the `ability_id` in NPC `npc_ability_ids` configs or player loadout definitions.

**Adding a new buff:**
1. Add a `BuffTemplate` entry to `data/buffs.ron`.
2. Reference the `buff_id` from ability `on_hit_buffs` or timeline `ApplyBuff` actions.

## See Also

- [Hitbox & Sensor System](hitbox_and_sensor_system.md) — How ability timelines drive hitbox lifecycle
- [NPC AI & Threat](npc_ai_and_threat.md) — `npc_ability_ids` references ability IDs from this pipeline
- [Game Core Simulation Model](game_core_simulation_model.md) — `StatBlock` computation from equipment + buffs
- [Encounter & Director](encounter_and_director.md) — How encounter rules drive boss phases
