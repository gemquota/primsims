# Pixel Physics · Simulation Workbench v0.1

**Project:** 02 · Pixel Physics  
**Status:** Workbench decisions resolved; first implementation slice  
**Core premise:** Every logical screen pixel is a physical cell. Its displayed colour is derived from its current material and physical state.

## 1. Purpose and experiment

Build an interactive 2D pixel-lattice world in which local physical interactions produce visible material motion and transformation. The first experiment asks:

> Can simple, explicit local rules for gravity, momentum, pressure-like crowding, heat transfer and phase change produce an interesting, inspectable material world at interactive speed?

Success means a user can paint materials and heat into the world, observe granular settling and liquid/gas motion, see thermal diffusion and phase changes, pause and step the simulation, and reproduce a run from a fixed seed.

## 2. Model selection

| Decision | Selection | Rationale |
|---|---|---|
| Model class | Discrete cellular material lattice | One active state per logical pixel; direct mapping to screen |
| Dimensions | 2D | Matches the pixel grid and keeps first prototype tractable |
| Time | Fixed-step, frame-independent | Stable update semantics and reproducible experiments |
| State | Material + temperature + velocity + age | Minimal useful physical state |
| Interactions | Local neighbourhood | Gravity, collisions, flow, heat conduction and phase transitions |
| Rendering | Nearest-neighbour pixel display | Preserves the pixel-scale character |
| Execution | CPU reference first, typed arrays | Correctness and portability before GPU migration |
| Determinism | Seeded PRNG and stable scan/update order | Repeatable initial conditions and experiments |
| Boundaries | Solid side/bottom walls; configurable open top | Contain matter while allowing gas to escape |
| UI | Touch-first brush, material palette, pause, step, reset, presets | Direct manipulation without hover |

## 3. Physical interpretation and limits

A cell is a finite material parcel, not a mathematically infinitesimal point. Material occupancy is discrete. The initial model is a cellular approximation, not a full Navier-Stokes or molecular-dynamics solver.

- **Gravity:** downward acceleration and collision-driven settling.
- **Momentum:** per-cell velocity with damping and collision response.
- **Granular matter:** sand falls, piles and displaces eligible lighter material.
- **Liquid:** water falls, spreads laterally and responds to local crowding.
- **Gas:** steam rises and diffuses, escaping through the open upper boundary.
- **Thermal energy:** temperature diffuses between adjacent cells with material-dependent conductivity.
- **Phase change:** water evaporates above its boiling threshold; steam condenses below its condensation threshold; ice melts when heated; water freezes when sufficiently cold.
- **Combustion/heat source:** fire is a short-lived hot cell that transfers heat and can extinguish.
- **Colour:** material identity plus temperature and speed determine appearance. Colour is a readout, never the authoritative state.

Conservation is approximate in v0.1. Phase changes preserve cell occupancy, but thermal diffusion, boundary escape and simplified combustion need explicit accounting before making strict conservation claims.

## 4. State layout

Typed arrays indexed by y * width + x:
- material: Uint8Array
- temperature: Float32Array
- vx, vy: Float32Array
- age: Uint16Array
- scratch/update markers as required

Material IDs are stable constants. Empty cells carry ambient temperature. Simulation state is independent of canvas resolution and CSS scaling.

## 5. Workbench primitive selection

| Primitive | Selection | Initial scope |
|---|---|---|
| Configuration & Parameters | Required | Grid size, gravity, timestep, thermal settings, seed |
| Camera & Interaction | Minimal | Fixed 2D view, touch/mouse brush |
| Simulation State & Timeline | Required | Pause, step, reset, deterministic seed |
| World & Procedural Generation | Minimal | Empty world and material presets |
| Spatial & Field Systems | Required | Neighbourhood, material and temperature fields |
| Computation, Dynamics & Rendering | Required | Fixed-step cellular physics and pixel renderer |
| Entities & Populations | Not selected | No separate agents |
| Behaviour & Intelligence | Not selected | No autonomous agents |
| Perception, Learning & Memory | Not selected | Not relevant to first model |
| Evolution, Genetics & Development | Not selected | Not relevant to first model |
| Interaction, Communication & Relationships | Not selected | Local material interactions cover initial scope |
| Environment, Resources & Rules | Required | Gravity, heat, boundaries, material properties |
| Observation & Analytics | Minimal | Tick, cell counts, temperature and frame rate |
| Experimentation & Optimization | Required | Presets, fixed seeds, step controls, benchmark hooks |
| Diagnostics & Validation | Required | Bounds, finite-state and repeatability checks |
| Statistics & Uncertainty | Deferred | Add distributions after stable measurements |
| Causal Analysis | Deferred | Later interventions and controlled comparisons |
| Comparative Analysis & Emergence | Deferred | Later multi-run comparisons |

## 6. First implementation acceptance tests

1. World initializes with finite temperatures and valid material IDs.
2. Sand falls under gravity and comes to rest on a solid floor.
3. Water falls and spreads when blocked.
4. Steam rises and can leave through the top boundary.
5. Heat diffuses from hot to cooler neighbours.
6. Water/steam/ice phase transitions occur at defined thresholds.
7. Pause prevents state changes; single-step advances exactly one tick.
8. Same seed and same inputs produce the same state hash.
9. Rendering remains crisp under responsive scaling and pointer input maps to logical cells.
10. No invalid array indices or non-finite physical state occur during a long seeded run.

## 7. Explicit non-goals for v0.1

No claim of molecular accuracy, full fluid dynamics, pressure-wave solver, electricity/magnetism, quantum mechanics, relativistic physics, 3D, multi-material chemistry, or GPU compute. These are possible later models, not features to fake with colour gradients.

## 8. Next milestones

- **P2-M1:** Pixel lattice, granular/liquid/gas movement, thermal diffusion, phase changes, touch painting and diagnostics.
- **P2-M2:** Better momentum/collision handling, pressure and buoyancy, material property editor, measurement overlays.
- **P2-M3:** Optional alternate physical solvers (lattice gas/fluid, wave medium, reaction-diffusion), selectable as distinct models rather than muddled into one rule set.
- **P2-M4:** GPU acceleration after CPU reference tests and device profiling.

## 9. Workbench outcome

The first prototype is a 2D discrete material lattice with one material parcel per logical pixel and explicit per-cell thermal and kinematic state. CPU typed-array execution is selected as the correctness baseline. The visual layer maps physical state to colour. The project remains independent of Project 01.


## 10. Prototype verification · v0.1

The first implementation is committed under `2/sim/`. Validation performed against the browser-independent simulation core with a lightweight DOM/canvas harness:

- JavaScript syntax compilation: passed.
- Sand settling: one seeded sand cell reaches the bottom boundary and remains there after 250 ticks.
- Phase transitions: heated water becomes steam; heated ice becomes water; cooled water becomes ice.
- Determinism: the same seeded mixed preset advanced for 180 ticks produces the same material-state hash (901556980) and occupied-cell count (8,819) on repeated runs.
- State validity: all sampled temperatures remained finite in the deterministic run.

This is a logic harness, not a real-device rendering or mobile performance test. The first prototype uses CPU typed arrays and a 320×190 logical grid. No GPU acceleration or strict energy conservation is claimed.
