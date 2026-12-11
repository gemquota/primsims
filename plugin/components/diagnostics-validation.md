# Diagnostics & Validation

```yaml
id: primsims.diagnostics-validation
name: Diagnostics & Validation
version: 1.0.0
group: analysis
requires: [primsims.engine-configuration-parameters]
provides: [health-checks, assertions, validation-report]
```

## Responsibility
Define runtime health checks, invariants, numerical validation, error reporting, profiling hooks, and reproducible bug capture.

## Progressive decisions
1. Required invariants and failure severity.
2. Numerical tolerances and reference solutions.
3. Runtime health probes and sampling cost.
4. Logging levels and retention.
5. Crash/recovery and diagnostic snapshot policy.
6. Performance regression thresholds.

## Configuration
- `checks[]`: id, scope, predicate, cadence, severity.
- `tolerances[]`: metric, absolute, relative, unit.
- `logging.level`, `logging.sinks[]`, `logging.retention`.
- `profiling.enabled`, `profiling.samples`, `profiling.budgets`.
- `recovery.policy`, `recovery.snapshotOnFailure`.

## Runtime contract
Diagnostics observe and report; they do not silently repair authoritative state. Any repair is an explicit command with before/after evidence. Errors include component, model time, run ID, and relevant configuration hash.

## Outputs
Health status, invariant violations, diagnostic traces, validation report, profile samples.

## Acceptance tests
- Injected invariant violations are detected.
- Severity and failure policy match configuration.
- Diagnostics do not mutate state.
- Failure snapshots reproduce the failing configuration and seed.
