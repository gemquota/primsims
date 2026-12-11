# Experimentation & Optimization

```yaml
id: primsims.experimentation-optimization
name: Experimentation & Optimization
version: 1.0.0
group: analysis
requires: [primsims.state-timeline, primsims.observation-analytics]
provides: [experiment-plan, parameter-sweeps, optimization-results]
```

## Responsibility
Plan controlled experiments, parameter sweeps, search strategies, calibration, optimization, and repeatable run batches.

## Progressive decisions
1. Hypothesis and outcome metrics.
2. Independent, dependent, and controlled variables.
3. Search domain and parameter constraints.
4. Sweep, random, Bayesian, evolutionary, or custom optimizer.
5. Replicate count and seed strategy.
6. Compute budget, stopping rules, and objective trade-offs.

## Configuration
- `experiment.hypothesis`, `experiment.design`.
- `variables[]`: parameter ID, range, distribution, role.
- `optimizer.method`, `optimizer.constraints[]`, `optimizer.objectives[]`.
- `replicates.count`, `replicates.seedPolicy`.
- `stopping.maxRuns`, `stopping.budget`, `stopping.convergence`.

## Runtime contract
Each run receives an immutable configuration and unique seed. Results retain failed, incomplete, and timed-out statuses distinctly. Optimization cannot rewrite historical run inputs.

## Outputs
Experiment plan, run matrix, parameter proposals, objective results, convergence metadata.

## Acceptance tests
- Run matrix covers declared design.
- Replicate seeds are unique or intentionally paired.
- Interrupted experiments can resume without duplicate run IDs.
- Optimizer respects constraints and records every proposal.
