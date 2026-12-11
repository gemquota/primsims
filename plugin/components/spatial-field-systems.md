# Spatial & Field Systems

```yaml
id: primsims.spatial-field-systems
name: Spatial & Field Systems
version: 1.0.0
group: engine
requires: [primsims.engine-configuration-parameters, primsims.world-procedural-generation]
provides: [spatial-index, continuous-fields, neighbourhood-queries]
```

## Responsibility
Provide spatial indexing and continuous fields for density, temperature, pressure, nutrients, signals, forces, gradients, and other distributed quantities.

## Progressive decisions
1. Discrete, continuous, or hybrid spatial representation.
2. Grid, sparse grid, tree, hash, mesh, or particle index.
3. Field dimensions, resolution, and precision.
4. Advection, diffusion, decay, and boundary rules.
5. Query frequency and update cadence.
6. CPU/GPU residency and synchronization requirements.

## Configuration
- `index.type`, `index.cellSize`, `index.rebuildPolicy`.
- `fields[]`: id, channels, dimensions, resolution, precision, units.
- `fields[].transport`: diffusion, advection, decay, source/sink rules.
- `fields[].boundary`: per-face conditions.
- `queries.neighbourhoods[]`: radius, metric, result cap.
- `storage.backend`: cpu, gpu, mirrored.

## Runtime contract
Field channels declare units and update phase. Spatial queries define inclusive/exclusive radius semantics and deterministic ordering when required. GPU-resident fields expose explicit synchronization boundaries.

## Outputs
Spatial index, field handles, gradients, neighbourhood query results.

## Acceptance tests
- Query results match brute-force reference within tolerance.
- Field mass/quantity conservation is tested where applicable.
- Boundary conditions are applied consistently.
- Index rebuilds do not return stale entity locations.
