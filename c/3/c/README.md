# C / 3 / C — Reaction Network Evolution

**Ethos:** pathways, not particles. The unit of competition is a reaction edge in a changing graph.

## Upgrade 1
- Network nodes now carry independent stability and specificity traits.
- Edge selection combines throughput, a resource-efficiency proxy and pathway robustness.
- Edge mutation independently perturbs rate, cost and endpoint wiring.
- New intermediate nodes receive independently sampled traits.
- Exports include the selection-model description and mean node traits.

## Research question
Can network topology and pathway traits evolve under competing resource, throughput and robustness pressures?

## Model limits
Fitness remains heuristic, not a measure of chemical free energy. Graph mutation is not molecular evolution and no stoichiometric or atom-balance constraints are enforced. This is an exploratory network model, not evidence of open-ended evolution or life.

## Experiments
Compare sparse, mesh and deep topologies. Sweep mutation and selection strength, shock the resource pool, and inspect whether robustness trades off against throughput and resource efficiency.
