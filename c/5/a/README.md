# C5A · Open Artificial Chemistry

C5A integrates the implemented experimental mechanics of C3A, C3B and C3C into one open-ended artificial chemistry world.

## Integrated systems
- Discrete molecular species with local encounters, ligation, cleavage and templated copying.
- Coupled spatial energy/nutrient fields with diffusion, gradients, patchy niches and layered regions.
- Particle/field representation modes with field-to-particle nucleation and particle-to-field dissolution in hybrid mode.
- Reaction-network topology and independent kinetic, topology, catalyst and specificity mutation traits.
- Selective persistence and extinction pressures.
- Deformable compartments with permeability, transport, tension, rupture, growth, fission and lineage.
- Energy capture from environmental gradients, including catalyst-associated energy uptake.
- Adaptive entity budget, deterministic seeded initial conditions, perturbation, exact checkpoint restoration and JSON export.

## Discovery and analysis
- Species richness, network size, compartment count, division and extinction measures.
- Graph-cycle candidate score, persistence score and molecular energy score.
- Independent detector-agreement score across those three diagnostics.
- Event log and periodic exact-state checkpoints for replay.

These are exploratory diagnostics. Graph cycles do not establish a chemically closed autocatalytic set; persistence and energy bookkeeping are model proxies, not proof of metabolism or life.

## Interpretation and limitations
The energy ledger and reaction rules are exploratory model constructs, not calibrated thermodynamics. The engine does not claim to reproduce abiogenesis, physical chemistry or a validated metabolism. Boundary and field families are simplified numerical experiments.

## Runtime
The page uses the shared C5 engine at `../engine.js`. CPU reference implementation with an adaptive entity budget; no GPU acceleration is claimed.
