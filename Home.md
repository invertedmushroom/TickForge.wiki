# Architecture Overview

## What This Project Does

This repository is a networked action MMO built around Rapier3D and SpacetimeDB. It splits the game into a shared schema/protocol layer, a deterministic simulation core, a native simulation worker, a WASM server module that owns authoritative persistence and reducers, and two client front ends: a lightweight SDK client and a Bevy-based 3D client.

## System Architecture

The architecture is layered from shared data contracts upward. `crates/game_schema/src/lib.rs` defines the canonical domain types such as `Vec3f`, `EntityKind`, `EntityState`, `DamageType`, `EquipmentSlot`, `CCEffect`, and intent payloads, while `crates/game_protocol/src/lib.rs` adds transport-facing wrappers like `TickId`, `EntityId`, `SimEvent`, and `PlayerIntent`. On top of that, `crates/game_core/src/lib.rs` owns the simulation model and rules, especially `sim_state.rs`, which defines the authoritative in-memory state and tick result aggregation. The native runtime in `crates/simulation_worker/src/lib.rs` drives the tick pipeline, physics integration, and commit flow, while `crates/server_module/src/lib.rs` provides the SpacetimeDB module with tables, reducers, and AOI-style views. The presentation layer lives in `crates/game_client_bevy/src/main.rs`, which wires Bevy plugins together and consumes server tables through the SDK client in `crates/game_client/src/client.rs`.

## Technology Stack

| Area | Technology |
|---|---|
| Language & runtime | Rust 2024 edition, workspace resolver 2 |
| Game simulation | `game_core`, `simulation_worker`, `rapier3d 0.32`, `nalgebra 0.34` |
| Serialization | `serde 1`, `serde_json 1`, `ron 0.8` |
| Server platform | SpacetimeDB `2.1`, `spacetimedb-sdk 2.1` |
| Client rendering | Bevy `0.15` |
| Logging | `log 0.4`, `env_logger 0.11` |
| Workspace policy | `AGPL-3.0-or-later` |

The workspace manifest at the repository root pins the shared dependencies and keeps the layering explicit. `game_schema` is the base contract crate, `game_protocol` depends on it, `game_core` depends on both protocol and schema, `simulation_worker` depends on all three plus Rapier and Nalgebra, and `server_module` enables `game_schema` with the `spacetimedb` feature so the same types can cross the WASM boundary.

## Modules at a Glance

`game_schema` is the shared domain model used everywhere. Its entry point is `crates/game_schema/src/lib.rs`, which re-exports the core types and conditionally derives SpacetimeDB-compatible types behind the `spacetimedb` feature. This crate is the canonical source for entity classification, damage typing, equipment slots, crowd-control effects, intent vocabulary, dungeon template types (`DungeonFile`, `DungeonTemplate`, `ShapeDef` — Cuboid/Cylinder/Heightfield/TriMesh, `InteractableDef`), and static world-layer authoring (`WorldLayersFile`, `WorldLayerDef`). See the [Game Schema Contracts](game_schema_contracts.md) wiki page or the crate source at `crates/game_schema/src/lib.rs`.

`game_protocol` is the transport and ordering layer. The main entry point is `crates/game_protocol/src/lib.rs`, with modules such as `tick.rs`, `entity_id.rs`, `event.rs`, `intent.rs`, and `types.rs`. It defines `TickId`, `EntityId`, `SimEvent`, and `PlayerIntent`, which are the protocol envelopes used to order gameplay and reconcile client input. See the [Game Protocol Boundary](game_protocol_boundary.md) wiki page or the crate source at `crates/game_protocol/src/lib.rs`.

`game_core` is the simulation rules engine. Its entry point is `crates/game_core/src/lib.rs`, and the most important file is `crates/game_core/src/sim_state.rs`, which defines the canonical simulation state, mutation auditing, and `TickResult`. The crate is organized into combat, encounter, entity, physics, region, stats, director, and dungeon subsystems. The `dungeon` module provides `DungeonRegistry` for template caching and `resolve_linked_entities()` for the two-pass interactable spawn resolution. `sim_state.rs` also defines the interactable runtime types (`SimInteractKind`, `SimInteractState`, `InteractableInfo`) and the per-entity `interactables` HashMap on `SimState`. See the [Game Core Simulation Model](game_core_simulation_model.md) wiki page or the crate source at `crates/game_core/src/lib.rs`.

`simulation_worker` is the native runtime that executes the tick pipeline and physics. The entry point is `crates/simulation_worker/src/lib.rs`, which exposes `tick_pipeline`, `physics`, `simulation_runner`, `tick_driver`, `commit_builder`, and `commit_authority`, with optional `coordinator` and `module_bindings` behind the `connected` feature. Its `tick_pipeline` directory contains the phase-based runtime that turns intents into simulation output. See the [Simulation Worker Coordinator](simulation_worker_coordinator.md) and [Tick Pipeline](simulation_worker_tick_pipeline.md) wiki pages or the crate source at `crates/simulation_worker/src/lib.rs`.

