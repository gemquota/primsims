# World & Procedural Generation

```yaml
id: primsims.world-procedural-generation
name: World & Procedural Generation
version: 1.0.0
group: engine
requires: [primsims.engine-configuration-parameters]
provides: [world-topology, terrain-data, world-seed]
```

## Responsibility
Generate and manage world topology, terrain, regions, spatial partitions, procedural layouts, and world boundaries.

## Progressive decisions
1. World shape, dimensions, and scale.
2. Finite, wrapping, open, or configurable boundary conditions.
3. Terrain representation: heightfield, mesh, voxel, grid, graph, or hybrid.
4. Procedural method and seed strategy.
5. Region/biome partitioning and level of detail.
6. Editing and regeneration rules.

## Configuration
- `world.shape`, `world.extents`, `world.resolution`.
- `world.boundaries`: per-axis mode and parameters.
- `terrain.representation`, `terrain.resolution`, `terrain.layers[]`.
- `generation.algorithm`, `generation.seed`, `generation.parameters`.
- `regions.partitioning`, `regions.rules[]`.
- `streaming.enabled`, `streaming.chunkSize`, `streaming.lod[]`.

## Runtime contract
Generation must be deterministic from a seed and configuration. Topology changes are versioned events. Consumers receive stable world coordinates and query interfaces rather than private terrain buffers.

## Outputs
World topology, terrain/region data, generator metadata, topology-change events.

## Acceptance tests
- Same seed and config yield identical topology hashes.
- Boundary behaviour is correct at faces, edges, and corners.
- Chunk seams are absent or within declared tolerance.
- Regeneration does not invalidate stable IDs without a migration event.
