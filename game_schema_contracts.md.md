# Game Schema Contracts

## Purpose & Role

`game_schema` exists to keep the game’s vocabulary stable across every runtime. It is the centralized crate that defines the "Common Tongue" for the server, worker, protocol layer, and clients. 

By centralizing these contracts, the workspace prevents architectural drift. The **SpacetimeDB module** uses these types for persistent tables, the **Simulation Worker** uses them for deterministic logic, and **Clients** use them to render the world and submit inputs.

## Public API

The crate root (`lib.rs`) is a declarative surface that re-exports types from internal modules:

* **`types.rs`**: `Vec3f` (The spatial primitive).
* **`entity.rs`**: `EntityKind`, `EntityState`, `NpcAiState` (Taxonomy and lifecycle).
* **`damage.rs`**: `DamageType` (Combat classification).
* **`equipment.rs`**: `EquipmentSlot` (Inventory contracts).
* **`intent.rs`**: `MoveDir`, `UseAbilityData`, `BlockData`, `IntentAction`, `AbilityTarget` (The player input language).
* **`cc.rs`**: `CCEffect` (Crowd control taxonomy).

## Architecture

The crate is organized by **domain** (gameplay concepts) rather than technical implementation. It contains **no behavior**, only data contracts. This makes it safe to use in both native Rust and the SpacetimeDB WASM module.



```mermaid
flowchart TD
  Schema[Game Schema] --> Types[Spatial Types]
  Schema --> Entity[Entity Types]
  Schema --> Combat[Combat Types]
  Schema --> Intent[Intent Types]
  Schema --> CC[Crowd Control]
  Intent --> Protocol[Game Protocol]
  Intent --> Server[Server Module]
  Entity --> Server
  Combat --> Worker[Simulation Worker]
  CC --> Worker
```

## Key Abstractions

### Spatial & Entity
* **`Vec3f`**: An engine-agnostic 3D vector (`x`, `y`, `z`).
* **`EntityKind`**: Classifies actors (Player, NPC, Projectile, Boss, etc.).
* **`EntityState`**: Tracks the lifecycle (Spawning, Active, DespawnPending, Removed).
* **`NpcAiState`**: Shared AI state machine (Idle, Patrol, Combat, Flee, Scripted, Evade). `Evade` represents an NPC walking back to its home position after exceeding leash radius.

### Morton Chunk Encoding (`morton.rs`)

Chunk-grid coordinates are encoded as a single `u64` Morton key for O(1) lookup and storage in `terrain_chunk` rows. The implementation lives in `crates/game_schema/src/morton.rs` and is exported by `game_schema`:

| Symbol | Kind | Purpose |
|---|---|---|
| `CHUNK_MORTON_BIAS` | `const i32 = 1 << 20` | Unsigned-bias applied before encoding so signed grid coords map to non-negative Morton keys |
| `encode_chunk_morton(x, y, z: i32) → u64` | fn | Interleaves 21-bit biased ZYX coordinates into a 63-bit Morton code |
| `decode_chunk_morton(key: u64) → (i32, i32, i32)` | fn | Reverses `encode_chunk_morton`; subtracts bias to restore signed grid coords |
| `voxel_idx(lx, ly, lz: u32, size: u32) → usize` | fn | Linear index into a flat voxel buffer for a chunk-local coordinate |

The bias ensures that chunk `(0, 0, 0)` maps to a positive key, preserving total ordering for the Morton space-fill and enabling the `terrain_chunk` index (`btree(columns=[morton_key])`) to accelerate range scans. Chunk coordinates are **not** voxel coordinates — one chunk holds `size³` voxels addressed via `voxel_idx`.

### Combat & Input
* **`DamageType`**: Canonical categories (Physical, Magical, True).
* **`IntentAction`**: The bridge between client input and authoritative simulation. It enumerates commands like movement, targeting, blocking, and world-object interaction. Variants: `Move(MoveDir)`, `UseAbility(UseAbilityData)`, `Stop`, `FaceTo(MoveDir)`, `Interact(u64)`, `Block(BlockData)`, `ReleaseAbility(u32)`, `Jump`, `WeaponSwap`, `TagTarget(u64)`. `Interact(target_entity_id)` triggers the controller's interactable handling pipeline.
* **`CCEffect`**: Defines exactly what "Stun" or "Silence" means across the network.

## Extension Points

This crate is extended through **schema evolution**, not behavior injection. 
* **Safety First**: When adding new variants to `IntentAction` or `CCEffect`, you must preserve serialization compatibility. 
* **Flow**: Concepts should be modeled here **first**, then propagated outward to the worker and server module.

## Dependencies & Constraints

* **Lightweight**: Designed to be dependency-free to ensure fast compilation and easy serialization.
* **SpacetimeDB Feature**: The `spacetimedb` feature flag allows these types to derive `SpacetimeType` for WASM consumers without duplicating code.
* **Compatibility Constraint**: Because these are shared contracts, a simple field rename here is a "breaking change" for the entire system (persistence, protocol, and rendering).

## Usage Examples

**Server Reducer (Direct Intake):**
```rust
pub fn submit_intent(
    ctx: &ReducerContext,
    entity_id: u64,
    action: IntentAction, // Canonical shared type
) -> Result<(), String>
```

**Client (Constructing Input):**
```rust
UseAbilityData {
    ability_id: 42,
    target: AbilityTarget::Position(Vec3f::new(10.0, 0.0, 5.0)),
    target_hint: None,
}
```

**Simulation (Lifecycle Logic):**
```rust
match entity.state {
    EntityState::Active => { /* simulate */ }
    EntityState::DespawnPending => { /* cleanup */ }
    _ => {}
}
```

In short, `game_schema` provides the **nouns**, allowing the rest of your system to focus on the **verbs**.

---

## See also

- [Game Protocol Boundary](game_protocol_boundary.md) — transport wrappers built on these types
- [Server Module](server_module.md) — the WASM module that derives SpacetimeDB traits from these types
- [Game Core Simulation Model](game_core_simulation_model.md) — the simulation rules that operate on schema types