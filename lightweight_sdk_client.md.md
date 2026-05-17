# Lightweight SDK Client

## Purpose & Role

The lightweight SDK client is a headless, minimal SpacetimeDB consumer. It is designed to connect, authenticate, and observe live world state without the overhead of a rendering engine or gameplay runtime. 

**Its primary roles are:**
* **Validation**: Proving connectivity and exercising generated module bindings.
* **Foundation**: Providing the network layer that the Bevy client eventually builds upon.
* **Testing**: Serving as a stable environment for smoke tests and debugging.

While the Bevy client turns data into a 3D experience, this module stays "close to the wire," managing the connection lifecycle and persisting auth tokens locally.

## API Surface

The entry points are intentionally small:
* **`main.rs`**: The executable "front door" that parses environment variables.
* **`client.rs`**: Contains the core connection loop and subscription logic.
* **`smoke_test.rs`**: A test-oriented execution path for automated validation.

### Configuration
The client is configured via the `ClientConfig` struct, typically populated by environment variables:
* `STDB_URI`: Defaults to `http://localhost:3000`.
* `STDB_MODULE`: Defaults to `tickforge`.
* `STDB_TOKEN`: Used to override or provide persisted credentials.

## Architecture

The module follows a "connect once, subscribe once" philosophy. Once live, it continuously "pumps" the connection to keep the state updated.



```mermaid
flowchart TD
  Main[Main] --> Mode{Test mode?}
  Mode -->|No| RunClient[Client run]
  Mode -->|Yes| RunTests[Smoke tests]
  RunClient --> Conn[DbConnection]
  RunTests --> Conn
  Conn --> Subs[Subscriptions]
  Conn --> Cbs[Table callbacks]
  Conn --> Loop[Frame tick loop]
  Subs --> Data[Live rows]
  Cbs --> Data
```

## Core Logic

### Connection Lifecycle
1.  **Token Resolution**: Looks for a token in the config, falling back to a local `.client_token` file.
2.  **Initialization**: Handlers are registered *before* the connection is built to ensure no initial snapshots are missed.
3.  **On Connect**: The client persists the new token, logs the server identity, and initiates subscriptions.

### Subscriptions & Callbacks
The client subscribes to a specific "slice" of the world using SQL-style view queries:
```sql
SELECT * FROM my_region
SELECT * FROM nearby_transforms
SELECT * FROM nearby_health
SELECT * FROM nearby_entities
```

It uses **row-level callbacks** (`on_insert`, `on_delete`) to react to changes instantly. For example, when an entity enters the player's Area of Interest (AOI), the `nearby_transforms` callback logs the update immediately.

## Configuration & Dependencies

* **SpacetimeDB SDK**: Relies on `DbConnection` and `DbContext` primitives.
* **Module Bindings**: Uses the generated Rust code that matches the server's schema. This ensures the headless client and the Bevy client always "speak the same language."
* **Feature Gating**: Requires the `connected` feature flag; otherwise, the binary will exit with a helpful rebuild message.

## Error Handling & Resilience

This module favors **fail-fast** behavior:
* **Panics**: If the initial connection fails, the client panics. This is preferred for a CLI tool where clear setup failure is more useful than silent retries.
* **Defensive Persistence**: If the `.client_token` file is missing or unwritable, the client logs the error but continues, allowing for unauthenticated or ephemeral sessions.
* **Smoke Test Exit Codes**: Returns `0` for success and `1` for failure, making it perfect for CI/CD pipelines.

## Related Flows

The Lightweight SDK Client is the functional "parent" of the Bevy client's networking plugins. While Bevy adds the "Game" (rendering, ECS, input), this module provides the "Engine" (data sync and auth). 

The **Smoke Test** flow is particularly important—it uses the client to drive reducers (like `spawn_player`) and verify that the server responds correctly, proving the entire SpacetimeDB stack is healthy without needing to launch a 3D window.

---

## See also

- [Testing](testing.md) — full test infrastructure guide including smoke test naming conventions
- [Bevy Presentation Client](bevy_presentation_client.md) — the 3D client that builds on this SDK
- [Server Module](server_module.md) — the reducers and views this client calls
