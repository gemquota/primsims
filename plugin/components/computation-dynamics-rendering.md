# Computation, Dynamics & Rendering

```yaml
id: primsims.computation-dynamics-rendering
name: Computation, Dynamics & Rendering
version: 1.0.0
group: engine
requires: [primsims.engine-configuration-parameters, primsims.state-timeline]
provides: [execution-scheduler, dynamics-kernels, render-pipeline]
```

## Responsibility
Specify numerical execution, scheduling, dynamics solvers, CPU/GPU compute, rendering, resource lifetime, and frame presentation.

## Progressive decisions
1. CPU, GPU, or hybrid data residency.
2. Numerical method and stability requirements.
3. Update phases and synchronization points.
4. Rendering API and visual representation.
5. Compute/render budget and quality scaling.
6. Precision, determinism, and fallback requirements.

## Configuration
- `scheduler.phases[]`, `scheduler.dependencies[]`.
- `compute.backend`, `compute.workgroupSize`, `compute.precision`.
- `dynamics.integrator`, `dynamics.substeps`, `dynamics.stabilityLimits`.
- `render.backend`, `render.pipeline`, `render.qualityTiers[]`.
- `resources.memoryBudget`, `resources.pooling`, `resources.disposalPolicy`.

## Runtime contract
Separate simulation update from rendering. Declare buffer ownership, synchronization, and readback explicitly. Avoid CPU readback in hot loops unless required. GPU fallback must preserve declared semantics within a documented tolerance.

## Outputs
Execution graph, compute kernels contract, render graph, performance telemetry.

## Acceptance tests
- Scheduler rejects dependency cycles.
- Numerical solver passes reference stability tests.
- Resource allocations are bounded and disposed.
- Simulation remains correct when render frames are skipped.
- CPU/GPU comparison meets declared numerical tolerance.
