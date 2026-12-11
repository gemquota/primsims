# Observation & Analytics

```yaml
id: primsims.observation-analytics
name: Observation & Analytics
version: 1.0.0
group: analysis
requires: [primsims.state-timeline]
provides: [probes, metrics, event-stream, export]
```

## Responsibility
Define observation points, metrics, event capture, sampling, dashboards, and data export without changing the simulation being observed.

## Progressive decisions
1. Research questions and measurable outcomes.
2. Entity, population, field, or system-level probes.
3. Sampling cadence and aggregation windows.
4. Event capture and retention.
5. Export formats and live visualization needs.
6. Overhead budget and privacy of agent state.

## Configuration
- `probes[]`: target, selector, fields, cadence.
- `metrics[]`: formula, units, aggregation, missing-data policy.
- `events.filters[]`, `events.retention`.
- `sampling.mode`, `sampling.interval`, `sampling.seed`.
- `export.formats[]`, `export.destination`, `export.chunkSize`.

## Runtime contract
Observation is read-only. Sampling is timestamped in model time and wall time. Metric definitions are versioned. Exports include schema, units, seed, configuration hash, and run identifier.

## Outputs
Probe samples, metric series, event stream, export artifacts.

## Acceptance tests
- Probes do not mutate simulation state.
- Sampling cadence and timestamps are correct.
- Metrics match reference calculations.
- Export/import preserves values, units, and metadata.
