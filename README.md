# Robust Risk-Coverage Frontiers

Robust Risk-Coverage Frontiers is a Python research repository for studying how often a fixed classifier can answer while bounding its error among accepted predictions. The bound applies to deployment distributions within a declared total-variation (TV) radius. The source release lets researchers and reviewers rerun the synthetic study, check the numerical theory examples, and build the anonymous manuscript.

## Quick Start

Run these commands from a checkout on a system with Python 3.10, `venv`, and a Bash-compatible shell. NumPy handles sampling and array calculations, SciPy solves the finite-support linear programs, and scikit-learn and pandas support the fitted-score and tabular studies. [Pinned dependencies](requirements.txt) · [Package metadata](pyproject.toml)

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
```

The test suite covers threshold selection, frontier calculations and numerical tolerances, synthetic outputs, and selected public-data checks with local fixtures. It runs without the frozen supplement or dataset downloads. [Tests](tests/)

## Method and Evidence

A selective classifier can abstain on uncertain predictions. Its relevant error rate is conditional on answering, so accepted errors and coverage must be considered together. For a deterministic acceptance event `A`, an error event `E`, nominal coverage `c = P(A) > 0` and accepted-error mass `b = P(A ∩ E)`, the paper derives

$$
\sup_{\substack{\operatorname{TV}(Q,P) \le \rho \\ Q(A)>0}}
\frac{Q(A\cap E)}{Q(A)}=\min\!\left(1,\frac{b+\rho}{c}\right).
$$

Exactness requires an unrestricted TV ball on the declared outcome space that can place mass in the accepted-error cell. At a risk target `α < 1`, the gate `b + ρ ≤ αc` also ensures positive coverage throughout the ball. The population certificate frontier admits score strata in order of increasing conditional error, with possible boundary randomization. Nonincreasing error as confidence rises is sufficient for a confidence threshold to attain the frontier. For a fixed randomized acceptance kernel, the frontier optimizes a sufficient certificate under TV shifts to the scored outcomes. [Manuscript, Theorems 1 and 2](paper/main.tex)

For finite-class calibration, simultaneous Hoeffding bounds give a lower coverage bound `c_lower` and upper accepted-error bound `b_upper`. The runners accept a threshold when `c_lower > ρ` and `b_upper + ρ ≤ α * c_lower`. The guarantee requires i.i.d. nominal calibration, a score and rule class fixed independently of calibration, and a valid declared radius. The coverage comparator must have sufficient certificate margin. [Manuscript, Theorem 3](paper/main.tex) · [Theory and literature audit](paper/THEORY_AND_LITERATURE_AUDIT.md)

| Study | Design and result |
| --- | --- |
| Fixed-score synthetic study | Two populations, a seven-threshold grid, and separate calibration and confirmation streams. Both populations yield positive certificates at `ρ = 0.01` and `α = 0.05`. Nominal and robust calibration both select threshold `0.5`. The nominal and 1% contamination confirmation bounds are below `0.038`. |
| Fitted synthetic score | Exploratory logistic regression with separate training, calibration, and confirmation samples. |
| UCI Adult | The exploratory income-classification pipeline uses the official train and test files and a separate calibration split. Neither nominal nor shifted calibration yields a certificate. |
| UCI Covertype | Logistic regression and histogram gradient boosting are fitted on a training partition. Calibration and confirmation draw independently with replacement from a separate fixed evaluation pool and may revisit source rows. There is one nominal certificate and no positive shifted certificate. |

The stress distributions probe behavior outside the declared envelope. The public-data results apply to the stated protocols, including the finite evaluation pool in Covertype. [Preregistered synthetic design](experiments/shift_robust_selective_risk/preregistration_v4.md) · [Claim-evidence matrix](paper/CLAIM_EVIDENCE_MATRIX.md)

## Architecture

Each study runs as a local command. Study runners produce records on disk. Auditors read those records and recompute statistics, verify source or dataset digests, or refit models according to the study. Theory validators exercise constructed finite-support cases separately. The supplement's `reproduce.py` dispatches these entry points for the selected mode.

```mermaid
flowchart TD
    Synthetic["Seeded synthetic inputs"] --> Study["Study runners"]
    Tabular["Adult files and Covertype cache"] --> Study
    Study --> Records["CSV records and JSON summaries"]
    Records --> Auditors["Independent result auditors"]
    Auditors --> Reports["Audit reports"]

    Profiles["Constructed finite-support cases"] --> Theory["Theory validators"]
    Theory --> Diagnostics["LP and simulation diagnostics"]

    Bundle["Frozen supplement"] --> Driver["reproduce.py"]
    Driver -. core or all .-> Study
    Driver -. core or all .-> Theory
    Driver -. all modes .-> Auditors
