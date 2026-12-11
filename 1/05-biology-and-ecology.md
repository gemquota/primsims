# Biology, Development and Ecology

## Organism lifecycle

The model should support lifecycle stages and state transitions for growth, maturity, reproduction, senescence, death and decomposition. The exact lifecycle is species/lineage-dependent rather than hard-coded as one universal template.

## Genetics and inheritance

A hierarchical genome contains structural, regulatory, metabolic, sensory, behavioural and reproductive domains. Mutation may alter parameters, duplicate/delete components, change regulatory links or recombine inherited material.

Inheritance occurs at the individual level and, where explicitly defined, at collective levels. Collective inheritance requires a concrete transmission mechanism, such as constituent inheritance, structural templates or specialized collective reproduction. It must not be implemented as magical assignment of a shared genome.

## Development and morphology

Use a hybrid of modular structures and implicit geometry. Development reads genome/regulatory state, evaluates conditions, advances growth processes and changes morphology over time.

Maintain separate representations for:
- Biological structure.
- Collision approximation.
- Rendering geometry.
- Analytical measurements.

This allows visual complexity without requiring every rendered detail to participate in physics.

## Behaviour and perception

Use a hybrid of state-machine controllers and neural/controller networks. Simple controllers should be the default. More expensive controller complexity should be introduced only where it creates measurable behavioural value.

Perception may include local field sampling, nearby entity detection, contact, chemical cues and collective signals. Learning and memory can evolve progressively rather than being mandatory for every organism.

## Reproduction

Support multiple strategies over time. Begin with a tractable asexual pathway, then add sexual compatibility, mate choice, recombination and reproductive competition. Reproduction must produce valid offspring with explicit parentage and inheritance records.

## Ecological relationships

The design space includes:
- Predation.
- Parasitism.
- Mutualism.
- Symbiosis.
- Competition.
- Commensalism.
- Collective behaviour and cooperation.

Relationships should be expressed through mechanisms and resource/fitness consequences, not labels alone.

## Energy and matter economy

Organisms may harvest environmental energy, consume resources, prey on other organisms, exchange resources, decompose and recycle matter. Maintenance, movement, growth, development, reproduction, signalling and repair incur explicit costs.

Energy and matter remain separate ledgers. Decomposition returns matter to defined pools; it does not simply delete an entity and its mass.

## Selection and evolution

Potential mechanisms include natural and sexual selection, frequency-dependent effects, kin/group selection, drift, niche construction and coevolution. Each mechanism needs an operational definition and measurable effect.

Evolutionary change should emerge from heritable variation and differential persistence/reproduction. Avoid directly scripting desired adaptations.
