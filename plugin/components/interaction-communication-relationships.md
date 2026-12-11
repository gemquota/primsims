# Interaction, Communication & Relationships

```yaml
id: primsims.interaction-communication-relationships
name: Interaction, Communication & Relationships
version: 1.0.0
group: systems
requires: [primsims.entities-populations, primsims.spatial-field-systems]
provides: [interaction-events, communication-network, relationship-state]
```

## Responsibility
Model contact, collision-triggered interactions, signalling, communication channels, social bonds, cooperation, competition, mating, fusion, and group formation.

## Progressive decisions
1. Physical, chemical, visual, acoustic, or abstract channels.
2. Range, attenuation, bandwidth, and latency.
3. Contact and collision semantics.
4. Relationship types, persistence, and decay.
5. Group formation, dissolution, and membership.
6. Conflict resolution and interaction priority.

## Configuration
- `channels[]`: medium, range, bandwidth, noise, latency, attenuation.
- `interactions[]`: trigger, participants, preconditions, effects.
- `relationships.types[]`: directedness, strength, decay, persistence.
- `groups.policy`, `groups.capacity`, `groups.membershipRules[]`.
- `arbitration.priority`, `arbitration.cooldowns`.

## Runtime contract
Interactions are explicit transactions with participants, preconditions, effects, and outcomes. Communication is not assumed to be instantaneous or universally observable. Relationship state has declared ownership and update rules.

## Outputs
Interaction events, messages/signals, relationship graph, group membership events.

## Acceptance tests
- Invalid interactions fail without partial mutation.
- Channel attenuation and latency are applied.
- Relationship updates obey declared bounds and decay.
- Group membership invariants hold after simultaneous changes.
