# System Architecture

## Architectural invariants

1. The committed simulation state is the source of truth.
2. Rendering is a read-only consumer of published state.
3. Each subsystem owns its data and mutation rules.
4. Subsystems exchange explicit commands, events or staged state updates.
5. Updates occur in deterministic scheduler phases.
6. Energy and matter ledgers are independently auditable.
7. Randomness is seeded and partitioned by subsystem.
8. CPU reference behaviour exists for numerical rules accelerated on the GPU.

## Major subsystems

- **WorldSystem:** dimensions, origin, boundaries, coordinate scale and world lifecycle.
- **FieldSystem:** sparse volumetric field allocation, sampling, transport, refinement and coarsening.
- **SpatialSystem:** hierarchical indexing, neighbourhood queries and spatial acceleration.
- **EntitySystem:** stable organism identities and high-throughput state storage.
- **GenomeSystem:** genome representation, mutation, recombination and inheritance.
- **DevelopmentSystem:** regulatory evaluation and morphology construction.
- **MetabolismSystem:** energy and matter exchange, maintenance and transformation.
- **BehaviourSystem:** sensing, controller evaluation and action proposals.
- **ReproductionSystem:** mating, reproduction, offspring creation and inheritance.
- **CollectiveSystem:** colony membership and persistent collective structures.
- **EvolutionSystem:** selection, lineage, adaptation and ecological/evolutionary events.
- **ObservationSystem:** measurements, events, inspection and visualization snapshots.
- **ExperimentSystem:** scenario configuration, seeds, snapshots, branches and reproducibility.

## Data ownership

Frequently updated organism attributes should use data-oriented storage, such as typed arrays or structure-of-arrays layouts. Stable IDs must not be confused with transient array indices. Variable-length genome, morphology and relationship data can be stored in separate indexed pools.

Field storage is owned by FieldSystem. EntitySystem stores references/handles to morphology and genome records rather than duplicating their authoritative state.

## Scheduler and state commits

Each tick reads the previous committed state and writes to a next-state buffer or emits validated proposals. No subsystem may arbitrarily mutate another subsystem's committed state.

Proposed phase order:
1. Read committed state.
2. Update environmental fields.
3. Evaluate perception.
4. Evaluate behaviour and propose actions.
5. Resolve movement and interactions.
6. Resolve metabolism and resource exchange.
7. Advance development and growth.
8. Resolve reproduction and inheritance.
9. Resolve death and decomposition.
10. Update collective structures.
11. Process ecological and evolutionary events.
12. Validate invariants and accounting.
13. Commit next state.
14. Publish observations for rendering and analysis.

The order is a contract, not a claim that all phases must run at the same frequency. Slower systems may use explicit multi-rate schedules.

## Failure boundaries

Subsystems should report invalid state, rejected actions, exhausted capacity and numerical instability through structured diagnostics. A failed subsystem update must not silently partially commit world state.

## Determinism

Given the same initial configuration, seed and execution profile, the simulation should be reproducible within the guarantees of that profile. Bit-identical results across different GPU vendors are not assumed. Cross-device comparisons use explicit numerical tolerances and recorded runtime metadata.
