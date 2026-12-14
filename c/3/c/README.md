# C / 3 / C — Reaction Network Evolution

**Ethos:** pathways, not particles. The unit of competition is a reaction edge in a changing graph.

[Launch the experiment](./)

## Research question
Can reaction networks acquire higher product throughput under resource limitation through pathway-level variation and selection, without introducing organisms or agents?

## Model
Abstract molecular species are graph nodes. Directed reaction pathways are edges with rates and maintenance costs. Shared resources limit throughput. At selection intervals, lower-scoring edges are removed and surviving pathways can be perturbed or duplicated. Mutation can add new intermediate species.

## Controls and measurements
Resource replenishment, mutation pressure, maintenance cost, selection strength and initial graph topology. Measurements include pathway count, mean pathway score, resource pool, graph diversity, product flux and extinctions. Runs export graph state and conditions as JSON.

## Limits
This is a graph-evolution toy model, not a calibrated chemical kinetics model. Pathway scores are heuristic and the current implementation is not a proof of chemical autocatalysis, open-ended evolution or life. Explicit stoichiometry and mass balance are absent.

## Experiments
1. Compare sparse, meshed and deep initial graphs.
2. Sweep mutation and selection pressure.
3. Apply resource shocks and measure recovery.
4. Add deterministic seeds, lineage tracking, network closure tests and matched-run statistics.
