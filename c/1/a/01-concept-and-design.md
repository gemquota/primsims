# Concept and Design

## Purpose

Create a persistent, three-dimensional artificial-life world in which biological organization and ecological complexity emerge from interacting organisms, developmental processes and continuous environmental fields.

The experience should feel alien and generative rather than like a conventional species-management game. Scientific legibility remains available through inspection layers, measurements, lineage views and event histories.

## Ecological foundation

The model is hybrid:
- Discrete organisms carry identity, lifecycle state, morphology, genome, energy, biomass and controller state.
- Continuous fields carry spatially distributed environmental quantities such as nutrients, energy availability, temperature, moisture, chemical signals and biological activity.
- Organisms sense, consume, emit, transform and transport field quantities.
- Fields feed back into organism behaviour, physiology, development and survival.

Neither side is decorative. Organisms modify fields and fields causally influence organisms.

## Levels of living organization

The simulation supports several possible organizational levels:
1. Individual organisms.
2. Colonies and coordinated populations.
3. Persistent self-organizing living structures.
4. Ecological networks of dependencies and exchanges.

A higher-level structure is not automatically treated as an evolutionary individual. It must have defined persistence, reproduction or propagation, heritable variation and selection criteria before being assigned unit-of-selection status.

## Energy and matter

The ecology combines environmental harvesting, resource consumption, predation, symbiosis, decomposition and recycling. Energy and matter are separate accounting systems. Energy may dissipate; matter must have explicit transfers between organisms, resources, decomposers and environmental reservoirs.

## Evolution

Evolution is not limited to one selection pressure. Candidate mechanisms include:
- Natural selection through survival and reproduction.
- Sexual selection and mate competition.
- Frequency-dependent selection.
- Kin and group selection where criteria are defined.
- Drift in finite populations.
- Niche construction and environmental feedback.
- Coevolution among interacting organisms.
- Competition, predation, parasitism and mutualism.

The initial engine should implement a small coherent subset before expanding the catalogue.

## Organism design

Genomes combine modular instructions with continuous developmental processes. Morphology combines explicit structural modules with implicit geometry. Development translates inherited instructions and environmental/regulatory conditions into a changing body plan.

Movement may include active locomotion, passive transport, growth-driven displacement, collective movement and attachment/detachment.

## Visual language

- Dark, immersive, organic environment.
- Bioluminescent and materially distinct organisms and fields.
- Abstract generative aesthetics with restrained psychedelic qualities.
- Colour and form encode meaningful categories, not decoration.
- Avoid excessive circles, badges and unrelated HUD ornaments.
- Provide optional scientific inspection without forcing a dense dashboard onto the world view.

## Interaction

Full-screen 3D world, mobile-first controls, modular floating panels, camera navigation, selection/inspection, timeline, snapshots, scenario editing and reproducible experiment controls. Essential interactions must not depend on hover.
