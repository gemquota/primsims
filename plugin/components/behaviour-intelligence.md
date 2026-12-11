# Behaviour & Intelligence

```yaml
id: primsims.behaviour-intelligence
name: Behaviour & Intelligence
version: 1.0.0
group: systems
requires: [primsims.entities-populations]
provides: [behaviour-models, decision-policies, agent-state]
```

## Responsibility
Specify agent goals, drives, decision architectures, state machines, planners, reactive policies, learning interfaces, and collective behaviour.

## Progressive decisions
1. Reactive rules, finite-state machines, behaviour trees, utility AI, planners, or hybrid.
2. Individual versus shared goals.
3. Internal drives, priorities, and constraints.
4. Decision update frequency and compute budget.
5. Memory requirements and learning policy.
6. Explainability and behaviour telemetry.

## Configuration
- `architecture.type`, `architecture.modules[]`.
- `goals[]`: id, priority, success condition, expiry.
- `drives[]`: id, value range, update rule, influence.
- `policies[]`: conditions, action set, arbitration.
- `stateMachines[]`: states, transitions, guards, effects.
- `decision.budget`, `decision.cadence`, `decision.tieBreak`.

## Runtime contract
Behaviour emits intent/action proposals; an action resolver validates and arbitrates them. Policies cannot directly mutate unrelated entities. Stochastic decisions consume named random streams for replay.

## Outputs
Agent state, goal status, action proposals, decision traces.

## Acceptance tests
- Invalid transitions and illegal actions are rejected.
- Arbitration is deterministic when configured.
- Decision budgets are enforced.
- Traces explain the selected action and rejected alternatives.
