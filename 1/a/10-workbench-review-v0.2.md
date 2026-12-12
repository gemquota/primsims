# Simulation Workbench Review v0.2

**Project:** Alien Evolutionary Ecology  
**Review basis:** Existing project specification and architecture decisions in this directory  
**Status:** Reconciled design baseline; implementation authorization already supplied for the current project  
**Scope:** Re-select primitives, resolve dependencies, separate Milestone 1 requirements from later capabilities, and establish the next implementation sequence.

## 1. Scope carried forward

- Experimental artificial-life and evolutionary ecology.
- Fully 3D configurable browser world.
- Discrete organisms coupled to continuous volumetric environmental fields.
- Individuals, colonies, persistent collectives and ecological networks.
- Hybrid modular genetics and continuous development.
- Separate energy and matter accounting.
- Abstract generative presentation with optional scientific inspection.
- GPU-aware hybrid execution, with CPU reference behaviour and measured acceleration.
- Browser delivery through GitHub Pages; mobile performance is a first-class constraint.

No fixed world dimensions, population cap, or GPU storage format is promoted to a hard requirement without profiling.

## 2. Primitive selection

| Primitive | Selection | Why / when |
|---|---|---|
| Configuration & Parameters | Required | Canonical world, timestep, seed, fidelity and performance profiles. Reuse Simulation Slider Primitive. |
| Camera & Interaction | Required | 3D navigation, touch input, inspection and responsive controls. |
| Simulation State & Timeline | Required | Authoritative committed state, snapshots, replay metadata and later branching. |
| World & Procedural Generation | Required | Seeded heterogeneous 3D environments and editable initial conditions. |
| Spatial & Field Systems | Required | Sparse adaptive fields, spatial indexing, sampling and transport. |
| Computation, Dynamics & Rendering | Required | Scheduler, numerical execution, CPU reference, GPU resource management and rendering. |
| Entities & Populations | Required | Stable organism IDs, typed-array state, lifecycle and population accounting. |
| Behaviour & Intelligence | Required, minimal first | Deterministic action proposals and simple controllers before costly neural models. |
| Perception, Learning & Memory | Deferred integration | Basic sensing is needed for the living loop; learning and memory are not Milestone 1 blockers. |
| Evolution, Genetics & Development | Required later; minimal inheritance in Milestone 2 | Asexual inheritance and mutation establish the first evolutionary loop; advanced development follows. |
| Interaction, Communication & Relationships | Required later | Resource competition and simple interaction first; complex communication and symbiosis later. |
| Environment, Resources & Rules | Required | Field-resource coupling, energy availability, environmental constraints and material pools. |
| Observation & Analytics | Required | State inspection, population/field metrics and event traces. |
| Experimentation & Optimization | Required | Seeds, scenario profiles, repeatable experiments and benchmark harness. |
| Diagnostics & Validation | Required | Invariants, accounting audits, deterministic tests and regression evidence. |
| Statistics & Uncertainty | Optional initially | Add distributional and uncertainty analysis as experiments become meaningful. |
| Causal Analysis | Deferred | Interventions and counterfactual analysis after stable experiments exist. |
| Comparative Analysis & Emergence | Deferred | Cross-run and emergence analysis after repeatable runs and useful metrics exist. |

## 3. Module opt-in and defaults

The user-established decisions below are retained. Items described as candidates remain provisional.

| Area | Current decision / default | Status |
|---|---|---|
| World topology | Fully 3D; configurable periodic, reflective, absorbing and open boundaries | Accepted |
| Spatial representation | Hierarchical index plus sparse fixed-size field bricks | Accepted |
| Field brick | 8×8×8 cells as initial candidate | Provisional, profile |
| Field adaptation | Gradient/activity/error-driven refinement; hysteretic coarsening | Accepted |
| Time | Fixed logical timestep, candidate 1/30 s, independent of render cadence | Provisional |
| State ownership | Subsystems own data; staged next-state writes and explicit commit | Accepted |
| Entity storage | Stable IDs plus data-oriented high-frequency attributes | Accepted |
| RNG | Seeded, subsystem-partitioned streams and stable event ordering | Accepted |
| Morphology | Modular structures plus implicit geometry and continuous development | Accepted |
| Inheritance | Individual inheritance plus explicitly mechanized collective transmission | Accepted |
| Energy/matter | Separate auditable ledgers and explicit transfers | Accepted |
| Execution | CPU orchestration/reference; GPU acceleration only where measured | Accepted |
| WebGPU/compute | Initial WebGL2-compatible baseline; no assumption of general compute shaders | Accepted |
| Presentation | Abstract generative style with scientific inspection mode | Accepted |
| Fidelity | Progressive per subsystem | Accepted |
| Determinism | Repeatable within a recorded execution profile; cross-device tolerance-based comparison | Accepted |

## 4. Shared contracts

- **Coordinates:** 3D world coordinates; explicit origin, scale and boundary policy.
- **Time:** fixed simulation timestep; render interpolation is read-only.
- **Identity:** stable entity IDs independent of storage indices.
- **Randomness:** explicit root seed and subsystem streams.
- **State:** committed state is authoritative; writes are staged and validated before commit.
- **Fields:** each field declares units, type, resolution, update rate, transport and conservation/bounds policy.
- **Accounting:** energy and matter are separate ledgers.
- **Geometry:** biological structure, collision proxy, render mesh and analytical representation are separate.
- **GPU ownership:** CPU remains the reference and orchestration authority until benchmarks justify moving a workload.

## 5. Dependency graph

