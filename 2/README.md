# Project 02 · Emergent Ecology

**Status:** Autonomous ecology prototype  
**Model:** Agent-based evolutionary ecosystem coupled to a spatial nutrient raster  
**Principle:** Organisms spawn, forage, compete, reproduce, mutate and die without manual placement or painting.

[**Launch Emergent Ecology →**](sim/)

## Ecosystem

- **Producers:** stationary plant colonies grow from the nutrient field, spread by seed dispersal and compete for local resources.
- **Grazers:** autonomous herbivores seek plant biomass, consume it, evade predators and reproduce when energy reserves permit.
- **Predators:** hunters track and pursue grazers, convert prey energy into their own reserves, and reproduce when successful.
- **Decomposers:** consume detritus and recycle nutrients back into the environmental field.
- **Environment:** a continuous nutrient raster diffuses, regenerates slowly, is depleted by plant growth and receives recycled detritus.

Organism traits are inherited with mutation: speed, size, vision, metabolism, and feeding efficiency. Energy balance and lifespan determine survival. Reproduction is conditional on energy reserves, so population growth is constrained by resource availability rather than a scripted population counter.

## Controls and observation

- Pause/resume and start a new seeded world.
- Choose balanced, lush, scarcity or predator-pressure initial conditions.
- Change simulation rate.
- Inspect nutrient, energy or lineage visualisations.
- Tap an organism to inspect its lineage, generation, age and heritable traits.

There are no brushes, manual organism spawners or direct field-painting controls. The initial ecosystem is seeded automatically and then runs autonomously.

## Model limits

This is a compact exploratory ecosystem, not a calibrated ecological model. It uses simplified energy budgets, local sensing, toroidal boundaries and heuristic movement/feeding. Trait evolution is mutation plus differential survival/reproduction, not a full genetic or speciation model. Population and energy accounting, spatial indexing and ecological parameter calibration remain areas for validation.

## Project structure

- `sim/index.html` — self-contained interactive ecology simulation.
- `10-workbench-review.md` — model choices, ecological loops and validation plan.
- `01-workbench-intake.md` — original intake, retained for provenance.

Project 01 remains independent and unchanged.
