# Project 02 · Pixel Physics

**Status:** GPU raster-field prototype deployed for browser testing  
**Model:** 2D Eulerian raster simulation  
**Principle:** Every raster sample stores continuous field values. Pixels are samples of the simulated medium, not particles or material tiles.

[**Launch Pixel Physics →**](sim/)

## What it simulates

The primary state is a four-channel floating-point field stored in GPU textures:

- **Velocity (x/y):** a 2D flow field.
- **Dye density:** a passive scalar advected by the flow.
- **Temperature:** a scalar field that diffuses and drives buoyant motion.

Each frame runs GPU passes for semi-Lagrangian advection, scalar diffusion, divergence estimation, iterative pressure solving and velocity projection. This produces an approximately incompressible flow field with visible vortices, shear and thermal plumes. User input injects dye, heat or momentum directly into the field.

## Controls

- Drag to inject dye, heat, momentum or erase local field values.
- Pause, single-step, reset and choose initial conditions.
- Change pressure-solver iterations and simulation rate.
- Inspect dye, velocity direction, temperature, pressure and speed views.

## Numerical model and limits

This is a compact 2D incompressible-flow approximation, not a high-fidelity CFD package. It uses a semi-Lagrangian advection step and a Jacobi pressure projection. The current prototype does not yet implement a calibrated physical unit system, adaptive time stepping, obstacle geometry, a rigorous energy budget, or a validated boundary-condition treatment. The pressure iteration count is exposed because quality and frame time trade against each other.

The solver requires WebGL2 and `EXT_color_buffer_float`. Float texture linear filtering is used when supported; otherwise the device falls back to nearest sampling. No CPU particle simulation is involved.

## Project structure

- `sim/index.html` — self-contained WebGL2 raster solver.
- `10-workbench-review.md` — model, numerical method, assumptions and validation plan.
- `01-workbench-intake.md` — original intake, retained for provenance.

Project 01 is independent and unchanged.
