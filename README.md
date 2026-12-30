# Primsims

A collection of artificial-life / simulation experiments and their
specifications, plus a static project index (`index.html`) that catalogues
the repository and links the deployed experiments.

> Status honesty: this README describes what is in the tree. It does not
> claim determinism, emergence, or performance for any experiment; those
> claims require per-experiment tests/measurements, which are not asserted
> here.

## Structure

| Path | Contents |
|---|---|
| `index.html` | Project index / deployment dashboard (single file). At runtime it reads the live GitHub repository tree via the GitHub API, so it reflects the pushed `main`, not local uncommitted edits. |
| `c/` | "C" family experiments (numbered subdirectories, each with its own `index.html` and/or docs). |
| `m/` | "M" family experiments (numbered subdirectories, each with its own `index.html` and/or docs). |
| `plugin/` | Simulation Workbench plugin material (`README.md`, `workbench.md`, manifest/registry). |

## Running an experiment

- Deployed: open the experiment from the project index (GitHub Pages).
- Locally: serve the repository root with any static file server, e.g.
  `python3 -m http.server` from this directory, then open the experiment's
  own `index.html` (for example `c/1/a/sim/index.html`). Note the root
  index still fetches the live GitHub tree, so use direct experiment paths
  to test local changes.

## Experiments vs specifications

An **experiment** is runnable code in the tree (an `index.html`/runtime you
can open). A **specification** is a document describing intended behaviour.
A spec existing does not mean the behaviour is implemented, and an
experiment running does not mean its spec's claims are verified. Treat each
subdirectory's own README/docs as its local source of truth, and check for
tests before trusting a claim.

## Implementation status (conservative)

| Area | Status | Basis |
|---|---|---|
| Root index | implemented | `index.html` in tree; live-render not verified by this README |
| `c/` experiments | experimental | runnable pages present; correctness/determinism unverified here |
| `m/` experiments | experimental | runnable pages present; correctness/determinism unverified here |
| `plugin/` | unknown | docs/manifest present; host integration unverified here |
| Cross-experiment determinism / emergence / performance | unknown | no shared test suite or benchmark in the root tree |

Status vocabulary: implemented / experimental / spec-only / planned /
unknown. Downgrade, never upgrade, without evidence.

## Proposed roadmap (M0–M7)

Proposed, not a committed plan. Each milestone is done only when its
completion criterion is observed, not when code is written.

- **M0 Docs truth** — this README exists; status matrix matches the tree.
  Done when: a fresh reader can run one experiment from these instructions.
- **M1 Index robustness** — loading/ready/stale/failure states, retry,
  timeout, mobile-visible status. Done when: failure and refresh behaviour
  are exercised (including at 390px) without losing existing content.
- **M2 Per-experiment inventory** — each `c/`/`m/` experiment labelled
  implemented/experimental/spec-only with its entry point. Done when: no
  experiment is unlabelled.
- **M3 Smoke checks** — automated check that every linked experiment page
  exists and parses. Done when: the check runs and fails on a broken link.
- **M4 Determinism evidence** — for experiments claiming it, seeded replay
  tests. Done when: same seed + inputs reproduce the same fingerprint.
- **M5 Performance evidence** — measured frame/step timings on target
  hardware. Done when: numbers with device + build are recorded.
- **M6 Spec reconciliation** — specs marked implemented vs aspirational per
  section. Done when: no spec section silently implies unbuilt behaviour.
- **M7 Consolidation** — retire/merge duplicate experiments explicitly.
  Done when: removals are listed with rationale, nothing silently dropped.
