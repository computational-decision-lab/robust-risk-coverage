# Robust Risk-Coverage Frontiers

Reproducible research code and an anonymous manuscript on selective prediction under a declared total-variation (TV) distribution shift.

![Overview of the risk-coverage certification method](paper/figures/Robust_Risk_Coverage_Figure1_4K.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](pyproject.toml)

## Overview

Selective prediction lets a classifier abstain on uncertain examples. Under distribution shift, a low error rate among accepted predictions may no longer hold. This project studies how much nominal coverage can be certified when deployment distributions lie within a **declared** event-level TV radius of a nominal distribution.

The research connects three results: an exact worst-case risk calculation for deterministic acceptance events, an optimization problem for maximum nominal coverage under its certificate, and a finite-class calibration guarantee for data-dependent rule selection. The repository includes the paper source, synthetic experiments, public-dataset extensions, numerical theory checks, and tests.

**This is research software, not a prediction service.** It does not expose an HTTP API, ship a trained deployment model, or infer a valid shift radius from deployment data.

## Method

Let `A` be the acceptance event, `E` the error event, `c = P(A)` the nominal coverage, and `b = P(A ∩ E)` the nominal accepted-error mass. For a deterministic rule and an unrestricted TV ball of radius `ρ`, the worst-case conditional error is

```text
sup_{Q : TV(Q,P) ≤ ρ} Q(E ∩ A) / Q(A) = min(1, (b + ρ) / c)
```

This expression requires `c > 0` and that the ambiguity set can transfer the required mass into the accepted-error event. The corresponding certificate at target risk `α < 1` is `αc − b ≥ ρ`. The paper then maximizes nominal coverage subject to this certificate. A highest-score threshold is optimal only under the stated monotonicity condition on conditional error; otherwise, threshold rules can be suboptimal.

The theorem's assumptions matter. The radius is declared or justified externally, accepted events need positive probability under certified distributions, and finite-sample guarantees require the stated sampling and independently fixed score/class conditions. Fractional-rule certificates and deterministic-event exact risk are distinguished in the manuscript.

## Results and Scope

- The main confirmatory experiment uses two synthetic populations. With the declared `ρ = 0.01` and risk target `α = 0.05`, both yield positive certificates. Nominal and robust calibration select the same threshold, so this cohort does not demonstrate a coverage improvement from robust calibration.
- The fitted-score synthetic extension is exploratory.
- The UCI Adult extension yields no certified rule. The UCI Covertype extension has a nominal result but no positive shifted certificate. The Covertype target is a fixed empirical evaluation pool, not geographic generalization.
- Constructed finite-support examples and linear programs check selected theoretical identities. Simulations and numerical checks do not replace the stated proofs or establish guarantees beyond their assumptions.

See the [manuscript](paper/main.tex), [claim-evidence matrix](paper/CLAIM_EVIDENCE_MATRIX.md), [theory and literature audit](paper/THEORY_AND_LITERATURE_AUDIT.md), and [submission checklist](SUBMISSION_CHECKLIST.md) for assumptions and evidence boundaries.

### Capability Status

| Capability | Status | Implemented evidence and boundary |
|---|---|---|
| Fixed-score synthetic calibration and confirmation | Implemented | [`run_study.py`](experiments/shift_robust_selective_risk/run_study.py) generates seeded samples, applies nominal and TV certificates, and writes CSV and JSON results. |
| Event-level TV and finite-support frontier checks | Implemented | [`run_tv_frontier_validation.py`](experiments/shift_robust_selective_risk/run_tv_frontier_validation.py) compares the closed form with 24 SciPy linear programs and exercises constructed score profiles. |
| Finite-sample and generalized-support validators | Implemented | The versioned theory modules provide analytic/numerical checks. Simulation output is diagnostic and does not prove a probability guarantee. |
| Fitted-score, Adult, and Covertype studies | Experimental | Separate preregistered runners and auditors exist. The fitted-score result is exploratory, Adult yields no certificate, and Covertype's target is a fixed evaluation pool. |
| Full frozen-evidence audit and end-to-end reproduction | External dependency | [`reproduce.py`](reproduce.py) implements `audit`, `core`, and `all` modes, but its required `MANIFEST.json`, `evidence/`, and `datasets/` inputs are distributed in a separate supplement, not this public source tree. |

There is no implemented hosted prediction, trading, or batch-inference service.

## Architecture

