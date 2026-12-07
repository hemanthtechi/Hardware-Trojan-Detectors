# Gate-Level Hardware Trojan Evaluation: Code and Results

This archive contains computational scripts and result files supporting the MethodsX manuscript on reproducible, host-aware evaluation of gate-level hardware Trojan detectors. It consolidates the score audit, Cohort A retraining, matched-host analysis, Cohort B host-disjoint evaluation, and final MLP/random-gate reruns.

## Contents

- `01_phase6b_source_score_audit/`: audit of published prediction scores, fold manifests, and recomputed metrics.
- `02_phase6c_cohortA_retraining/`: fresh classifier training and analysis for the 38-feature cohort, including saved predictions and metrics.
- `03_phase7_matched_host_analysis/`: matched-host pairing and prevalence-standardized AP analysis using Cohort A saved predictions.
- `04_phase7d_cohortB_host_disjoint/`: original four-host, five-feature evaluation, ablations, figures, and host-bootstrap summaries. The included original campaign has 100 host-disjoint fits and 36 ablation fits; its MLP used the earlier 60-iteration setting.
- `05_final_protocol_reruns/`: revised 300-iteration MLP reruns (20 fits) and stratified random-gate comparison (25 fitted models, 100 host/model/seed test records), with split manifests, outputs, summary, and environment record.
- `FILE_MANIFEST.csv`: file sizes and SHA-256 checksums for archive integrity.

## Reproducing the final Cohort B protocol results

Obtain `phase7d_features_COMPLETE.zip` from the authors or its authorized source; it is not included because redistribution permissions must be confirmed. From `05_final_protocol_reruns/`, run:

```bash
python -m pip install -r ../requirements.txt
python final_protocol_runs.py /path/to/phase7d_features_COMPLETE.zip --out results
```

The script applies documented train-only preprocessing and class weighting. Host-disjoint evaluation holds out each of four hosts in turn using seeds 11, 29, 47, 71, and 101. Random-gate evaluation creates an 80:20 stratified row split within each host for each seed, pools training rows for one model fit, and evaluates each host's held-out rows separately. Each random split contains 40,380 training rows (95 positives) and 10,096 test rows (24 positives). The MLP uses the revised 300-iteration budget in both comparisons.

The saved final rerun outputs reproduce the reported MLP host-disjoint AP of 0.038554 (rounded to 0.0386), all 20 higher random-gate AP comparisons at natural prevalence, 19 of 20 at standardized 5% prevalence, and the manuscript's mean AP gaps: RF 31.86, XGBoost 27.06, linear SVM 3.31, Extra Trees 32.08, and MLP 19.62 percentage points. These are descriptive comparisons; the protocols also differ in training-set size and test composition.

## Reproducing the other analyses

Each analysis directory includes its own README and entry-point script. Cohort A analyses require the original `Shift-controlled gate-level hardware Trojan corpus.zip`, which is not redistributed here. Cohort B host-disjoint and ablation analyses require the authorized five-feature input archive noted above. Install dependencies from `requirements.txt`, then follow the applicable directory README.

## Data, provenance, and interpretation

This supplement contains analysis code, manifests, aggregate results, figures, and saved Cohort A prediction records. It does not redistribute the source hardware benchmark archives or five-feature input files. Obtain source data under their applicable licenses and terms. Source-provided labels and numerical features were not independently authenticated. Cohort A and Cohort B use distinct feature spaces and are analyzed separately; no model transfer between them is claimed. The two-host comparison and four-host protocol comparison support descriptive evaluation only and do not establish smart-grid device performance or operational security.

The scripts implement fixed reported configurations and do not establish that classifiers or thresholds are optimal. Preserve the included manifests and checksums when reproducing the analyses.