```text
Configuration + State/Timeline
              |
       World + Coordinates
              |
       Spatial + Fields
              |
       Scheduler + Accounting + Diagnostics
              |
       Entities + Environment
              |
       Perception + Behaviour
              |
       Metabolism + Reproduction + Genetics
              |
       Development + Morphology
              |
       Interactions + Collectives + Evolution
              |
       Observation + Experiments + Analysis
```

Camera/rendering consumes published state and is not a dependency of biological correctness. Experimentation and diagnostics cross-cut the stack.

## 6. Conflict and risk register

1. **WebGL2 compute expectations:** WebGL2 does not provide general-purpose compute shaders. Use CPU reference plus framebuffer/texture passes where suitable; reconsider WebGPU only as a separately benchmarked backend.
2. **Adaptive field transitions:** refinement/coarsening can introduce mass or energy errors. Define transfer rules and test them before enabling adaptive transitions at scale.
3. **Determinism:** parallel floating-point order can vary. Promise deterministic seeds and stable event semantics within a profile, not universal bitwise identity.
4. **Entity identity:** compaction must never change stable IDs or lineage references.
5. **Collective inheritance:** do not call a colony an evolutionary unit without explicit propagation, variation and selection.
6. **Scope pressure:** defer advanced learning, neural controllers, causal inference and cross-run emergence analytics until their prerequisite data exists.
7. **Mobile budgets:** profile CPU tick, field memory, draw cost, upload cost and frame time independently on Adreno 710-class hardware.

## 7. Reordered implementation plan

### M1-A: Build and contracts
- Static site and Pages deployment.
- TypeScript project scaffold and test runner.
- Versioned configuration schema and validation.
- Deterministic PRNG streams.
- World coordinates, boundary utilities and stable ID allocator.

### M1-B: Spatial and field foundation
- Hierarchical spatial index and neighbour queries.
- Sparse field-brick allocator.
- Field descriptors, sampling and interpolation.
- Boundary handling and field-transfer reference tests.
- CPU diffusion/transport reference solver.

### M1-C: Execution and correctness
- Fixed-step scheduler and staged state commits.
- Energy/matter ledger primitives.
- Invariant and property tests.
- Seeded reproducibility fixtures and diagnostic reporting.

### M1-D: Inspectable runtime
- Minimal 3D world and camera.
- Field and entity debug visualization.
- CPU/GPU/memory/frame profiler.
- Mobile capability and performance report.

### M2: Minimal living loop
- Organism lifecycle and population store.
- Environmental energy harvesting and maintenance.
- Basic sensing and deterministic behaviour.
- Growth, asexual reproduction, inheritance and mutation.
- Death, decomposition and population/lineage metrics.

## 8. Acceptance gates

| Gate | Evidence required |
|---|---|
| Build | Clean install, production build and typecheck |
| Configuration | Valid/invalid fixtures and schema-version handling |
| RNG | Same seed/profile produces repeatable sequences |
| Boundaries | Tests for all configured modes and axes |
| Spatial | Brute-force comparison for neighbour queries |
| Fields | Sampling, interpolation, allocation and transfer tests |
| Solver | Reference diffusion/transport fixtures with bounded error |
| Scheduler | Phase order, staged-write and commit tests |
| Accounting | Energy and matter ledgers balance within declared tolerances |
| Runtime | Visible 3D world, inspection and reproducible profile |
| Performance | Recorded tick/frame/memory measurements on desktop and Android |

## 9. Explicit exclusions from the first release

- No GPU-only authoritative biological state.
- No complex neural network per organism.
- No assumption that every field needs maximum resolution or update frequency.
- No advanced sexual selection, speciation or collective inheritance before basic reproduction works.
- No causal or comparative analytics before reproducible experiments exist.
- No claim of simulation implementation based on this documentation or the static Pages site.

## 10. Workbench outcome

**Selected:** 12 primitives required from the start, 2 additional primitives required later in the project lifecycle, 1 deferred integration, and 3 optional/deferred analysis primitives as detailed above. This is 14 selected primitives across the full project lifecycle.

**Immediate build scope:** M1-A through M1-D.  
**Next biological milestone:** M2 minimal living loop.  
**Unresolved decisions:** exact world dimensions, target initial population, brick memory layout, field precision/format, GPU backend beyond WebGL2, and numerical tolerances. Resolve these through profiling or a focused design decision, not arbitrary constants.

This review supersedes the earlier broad primitive sequencing where it conflicts with the dependency order above. It does not claim any engine subsystem has been implemented.


## 11. Runtime implementation checkpoint · build 0.1

**Deployed runtime:** https://gemquota.github.io/primsims/1/sim/

The first executable slice is now published under `1/sim/`. It includes a WebGL2 3D point renderer, CPU-authoritative fixed-step simulation, seeded initialization, sparse 8×8×8 field-brick allocation, energy/nutrient/signal/moisture/temperature channels, CPU diffusion, data-oriented organism arrays with stable IDs and parentage, basic movement and field sensing, energy harvesting, maintenance, growth, asexual reproduction, mutation, trophic differentiation, local predation, death and environmental return, live population history, organism inspection, boundary/speed/mutation controls and JSON state export.

**Verification performed:** JavaScript syntax compilation passed through `new Function`; GitHub Pages build and deploy jobs completed successfully for commit `9e7b2f9033641bd57fac2654a9418bb14eff8317`.

**Known limits:** This is not the complete project specification. The runtime does not yet implement staged next-state commits, hierarchical spatial queries, adaptive field refinement/coarsening, rigorous energy/matter conservation tests, complete save/load restoration, sexual reproduction, developed morphology, collective inheritance, scenario branching, or GPU field computation. These remain explicit engineering work, not implied features.
