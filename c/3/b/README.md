# C / 3 / B — Compartment Boundary Lab

**Ethos:** chemistry under boundary conditions. This is a mesoscale compartment experiment, not a creature simulator.

[Launch the experiment](./)

## Research question
Do selective boundaries, concentration gradients and compartment turnover allow reaction products to persist under conditions where a well-mixed reactor would lose them?

## Model
A 2D field of abstract vesicle-like compartments contains substrate, products and catalysts. Compartments exchange material with a shared external pool according to a permeability control. Internal reaction, leakage, feedstock supply, boundary tension and a crude load-triggered division event change the population of compartments.

## Controls and measurements
Permeability, feedstock, thermal agitation, boundary tension and initial compartment count. The runtime reports compartment count, internal inventory, product fraction, a concentration-gradient proxy, divisions and permeability setting. Runs can be exported as JSON.

## Limits
This is a deliberately phenomenological toy model. Compartments are not organisms, division is not reproduction, and the chemistry is not stoichiometric. The current 2D layout is a visualization, not a membrane mechanics solver. Metrics are descriptive proxies, not evidence of abiogenesis.

## Experiments
1. Sweep permeability while holding seed conditions fixed.
2. Compare high-feed and low-feed regimes.
3. Test whether product retention and compartment persistence trade off.
4. Add explicit molecular accounting, reproducible random seeds and ensemble confidence intervals.
