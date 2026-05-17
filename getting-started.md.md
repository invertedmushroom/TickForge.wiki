# Getting Started

## Welcome

Welcome aboard!

> [!TIP]
> See the [Architecture Overview](overview.md) for the full system diagram and tech stack.

---

## Prerequisites

Ensure you have the following installed before starting local development:

* **Rust toolchain** (edition 2024)
* **WASM target**: `rustup target add wasm32-unknown-unknown`
* **SpacetimeDB CLI** v2.1+
* **(Optional)** `spacetime` CLI added to your `PATH`

---

## Development Environment

The development environment relies on a local SpacetimeDB instance acting as the central hub for the worker and clients.

During local development, the usual flow is:
1. Start SpacetimeDB.
2. Publish the WASM server module.
3. Generate bindings for the worker and client.
4. Build the connected worker and client.
5. Register the worker.
6. Run the worker and connect the client(s).

---

## Getting the Code Running

### 1. The Fast Path (VS Code)
Press `Ctrl+Shift+B` to run **Dev Deploy + Run**. This opens three terminals:
* `SpacetimeDB Server`
* `Deploy & Register`
* `Simulation Worker`

### 2. Manual Script Execution
If you prefer running the PowerShell scripts directly:
```powershell
.\scripts\dev-deploy.ps1 -Clean       # Full reset
.\scripts\dev-deploy.ps1 -SkipPublish # Only build binaries
.\scripts\dev-deploy.ps1              # Standard deploy
```

### 3. Running the Bevy Client
```powershell
$env:STDB_URI = "http://localhost:3000"
$env:STDB_MODULE = "tickforge"
cargo run -p game_client_bevy --features connected
```

---

## Project Layout

```text
.
├── Cargo.toml            # Workspace definition & shared dependencies
├── data/
│   ├── abilities.ron     # Ability registry (damage, cooldowns, hitbox shapes)
│   ├── buffs.ron         # Buff/debuff templates and modifiers
│   └── items.ron         # Equipment catalog and stat grants
├── scripts/
│   └── dev-deploy.ps1    # Authoritative local setup script
└── crates/
    ├── game_schema/      # Shared domain types
    ├── game_protocol/    # Transport-facing protocol wrappers
    ├── game_core/        # Deterministic simulation logic
    ├── simulation_worker/# Native worker runtime
    ├── game_client/      # Lightweight SDK client
    ├── game_client_bevy/ # Bevy front end
    └── server_module/    # WASM module (tables/reducers)
```

The `data/` directory contains RON-format configuration files that are loaded at coordinator startup. These feed the `AbilityRegistry`, `BuffRegistry`, and item system. Changes to ability tuning, buff definitions, or equipment stats are made here rather than in Rust source.

---

## Where to Start Reading

* **Worker Entrypoint**: `crates/simulation_worker/src/main.rs` → `coordinator.rs`.
* **Bevy Client Entrypoint**: `crates/game_client_bevy/src/main.rs` → `spacetime.rs`.
* **Server Logic**: `crates/server_module/src/lib.rs` → `tables.rs` and `reducers.rs`.
* **Shared Data Model**: `crates/game_schema/src/lib.rs`.

---

## Key Concepts

### 1) Connected vs. Offline Mode
Several crates are feature-gated with `connected`. This allows you to build and test core simulation logic without a live server, switching to `connected` only when you need the full network stack.

### 2) Generated Bindings
The setup regenerates Rust bindings from `server_module` into the `simulation_worker` and `game_client`. If you change a table schema or a reducer signature, you **must** regenerate bindings before the Rust code will compile.

### 3) Worker Registration
The `server_module` enforces an authority boundary. If the worker connects but cannot commit changes, ensure you have run the `register_worker` reducer so the server recognizes that specific worker instance as authoritative.

### 4) Token Persistence
Both clients save their auth token to a local `.client_token` file. This means you don't have to re-authenticate or re-register your player identity every time you restart the application.

---

## Suggested Reading Order

1. [Architecture Overview](overview.md)
2. [Game Schema Contracts](game_schema_contracts.md)
3. [Game Protocol Boundary](game_protocol_boundary.md)
4. [Game Core Simulation Model](game_core_simulation_model.md)
5. [Simulation Worker Tick Pipeline](simulation_worker_tick_pipeline.md)
6. [Physics & Rapier Integration](physics_rapier_integration.md)
7. [Server Module](server_module.md)
8. [FAQ](FAQ.md)
9. [Testing](testing.md)
10. [Glossary](glossary.md)