```

| Component | Status | Responsibility |
| --- | --- | --- |
| [Primary runner](experiments/shift_robust_selective_risk/run_study.py) and [confirmatory auditor](scripts/audit_shift_robust_selective_risk_results.py) | Implemented | Generate independent samples, select nested acceptance thresholds, and check counts and reported risk from the stored tables. |
| [Event and coverage checks](experiments/shift_robust_selective_risk/run_tv_frontier_validation.py) and [radius sweep](experiments/shift_robust_selective_risk/run_frontier_rho_curve.py) | Implemented | Compare the deterministic event formula with SciPy linear programs, and compare the sorted-stratum frontier with score thresholds on constructed profiles. |
| [Generalized TV support](theory/shift_robust_selective_risk_v2/) and [finite-class simulation](theory/shift_robust_selective_risk_v3/) | Implemented | Check the finite-support calculation and exercise the calibration guarantee numerically. The manuscript contains the proofs. |
| [Fitted-score](experiments/shift_robust_selective_risk/run_learned_score_extension.py), [Adult](experiments/shift_robust_selective_risk/run_adult_extension.py), and [Covertype](experiments/shift_robust_selective_risk/run_public_benchmark_extension.py) studies | Experimental | Fit and evaluate scores under their own protocols. Adult and Covertype require local dataset inputs. |
| [Frozen evidence workflow](reproduce.py) | External dependency | Verify pinned versions and dispatch audit or rerun modes using a separate manifest, evidence archive, and dataset caches. |

### Repository Layout

```text
.
|-- experiments/shift_robust_selective_risk/  # Protocols, runners, and extension auditors
|-- theory/                                  # Finite-support and finite-class validators
|-- scripts/                                 # Confirmatory result auditor
|-- tests/                                   # Unit and numerical regression tests
|-- paper/                                   # LaTeX source, figure, bibliography, and style
|-- reproduce.py                             # Environment check and supplement driver
|-- pyproject.toml                           # Package metadata and pytest configuration
`-- requirements.txt                         # Pinned runtime and test dependencies
```

## Run and Verify

### Synthetic Study

The default run uses 512 calibration roots per population and 512 confirmation roots per evaluation cell, with 256 i.i.d. observations per root. Each output directory contains calibration and confirmation CSVs plus `study_summary.json`, which records the seed, thresholds, sample counts, and runner SHA-256. The auditor expects the default counts and seed. [Runner](experiments/shift_robust_selective_risk/run_study.py) · [Auditor](scripts/audit_shift_robust_selective_risk_results.py)

```bash
run_root="$(mktemp -d)"
python experiments/shift_robust_selective_risk/run_study.py \
  --output "$run_root/confirmatory"
python scripts/audit_shift_robust_selective_risk_results.py \
  --run-dir "$run_root/confirmatory" \
  --output "$run_root/confirmatory-audit.json"
```

A separate numerical check solves 24 event-level linear programs and compares deterministic and randomized thresholds with the frontier on constructed monotone and nonmonotone profiles. Read `theory_validation` in the printed summary or `summary.json` for the outcome. [Frontier validator](experiments/shift_robust_selective_risk/run_tv_frontier_validation.py)

