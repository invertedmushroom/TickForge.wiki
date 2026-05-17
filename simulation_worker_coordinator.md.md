# Simulation Worker Coordinator

## Purpose & Role

The `simulation_worker` coordinator exists to keep the native simulation worker in lockstep with SpacetimeDB’s authoritative tick stream. It acts as the "glue" between an in-memory, deterministic simulation and the database reducers that persist the results. 

**Key Responsibilities:**
* Subscribes to necessary authoritative tables.
* Waits for the next authoritative tick signal.
* Gathers pending player intents.
* Advances the simulation runner.
* Commits resulting state changes back to the database.

This module is the **orchestrator**, not the simulation logic itself. It handles the lifecycle (connect, subscribe, drive, commit, retry) while leaving the actual physics and rules to the `simulation_runner` and the `tick_pipeline`.

## API Surface

The public surface is operational and focused on the worker's lifecycle:

* **`coordinator.rs`**: The top-level driver. It manages the SpacetimeDB connection, table subscriptions, and the commit/retry loop.
* **`simulation_runner.rs`**: The execution bridge. It turns authoritative inputs into a `TickResult` using the shared simulation model.
* **`tick_driver.rs`**: The logic gate. It translates tick availability and intent readiness into a stable progression model to ensure the worker doesn't get ahead of the server.

## Architecture

The module is built around a strict control loop: **Observe → Prepare → Run → Publish**. The worker is reactive; it cannot "invent" world state and only advances when canonical inputs are ready.



```mermaid
flowchart TD
  DB[SpacetimeDB] -->|tables| Coord[Coordinator]
  Coord -->|seed| Runner[Simulation Runner]
  Coord -->|intents| Driver[Tick Driver]
  Driver -->|tick| Runner
  Runner -->|result| Coord
  Coord -->|commit| DB
  DB -->|ack| Coord
  Coord -->|retry| Driver
```

**Single-tick sequence:**

```mermaid
sequenceDiagram
    participant DB as SpacetimeDB
    participant Co as Coordinator
    participant CA as CommitAuthority
    participant TP as TickPipeline
    participant Ph as Rapier Physics

    DB-->>Co: sim_tick.on_insert (tick N)
    Co->>CA: can_process_tick(N)?
    CA-->>Co: Proceed (in_flight < depth=2)
    Co->>Ph: terrain.drain_into()
    Co->>TP: run_tick(intents)
    Note over TP: 10 phases execute
    TP-->>Co: TickResult
    Co->>CA: mark_in_flight(N)
    Co->>DB: commit_tick_results(CommitPackage)
    Note over Co,DB: async — Co free to process tick N+1<br/>while commit is in flight
    DB-->>Co: ack callback
    Co->>CA: acknowledge_success(N)
    Note right of CA: last_processed_tick advances,<br/>in_flight slot freed
```

This separation keeps runtime integration (like handling a dropped connection) isolated from the deterministic simulation rules.

## Core Logic

### The State Machine
1. **Subscription & Seeding**: The coordinator connects to SpacetimeDB and seeds the runner with the current authoritative context. The subscription covers `sim_tick`, `player_intent`, `entity`, `entity_health`, `entity_transform`, `active_buff`, `npc_state`, `player_equipment`, `instance`, `interactable_config`, `world_phase`, `npc_goal`, `npc_config`, `entity_team`, `entity_layer`, `encounter_add`, **`terrain_set`**, and **`terrain_chunk`**. Notable exclusions: `entity_region` (private — spatial data used for stealth/AOI) and `instance_membership` (only needed server-side by `expire_instances`). Seeding includes populating `SimState.interactables` via `interactable_config` `on_insert` / `on_update` / `on_delete` callbacks (converting DB rows to `InteractableInfo` with `convert_interactable_info`).

  **Terrain bridging (§4.8b Phase 5):** `terrain_set.on_insert` resolves pending `(layer, set_name)` bindings, then enqueues `TerrainEdit::Insert` for every `terrain_chunk` row cached for that set. `terrain_chunk.on_insert` / `on_update` / `on_delete` enqueue `TerrainEdit::Insert` / `Update` / `Delete` respectively. None of these callbacks touch physics directly — they only push into `CoordinatorState.terrain.pending_edits`. When a new instance layer is materialised via `Instance::on_insert`, `terrain.register_binding(layer, set_name)` is called and the queue is seeded with any chunks already in the SDK cache.

   **Layer and team bridges**: `entity_layer` and `entity_team` tables are mirrored into dense caches via `on_insert`/`on_update`/`on_delete` callbacks. On initial subscription (`on_applied`), all rows are bulk-seeded into the caches. During live operation, each callback acquires the coordinator lock and calls `SimulationRunner::set_entity_layer()` or `set_entity_team()` to update the physics-level user_data and the O(1) lookup caches used by the tick pipeline. The `entity_layer` bridge replaced an earlier design that derived layer from `instance_membership` + `instance.layer` lookups — that approach only covered players, not dungeon NPCs, props, or bosses.

  **Encounter-add bridge**: `encounter_add.on_insert` mirrors DB-assigned scripted adds into `SimulationRunner::register_encounter_add_with_tags`, which populates the tick pipeline's `add_to_boss` and `entity_tags` maps. This is the production path that lets `OnEntityDied { tag }` rules observe adds spawned through `commit_tick_results`.

  **Tier 2 bridges**: `world_phase` rows are mirrored into the pipeline's `world_phases` map, and `npc_goal` rows are mirrored into `npc_goals`. The bridge is live, but AI currently interprets only `goal_kind == "go_idle"` for `NpcAiState::Scripted`; other goal kinds are stored and ignored.
