# Implementation Roadmap

This roadmap is ordered by dependency, not by visual excitement. The engine needs to be correct before the alien slime gets a shader budget.

## Milestone 1: Core world engine

1. Project scaffold, module boundaries and build pipeline.
2. Configuration schema, world dimensions, boundaries, timestep and seeds.
3. World-state registry and stable identity model.
4. 3D coordinate utilities and hierarchical spatial indexing.
5. Neighbourhood query API and correctness tests.
6. Sparse field-brick allocator.
7. Field sampling, interpolation and boundary handling.
8. Field refinement/coarsening and state transfer.
9. Initial CPU field solver for diffusion and basic transport.
10. Fixed-timestep staged scheduler and state commits.
11. Energy and matter accounting primitives.
12. Validation harness and invariant reporting.
13. Minimal 3D visualization and camera.
14. Performance profiler for CPU, GPU, memory and frame time.

**Milestone 1 exit criteria:** reproducible world initialization; tested boundaries and spatial queries; field allocation/sampling/solver tests; staged scheduler; balanced accounting test fixtures; minimal inspectable visualization; baseline performance report.

## Milestone 2: Minimal living loop

- Organism data model and lifecycle.
- Basic sensing and behaviour.
- Environmental energy harvesting.
- Maintenance and growth.
- Asexual reproduction.
- Genome inheritance and mutation.
- Death and decomposition.
- Population/lineage observation.

**Exit criteria:** the minimal evolutionary experiment passes repeatedly with recorded seeds and balanced ledgers.

## Milestone 3: Development and morphology

- Hierarchical genome.
- Regulatory links.
- Developmental process scheduler.
- Modular morphology.
- Implicit geometry integration.
- Capability derivation and morphology validation.

## Milestone 4: Ecological interactions

- Competition and resource depletion.
- Predation.
- Chemical signalling.
- Symbiosis and parasitism.
- Collective behaviour and colony membership.
- Decomposition and recycling refinements.

## Milestone 5: Reproduction and evolutionary depth

- Sexual compatibility and mating.
- Recombination.
- Mate choice and sexual selection.
- Frequency-dependent effects.
- Drift and niche construction.
- Coevolution and defined collective inheritance mechanisms.

## Milestone 6: Scenario and experiment workbench

- Scenario editor.
- World/landform/field/resource configuration.
- Organism, genome and controller presets.
- Save/import/export.
- Snapshots and branchable experiments.
- Reproducibility metadata and comparisons.

## Milestone 7: GPU and presentation expansion

- Profile-guided GPU field solver.
- Sparse field visualization.
- Rendering and interaction refinement.
- Device capability profiles.
- Mobile performance optimization.
- Scientific inspection and analysis overlays.

Milestones may overlap only when interface contracts and tests are stable. Do not add complex biological subsystems while the world-state and scheduler contracts remain unstable.
