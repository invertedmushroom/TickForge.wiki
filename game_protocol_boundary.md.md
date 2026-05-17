# Game Protocol Boundary

## Purpose & Role

`game_protocol` exists to make the simulation boundary explicit. It sits between the shared gameplay schema and the runtime systems that actually move, fight, and commit state. 

Rather than passing around raw primitives, this crate wraps core concepts in **canonical transport types**. This ensures that the simulation worker, server module, and clients all stay aligned without needing to depend on engine-specific types (like Rapier physics or Bevy rendering).

## Public API

The crate root acts as a namespace for the transport boundary:

* **`TickId`**: The canonical simulation clock. A `u64` newtype used instead of wall-clock time for all gameplay decisions.
* **`EntityId`**: The stable cross-system identity. Includes an `INVALID` constant to safely represent "no entity."
* **`PlayerIntent`**: The client-to-server envelope. It bundles `EntityId`, `sequence_id`, and `target_tick` with the action.
* **`SimEvent`**: The server-to-client envelope. Uses a combination of `tick_id` and `event_sequence` to ensure deterministic replay.
* **`Transform` & `Quatf`**: Engine-neutral spatial types (position, rotation, velocity) that allow the worker to talk to the client without leaking physics library details.

## Architecture

The crate is deliberately thin, depending only on `game_schema` and `serde`. It doesn't implement rules; it standardizes **data crossing**.



It operates in two layers:
1.  **Lower Layer**: Reuses `game_schema` vocabulary (`Vec3f`, `IntentAction`, etc.).
2.  **Upper Layer**: Adds transport semantics (ordering, identity, and sequencing).

```mermaid
flowchart TD
  Schema[Shared Schema] --> Protocol[Game Protocol]
  Protocol --> Worker[Simulation Worker]
  Protocol --> Client[Game Client]
  Worker -->|events| Protocol
  Worker -->|transforms| Protocol
  Client -->|intents| Protocol
```

## Key Abstractions

### Time & Identity
* **`TickId`**: The unit of authoritative ordering. It is rendered in logs as `Tick(n)` to distinguish it from raw counts.
* **`EntityId`**: The stable external identity that ties together internal indices and physics handles.

### Envelopes
* **`SimEvent` & `EventPayload`**: The taxonomy for all authoritative changes (Combat, CC, Spawning). By pairing an ID with a sequence number, the system can reconstruct a deterministic event stream.
* **`PlayerIntent`**: Richer than a raw action enum; its metadata allows the server to reject stale inputs and the worker to schedule work for the correct tick.

Implementation note: the `PlayerIntent` struct in source contains a `client_observed_tick` field that is a raw `u64` (the worker and reducers treat it as a numeric tick value) while `target_tick` is a `TickId` newtype. This asymmetry is a small typing decision in the source; the field's semantic meaning is "the last client-observed simulation tick" and it is used for validation and logging.

### Spatial Bridge
* **`Transform`**: A snapshot of an entity's physical state. The worker converts Rapier state into this neutral format, which the client then uses for interpolation.

## Extension Points

* **`EventPayload`**: New authoritative event categories (e.g., a new "Weather" or "Quest" event) should be added here so all runtimes can observe them.
* **`IntentAction`**: Added in the schema layer first, then wrapped by the `PlayerIntent` envelope here.
* **`TickConfig`**: The place to change the tick rate or default cadence for the entire workspace.

## Dependencies & Constraints

* **Portability**: By depending only on `serde` and `game_schema`, the boundary remains portable across WASM and native environments.
* **Stability**: Changes to `TickId` or `EntityId` are expensive because they are embedded in nearly every input and output path.
* **Determinism**: `SimEvent` must include `event_sequence` because tick order alone isn't enough to guarantee a perfectly reconstructed stream.

## Usage Examples

**Input Flow:**
A client constructs a `PlayerIntent` when a key is pressed. It is tagged with a `sequence_id` and a `target_tick`, making it safe for the server to queue without fearing network jitter.

**Output Flow:**
The worker processes that intent, steps the physics, and emits `SimEvent` records. Each event carries a `TickId`, allowing the server to persist them in the exact order they occurred.

**Spatial Sync:**
The worker converts internal physics state to a `Transform` snapshot. The client consumes this to update the visual position of entities without needing a local physics simulation.

---

## See also

- [Game Schema Contracts](game_schema_contracts.md) — the domain types this crate wraps
- [Game Core Simulation Model](game_core_simulation_model.md) — the simulation that consumes protocol types
- [Lightweight SDK Client](lightweight_sdk_client.md) — the client that sends and receives protocol envelopes