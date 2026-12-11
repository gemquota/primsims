# Statistics & Uncertainty

```yaml
id: primsims.statistics-uncertainty
name: Statistics & Uncertainty
version: 1.0.0
group: analysis
requires: [primsims.observation-analytics]
provides: [descriptive-statistics, uncertainty-estimates, distributions]
```

## Responsibility
Specify descriptive and inferential statistics, stochastic uncertainty, confidence/credible intervals, distribution fitting, and sensitivity summaries.

## Progressive decisions
1. Target estimands and population of inference.
2. Descriptive summaries and distributions.
3. Replication and sampling assumptions.
4. Confidence or credible interval method.
5. Missingness, censoring, and outlier policy.
6. Multiple comparison and reporting policy.

## Configuration
- `estimands[]`: metric, population, time window.
- `methods.descriptive[]`, `methods.interval`, `methods.distributionFit`.
- `replicates.minimum`, `replicates.target`.
- `missingData.policy`, `outliers.policy`.
- `uncertainty.level`, `uncertainty.method`, `bootstrap.samples`.

## Runtime contract
Every estimate records method, assumptions, sample count, seed where stochastic, and uncertainty measure. Do not present a point estimate as certainty. Distinguish between variability across agents, runs, and measurement noise.

## Outputs
Summary statistics, distributions, interval estimates, uncertainty metadata.

## Acceptance tests
- Statistics match trusted reference datasets.
- Small-sample limitations are reported.
- Bootstrap results are reproducible under fixed seed.
- Missing-data handling is explicit and auditable.
