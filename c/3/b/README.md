# C / 3 / B — Compartment Boundary Lab

**Ethos:** chemistry under deformable boundary conditions. This is a mesoscale compartment experiment, not a creature simulator.

## Upgrade 1
- Compartments carry distinct membrane morphotypes: round, elliptic, lobed and budding.
- Boundary outlines undulate over time and respond to an internal stress proxy.
- Stress arcs expose high-asymmetry or overloaded membrane states.
- Exports report morphotype counts and mean membrane stress.

## Research question
Do selective, deformable boundaries preserve useful chemistry under exchange, growth and turnover?

## Model limits
Morphotypes and stress are phenomenological shape rules, not a continuum membrane mechanics solver. Compartments are not organisms; division is a threshold event, not reproduction. Chemical quantities remain abstract and are not stoichiometrically conserved.

## Experiments
Sweep permeability and tension, then compare retention, stress and division. Test whether a morphology transition improves product retention or merely changes the visual boundary.

## Second upgrade · coupled compartment morphogenesis

A second independent engine is added beside the original boundary experiment.

- Vesicle, sheet, tube, lobed and nested morphotypes.
- Coupled membrane stress, transport, permeability and growth.
- Configurable division threshold and population size.
- Matched unbounded-pool comparison for product retention.
- Resource pulse, step/pause controls and JSON export.

**Scientific limits:** this is a 2D phenomenological model. Membranes are rendered contours rather than finite-element surfaces; transport is lumped, and the unbounded pool is a simplified control rather than a spatially matched reaction-diffusion solver.
