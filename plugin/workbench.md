# Simulation Workbench

```yaml
id: primsims.simulation-workbench
name: Simulation Workbench
version: 1.0.0
kind: orchestrator
entrypoint: workbench.md
```

## Purpose

Guide the design of a simulation by selecting and composing component plugins, collecting only the decisions needed by selected components, resolving dependencies and incompatibilities, and emitting a consolidated implementation specification.

The Workbench is a specification and planning orchestrator. It does not claim that a simulation has been compiled, executed, tested, or deployed.

## Component registry

The 18 components are grouped as follows:

**Engine**
1. Engine Configuration & Parameters
2. Camera & Interaction
3. State & Timeline
4. World & Procedural Generation
5. Spatial & Field Systems
6. Computation, Dynamics & Rendering

**Systems**
7. Entities & Populations
8. Behaviour & Intelligence
9. Perception, Learning & Memory
10. Evolution, Genetics & Development
11. Interaction, Communication & Relationships
12. Environment, Resources & Rules

**Analysis**
13. Observation & Analytics
14. Experimentation & Optimization
15. Diagnostics & Validation
16. Statistics & Uncertainty
17. Causal Analysis
18. Comparative Analysis & Emergence

## Workflow

### 1. Establish the simulation brief

Capture:
- scientific, exploratory, artistic, or engineering purpose;
- target phenomenon and questions;
- intended scale and fidelity;
- 2D, 2.5D, or 3D geometry;
- target platforms and performance envelope;
- determinism and reproducibility requirements;
- expected outputs and evidence of success.

Do not infer a user's scientific objective from a visual style request.

### 2. Select components

Allow any component to be enabled or disabled. Explain required dependencies before enabling them. Do not force analysis plugins into a minimal runtime-only simulation.

### 3. Progressive question sets

Ask questions only for selected components. Begin with decisions that change architecture. Defer tuning values until the architecture is settled. Questions are opt-in and may use documented defaults where safe.

### 4. Resolve dependencies

Build a directed dependency graph. Detect:
- missing required providers;
- incompatible coordinate frames or units;
- conflicting state ownership;
- update-order cycles;
- unsupported execution backends;
- contradictory boundary or determinism settings.

Never resolve a conflict by silently discarding a user selection. Return the conflict and the smallest set of viable resolutions.

### 5. Consolidate contracts

Produce a single configuration with:
- component IDs and versions;
- parameter definitions, defaults, bounds, and units;
- state ownership;
- input/output data contracts;
- event contracts;
- update phases and ordering;
- random seed policy;
- coordinate and unit conventions;
- capability and fallback declarations.

### 6. Produce implementation plan

Emit:
- architecture summary;
- dependency graph;
- runtime subsystem order;
- data layout and ownership;
- critical algorithms;
- rendering and interaction plan;
- test and benchmark plan;
- unresolved decisions and risks.

Separate specification from implemented status. A plan is not evidence of implementation.

### 7. Verification

Run static contract checks before implementation. After implementation, require component-level tests, integration tests, deterministic replay tests where applicable, and target-device profiling. Record actual outcomes, not intended outcomes.

## Canonical configuration envelope

```json
{
  "schemaVersion": "1.0.0",
  "simulation": {
    "id": "string",
    "title": "string",
    "purpose": "string",
    "seed": 1,
    "timeStep": {"value": 1, "unit": "model-time-unit"}
  },
  "components": [
    {"id": "primsims.component-id", "version": "1.0.0", "enabled": true, "config": {}}
  ],
  "contracts": {
    "coordinateFrame": "right-handed-y-up",
    "lengthUnit": "world-unit",
    "timeUnit": "model-time-unit",
    "determinism": "seeded"
  },
  "execution": {
    "backend": "cpu",
    "updateOrder": [],
    "renderMode": "realtime"
  },
  "verification": {
    "requiredTests": [],
    "performanceTargets": {}
  }
}
```

## Output contract

The Workbench returns a machine-readable specification plus a human-readable report. Every selected component must appear in both. The report must list defaults, user decisions, unresolved choices, dependency edges, validation warnings, and implementation status.

## Acceptance criteria

- All 18 components are individually selectable.
- Only selected components contribute configuration questions.
- Required dependencies are surfaced and resolved explicitly.
- Conflicting settings are reported with actionable resolutions.
- The final specification is internally consistent and versioned.
- No implementation, test, or deployment success is claimed without evidence.
