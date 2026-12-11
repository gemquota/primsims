# Primsims Simulation Plugin Suite

Version: 1.0.0  
Status: source package  
Repository: https://github.com/gemquota/primsims  
Location: `plugin/`

This directory contains the Simulation Workbench orchestrator and 18 independently selectable simulation component plugins. Each component is a self-contained specification module with an explicit contract, configuration surface, dependencies, validation rules, and acceptance criteria.

## Contents

- `workbench.md` — orchestration plugin.
- `components/engine-configuration-parameters.md`
- `components/camera-interaction.md`
- `components/state-timeline.md`
- `components/world-procedural-generation.md`
- `components/spatial-field-systems.md`
- `components/computation-dynamics-rendering.md`
- `components/entities-populations.md`
- `components/behaviour-intelligence.md`
- `components/perception-learning-memory.md`
- `components/evolution-genetics-development.md`
- `components/interaction-communication-relationships.md`
- `components/environment-resources-rules.md`
- `components/observation-analytics.md`
- `components/experimentation-optimization.md`
- `components/diagnostics-validation.md`
- `components/statistics-uncertainty.md`
- `components/causal-analysis.md`
- `components/comparative-analysis-emergence.md`

## Integration model

The Workbench composes these specifications; it does not silently implement a simulation engine. A consuming application resolves plugin dependencies, validates the combined configuration, and then implements the resulting execution plan. Plugins communicate through versioned data contracts and must not mutate another plugin's owned state.

## Compatibility and versioning

- Package format: Markdown specification modules, schema-oriented contracts.
- Suite version: 1.0.0.
- Component contract version: 1.0.0 unless a component declares otherwise.
- Breaking contract changes require a major version.
- New optional fields and capabilities require a minor version.
- Clarifications and compatible corrections require a patch version.

## Required integration guarantees

1. Configuration is validated before runtime construction.
2. Randomness is seeded and recorded when deterministic replay is requested.
3. Simulation time is explicit; wall-clock time is never substituted for model time without an adapter.
4. State ownership is singular. Cross-plugin communication uses declared inputs, outputs, events, or read-only views.
5. Units, coordinate frames, boundary conditions, and update ordering are explicit.
6. Diagnostics and experiment metadata are retained with every exported run.
7. Optional components degrade explicitly; they do not silently invent substitute behaviour.
