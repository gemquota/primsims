# Perception, Learning & Memory

```yaml
id: primsims.perception-learning-memory
name: Perception, Learning & Memory
version: 1.0.0
group: systems
requires: [primsims.entities-populations, primsims.spatial-field-systems]
provides: [perception-model, memory-store, learning-updates]
```

## Responsibility
Define sensory channels, observation filtering, attention, memory storage/retrieval, learning rules, and information limits.

## Progressive decisions
1. Sensory modalities and range.
2. Occlusion, noise, latency, and fidelity.
3. Attention and prioritization.
4. Short-term, episodic, semantic, or spatial memory.
5. Learning algorithm and update cadence.
6. Memory capacity, decay, and forgetting.

## Configuration
- `sensors[]`: modality, range, resolution, noise, latency, occlusion.
- `attention.policy`, `attention.capacity`.
- `memory.types[]`, `memory.capacity`, `memory.retention`.
- `learning.algorithm`, `learning.rate`, `learning.rewardSignal`.
- `privacy.visibilityRules[]`: which agent may access which observation.

## Runtime contract
Perception returns observations, not ground truth. Memory writes are versioned and attributable. Learning updates declare the data window and reward signal used. Agents cannot read another agent's private memory without an explicit sharing rule.

## Outputs
Observation packets, memory records, retrieval results, learning deltas.

## Acceptance tests
- Sensor noise and latency match configured distributions.
- Occlusion is respected.
- Memory limits and decay policies are enforced.
- Learning can be disabled without changing unrelated state.
