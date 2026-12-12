# Validation and Experiments

## Validation principles

Every subsystem needs explicit invariants, measurable outputs and failure conditions. A visually plausible result is not evidence of numerical or biological correctness.

## Required test families

- World coordinate and boundary behaviour.
- Spatial indexing and neighbourhood query correctness.
- Field sampling and interpolation.
- Field refinement/coarsening transfer.
- Diffusion/transport stability.
- Energy ledger balance.
- Matter ledger balance.
- Genome mutation and inheritance validity.
- Morphology structural validity.
- Reproduction and parentage.
- Collective membership and persistence.
- Scheduler ordering and commit isolation.
- Seeded reproducibility.
- Save/load equivalence.
- CPU/GPU numerical agreement within declared tolerances.
- Performance and memory regression.

## Minimal evolutionary experiment

The first end-to-end experiment should demonstrate:
1. Organisms exist in a configured world.
2. Organisms sense an environmental resource field.
3. They harvest energy and incur maintenance costs.
4. Organisms grow when resources permit.
5. They reproduce after reaching valid conditions.
6. Offspring inherit genome state and receive mutations.
7. Environmental conditions affect survival and reproduction.
8. Population and lineage statistics change over time.
9. Energy and matter ledgers remain within defined tolerances.
10. The experiment can be saved and replayed from its seed/configuration.

## Experiment reproducibility

An experiment record should include:
- Scenario/configuration version.
- Random seed and random-stream policy.
- Simulation build/version.
- Numerical profile and timestep.
- Device/runtime metadata where relevant.
- Initial population and field state.
- Parameter changes and event history.
- Snapshot and branch lineage.

## Diagnostics

Expose structured counters and events for invalid state, rejected actions, allocation failures, numerical instability, ledger imbalance and performance bottlenecks. Diagnostics should be inspectable without turning the main visual experience into a wall of telemetry.
