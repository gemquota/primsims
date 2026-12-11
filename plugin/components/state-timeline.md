# State & Timeline

```yaml
id: primsims.state-timeline
name: State & Timeline
version: 1.0.0
group: engine
requires: [primsims.engine-configuration-parameters]
provides: [state-store, simulation-clock, snapshots, replay]
```

## Responsibility
Define authoritative state lifecycle, model clock, snapshots, checkpoints, serialization, replay, pause/resume, and branching. This component owns timeline metadata and snapshot policy, not domain-specific state schemas.

## Progressive decisions
1. Fixed or adaptive model timestep.
2. Pause, single-step, speed multiplier, and time scaling.
3. Snapshot frequency and retention.
4. Replay determinism level.
5. Save format, migration, and branching policy.
6. State history memory budget.

## Configuration
- `clock.step`, `clock.maxSubsteps`, `clock.speed`.
- `clock.pausePolicy`: freeze, continue-background.
- `snapshots.interval`, `snapshots.maxCount`, `snapshots.compression`.
- `replay.mode`: input-log, state-delta, full-snapshot.
- `serialization.schemaVersion`, `serialization.migrations[]`.
- `branching.enabled`, `branching.maxBranches`.

## Runtime contract
Expose model time separately from wall time. State mutations occur in ordered simulation transactions. Snapshots are immutable. Replay records external commands and random stream state when strict reproducibility is requested.

## Outputs
Clock state, snapshot references, replay log, restore and branch events.

## Acceptance tests
- Pause freezes model time.
- Single-step advances exactly one configured step.
- Snapshot restore reproduces the saved state hash.
- Replay detects missing or reordered commands.
- Schema migrations are explicit and tested.