```bash
python experiments/shift_robust_selective_risk/run_tv_frontier_validation.py \
  --output "$(mktemp -d)/frontier"
```

### Data and Frozen Evidence

Adult requires the official `adult.data` and `adult.test` files. Its runner verifies both SHA-256 digests before fitting. Covertype requires a scikit-learn cache, disables implicit downloads, and records the split indices and sampled source rows. Both accept a writable `--storage-root` that contains their dataset input and output paths. Their `--help` shows the supported arguments. Use Covertype caches from a trusted source, since scikit-learn deserializes them locally. [Adult runner](experiments/shift_robust_selective_risk/run_adult_extension.py) · [Covertype runner](experiments/shift_robust_selective_risk/run_public_benchmark_extension.py) · [Data terms](DATA_LICENSES.md)

The public Git tree provides source and tests. The separate TMLR supplement supplies `MANIFEST.json`, `evidence/`, and `datasets/`, including the evidence paths referenced by the claim-evidence matrix. All three frozen modes require that bundle, and this repository currently provides no bundle download URL. Run from the extracted supplement root with Python **3.10.12** and its pinned requirements. [Supplement driver](reproduce.py)

```bash
python -m pip install -r requirements.txt
python reproduce.py --check-environment
python reproduce.py --mode audit --output "$(mktemp -d)/frozen-audit"
```

| Mode | Work performed |
| --- | --- |
| `audit` | Check the manifest and independently audit frozen confirmatory, fitted-score, Adult, and Covertype records. |
| `core` | Regenerate the default synthetic cohort, compare it with the frozen records, and rerun the theory diagnostics. |
| `all` | Run the core checks, refit the exploratory scores using the bundled caches where needed, and compare the regenerated scientific results with the frozen summaries. |

### Run Outputs and Diagnostics

Use a fresh output directory for each attempt. Study runners check for nonempty output directories before generating results. The Adult CLI can still write `failure_receipt.json` on an output collision, and the supplement driver requires a nonexistent output path. The driver writes `ENVIRONMENT.json` and records success in `RUN_AUDIT.json` or a caught failure in `FAILURE.json` when the output is writable. Preserve the output with its source revision and inputs for comparison. Review generated receipts before sharing, since some record absolute paths. [Adult runner](experiments/shift_robust_selective_risk/run_adult_extension.py) · [Supplement driver](reproduce.py)

Commands use local CPU and filesystem resources without service credentials. The supplement driver defaults `OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, and `MKL_NUM_THREADS` to `1` when unset. These settings control numerical library threads. [Supplement driver](reproduce.py)

### Manuscript

Install Make and a LaTeX distribution with `latexmk`, pdfLaTeX, BibTeX, and the dependencies of the TMLR style. The build writes `paper/build/main.pdf`. [Build instructions](paper/README.md) · [Submission checklist](SUBMISSION_CHECKLIST.md)

```bash
make -C paper
```

## Engineering Boundaries

- The TV radius is supplied by the experiment design or justified externally. The synthetic and finite-pool results support the stated populations and shift assumptions.
- Verification runs through local batch commands. The repository has no CI workflow or committed runtime and memory benchmarks. The frontier validator reports its status in JSON, including cases where a reported failure would leave the process exit code at zero. [Frontier validator](experiments/shift_robust_selective_risk/run_tv_frontier_validation.py)
- Suggested near-term work is to publish the complete supplement at a stable, license-reviewed location and automate source, test, and documentation checks. Standardizing failure exit codes and measuring runtime and memory for dataset refits would support later automation.

## License and Citation

The original source code is released under the MIT License, copyright 2026 Computational Decision Lab. Bundled TMLR style files retain their own license. Obtain the public datasets under their provider terms. [MIT License](LICENSE) · [TMLR style license](paper/style/LICENSE) · [UCI Adult](https://archive.ics.uci.edu/dataset/2/adult) · [UCI Covertype](https://archive.ics.uci.edu/dataset/31/covertype) · [Citation metadata](CITATION.cff)
