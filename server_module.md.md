# Server Module

## Purpose & Role

The `server_module` is the authoritative SpacetimeDB module for the game world. Its job is not to simulate every rule itself, but to own the **persistent truth** that the rest of the system agrees on. It defines who exists, what state they are in, which intents are queued, and which tick is current.

Essentially, this module is the persistence boundary. It separates simulation logic from database mutation, acting as the primary persistence owner for authoritative tables like entities, player intents, and health.

## API Surface

The public surface is small and focused on reducers and views:

* **Reducers (`reducers.rs`)**:
  * Common reducers include:
    * `init` — seeds the world and starts the tick loop
    * `client_connected`, `client_disconnected` — connection lifecycle hooks
    * `tick_trigger` — advances the canonical simulation tick (scheduler only)
    * `submit_intent` — single-shot intake; validates and stores one player action for the next simulation tick
    * `submit_intents_batch` — redundancy resend (up to 16 entries) so a single dropped reducer call doesn't lose input
    * `spawn_player`, `spawn_npc` — entity creation helpers
    * `commit_tick_results` — called by the simulation worker to persist the main TickResult projection (transforms, health, combat events, world events, consumed intents, entity state, regions, buffs, cleared buff entities, NPC state, director spawns, encounter-add memberships, interactable updates, **death state inserts**)
    * `commit_boss_phase`, `increment_zone_counter` — current follow-up reducers for Tier 1 encounter/world outputs after a successful main tick commit
    * `world_clock` — scheduled Tier 2 reducer; currently upserts `world_phase` from hardcoded `zone_counter` thresholds
    * `register_worker`, `clear_events` — worker registration and event GC
    * Economy reducers: `equip_item`, `unequip_item`, `swap_item`, `loot_item`, `respawn_player`
    * `debug_*` reducers gated behind the `debug` feature for testing: `debug_set_hp`, `debug_apply_buff`, `debug_teleport`, `debug_grant_item`, `debug_remove_entity`, `debug_spawn_boss`, `debug_spawn_scenario`, `debug_set_layer`, `debug_set_team`, `debug_join_instance` (bypasses party check for solo instance testing)

    Note: the module exposes a larger set of reducers (admin, economy, and debug helpers). See the source for the full list and argument shapes.
* **Views (`views.rs`)**: 
    * Provides AOI (Area of Interest) filtered read models for clients, such as `nearby_transforms`, `nearby_health`, and `nearby_entities`.

### Selected Tables (server persistence)

Key persisted tables include (not exhaustive):

- `module_config`, `sim_tick`, `tick_schedule`
- `entity`, `entity_transform`, `entity_health`, `entity_region`, `entity_team`, `entity_layer`, `stealthed_entity`
- `player_intent`, `client_sequence`, `player_inventory`, `player_equipment`, `bank`
- `active_buff`, `npc_state`, `npc_config`, `encounter_add`
- `boss_phase`, `zone_counter`, `world_phase`, `npc_goal`

`npc_config` carries per-NPC behavior tuning: `passive` (training dummy), `no_chase` (stationary fighter), up to 4 `ability_id` slots, `leash_radius` (0 = no leash; distance from home before evade), `aggro_radius` (0 = disabled; proximity aggro scan range), optional `encounter_name` for boss rule lookup, and optional `body_shape` for per-entity capsule/collider sizing. `encounter_add` ties DB-assigned scripted add IDs back to their owning boss plus authoring tags. `interactable_config` carries per-entity interaction metadata: `interact_kind`, `linked_entity`, `required_buff`, `required_item`, `interact_range`, `body_shape` (authoritative prop shape discriminant), and `state`.
- `combat_event`, `world_event`
- `trusted_worker`
- `terrain_set`, `terrain_chunk`, `terrain_manifest`, `terrain_core` — voxel terrain tables (§4.8b Phase 1). `terrain_set` names a baked terrain (one row per authored terrain name); `terrain_chunk` holds per-chunk baked mesh data (`vertices: Vec<f32>`, `indices: Vec<u32>`) keyed by `(terrain_set_id, chunk_morton)`; `terrain_manifest` tracks `content_hash` + `version` for diff-based rebake; `terrain_core` stores per-voxel Dual Contouring data (Hermite normals, QEF offset, material). `chunk_morton` encodes 3-D chunk coordinates as a 64-bit zyx-interleaved Morton code with a `±2²⁰` chunk bias (encoder/decoder in `game_schema::morton`). The simulation worker subscribes to `terrain_set` and `terrain_chunk`; terrain_manifest and terrain_core are currently editor-only.

