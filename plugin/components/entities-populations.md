# Entities & Populations

```yaml
id: primsims.entities-populations
name: Entities & Populations
version: 1.0.0
group: systems
requires: [primsims.engine-configuration-parameters, primsims.state-timeline]
provides: [entity-model, population-model, lifecycle-events]
```

## Responsibility
Define entity identity, archetypes, components, populations, spawning, lifecycle, ownership, and aggregate population operations.

## Progressive decisions
1. Entity/archetype model and component schema.
2. Population sizes and spawn distributions.
3. Lifecycle states and transition rules.
4. Identity persistence and serialization.
5. Entity ownership and authority.
6. Population-level aggregation and culling.

## Configuration
- `entities.schema[]`: component ID, type, defaults, constraints.
- `archetypes[]`: composition and initialization rules.
- `populations[]`: count, distribution, caps, spawn policy.
- `lifecycle.states[]`, `lifecycle.transitions[]`.
- `identity.strategy`, `identity.persistence`.
- `limits.maxEntities`, `limits.spawnBudgetPerStep`.

## Runtime contract
Entity IDs are stable within a run and never reused while references may exist. Lifecycle transitions emit events. Population caps and spawn budgets are enforced centrally.

## Outputs
Entity store schema, population registry, lifecycle and spawn/despawn events.

## Acceptance tests
- IDs remain unique under high-rate spawning.
- Lifecycle transitions reject invalid state changes.
- Serialization restores entity composition.
- Population caps hold under concurrent spawn requests.
