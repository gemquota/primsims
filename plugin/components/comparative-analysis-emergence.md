# Comparative Analysis & Emergence

```yaml
id: primsims.comparative-analysis-emergence
name: Comparative Analysis & Emergence
version: 1.0.0
group: analysis
requires: [primsims.observation-analytics, primsims.statistics-uncertainty]
provides: [run-comparisons, emergence-signatures, scale-analysis]
```

## Responsibility
Compare runs, parameter regimes, models, populations, and scales; detect recurring structures, transitions, emergent organization, and cross-run patterns.

## Progressive decisions
1. Runs/models/scales to compare.
2. Alignment method for time and spatial coordinates.
3. Similarity and distance measures.
4. Emergence indicators and thresholds.
5. Pattern persistence and significance criteria.
6. Visualization and report requirements.

## Configuration
- `comparison.datasets[]`: run IDs, model versions, cohorts.
- `alignment.time`, `alignment.space`, `alignment.events`.
- `measures[]`: metric, normalization, weighting.
- `emergence.indicators[]`: definition, scale, threshold, persistence.
- `clustering.method`, `changePoint.method`, `report.outputs[]`.

## Runtime contract
Comparisons retain provenance and normalization choices. A pattern is not called emergent solely because it is visually striking; report the operational definition, baseline, persistence, and uncertainty. Distinguish within-run dynamics from between-run variation.

## Outputs
Comparison matrix, similarity structures, candidate emergence signatures, scale-transition report.

## Acceptance tests
- Identical runs compare as identical under the selected metric.
- Alignment errors are surfaced, not silently interpolated.
- Emergence flags include definition and supporting evidence.
- Results are reproducible from retained run metadata.