`server_module` is the authoritative SpacetimeDB WASM module. Its entry point is `crates/server_module/src/lib.rs`, which is intentionally small and delegates to `tables.rs`, `reducers.rs`, and `views.rs`. `tables.rs` defines the persisted world state including instance, party, interactable, death-state, encounter_add, entity_layer (public layer projection for worker subscription), entity_team (combat target filtering), and npc_config tables. `reducers.rs` handles connection, intent submission, tick scheduling, party management, encounter add membership commits, and instance lifecycle (`create_instance` with two-pass dungeon spawning, `join_instance`, `leave_instance`, `expire_instances`). `views.rs` exposes AOI queries such as `my_region` and `nearby_entities`. See the [Server Module](server_module.md) wiki page or the crate source at `crates/server_module/src/lib.rs`.

`game_client` is the lightweight SDK client and smoke-test harness. The entry point is `crates/game_client/src/main.rs`, which reads `STDB_URI`, `STDB_MODULE`, and `STDB_TOKEN`, then calls into `crates/game_client/src/client.rs`. It subscribes to the server views and logs AOI snapshots rather than rendering them. See the [Lightweight SDK Client](lightweight_sdk_client.md) wiki page or the crate source at `crates/game_client/src/lib.rs`.

`game_client_bevy` is the interactive 3D client. The main entry point is `crates/game_client_bevy/src/main.rs`, which assembles Bevy plugins for camera, HUD, diagnostics, ability bar, sync, input, combat log, VFX, inspector, admin, inventory, and the instance panel. It is the presentation layer on top of `game_client`, and its `connected` feature gates the SpacetimeDB-backed gameplay systems. See the [Bevy Presentation Client](bevy_presentation_client.md) wiki page or `crates/game_client_bevy/src/main.rs`.

## Key Flows

- The authoritative tick loop starts in `server_module::reducers::tick_trigger` in `crates/server_module/src/reducers.rs`, which is scheduler-gated, advances the simulation clock, and coordinates tick execution through the persisted DB state. The outcome is a new committed world snapshot and pruned backlog state.

- Player input flows from `game_client_bevy/src/input.rs` into SpacetimeDB intents, where `submit_intent` in `crates/server_module/src/reducers.rs` validates sequence ordering, ownership, and target tick. The outcome is a queued `PlayerIntent` that the worker can consume on the next simulation tick.

- Simulation output flows from `game_core::sim_state::TickResult` through `simulation_worker::tick_pipeline` into commit builders and then into SpacetimeDB tables and events. The outcome is replicated transforms, health, buffs, NPC state, interactable state changes, and event streams; `boss_phase` and `zone_counter` currently follow via ack-triggered reducers after the main tick commit.

- Client presentation flows from SpacetimeDB views such as `nearby_entities`, `nearby_transforms`, and `nearby_health` into `game_client_bevy/src/sync.rs`, `hud.rs`, and `combat_log.rs`. The outcome is a live Bevy scene with replicated entities, UI overlays, combat text, and VFX.

- Connection and AOI discovery flow through `game_client/src/client.rs`, which subscribes to `my_region` and nearby views, logs inserts and deletes, and persists the auth token locally. The outcome is a minimal validation client that verifies server connectivity and data visibility.

- Instance lifecycle flows from `create_instance` in `server_module/src/reducers.rs` through two-pass entity spawning (interactable-backed entity rows + `InteractableConfig` rows with resolved links) into worker-side `instance.on_insert` which spawns environment colliders from `DungeonRegistry` templates via `PhysicsBackend::add_environment_collider_on_layer()`. Instance expiry triggers bulk collider removal via `remove_environment_colliders_by_layer()`. Layer 0 is the open world; layers 100+ are dynamic instances.

## Critical Paths

The most important code path to understand first is `crates/game_core/src/sim_state.rs`, because it defines the simulation’s ownership model, mutation auditing, and the shape of `TickResult`. That file is the clearest expression of what the engine considers authoritative state, and it is the foundation for every downstream system.

The next critical path is `crates/server_module/src/reducers.rs`, especially `init`, `client_connected`, `client_disconnected`, `tick_trigger`, and `submit_intent`. These reducers define the server’s authority boundaries, tick scheduling, and input validation rules. In particular, `tick_trigger` explicitly rejects non-scheduler callers, and `submit_intent` computes `target_tick = current_tick + 1`, which is central to deterministic ordering.

`crates/server_module/src/tables.rs` is also high-risk because it defines the persisted world model and the authoritative write-path rules for entities, health, buffs, NPC state, player input, instances, parties, interactable configs, encounter_add, entity_layer (public projection of entity_region.layer), entity_team, npc_config, and death state. Any change here affects both the server module and the worker's commit logic.

On the worker side, `crates/simulation_worker/src/lib.rs` and `crates/simulation_worker/src/tick_pipeline/mod.rs` are the runtime backbone. The pipeline modules under `tick_pipeline/` orchestrate AI, combat, controller updates, skill dispatch, collectors, and finalization, while `physics/rapier_world.rs` and `physics/conversions.rs` bridge the game model to Rapier. This is the most performance-sensitive part of the system.

On the client side, `crates/game_client_bevy/src/sync.rs`, `input.rs`, `combat_log.rs`, and `ability_bar.rs` are the most important integration points. `sync.rs` turns server tables into Bevy entities, `input.rs` turns player actions into protocol intents, `combat_log.rs` translates combat events into UI and VFX signals, and `ability_bar.rs` centralizes ability metadata and cooldown presentation. These files are the main bridge between authoritative simulation and player-facing behavior.