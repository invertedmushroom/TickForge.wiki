# Testing

## Overview

The project has three test tiers: unit tests (pure Rust, no database), integration tests (deterministic replay with mock physics), and live smoke tests (full SpacetimeDB stack). Each tier is designed to run without the others — there is no requirement to have a running server for unit or integration tests.

---

## Unit Tests

Standard `#[test]` functions distributed across two crates:

| Crate | Approximate count | Key areas |
|---|---|---|
| `game_core` | ~90 | SimState lifecycle, hitbox spawn/dedup, stats pipeline, sparse set, region rules, director triggers (incl. `WorldPhase`, `clear_for_layer`, per-event `SpawnScaling`), `SpawnRulesRegistry` (RON parse, `OpenWorldAny` expansion, dungeon lookup), dungeon templates, encounter state machine, collision layer uniqueness |
| `simulation_worker` | ~355 | Commit authority (pipelined ack, retry, FIFO), commit builder (marshalling, event classification), entity sync (insert/update/delete, aggro restore), lag compensation (rewind, shape intersection, swept casts), physics (gravity, raycast, LOS, sphere queries, KCC movement, per-chunk collider removal), simulation runner (tick lifecycle, seed alignment, cave-aware spawn resolve), tick driver (desync correction), tick pipeline phases (hitbox→damage→death→despawn, cooldowns, rotation, NPC AI, block/knockback, buffs, region cells, interactables, encounter mechanics), coordinator terrain state (TerrainState register/resolve/unbind, drain, chunk apply/delete) |
| `game_client_bevy` | 1 | Input position clamping |

Run with:

```sh
cargo test -p game_core
cargo test -p simulation_worker
cargo test                        # all workspace tests
```

---

## Integration Tests (Deterministic Replay)

Located in `crates/simulation_worker/tests/`. These tests run the full tick pipeline against a `MockPhysics` backend — no Rapier, no database, fully deterministic.

| File | Tests | Purpose |
|---|---|---|
| `deterministic_replay.rs` | 4 | Two independent pipeline runs produce byte-identical JSON output. Validates simulation determinism. |
| `encounter_pipeline.rs` | ~23 | Boss encounter phase transitions, rule repeat semantics, mechanics, sequence/parallel continuations, tagged add deaths, volume triggers, cleanup, dungeon layer propagation. |
| `evade_heal_and_slot_reuse.rs` | 7 | Evade-arrival healing, entity slot reuse, sparse component cleanup, region layer preservation. |
| `event_sequence_preservation.rs` | 1 | Event sequence numbers survive marshalling roundtrip. |
| `mock_physics_teardown.rs` | 1 | Physics world cleanup on entity removal. |
| `restart_continuity.rs` | 4 | State survives worker restart: buffs, NPC AI state, stale buff clearing, modifier roundtrip. |
| `network_fault_harness.rs` | 7 | Drives the pipeline through a configurable `NetworkModel` (latency / jitter / drop / 12-deep ring buffer / seeded LCG) honoring real reducer dedup + `target_tick == current_tick` filter. Quantifies that strict `+1` lead is unsurvivable beyond 50 ms RTT (motivating deferred adaptive-lead work) and that ring-buffer redundancy halves effective loss only when the client leads ≥ 2 ticks. Includes a determinism contract. |
| `world_progression_kill_to_phase.rs` | 1 | End-to-end Tier 2 orchestration: NPC kills → zone counter → world phase transition. |

### Replay Fixture System

The `deterministic_replay` tests use JSON fixture files in `crates/simulation_worker/tests/fixtures/`:

- **Capture:** Run `cargo test -p simulation_worker --test deterministic_replay capture_combat_lifecycle_fixture_to_json -- --ignored --exact` to generate a `.generated.json` fixture from a combat scenario seed.
- **Validation:** `assert_fixture_expected()` runs two independent pipeline instances with identical inputs and verifies byte-identical JSON event output.
- **Corpus:** `deterministic_replay_fixture_corpus_expected()` auto-discovers all `.json` files in `fixtures/` (excluding `.generated.json`) and validates each.

The key property: same inputs → byte-identical JSON output, proving simulation determinism without a database or network.

---

## Live Smoke Tests

The smoke test harness in `crates/game_client/src/smoke_test.rs` connects to a running SpacetimeDB instance as a normal client and exercises the full stack: subscriptions, reducers, AOI filtering, RLS enforcement, and multi-client visibility.

### Running

```sh
# Single-client suite
cargo run -p game_client --features connected -- --test

# Multi-client suite  
cargo run -p game_client --features connected -- --test-multi
```

Requires a running SpacetimeDB server, deployed module, and registered worker. The VS Code "Dev Deploy + Run" task starts all three.

**Environment variables:** `STDB_URI` (default `http://localhost:3000`), `STDB_MODULE` (default `tickforge`), `STDB_TOKEN` (optional).

### Test Naming Convention

Tests use a prefix-based naming scheme:

| Prefix | Category | Description |
|---|---|---|
| **T** | AOI / Views | Region visibility, cell adjacency, layer filtering |
| **ST** | Stealth | Stealth buff visibility rules, team-based reveal |
| **S** | Smoke | Basic lifecycle — spawn, move, ability, intent consumption |
| **F** | Fault | Boundary enforcement — stale sequence, foreign entity, queue overflow, cooldown, unauthorized commit |
| **B** | Batch | `submit_intents_batch` reducer contract — empty batch, ordering, in-batch / queued duplicates, stale skip, `MAX_BATCH_LEN = 17` rejection, gap preservation, and `MAX_QUEUED_INTENTS` tail-drop + ring-buffer-style resend recovery (B1–B8 in `run_intent_batch_tests`) |
| **D** | Denial / RLS | Raw table access blocked, private table subscription rejected |
| **M** | Multi-client | Mutual visibility, disconnect resilience (in `multi_client_test.rs`) |

### Subscriptions

The smoke test subscribes to 14 tables:

```sql
SELECT * FROM my_region
SELECT * FROM nearby_transforms
SELECT * FROM nearby_entities
SELECT * FROM nearby_health
SELECT * FROM entity               -- RLS: expect 0 rows
SELECT * FROM entity_transform     -- RLS: expect 0 rows
SELECT * FROM entity_health        -- RLS: expect 0 rows
SELECT * FROM combat_event
SELECT * FROM player_intent
SELECT * FROM client_sequence
SELECT * FROM module_config
SELECT * FROM sim_tick
SELECT * FROM entity_team
SELECT * FROM active_buff
```

The first four are AOI views that filter by the player's region cell and layer. The raw entity tables are subscribed to specifically to verify RLS enforcement — tests T3, D2, and D3 assert these return 0 rows.

### RLS and Test Design

The smoke test connects as a **normal anonymous client**, not a trusted worker. This means:

- Raw entity tables (`entity`, `entity_transform`, `entity_health`) return zero rows due to RLS filters.
- All entity data must be read through `nearby_*` views.
- Tests that previously queried raw tables were migrated to use views when RLS was added.
- Three tests (T3, D2, D3) exist as **negative assertions** — they verify RLS is working by confirming the raw tables are empty.

---

## See also

- [FAQ — Operational Gotchas](FAQ.md#operational-gotchas) — stale module bindings, common setup issues
- [Server Module — Security](server_module.md#security-row-level-security-rls) — RLS filter implementation
- [Lightweight SDK Client](lightweight_sdk_client.md) — the client library the smoke tests build on
