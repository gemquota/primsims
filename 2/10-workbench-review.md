# Pixel Physics · Simulation Workbench v0.2

**Project:** 02 · Pixel Physics  
**Status:** GPU raster-field prototype implemented; browser/device validation pending  
**Core premise:** The raster is the simulation domain. Each pixel is a sample of continuous physical fields, not a particle, tile or material parcel.

## 1. Experiment

Build a touch-interactive 2D physical field whose state evolves across the entire raster. The first model couples fluid velocity, passive dye and temperature. Users inject local disturbances and inspect the resulting field evolution.

Success means that a momentum impulse creates a moving flow, dye is carried by that flow, counter-rotating vortices persist and interact, heat diffuses and drives buoyant motion, and the pressure projection suppresses divergent velocity.

## 2. Model selection

| Decision | Selection | Reason |
|---|---|---|
| Model class | Eulerian raster field | State is attached to spatial samples, not moving objects |
| Domain | 2D rectangular grid, 384 × 240 | Fixed simulation resolution independent of display size |
| State | RGBA floating-point texture | Velocity x/y, dye density, temperature |
| Fluid model | Incompressible-flow approximation | Advection plus pressure projection |
| Advection | Semi-Lagrangian backtrace | Stable at useful interactive time steps |
| Pressure | Jacobi iteration | Simple GPU-friendly Poisson solve |
| Scalar transport | Advection plus local diffusion | Dye and thermal fields spread continuously |
| Buoyancy | Temperature-coupled vertical acceleration | Hot regions rise in the field |
| Execution | WebGL2 fragment-shader passes | State remains GPU-resident |
| Input | Touch/mouse field injection | Directly applies scalar or momentum disturbances |
| Rendering | Fullscreen raster shader | Colour visualizes selected physical fields |

## 3. State and numerical passes

The primary state texture stores:
- R: horizontal velocity.
- G: vertical velocity.
- B: passive dye density.
- A: temperature.

Per simulation tick:
1. Semi-Lagrangian backtrace advects velocity, dye and temperature.
2. Local neighbour averaging diffuses dye and temperature.
3. Temperature adds a buoyancy force to vertical velocity.
4. A divergence pass estimates local velocity divergence.
5. Jacobi iterations solve an approximate pressure Poisson equation.
6. A projection pass subtracts the pressure gradient from velocity.
7. A display pass maps dye, velocity, temperature, pressure or speed to colour.

The state is held in floating-point GPU textures and ping-ponged between passes. CPU work is limited to scheduling, input and UI. The renderer draws the raster directly; it does not draw individual simulated particles.

## 4. Interventions and initial conditions

- **Dye:** injects a passive scalar.
- **Heat:** injects thermal energy.
- **Momentum:** injects a local velocity impulse based on pointer movement.
- **Erase:** damps all local state channels.
- **Vortex pair:** opposing momentum impulses with a dye tracer.
- **Thermal plume:** hot bands that rise through buoyancy.
- **Shear:** opposing horizontal flow regions.
- **Pressure impulse:** an initial upward momentum and heat disturbance.

## 5. Workbench primitive selection

| Primitive | Selection | Scope |
|---|---|---|
| Configuration & Parameters | Required | Grid, solver iterations, rate and brush size |
| Camera & Interaction | Minimal | Fixed raster view; touch/mouse injection |
| Simulation State & Timeline | Required | Pause, step, reset, initial conditions |
| World & Procedural Generation | Minimal | Analytic field initial conditions |
| Spatial & Field Systems | Core | Velocity, dye, temperature, divergence and pressure fields |
| Computation, Dynamics & Rendering | Core | GPU advection, diffusion, pressure solve, projection and raster display |
| Entities & Populations | Not selected | No individual agents or particles |
| Behaviour & Intelligence | Not selected | No autonomous agents |
| Perception, Learning & Memory | Not selected | Not applicable |
| Evolution, Genetics & Development | Not selected | Not applicable |
| Environment, Resources & Rules | Required | Buoyancy, scalar diffusion and domain boundaries |
| Observation & Analytics | Minimal | Frame rate, elapsed simulation time and solver settings |
| Experimentation & Optimization | Required | Initial conditions, iteration count and rate |
| Diagnostics & Validation | Required | Shader compilation, framebuffer completeness and numerical stability |
| Statistics & Uncertainty | Deferred | Field distributions and convergence metrics |
| Causal Analysis | Deferred | Controlled force and parameter interventions |
| Comparative Analysis & Emergence | Deferred | Solver and resolution comparisons |

## 6. Known limitations

- This is a compact educational fluid solver, not validated CFD.
- The pressure solve uses a fixed-count Jacobi iteration. Residual and convergence are not yet measured.
- Boundary handling currently relies on clamped texture sampling; explicit no-slip/free-slip wall conditions are not yet implemented.
- The model has no calibrated physical units or adaptive timestep.
- Temperature is a scalar with simplified diffusion and buoyancy coupling, not a complete thermodynamic model.
- No obstacles, multi-phase fluids, surface tension, or strict energy conservation are implemented.
- WebGL2 plus `EXT_color_buffer_float` is required. Actual Android GPU frame time and shader compatibility still need device testing.

## 7. Validation plan

1. Confirm all shaders compile and all floating-point framebuffers are complete.
2. Verify the fullscreen triangle covers the entire raster.
3. Confirm a momentum impulse creates a velocity field and persists after pointer release.
4. Confirm dye is advected by the velocity field rather than falling or swapping cells.
5. Confirm a hot plume diffuses and rises relative to the ambient field.
6. Confirm pressure projection reduces measured divergence as iteration count increases.
7. Confirm pause freezes the field and one step advances exactly one simulation tick.
8. Profile 384 × 240 on target mobile hardware at several pressure iteration counts.
9. Test both float-linear and nearest-sampling fallback paths.

## 8. Next milestones

- **P2-M1:** GPU-resident velocity/dye/temperature raster and pressure-projection loop. Implemented in the current prototype; browser/device validation remains.
- **P2-M2:** Explicit boundary conditions, pressure residual diagnostics, vorticity confinement and more robust thermal transport.
- **P2-M3:** Obstacle masks, alternate fluid boundary configurations and controlled experiments.
- **P2-M4:** Resolution scaling and Android GPU profiling; optimize only against measured bottlenecks.

## 9. Workbench outcome

Project 02 is now a raster-field simulation. The falling-sand cellular material model has been replaced. Project 01 remains untouched. The implementation is a real GPU field solver prototype, but deployment success must not be confused with browser or device validation.
