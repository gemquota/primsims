# Engine Configuration & Parameters

```yaml
id: primsims.engine-configuration-parameters
name: Engine Configuration & Parameters
version: 1.0.0
group: engine
requires: []
provides: [simulation-config, parameter-registry, capability-profile]
```

## Responsibility
Define the global simulation envelope and typed parameter system. This component owns canonical configuration, parameter metadata, validation, presets, and capability declarations. It does not own domain-specific entity or field state.

## Progressive decisions
1. Target platform and minimum device class.
2. Simulation dimensionality and scale.
3. CPU, GPU, or hybrid execution.
4. Fixed, variable, or adaptive timestep.
5. Determinism and replay requirements.
6. Resource budgets: memory, compute, entity count, and draw budget.

## Configuration contract
- `platform.targets[]`: supported browser, desktop, or mobile targets.
- `world.dimensions`: 2, 2.5, or 3.
- `execution.backend`: cpu, gpu, hybrid.
- `time.mode`: fixed, variable, adaptive.
- `time.step`: positive numeric value with explicit unit.
- `determinism.mode`: none, seeded, strict-replay.
- `determinism.seed`: integer or seed-generation policy.
- `budgets.memoryBytes`, `budgets.computeMs`, `budgets.maxEntities`, `budgets.maxDrawCalls`.
- `parameters[]`: id, type, default, min, max, step, unit, mutability, description.

## Behaviour
Validate types, ranges, units, required values, duplicate IDs, and unsupported capabilities before runtime creation. Parameters must declare whether they are static, live-tunable, or reset-required. Preserve unknown extension fields under namespaced keys.

## Outputs
Canonical configuration, parameter registry, resolved capability profile, validation report.

## Dependencies and conflicts
No required dependencies. Other components depend on this component for global units, timestep, and execution capability. Reject incompatible backend requirements rather than silently downgrading.

## Acceptance tests
- Reject NaN, infinity, invalid ranges, duplicate IDs, and unitless dimensional values.
- Serialize and deserialize without semantic drift.
- Identical strict-replay configurations produce identical configuration hashes.
- Unsupported target capabilities are reported before runtime initialization.
