# Causal Analysis

```yaml
id: primsims.causal-analysis
name: Causal Analysis
version: 1.0.0
group: analysis
requires: [primsims.observation-analytics, primsims.experimentation-optimization]
provides: [causal-graph, interventions, counterfactual-analysis]
```

## Responsibility
Represent causal hypotheses, dependencies, interventions, counterfactuals, mediation, and causal mechanism diagnostics.

## Progressive decisions
1. Causal question and target effect.
2. Variables and temporal ordering.
3. Directed acyclic graph or dynamic causal graph.
4. Confounders, mediators, and colliders.
5. Intervention design and identification assumptions.
6. Counterfactual scope and uncertainty method.

## Configuration
- `variables[]`: id, meaning, measurement, time index.
- `edges[]`: from, to, mechanism, confidence, evidence.
- `interventions[]`: target, value/policy, timing, scope.
- `estimands[]`: treatment, outcome, target population.
- `assumptions[]`, `identification.method`, `counterfactual.method`.

## Runtime contract
Separate observed association from causal claims. Every estimate carries its graph, assumptions, intervention definition, and identification method. Reject cycles in static DAG mode; require explicit temporal semantics for dynamic feedback.

## Outputs
Causal graph, intervention plan, effect estimates, counterfactual comparisons, assumption report.

## Acceptance tests
- Static DAG cycles are rejected.
- Intervention changes only declared variables.
- Estimates are traceable to assumptions and data.
- Non-identifiable effects are reported as such.
