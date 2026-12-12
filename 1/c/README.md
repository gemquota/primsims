# Project 1/c · Unified Artificial Life

Project 1/c combines the two prior artificial-life experiments under one programme.

- **Volumetric alien ecology:** original Project 01, with 3D organisms, sparse environmental fields, harvesting, reproduction, mutation, predation and inspection.
- **Autonomous trophic ecology:** former Project 02, with producers, grazers, predators, decomposers, detritus and nutrient cycling.

The inherited runtimes are preserved as modules. They are grouped here, but their state engines are not yet merged into one executable world. Integration requires shared configuration, seeded randomness, lifecycle and lineage contracts, energy/matter ledgers, field units and cross-scale validation.

## Launch
- [Volumetric organism world](volumetric/)
- [Autonomous trophic ecology](ecology/)

## Combined target
A spatially structured living environment in which individuals and collectives interact with continuous fields; producers capture resources; consumers transfer energy; decomposers recycle matter; and environmental conditions feed back into development, behaviour, survival and reproduction.

## Provenance
The original specifications remain in `../`. The original 3D runtime is copied to `volumetric/`; the former 2D trophic ecology runtime is copied to `ecology/`. Project 02 is now reserved for pixel-field physics.
