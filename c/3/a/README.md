# C / 3 / A — Autocatalytic Matter Lab

**Ethos:** chemistry before biology. Discrete molecular sequences react inside a spatially explicit stochastic reactor.

## Upgrade 1
- Molecules undergo bounded 2D diffusion with thermal jitter and weak mixing drift.
- Reactions are now neighbourhood-limited rather than uniformly sampled across the vessel.
- Reaction history is analysed for directed cycles; exports include cycle coverage and node/edge counts.

## Research question
Can persistent, self-reinforcing reaction networks emerge without organisms, agents or scripted ecology?

## Important interpretation limits
The directed-cycle diagnostic detects graph cycles only. It does **not** establish autocatalytic closure, stoichiometric balance, thermodynamic feasibility or self-sustaining chemistry. Reaction probabilities remain phenomenological. The model is exploratory toy chemistry, not calibrated prebiotic kinetics.

## Experiments
Compare identical seeds across diffusion/mixing, catalyst influence and washout. Apply inventory perturbations and inspect whether local reaction structures and graph cycles persist.

## Second upgrade · spatial hybrid chemistry

The page now contains a separate round-two experimental engine alongside the original discrete reactor.

- Selectable particle, field-labelled and hybrid modes.
- Multiple spatial zones with resource gradients and barrier-limited exchange.
- Dynamic species and reaction-rule growth.
- Separate graph-cycle, catalyst-regeneration and reaction-family balance diagnostics.
- Perturbation, single-step control and JSON export.

**Scientific limits:** the zone pools are coarse-grained, and reaction-family balance is only a bookkeeping proxy. This build does not yet perform atom-resolved elemental conservation, formal autocatalytic-set closure proofs, confidence intervals, or calibrated chemical kinetics. The combined diagnostic is a screening score, not a probability.