```mermaid
flowchart TD
    R["Synthetic study runner<br/>run_study.py"] --> C["Nominal calibration<br/>fixed score grid and TV certificate"]
    C --> S["Select highest-coverage<br/>passing threshold"]
    S --> H["Independent confirmation<br/>nominal, bounded-shift, stress"]
    R --> E["Summary and CSV outcomes"]
    H --> E

    V["Frontier validation<br/>event-level and finite-support examples"] --> LP["Independent SciPy linear programs"]
    T["Theory validators<br/>support identity and finite-class selection"] --> V

    X["Exploratory runners<br/>fitted score, Adult, Covertype"] --> XA["Separate audits<br/>arithmetic, source and score checks"]

    E --> P["Manuscript claims and figures"]
    XA --> P
    LP --> P
```

The figure shows the research and validation flow. The public Git repository contains source and tests, but not all frozen experimental records. The separate TMLR supplement contains the evidence and dataset caches consumed by the full audit workflow.

## Project Layout

| Path | Purpose |
|---|---|
| `experiments/shift_robust_selective_risk/run_study.py` | Generates the two-population synthetic calibration and confirmation study. |
| `experiments/shift_robust_selective_risk/run_tv_frontier_validation.py` | Compares the event-level TV formula and finite-support coverage examples with linear programs. |
| `experiments/shift_robust_selective_risk/run_frontier_rho_curve.py` | Produces the exploratory certificate-frontier curve. |
| `experiments/shift_robust_selective_risk/run_learned_score_extension.py` | Fits and evaluates an exploratory one-dimensional logistic score. |
| `experiments/shift_robust_selective_risk/run_adult_extension.py` | Runs the exploratory UCI Adult extension. |
| `experiments/shift_robust_selective_risk/run_public_benchmark_extension.py` | Runs the exploratory UCI Covertype extension. |
| `theory/shift_robust_selective_risk_v2/` | Validates a generalized finite-support TV calculation. |
| `theory/shift_robust_selective_risk_v3/` | Audits finite-sample learned-frontier selection. |
| `scripts/audit_shift_robust_selective_risk_results.py` | Independently checks primary-study records and derived summaries. |
| `tests/` | Unit and numerical regression tests for the released source. |
| `paper/` | Anonymous LaTeX manuscript, references, TMLR style files, and overview figure. |
| `reproduce.py` | Entry point for environment checks and the full evidence-package audit/reproduction workflow. |

### Data Flow and Integrity

The primary synthetic study generates its inputs from the fixed distributions in its runner and records the master seed, sampling counts, and runner hash in `study_summary.json`. Calibration selects a threshold from a prespecified grid. Confirmation uses separately derived random streams for nominal, bounded-shift, and stress conditions. CSV rows preserve counts and per-root results for independent recomputation.

The Adult runner verifies SHA-256 digests of the two raw UCI files before fitting. The Covertype runner disables implicit downloads, splits the source dataset into training and finite evaluation pools, and records sampled source-row indices. Both extensions keep input data and generated outputs beneath a caller-selected storage root. Dataset files and frozen result records are not included in the public source checkout. See [DATA_LICENSES.md](DATA_LICENSES.md) and the paper for source and inferential boundaries.

The runners refuse to overwrite non-empty output directories. `reproduce.py` checks the frozen package manifest before auditing or reproducing results. These checks support traceability within the declared files and protocol; they do not guarantee availability, backup, or long-term archival of an external dataset or supplement.

## Requirements

- Python 3.10 or later to install the project, as declared in `pyproject.toml`.
- The exact frozen-result audit requires Python **3.10.12** and the versions in `requirements.txt`. `reproduce.py --check-environment` enforces these exact versions.
- A LaTeX installation with `latexmk` and pdfLaTeX to compile the manuscript.
- Public-data extensions need the dataset files and verified checksums described in [DATA_LICENSES.md](DATA_LICENSES.md).

There is no database, server process, environment-file template, Docker image, or CI workflow in this repository.
`reproduce.py` sets `OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, and `MKL_NUM_THREADS` to `1` only when each variable is unset. No credentials or external service accounts are used by the research runners.

## Install and Test

From the repository root, create an isolated Python environment and install the pinned dependencies:

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[test]"
python -m pytest -q
```

Alternatively, install the pinned requirements with `python -m pip install -r requirements.txt`. The released test suite covers the synthetic runner, theoretical validators, and extension code. Passing these tests checks the code paths exercised by the tests; it does not audit the absent frozen evidence package.

Check whether the active interpreter matches the exact frozen-audit environment with:

```bash
python reproduce.py --check-environment
```

This command reports `FAIL` when any required package version differs from the pinned version or Python is not 3.10.12. It reports the mismatch; it does not install or repair the environment.

## Run an Experiment

The main synthetic runner writes results to a new output directory. This smaller run is a smoke test, not the confirmatory cohort reported in the paper:

```bash
RRC_OUTPUT="$(mktemp -d)/synthetic-smoke"
python experiments/shift_robust_selective_risk/run_study.py \
  --output "$RRC_OUTPUT" \
  --calibration-roots 4 \
  --confirmation-roots 4 \
  --seed 20261119
```

The runner writes calibration and confirmation CSV files plus `study_summary.json`. It refuses to overwrite a non-empty output directory. The default experiment uses 512 calibration roots and 512 confirmation roots per cell, with 256 observations per root.

Run the focused TV-frontier numerical check with:

```bash
RRC_OUTPUT="$(mktemp -d)/frontier-check"
python experiments/shift_robust_selective_risk/run_tv_frontier_validation.py \
  --output "$RRC_OUTPUT"
```

Use a fresh output path for each run. Experiment settings and seeds are defined in the runner and its corresponding preregistration files under `experiments/shift_robust_selective_risk/`.

## Full Evidence Audit and Reproduction

**The public source checkout is not the complete reproduction bundle.** It does not contain `MANIFEST.json`, the `evidence/` records, or the `datasets/` caches that `reproduce.py` reads in `audit`, `core`, and `all` modes. Consequently, those full modes cannot be completed from this Git repository alone.

The separate anonymous TMLR supplement is self-contained and includes these frozen records and caches. **This repository does not provide a public download URL for that archive**, so a fresh checkout must obtain it from the project authors before running the full workflow. After obtaining it, extract the archive and run the following commands from the extracted `robust-risk-coverage-v9/` root using the pinned environment:

```bash
python -m pip install -r requirements.txt
python reproduce.py --check-environment

RRC_OUTPUT="$(mktemp -d)/frozen-audit"
python reproduce.py --mode audit --output "$RRC_OUTPUT"
```

The modes are:

- `audit` checks the frozen manifest and independently audits the confirmatory, fitted-score, Adult, and Covertype records.
- `core` reruns and checks the primary synthetic cohort and theory validations.
- `all` also reruns the fitted-score and public-data extensions. It uses the dataset caches in the complete supplement.

Run `python reproduce.py --help` for the command-line interface. Full reproduction is compute-intensive and writes a new audit/output directory; it does not overwrite an existing non-empty run. A numerical rerun checks consistency with the frozen protocol and records, not external empirical validity.

## Build the Manuscript

With `latexmk` and pdfLaTeX installed:

```bash
make -C paper
```

The generated PDF is written to `paper/build/main.pdf`. The source repository contains the anonymous manuscript source, figure, bibliography, and TMLR style files. The submission PDF and complete supplement are distributed separately.

## Data, License, and Citation

The source code is licensed under [MIT](LICENSE). Dataset files have their own provider terms; consult [DATA_LICENSES.md](DATA_LICENSES.md) before downloading, using, or redistributing the [UCI Adult](https://archive.ics.uci.edu/dataset/2/adult) and [UCI Covertype](https://archive.ics.uci.edu/dataset/31/covertype) data. The public source repository does not bundle the frozen evidence or raw public datasets.

Citation metadata is available in [CITATION.cff](CITATION.cff). The manuscript is a TMLR submission candidate. The repository checklist leaves upload pending, so this repository does not establish that a submission is under review or accepted.

## Limitations and Further Work

The results depend on a declared TV uncertainty set, fixed score/rule assumptions, sampling conditions, and finite datasets described in the paper. The public-data extensions do not establish a positive shifted certificate. The source release does not contain everything needed to independently rerun the paper's frozen evidence audits.

This repository reports no service-level latency, throughput, availability, or resource benchmark. Its runners write summaries and checksums, but do not implement centralized structured logs, metrics, alerts, health endpoints, retries for remote services, or operational recovery. There is no authentication or authorization layer because the checked-in code is a local research package, not a multi-user service. Do not infer production reliability, scale, or operational support from the research audit scripts.

There is no committed roadmap. The following are suggested engineering follow-ups, not scheduled or delivered work:

| Horizon | Suggested work | Status |
|---|---|---|
| Near term | Publish a stable, license-reviewed location for the complete frozen evidence bundle and document its retention and checksums. | Planned suggestion; no public bundle URL is currently recorded. |
| Medium term | Add automated CI for unit tests, package integrity, documentation links, and supported Python versions. | Planned suggestion; no CI workflow is present. |
| Longer term | If a hosted service becomes a requirement, define its API, threat model, resource budget, monitoring, and recovery objectives before selecting infrastructure. | Conditional proposal; no service architecture is planned or implemented. |

## Contributing

Changes to scientific methods or claims should update the relevant preregistration, tests, manuscript evidence mapping, and reproduction records together. Do not overwrite prior experiment outputs; the runners require a new output identity for each attempt. Follow the existing MIT and dataset-license terms when distributing code or data.
