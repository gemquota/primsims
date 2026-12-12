# Technical Specification v0.1

This document records the initial technical contract. Values marked as candidates require profiling and validation before they become hard limits.

## World configuration

```ts
interface WorldConfig {
  dimensions: [number, number, number];
  origin: [number, number, number];
  boundary: {
    x: BoundaryMode;
    y: BoundaryMode;
    z: BoundaryMode;
  };
  coordinateScale: number;
  randomSeed: number;
  simulation: {
    fixedDeltaTime: number;
    maxCatchUpSteps: number;
  };
}

type BoundaryMode =
  | "periodic"
  | "reflective"
  | "absorbing"
  | "open";
```

Initial candidate logical timestep: 1/30 simulation seconds, independent of render frame rate. World dimensions remain configurable and are not yet fixed.

## Entity state

An organism requires, at minimum:
- Stable ID, generation, lineage ID.
- Genome, morphology and controller handles.
- Optional colony/collective membership.
- Position and velocity.
- Energy, biomass and health.
- Age and lifecycle stage.
- Reproductive state.
- Relevant phenotype/capability summaries.

High-frequency numerical attributes should use data-oriented storage. Stable identity must survive compaction and reordering.

## Genome and development

Hierarchical genome domains:
- Structural.
- Regulatory.
- Metabolic.
- Sensory.
- Behavioural.
- Reproductive.

Regulatory links connect instructions and conditions. Mutation operators may include parameter changes, duplication/deletion, regulatory-link changes and recombination. Development is a separate process that interprets the genome and constructs/modifies morphology over time.

## Field architecture

Use a hierarchical spatial index backed by fixed-size field bricks. Initial candidate brick dimensions: 8×8×8 cells (512 cells). Bricks allocate on demand. Refinement responds to gradients, activity or estimated error; coarsening applies in quiet, low-variation regions. Hysteresis prevents rapid resolution oscillation.

Fields may have independent spatial resolutions and update rates. Resolution transitions must explicitly transfer/interpolate state and preserve conservation or defined bounds.

## Energy ledger

`E[t+1] = E[t] + E_in - E_out - E_dissipated`

Potential inputs: ambient harvesting, chemical energy, predation and exchange. Potential expenditures: maintenance, movement, growth, development, reproduction, signalling and repair.

## Matter ledger

Track biomass, environmental resources, decomposer pools and environmental reservoirs separately:

`M_total = M_organisms + M_resources + M_decomposers + M_environment`

All material transformations and transfers must be explicit. Energy dissipation is not a licence for matter to disappear.

## Morphology

A morphology contains structural modules, implicit geometry, developmental state and material properties. Each structural module has an ID, type, parent, local transform, growth state and material.

Development pipeline:
1. Read genome and regulatory state.
2. Evaluate developmental conditions.
3. Activate developmental processes.
4. Create, modify or remove modules.
5. Update implicit geometry.
6. Recalculate physical properties.
7. Update organism capabilities.

Biological structure, collision approximation, rendering geometry and analytical representation may be different representations of the same organism.

## Scheduler

Use a fixed logical timestep with staged updates and explicit commit barriers. Rendering interpolates between committed states and never writes biological truth.

## Performance contract

Measure:
- Total tick time.
- Field update and sampling time.
- Entity update time.
- Spatial query time.
- State transfer and allocation overhead.
- CPU/GPU memory.
- Render frame time.

Do not optimize by assumption. Establish a correct CPU reference and profile before moving additional systems to the GPU.
