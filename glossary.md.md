# Glossary

Quick definitions for domain-specific terms used across the wiki. Each entry links to the page that covers the concept in depth.

---

## SpacetimeDB

| Term | Definition |
|---|---|
| **Module** | A WASM binary deployed to SpacetimeDB that defines tables, reducers, and views. Ours is `server_module`. See [Server Module](server_module.md). |
| **Table** | A persistent, typed row store inside the module. Tables can be `public` (subscribable by clients) or `private` (module-only). See [Server Module — Selected Tables](server_module.md#selected-tables-server-persistence). |
| **Reducer** | A server-side function callable by clients or scheduled internally. Reducers are the only way to mutate tables. See [Server Module — API Surface](server_module.md#api-surface). |
| **View** | A Rust function decorated with `#[view]` that runs as module code and returns typed rows to subscribing clients. Because views execute inside the module they have full access to private tables and bypass per-table RLS. Our AOI views (`nearby_transforms`, `nearby_health`, `nearby_entities`, `my_region`) filter by region cell and layer. See [Server Module — Views](server_module.md#api-surface). |
| **Subscription** | A client-side standing query. SpacetimeDB pushes matching rows on insert/update/delete. The subscription engine requires indexed equi-join columns for multi-table queries. See [Lightweight SDK Client](lightweight_sdk_client.md). |
| **`:sender`** | A built-in SQL parameter in subscription filters that resolves to the calling client's identity. Used by RLS filters. See [Server Module — Security](server_module.md#security-row-level-security-rls). |
| **`#[client_visibility_filter]`** | An `unstable` attribute that attaches a SQL predicate to a table, restricting which rows each client can see via subscriptions. See [Server Module — Security](server_module.md#security-row-level-security-rls). |
| **Module Bindings** | Auto-generated Rust code (`module_bindings/`) that gives the worker and client typed access to tables and reducers. Must be regenerated after table schema changes. See [FAQ — Operational Gotchas](FAQ.md#operational-gotchas). |

---

## Rapier & Parry

| Term | Definition |
|---|---|
| **Rapier** | A 3D physics engine (v0.32) used server-side for movement, collision, and scene queries. See [Physics & Rapier Integration](physics_rapier_integration.md). |
| **Parry** | Rapier's underlying geometry library (`rapier3d::parry`). Used directly — without Rapier's BVH or physics state — for two standalone query passes: lag-compensated `intersection_test` (Phase 6, rewound positions) and projectile `cast_shapes` sweeps (Phase 3.5, current positions). See [Lag Compensation](lag_compensation.md). |
| **Rigid Body** | A physics object with position and velocity. Players, NPCs, and bosses use `KinematicPositionBased` bodies (no gravity, explicit position control via `set_next_kinematic_position`). Pushable and fixed props use `dynamic`/`fixed` bodies with CCD. Projectiles are not rigid bodies — they move as manually-stepped sensor hitboxes. See [Physics — Rapier Primitives](physics_rapier_integration.md#rapier-primitives-used). |
| **Collider** | A shape attached to a rigid body for collision detection. Player/NPC capsules, hitbox sensors, and environment geometry are all colliders. See [Physics — PhysicsWorld](physics_rapier_integration.md#physicsworld-rapierworld). |
| **KCC** | Kinematic Character Controller — Rapier's built-in controller that handles autostep, slope limiting, and snap-to-ground for character movement. See [Physics — Rapier Primitives](physics_rapier_integration.md#rapier-primitives-used). |
| **Sensor** | A collider flagged as non-solid. Used for hitbox volumes — detects overlap without blocking movement. See [Physics — Sensor Lifecycle](physics_rapier_integration.md#sensor-lifecycle-hitbox-pipeline). |
| **Interaction Groups** | A pair of bitmasks (membership + filter) that control which colliders can interact. See [Physics — Collision Groups](physics_rapier_integration.md#collision-groups). |
| **BVH** | Broad-phase Bounding Volume Hierarchy — Rapier's spatial acceleration structure for fast overlap queries. Not rewound for lag compensation. See [Lag Compensation — Why Not Rewind Rapier Bodies?](lag_compensation.md). |
| **CCD** | Continuous Collision Detection — prevents fast-moving objects from tunneling through thin geometry. Enabled on dynamic prop bodies (pushable and fixed). Projectiles do not have dedicated physics bodies; they use manually-moved sensor hitboxes detected via Parry `cast_shapes`. See [Physics — Rapier Primitives](physics_rapier_integration.md#rapier-primitives-used). |

---

## Simulation

| Term | Definition |
|---|---|
| **SimState** | The in-memory authoritative simulation state. Fixed-layout dense arrays per component type, no dynamic archetype migration. See [Game Core Simulation Model](game_core_simulation_model.md). |
| **TickResult** | The delta output of a single simulation tick — transforms, health changes, events, state transitions. Committed atomically to SpacetimeDB. See [Game Core — Key Abstractions](game_core_simulation_model.md#key-abstractions). |
| **EntityId / EntityIndex** | `EntityId(u64)` is the stable cross-system identity; `EntityIndex { slot, generation }` is the fast in-memory array offset, not stable across ticks. See [FAQ — ECS & Simulation Storage](FAQ.md#ecs--simulation-storage). |
| **Tick Pipeline** | The 10-phase execution model per tick: (1) input ingestion → (1.5) stat recalc → (2) controller/intent dispatch → (3) skill scheduling → (3.5) projectile movement → (4) physics step → (5) contact collection → (6) combat resolution → (7) AI decisions → (7.5) world orchestration → (8) state finalization → (9) event emission → (10) commit. Note: AI runs **after** combat, not before. See [Tick Pipeline](simulation_worker_tick_pipeline.md). |
| **RegionCell** | A spatial grid cell `(region_x, region_z, layer)` that scopes entity visibility. Cell size is 50 world units; a 5-unit hysteresis band prevents boundary thrashing. Entities only appear in AOI views when they share a cell and layer with the subscriber. See [Simulation Worker — Tick Pipeline](simulation_worker_tick_pipeline.md). |
| **AOI** | Area of Interest — the spatial filter that limits which entities a client can see, based on region cell and layer. Implemented as SpacetimeDB views. See [Server Module — Views](server_module.md#api-surface). |
| **RLS** | Row-Level Security — database-layer filters that block non-worker clients from subscribing to raw entity tables. See [Server Module — Security](server_module.md#security-row-level-security-rls) and [FAQ — Security](FAQ.md#security--table-visibility). |
| **Trusted Worker** | The `trusted_worker` table that allowlists simulation worker identities. RLS filters join against it. See [Server Module — Security](server_module.md#security-row-level-security-rls). |
