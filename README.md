# Spectral Seam Regularization: reproduction code

This package reproduces every experiment, figure, table and inline number of the paper
*When Should Local Models Agree? Spectral Seam Regularization for Function Atlases* and of its
technical appendix.

## Contents

| Path | What it is |
|---|---|
| `fam.py` | The coupled local-model solve (the estimator under study) |
| `spectral.py` | The spectral study: filter identity, effective degrees of freedom, bias-variance law, Seam Benefit Index, the SBI / GCV / oracle selectors, and the Euclidean ridge control at matched degrees of freedom |
| `run_experiments.py` | Local-model comparison and seam ablation, the benchmark against gradient-boosted trees and neural baselines, the low-data regime, the worked explanation, the dataset table, and timing |
| `baselines.py` | Classical local peers (locally weighted regression, RBF network, model tree) and scikit-learn / boosting / neural baselines |
| `datasets.py`, `metrics.py` | Data loading and metrics |
| `make_figures.py`, `tikz.py` | Regenerate the table and figure fragments and the inline numbers from `results/` |
| `analysis/` | Analyses that extend the spectral study (listed below) |
| `results/` | Precomputed outputs used by the paper |
| `analysis/out/` | Precomputed outputs of `analysis/` |

### Where each result comes from

| Paper item | Script | Output |
|---|---|---|
| Figure 1, Sections 5.1 to 5.3, Figure 2 (right), appendix spectrum and SBI-transfer tables | `spectral.py` | `results/spectral.json` |
| Figure 2 (left): exact in-sample risk of the modal control | `analysis/modal_fix.py`, `analysis/make_fig2_left.py` | `analysis/out/modal_fix.json`, `analysis/out/fig2_left.tex` |
| Dataset-level sign test for the ridge control; SBI sensitivity to the variance estimate | `analysis/stored_analysis.py` | `analysis/out/stored_analysis.json` |
| Matched-capacity controls (uniform G-metric shrinkage, random modes, coefficient graph), value and slope parts, cover reseeding | `analysis/refit_controls.py`, `analysis/summarize_refit.py` | `analysis/out/refit.ckpt.jsonl`, `analysis/out/cover.ckpt.jsonl`, `analysis/out/summary_refit.json` |
| Value vs slope: seam energies and label-noise variance | `analysis/value_slope_extra.py` | `analysis/out/value_slope_extra.json` |
| Within-fit SBI correlation (LEV, ERA) | `analysis/within_fit_rho.py` | `analysis/out/within_fit_rho.json` |
| Paired selector intervals (SBI vs GCV vs oracle) | `analysis/selector_ci.py` | printed |
| Proposition 1 count on every atlas, nerve connectivity, LEV/ERA spread | `analysis/atlas_checks.py` | `analysis/out/atlas_checks.json` |
| Appendix tables of the analyses above | `analysis/make_appendix_tables.py` | `analysis/out/appendix_tables.tex` |
| Table 1, Figure 3, per-dataset local comparison and paired tests | `run_experiments.py local_baselines` | `results/local_baselines.json` |
| Appendix per-dataset classification and regression tables (XGBoost, LightGBM, MLP, KAN) | `run_experiments.py main_benchmark,repair_nets` | `results/main_benchmark.json` |
| Appendix low-data regime | `run_experiments.py small_data` | `results/small_data.json` |
| Appendix worked local explanation | `run_experiments.py interpret` | `results/interpret.json` |
| Appendix benchmark-dataset table | `run_experiments.py dataset_table` | `results/dataset_table.json` |
| Appendix cost tables | `run_experiments.py scaling` | `results/scaling.json` |

## Requirements

Python 3.10 or newer.

    pip install -r requirements.txt            # numpy scipy scikit-learn pmlb

`requirements-optional.txt` lists `xgboost`, `lightgbm` and `torch`. They are needed only to re-run
the appendix benchmark against boosted trees and neural baselines (`main_benchmark`, `repair_nets`,
`small_data`). Every other result runs without them.

## External data

All datasets are public:
- California Housing and Diabetes are loaded through `sklearn.datasets`. California Housing is
  downloaded by scikit-learn on first use.
- All other datasets come from the Penn Machine Learning Benchmarks (PMLB). They are fetched by the
  `pmlb` package on first use and cached locally. Set the cache directory with the environment
  variable `FAM_DATA`; the default is `./data` next to the code.

Internet access is needed only for the first download.

## Reproduce

Run every command from this directory.

1. Regenerate figure and table fragments and inline numbers from the precomputed results, without
   retraining:

       python make_figures.py

2. Spectral study (about 3 minutes on a laptop CPU):

       python spectral.py

3. Analyses extending the spectral study (seconds to a few minutes each):

       python analysis/stored_analysis.py results/spectral.json analysis/out/stored_analysis.json
       python analysis/within_fit_rho.py results/spectral.json
       python analysis/selector_ci.py results/spectral.json
       python analysis/modal_fix.py . analysis/out/modal_fix.json
       python analysis/make_fig2_left.py analysis/out/modal_fix.json analysis/out/fig2_left.tex
       python analysis/refit_controls.py . analysis/out
       python analysis/refit_controls.py . analysis/out --cover
       python analysis/summarize_refit.py analysis/out
       python analysis/value_slope_extra.py . analysis/out/value_slope_extra.json
       python analysis/atlas_checks.py . analysis/out/atlas_checks.json
       python analysis/make_appendix_tables.py analysis/out results/spectral.json analysis/out/appendix_tables.tex

   `refit_controls.py` checkpoints every fit, so delete `analysis/out/*.ckpt.jsonl` to recompute
   from scratch. Each refit first checks that it reproduces the stored nRMSE of `spectral.py`.

4. Local-model comparison and ablation (Table 1, Figure 3):

       python run_experiments.py local_baselines

5. Appendix benchmarks, low-data regime, worked explanation, dataset table and timing:

       python run_experiments.py main_benchmark,repair_nets,small_data,interpret,dataset_table,scaling

All randomness is seeded by the split index, so results are deterministic for fixed library versions.
The modal control averages over seeded random combinations of modes, because a degenerate
eigenspace has no canonical basis; its output does not depend on the eigensolver.

## License

Released for research use under the MIT License.
