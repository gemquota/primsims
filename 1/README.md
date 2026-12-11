# Alien Evolutionary Ecology

**Status:** Architecture and specification baseline, v0.1  
**Project type:** Experimental artificial-life and evolutionary ecology simulation  
**Target:** Browser-based, fully 3D, GPU-accelerated where justified

Alien Evolutionary Ecology is an experimental artificial-life environment for observing the emergence of organisms, collective living structures, ecological relationships and evolutionary change in a procedurally generated alien world.

The project combines discrete organisms with continuous environmental fields. It is intended to produce complex ecological behaviour through local rules, resource flows, development, reproduction, selection and environmental feedback rather than scripted narratives.

## Design direction

- Evolutionary, abstract, experimental and organic, with a restrained psychedelic visual language.
- Fully three-dimensional, configurable worlds.
- Discrete organisms coupled to continuous volumetric fields.
- Multi-level living organization: individuals, colonies, persistent collective structures and ecological networks.
- Hybrid modular genetics and continuous developmental processes.
- Hybrid energy economy: environmental harvesting, resource consumption, predation, symbiosis, decomposition and recycling.
- Progressive physical fidelity, earned per subsystem.
- Abstract generative presentation with optional scientific inspection.

## Repository contents

- [Concept and design](01-concept-and-design.md)
- [Architecture](02-architecture.md)
- [Technical specification](03-technical-specification.md)
- [World and field systems](04-world-and-fields.md)
- [Biology, development and ecology](05-biology-and-ecology.md)
- [Computation and rendering](06-computation-and-rendering.md)
- [Validation and experiments](07-validation-and-experiments.md)
- [Implementation roadmap](08-implementation-roadmap.md)
- [Architecture decisions](09-architecture-decisions.md)

## Current implementation status

This directory records the agreed design and technical specification. It does **not** claim that the simulation engine, renderer, biological systems, GPU solvers or user interface have been implemented. The next phase is to scaffold the engine and establish a tested minimal evolutionary loop.

## Core engineering principles

1. Simulation state is authoritative; rendering never determines biological truth.
2. Subsystems own their state and expose explicit contracts.
3. State changes are staged and committed at defined scheduler barriers.
4. Energy and matter are accounted for separately.
5. Field resolution is adaptive and transitions preserve valid state.
6. Experiments are reproducible through explicit seeds and recorded configuration.
7. Complexity and physical fidelity are introduced progressively.
8. Visual, collision, physical and analytical representations may differ.

## Initial milestone

Build the core world engine: configuration, deterministic time and random streams, spatial indexing, sparse 3D field storage and sampling, staged scheduler, energy/matter ledgers, validation harness, minimal visualization and profiling.

See [the roadmap](08-implementation-roadmap.md) for acceptance criteria.
