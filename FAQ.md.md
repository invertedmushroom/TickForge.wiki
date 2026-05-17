# Frequently Asked Questions

Common questions about architectural decisions. For deeper context, see the [Game Core Simulation Model](game_core_simulation_model.md) and [Simulation Worker Tick Pipeline](simulation_worker_tick_pipeline.md). For term definitions, see the [Glossary](glossary.md).

---

## ECS & Simulation Storage

**Q: Why not just use `bevy_ecs` or `hecs` on the server?**

**A:** `hecs`, `bevy_ecs`, and similar frameworks optimize for flexible composition: dynamic component sets, archetype-based storage, broad query abstraction, and ergonomic scheduling. On the server those tradeoffs work against us. We need every mutation phase to be auditable (exactly one owner writes each field per tick), and we need cache-friendly dense arrays without hidden reallocations or archetype moves. The custom storage in `game_core` gives us both at the cost of being more explicit — you see every layout decision rather than relying on framework magic.

---

**Q: Can I dynamically add or remove components from an entity at runtime?**

**A:** No. `SimState` defines a fixed set of arrays at startup — every entity slot exists for every component type, whether or not that entity uses it. There is no "attach component" API. To express optional state you have two options:

- **Dense components** (e.g., `TacticalState` — crowd-control flags, block arc): the slot is always present; you write a default/cleared value rather than removing it.
- **Sparse components** (e.g., `ThreatTable` — NPC aggro map): stored in a `SparseSet<T>` so only entities that actually need it carry an entry. Iteration stays dense; absent entries cost nothing.

---

**Q: What is `EntityIndex` and why is it different from `EntityId`?**

**A:** There are two identity spaces:

| Type | Where it lives | Purpose |
|---|---|---|
| `EntityId(u64)` | DB, network, logs | Stable cross-system identity — safe to store anywhere |
| `EntityIndex { slot, generation }` | In-memory `SimState` only | Direct array offset for the hot path |

