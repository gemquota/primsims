# Environment, Resources & Rules

```yaml
id: primsims.environment-resources-rules
name: Environment, Resources & Rules
version: 1.0.0
group: systems
requires: [primsims.world-procedural-generation, primsims.spatial-field-systems]
provides: [environment-state, resource-ledgers, rule-evaluation]
```

## Responsibility
Specify environmental processes, resource stocks and flows, constraints, ecological or physical rules, and conservation/accounting.

## Progressive decisions
1. Environmental variables and spatial distribution.
2. Resource types, units, sources, sinks, and regeneration.
3. Consumption, transfer, and competition rules.
4. Conservation requirements and permitted losses.
5. Environmental cycles and external forcing.
6. Rule precedence and conflict handling.

## Configuration
- `environment.variables[]`: unit, range, initial field, dynamics.
- `resources.types[]`: unit, capacity, regeneration, decay.
- `resources.flows[]`: source, sink, rate, conditions.
- `rules[]`: predicate, priority, effect, scope.
- `conservation.accounts[]`: tracked quantity, tolerance, sinks/sources.
- `forcing.events[]`: schedule, spatial extent, intensity.

## Runtime contract
Resource changes are ledgered. Every transfer identifies source, sink, amount, and unit. Conservation checks distinguish legitimate external sources/sinks from numerical drift. Rule conflicts are resolved by explicit priority or reported.

## Outputs
Environment state, resource ledger, rule decisions, conservation audit.

## Acceptance tests
- Ledger balances within declared tolerance.
- Resource caps and regeneration limits hold.
- Conflicting rules produce deterministic, inspectable outcomes.
- External forcing is recorded in the run history.
