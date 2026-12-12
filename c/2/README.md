# Project 02 · Pixel Field

**Model:** Per-pixel continuous-state raster physics  
**Runtime:** 256 × 160 cells, each with reaction substrate/activator, temperature, pressure, density, horizontal/vertical velocity and energy.  
**Explicit exclusions:** Falling sand, particle/agent ecology, brush painting, manual spawning and sprite rendering.

[Launch Pixel Field](sim/)

## Core representation
Every pixel is a physical cell in the simulated medium. State lives in typed arrays, is updated through local neighbour interactions and is rendered directly to an ImageData raster. There are no separate organism or particle objects.

## Coupled dynamics
- Reaction-diffusion creates travelling fronts and persistent spatial patterns.
- Thermal transport diffuses temperature and couples it to reaction activity and motion.
- Pressure responds to velocity divergence and local density/thermal differences.
- Momentum responds to pressure gradients and viscosity-like damping.
- Density evolves through diffusion and flow divergence.
- Energy responds to local motion and chemical gradients.

This is an exploratory coupled lattice model, not yet a quantitatively validated fluid solver.

## Controls
Pause/resume, deterministic initial presets, simulation rate, field coupling, diffusion and visualisation of reaction, temperature, pressure, velocity, density or energy. There are no brushes or direct cell editing.

## Validation gates
1. Constant-field invariance when gradients and reactions are disabled.
2. Boundedness of all state channels over long runs.
3. Neighbour symmetry and periodic-boundary correctness.
4. Diffusion smoothing and momentum damping tests.
5. Deterministic repeatability per seed.
6. Mobile profiling at multiple raster resolutions and update rates.
7. Numerical calibration before claiming physical accuracy.

## Next milestones
Automated invariant tests, a stable documented lattice-fluid formulation, multiscale raster resolution, measured GPU acceleration and explicit conserved mass/energy accounting. Investigate life-like self-organisation without introducing agent sprites.
