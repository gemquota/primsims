# Project 02 · Pixel Field Workbench v0.1

**Model:** Per-pixel continuous-state raster physics  
**Status:** First executable raster-field prototype

## Representation
The 256 × 160 world is a raster of physical cells. Each cell stores continuous reaction substrate and activator, temperature, pressure, density, horizontal and vertical velocity, and local energy. There are no discrete organisms or particle entities.

## First dynamics
1. Reaction-diffusion with local activator/substrate kinetics.
2. Thermal diffusion with reaction and motion coupling.
3. Pressure perturbations from velocity divergence and density/temperature differences.
4. Pressure-gradient momentum response with damping.
5. Density diffusion and flow response.
6. Local energy response to movement and chemical gradients.

The implementation is an exploratory coupled lattice model, not a validated Navier–Stokes or compressible-fluid solver.

## Interaction
Pause, reset, deterministic presets, rate, coupling, diffusion and field visualisation. No painting, direct cell editing, agents or manual spawning.

## Validation gates
- Constant-field invariance with reactions and gradients disabled.
- Bounded state channels over long runs.
- Symmetric neighbour coupling and correct periodic boundaries.
- Diffusion smoothing and damping tests.
- Deterministic repeatability per seed.
- Mobile profiling and resolution scaling.
- Quantitative calibration before physical-accuracy claims.