2. **Execution**: For each tick, the coordinator gathers intents and hands them to the runner. The runner applies these to the `SimState` and produces a result.
3. **Persistence**: The resulting commit payload (entity updates, health changes, events, interactable state changes, boss phase updates, zone counter deltas) is sent back to the database via a single `commit_tick_results` call. `boss_phase` and `zone_counter` are committed inline as `BossPhaseUpdateInput` and `ZoneCounterDeltaInput` parameters — the former follow-up reducers `commit_boss_phase` and `increment_zone_counter` have been removed. All tick outputs now land in one transaction (Tier 1 atomicity is complete).
4. **Terrain drain (§4.8b Phase 5)**: Immediately before calling `run_tick`, the coordinator calls `terrain.drain_into(physics)`, which applies every queued `TerrainEdit` to the physics world. Insert: build a TriMesh collider per bound layer. Update: remove old colliders for that `row_id` then insert new ones. Delete: remove colliders. The drain is a no-op (single branch) when the queue is empty, which is the steady-state in production. At instance expiry, `terrain.unbind_layer(layer)` is called after the bulk `remove_environment_colliders_by_layer` purge.
5. **Catch-up**: After submitting the primary tick commit, the coordinator immediately drains additional backlogged ticks while `SimulationRunner::can_catch_up()` returns true. The terrain queue is also drained before each catch-up tick. This prevents the worker from waiting on future SDK callbacks just to process already-ready ticks.
5. **Sequencing**: The `tick_driver` ensures the worker never double-commits a tick or advances too early.

## Configuration & Dependencies

* **`game_core`**: Depends on the shared simulation model (combat, entity, and state-management structures).
* **SpacetimeDB SDK**: Uses the client integration to handle table subscriptions and reducer calls.
* **Assumptions**: 
    * Requires a live connection to SpacetimeDB.
    * Requires authoritative tick and intent tables to be present.
    * Assumes a deterministic environment where the same inputs always produce the same `TickResult`.

## Error Handling & Resilience

Resilience is handled through **conservative progression**:

* **Acknowledgement discipline**: A tick is only marked successful from the async ack callback. Reducer rejection or send failure goes through retry/exhaustion handling; a delayed ack simply leaves the tick in-flight until commit authority backpressure engages.
* **Reconnection**: Upon losing connection, the worker must resubscribe and re-seed from the database to ensure its in-memory state hasn't drifted from the canonical source. `EntitySync` rehydrates runtime snapshots during this pass, including registry-backed buff reconstruction and NPC AI state restoration.
* **Local Failure**: Because orchestration is separate from simulation, a failed commit only requires a replay or resubmission of the result, not a re-calculation of the simulation logic.

## Related Flows

This module sits at the top of the **Runtime Simulation Flow**. 
1. The **Server Module** seeds the tick stream and accepts intents.
2. The **Coordinator** listens to that stream.
3. The **Runner** computes the deterministic outcome.
4. The **Database** stores the result via a reducer.

This creates a closed loop where the database defines the timeline, and the worker provides the heavy-duty simulation processing.

## Commit Infrastructure

Two supporting modules handle the boundary between tick output and database persistence:

* **`commit_builder.rs`**: Assembles a completed `TickResult` into the reducer calls that write transforms, health, buffs, events, state transitions, and interactable state changes back to SpacetimeDB. Interactable updates travel in the same `commit_tick_results` transaction as the rest of the tick output. It is the serialization step between the pipeline’s in-memory deltas and the database’s row-level mutations.
* **`commit_authority.rs`**: Owns the worker-side commit cursor, in-flight pipeline depth, and retry/backpressure rules. It decides when a canonical tick may advance, when a failure should retry, and when the worker should crash for a clean reseed.

---

## See also

- [Tick Pipeline](simulation_worker_tick_pipeline.md) — the phased pipeline the coordinator drives each tick
- [Server Module](server_module.md) — tables and reducers the coordinator subscribes to and calls
- [Physics & Rapier Integration](physics_rapier_integration.md) — the physics backend wired into the coordinator's simulation runner
