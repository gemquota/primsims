# C / 4 / B — Morphogenetic Development

**Ethos:** development through local cell-state regulation and tissue mechanics.

## Round 1 upgrade
- Cells carry position, velocity, polarity, chemical signal, regulatory state, differentiation state and lineage.
- Local pairwise adhesion and repulsion create tissue mechanics.
- Chemical signalling and regulatory state influence differentiation.
- Division inherits and perturbs regulatory state.
- Radial, bilateral and branching initial asymmetries.
- Spatial-grid neighbour lookup reduces unnecessary all-pairs work for mobile devices.
- Export includes cell states, positions, velocities, polarity and lineage.

## Interpretation
This is a 2D phenomenological cell model. Forces, signalling and regulatory dynamics are deliberately simplified; it is not calibrated embryology, a full gene-regulatory network or a validated tissue mechanics solver.

## Next research direction
Explicit membrane geometry, cell shape, oriented division, apoptosis, regeneration and reproducible lineage statistics.

## Round 2 · hybrid tissue development
- Selectable particle, contour and state-triggered hybrid cell geometry.
- Coupled local chemical signalling, regulatory state, differentiation and mechanical interactions.
- Division events retain parent/child lineage records.
- Geometry switching, signal perturbation, lineage-event replay marker and JSON export.

**Limits:** contours are rendering approximations and mechanics remain phenomenological, not finite-element or level-set mechanics. Replay focuses a recorded event but does not reconstruct a complete historical state. Population controls cap cell count; no GPU backend is implemented. CPU execution is retained pending measured GPU benefit.