`EntityIndex` is fast (it's just an array index) but **not stable across ticks** — when an entity despawns its slot is recycled and `generation` increments. Always look up `EntityId → EntityIndex` at the start of a phase; never cache `EntityIndex` across tick boundaries.

---

**Q: What happens if I hold an `EntityIndex` from a previous tick and use it now?**

**A:** The access will be rejected safely. Each slot carries a `generation` counter that increments every time the slot is reused. If you hold `EntityIndex { slot: 7, generation: 1 }` and slot 7 has since been recycled (now at `generation: 2`), the lookup returns `None` or panics in debug — it will never silently read a different entity's data.

---

**Q: Does `SimState` interact with SpacetimeDB reducers during a tick?**

**A:** No. Reducers are completely isolated from the in-memory simulation. During a tick `TickPipeline` mutates `SimState` directly without touching the database. Only after the tick finishes does the coordinator take the resulting `TickResult` delta and call the commit reducer to persist it. The database is not on the hot path.

---

**Q: Why do hitboxes use a `HashMap` keyed by `AbilityExecutionId` instead of being ECS components?**

**A:** Hitboxes are spawned and destroyed within the same tick (or a small window of ticks). Unlike entities, they are not iterated uniformly across phases — they are looked up by the ability that owns them. Putting them in a parallel dense array would require a slot for every possible concurrent hitbox across all entities, most of which would be empty. A `HashMap<AbilityExecutionId, ActiveHitbox>` matches the actual access pattern and keeps the dense entity arrays clean.

---

## Security & Table Visibility

**Q: Can a client subscribe to raw tables like `entity_transform` and see all entities?**

**A:** No. The `entity_transform`, `entity_health`, and `entity` tables are protected by Row-Level Security (RLS) filters. A direct subscription returns zero rows unless the caller's identity is in the `trusted_worker` table. Clients receive entity data exclusively through AOI views (`nearby_transforms`, `nearby_health`, `nearby_entities`), which run as module code and bypass RLS. See the [Server Module — Security](server_module.md#security-row-level-security-rls) section for details.

---

**Q: What is the `rls_group` column and why is it always `0`?**

**A:** SpacetimeDB's subscription engine requires an indexed equi-join column — it cannot evaluate a bare cross-join. The `rls_group: u8` sentinel column (always `0`, btree-indexed) exists on both the protected tables and `trusted_worker` to satisfy that constraint. It carries no semantic meaning; it is a mechanical requirement of the current subscription engine. If SpacetimeDB adds cross-join support in the future, the column can be removed.

---

**Q: Why not just make the tables private instead of using RLS?**

**A:** SpacetimeDB tables are either public (subscribable) or private (module-only). Making them private would also block the simulation worker, which subscribes to these tables through the SDK. RLS gives us the middle ground: the table is public so the trusted worker can subscribe, but non-worker clients see empty result sets.

---

## Terrain

**Q: Can players edit terrain live?**

**A:** No. Terrain editing is admin/developer-only. The production path is baked terrain imported from `.gltf` / `.glb` into `terrain_chunk` rows by admin-gated reducers. `terrain_core` exists for a future editor workflow, but `terrain_core_upsert` is intentionally deferred and has no current caller.

---

**Q: Does the worker stream only nearby terrain chunks?**

**A:** No. The simulation worker subscribes to `terrain_set` and `terrain_chunk` and hydrates bound terrain sets into Rapier colliders. Terrain changes are expected to be rare admin/editor updates, so the worker favors simple authoritative hydration over chunk-level AOI streaming.

---

**Q: Why does the client load terrain differently from the worker?**

**A:** The Bevy client loads the visual map from local glTF assets under `assets/terrain/{set_name}/{set_name}.gltf`, preserving artist-authored normals, UVs, and materials. The worker uses `terrain_chunk` rows for collision only. Client AOI chunking applies to nearby entities through `nearby_*` views, not to static visual terrain.

---

**Q: Why use a Morton key for terrain chunks instead of `(x, y, z)` columns?**

**A:** A Morton key packs signed chunk-grid coordinates into one indexed `u64` while preserving useful spatial locality. The implementation lives in `game_schema::morton`: each axis gets 21 bits, coordinates are biased by `CHUNK_MORTON_BIAS` before encoding, and the bits are interleaved in ZYX order.

---

**Q: Does Morton encoding mean every terrain lookup is a perfect range query?**

**A:** No. Morton order preserves locality, but a 3D box is not always one contiguous key interval. It is a compact spatial key for `terrain_chunk` storage and lookup; exact box queries may still need to decode/filter candidates or issue multiple ranges.

---

**Q: Are voxels inside a chunk also Morton-encoded?**

**A:** No. Morton is used at the chunk level. Inside a chunk, voxel data uses the flat linear index implemented by `game_schema::morton::voxel_idx`:

```text
voxel_idx = x + y * N + z * N * N
```

That layout is simpler for dense voxel buffers and meshing-style iteration.

---

## Operational Gotchas

**Q: My client crashes on a reducer call that used to work, but the server module hasn't changed. What gives?**

**A:** The most common cause is stale `module_bindings`. When the server module's table definitions change (e.g., a new column like `rls_group` is added), the auto-generated bindings in the worker and client must be regenerated. Delete the `module_bindings` directory and redeploy with `cargo xtask dev schema` (or run the VS Code "Deploy & Register" task). The fresh bindings will match the new table layout.

---

**Q: Why do smoke tests subscribe to views like `nearby_entities` instead of raw tables?**

**A:** Because RLS blocks non-worker clients from raw entity tables. The smoke test harness connects as a normal client, so it must use the same AOI views that production clients use. A few test cases (T3, D2, D3) intentionally query the raw tables to verify that RLS returns zero rows — those are negative assertions, not data sources.

---

## See also

- [Server Module — Security](server_module.md#security-row-level-security-rls) — RLS filter implementation
- [Testing](testing.md) — full test infrastructure guide
- [Glossary](glossary.md) — quick term definitions for SpacetimeDB and Rapier concepts
