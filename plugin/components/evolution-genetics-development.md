# Evolution, Genetics & Development

```yaml
id: primsims.evolution-genetics-development
name: Evolution, Genetics & Development
version: 1.0.0
group: systems
requires: [primsims.entities-populations]
provides: [genome-model, inheritance, development-process, selection]
```

## Responsibility
Specify heritable information, genotype/phenotype mapping, mutation, recombination, development, reproduction, selection, and lineage tracking.

## Progressive decisions
1. Genome representation: parameter, modular, graph, sequence, or hybrid.
2. Inheritance and reproduction modes.
3. Mutation and recombination operators.
4. Developmental mapping and plasticity.
5. Selection pressures and fitness definition.
6. Lineage, generation, and extinction tracking.

## Configuration
- `genome.schema[]`: locus/module, type, range, heritability.
- `inheritance.mode`, `inheritance.parentContribution`.
- `mutation.operators[]`, `mutation.rate`, `mutation.bounds`.
- `recombination.mode`, `recombination.rules[]`.
- `development.stages[]`, `development.mapping`, `development.plasticity`.
- `selection.pressures[]`, `selection.fitness`, `lineage.enabled`.

## Runtime contract
Genotype and phenotype remain distinct. Development is a deterministic or explicitly stochastic transformation. Reproduction creates lineage records and uses named random streams. Fitness is a declared measurement, not an implicit universal score.

## Outputs
Genome schema, phenotype state, development events, reproduction records, lineage graph.

## Acceptance tests
- Inheritance respects parent contribution rules.
- Mutation rates match configured statistics over large samples.
- Development is reproducible under strict seed control.
- Lineage graph remains acyclic and complete.