These tables are the authoritative backing for the worker and client flows; changes here affect commit logic and views.

### Terrain Editor Reducers

Three admin-gated terrain upsert reducers ship alongside the core gameplay reducers (gated `is_module_admin || is_debug_caller`):

- `terrain_set_upsert(name, content_hash, version)` — insert or update a named terrain set.
- `terrain_chunk_upsert(set_id, morton, vertices, indices, lod)` — upsert one baked chunk mesh. Validates `vertices.len() % 3 == 0` and all `indices < n_verts`. Resolves existing `row_id` via the `(terrain_set_id, chunk_morton)` index.
- `terrain_manifest_upsert(set_id, morton, content_hash, version)` — upsert the manifest row for a chunk. Used by offline baking tools to track which chunks are dirty without re-uploading mesh data.
- `terrain_core_upsert` — deferred until the voxel editor pipeline ships (no current caller; per-voxel payload is large).

### `DeathStateInsertInput` (commit wire type)

The `commit_tick_results` reducer receives a `death_state_inserts: Vec<DeathStateInsertInput>` parameter. Each entry is produced by the worker's Phase 8b finalization — not derived by the reducer from observed lifecycle transitions. The reducer inserts the row verbatim and applies respawn-timing policy (`RESPAWN_DELAY_TICKS = 100`). This means `killer_entity`, `layer`, and `death_pos_*` come from authoritative worker state (`last_damage_source`/top-threat, `layer_of_idx`, `physics.get_transform`) rather than being fabricated from DB lookups with silent fallbacks.

## Security: Row-Level Security (RLS)

Three tables — `entity_transform`, `entity_health`, and `entity` — carry position, HP, and identity data for every entity in the world. Without protection a malicious client could subscribe to these raw tables and build a "maphack" showing every entity across all regions.

The module uses SpacetimeDB's `#[client_visibility_filter]` (behind the `unstable` feature) to lock these tables down at the database layer:

```rust
#[client_visibility_filter]
const ENTITY_TRANSFORM_ACCESS: Filter = Filter::Sql("
    SELECT entity_transform.*
    FROM entity_transform
    JOIN trusted_worker ON entity_transform.rls_group = trusted_worker.rls_group
    WHERE trusted_worker.worker_identity = :sender
");
```

Each filter performs an equi-join against `trusted_worker` on a sentinel column `rls_group` (always `0`, btree-indexed). Because SpacetimeDB's subscription engine requires an indexed equi-join — cross-joins are not supported — the sentinel column satisfies that constraint at near-zero storage cost.

**Effect:**

| Caller | Raw table access | View access |
|---|---|---|
| Anonymous / normal client | **Empty** (RLS blocks) | `nearby_*` views work normally |
| Registered worker | Full rows (identity in `trusted_worker`) | Full rows |

Clients continue to receive data through AOI views (`nearby_transforms`, `nearby_health`, `nearby_entities`, `my_region`), which run as module code and bypass RLS. The worker, whose identity is in `trusted_worker`, retains full access for commit and subscription.

The RLS filters live in `rls.rs`.

## Architecture



The module is built around three distinct concerns:
1.  **Persistence contracts (`tables.rs`)**: Defines the authoritative SpacetimeDB rows.
2.  **Mutation logic (`reducers.rs` + `reducers/`)**: Validates and applies state changes. The top-level `reducers.rs` contains the core reducers; the `reducers/` directory exists for future modular splits.
3.  **Read projections (`views.rs`)**: Exposes safe, filtered views to clients.

```mermaid
flowchart TD
  Client[Client] -->|subscribe| Views["Views (AOI)"]
  Client -->|intent| Reducers[Reducers]
  Client -.-x|"blocked by RLS"| Tables["Tables (entity, transform, health)"]
  Worker[Trusted Worker] -->|subscribe + commit| Tables
  Reducers --> Tables
  Tables --> Views
  RLS["RLS Filters (rls.rs)"] -.->|restrict| Tables
  Schema[Game Schema] --> Reducers
```

## Core Logic

### Tick Ownership
The `tick_trigger` acts as the heartbeat. It advances the canonical tick while verifying the scheduler's identity. This prevents "racing" ticks and prunes the backlog to stop unbounded lag.

### Intent Intake
The `submit_intent` reducer is the single-shot handoff point between client and server. It:
* Verifies entity ownership.
* Rejects stale or duplicate sequence numbers.
* Enforces a queue cap (`MAX_QUEUED_INTENTS`).
* Stores the `PlayerIntent` for consumption by the worker, bound to `target_tick = current_tick + 1`.
* Advances `client_sequence.last_processed_sequence` only on a successful insert (never on stale rejection or queue-full drop), so a transient drop never permanently masks a sequence id.

### Intent Bundling
`submit_intents_batch` is a redundancy-only sibling reducer accepting up to `MAX_BATCH_LEN = 16` `BatchedIntent` entries. It:
* Sorts the batch by `sequence_id` ascending.
* Idempotently skips entries whose `sequence_id <= last_processed_sequence` *or* that collide with an already-queued row.
* Binds new entries to the same `target_tick = current_tick + 1` as the single-shot path.
* Applies the `MAX_QUEUED_INTENTS` cap to the *resulting* queue depth, silently dropping tail entries when full so the client can resend them on the next batch tick.
* Logs `inserted` / `stale` / `duplicate` / `dropped_queue_full` per call (`debug` for non-trivial activity, `warn` whenever any tail was dropped). All-duplicate redundant resends log nothing.

The Bevy client mirrors this with a 12-deep `IntentRingBuffer` (`crates/game_client_bevy/src/input.rs`) that resends the unacked tail at 20 Hz, structurally absorbing single-call drops without losing input. See [Intent Lifecycle Contract](../docs/contracts/intent_tick_contract.md) for the full ordering rules.

### Tier 1 / Tier 2 Orchestration
`commit_tick_results` is the main atomic tick projection path. Today, `boss_phase` and `zone_counter` still land through follow-up reducers (`commit_boss_phase`, `increment_zone_counter`) after the main commit succeeds, so those outputs are not yet atomic with the rest of the tick.

`world_clock` is the scheduled Tier 2 reducer. It currently reads `zone_counter` and upserts `world_phase` using hardcoded threshold rules. Automated `npc_goal` writing is still planned; the worker-side read bridge already exists.

## Configuration & Dependencies

* **`game_schema`**: The module's primary dependency. It uses the shared schema crate with SpacetimeDB support enabled to derive database traits for shared gameplay types.
* **Worker Alignment**: The rules for sequencing, ownership, and timing must remain perfectly aligned with the **Simulation Worker’s** tick pipeline, as the worker is the primary consumer of the tables produced here.

## Error Handling & Resilience

The module is **defensive by design**:
* **Input Validation**: Rejects invalid ownership or overfilled queues immediately to prevent "bad data" from entering the persistent state.
* **Drift Protection**: `tick_trigger` protects against scheduler drift. A delayed server is considered better than a divergent one.

## Related Flows

The main flow follows this path: 
**Client Intent** → **`submit_intent`** → **Simulation Worker** → **Authoritative Tables** → **Client Views**.

```mermaid
flowchart LR
  Client[Client] -->|submit| Intent[submit_intent]
  Intent -->|store| Queue[PlayerIntent]
  Queue -->|next tick| Worker[Simulation Worker]
  Worker -->|commit| Tables[Authoritative Tables]
  Tables -->|AOI| Views[Nearby Views]
  Views -->|read| Client
```

This module is the persistence anchor. By owning the rules for what gets written and when, it allows the simulation worker to be deterministic and the clients to be reactive.

---

## See also

- [Simulation Worker Coordinator](simulation_worker_coordinator.md) — the worker that consumes these tables and calls commit reducers
- [FAQ — Security & Table Visibility](FAQ.md#security--table-visibility) — common questions about RLS and table access
- [Glossary — SpacetimeDB](glossary.md#spacetimedb) — quick term definitions for reducers, views, subscriptions
