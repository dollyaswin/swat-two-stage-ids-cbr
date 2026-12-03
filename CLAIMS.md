# Claims

This file lists the claims of the paper.
Each claim gives the value, the run that produces it and the section of the paper.
All values come from the test period unless the claim says otherwise.

Run folders:

- **S1**: `results/stage1_20261120_004551` (Stage 1)
- **S2**: `results/stage2_20261130_143952` (Stage 2, main run, `dev` features excluded)
- **S2-abl**: `results/stage2_20261130_223843` (Stage 2, leakage ablation, `dev` features kept)
- **S3**: `results/stage3_20261202_142752` (Stage 3, post-hoc analysis)

Each run folder lists its tables in `tables/results_index.csv`.

## Setup

| # | Claim | Value | Run | Paper |
|---|---|---|---|---|
| 0.1 | The data split is chronological. | 80% training, 20% test, 600-row gap | S1 `split_and_folds` | 3.3.1 |
| 0.2 | Model selection uses forward-chaining cross-validation. | 5 folds | S1 `split_and_folds` | 3.3.1 |
| 0.3 | Cross-validation selects the feature configuration. | base+drift, 206 features | S1 `feature_config_selection` | 4.1 |
| 0.4 | Stage 2 uses the features without the `dev` group. | 178 features | S2 `feature_set` | 3.4.1, 4.2 |
| 0.5 | The case base holds up to 100 cases per scenario. | 3,143 cases | S2 `case_base_size` | 4.2 |
| 0.6 | A gap separates the case base from the test rows. | 120 rows | S2 `input_split` | 3.4.1 |

## Claim 1: Stage 1 detection

| # | Claim | Value | Run | Paper |
|---|---|---|---|---|
| 1.1 | Logistic regression is the primary detector. | threshold θ = 14.866 (logit), 3-of-5 rule | S1 `primary_selection_rule`, `handoff` | 3.3.4, 4.1 |
| 1.2 | LR detects two of nine test events at the 1 FA/h budget. | 2/9 events, 0.04 FA/h | S1 `test_results`, `test_events` | 4.1 |
| 1.3 | The median detection delay of LR is 193 s. | 193 s | S1 `test_events` | 4.1 |
| 1.4 | A higher false-alarm budget detects more events. | 0.5 / 1 / 2 / 5 FA/h: 2 / 2 / 4 / 9 events | S3 `figure2_source_data` | 4.1, Figure 2a |
| 1.5 | The test false-alarm rate stays low up to the 2 FA/h budget. | 0.04 FA/h up to 2 FA/h; 0.93 FA/h at 5 FA/h | S3 `figure2_source_data` | 4.1, Figure 2a |
| 1.6 | The XGB hybrid has the highest PR-AUC but detects no event at the main operating point. | PR-AUC 0.384, 0 events | S1 `test_results` | 4.1 |
| 1.7 | LR detects attacks of scenarios absent from training. | 16/36 events, 0.12 FA/h | S1 `strategy_c_summary`, `strategy_c_events` | 4.1 |

## Claim 2: Stage 2 diagnosis

| # | Claim | Value | Run | Paper |
|---|---|---|---|---|
| 2.1 | CBR-KNN reaches an F1-macro comparable to random forest (RF). | 0.861 [0.792, 0.900] vs 0.852 | S2 `test_results`, `bootstrap_ci` | 4.2 |
| 2.2 | The F1-macro difference between CBR-KNN and RF is not significant. | 95% CI [−0.064, 0.054] | S2 `bootstrap_ci` | 4.2 |
| 2.3 | The Revise score separates correct and wrong diagnoses better than RF with a Normal class. | AUROC 0.957 vs 0.910 | S2 `revise` | 4.2 |
| 2.4 | Revise keeps most diagnoses, and almost all kept diagnoses are correct. | 87.2% kept, 99.9% of kept correct | S2 `revise`, `revise_tradeoff` | 4.2 |
| 2.5 | Revise rejects most wrong diagnoses. | 98.2% rejected | S2 `revise` | 4.2 |
| 2.6 | Revise labels most Normal test rows as Normal. | 84.5% | S2 `revise` | 4.2 |
| 2.7 | The retrieved precedent mostly comes from the correct scenario. | 95.2% | S2 explanation tables (`explain_*`) | 4.2 |
| 2.8 | One diagnosis takes a few milliseconds. | 3.1 ms | S2 `latency` | 4.2 |

## Claim 3: End-to-end pipeline

| # | Claim | Value | Run | Paper |
|---|---|---|---|---|
| 3.1 | Stage 1 forwards a small share of rows to Stage 2. | 522 of 89,983 rows (0.58%) | S2 `e2e_compute` | 4.3 |
| 3.2 | The median latency of both stages on an alarmed row is 8.5 ms (Stage 1: 5.3 ms, Stage 2: 3.1 ms). | 8.5 ms | S2 `e2e_compute` | 4.3 |
| 3.3 | The Stage 1 filter reduces the batch diagnosis time of the test period. | 171.7 s → 1.0 s | S2 `e2e_compute` | 4.3 |
| 3.4 | Revise labels alarmed attack rows of unseen behaviour as unknown or Normal (Protocol B). | 58.7% unknown, 41.3% Normal | S2 `e2e_baselines` | 4.3, Table 8 |
| 3.5 | Revise reduces false-alarm rows that receive a scenario label. | 100% → 3.3% | S2 `e2e_false_alarms` | 4.3, Table 8 |

## Claim 4: Leakage ablation

| # | Claim | Value | Run | Paper |
|---|---|---|---|---|
| 4.1 | With the `dev` features, CBR-KNN appears better than Random Forest. | 0.925 vs 0.791; difference 0.136 [0.077, 0.187] | S2-abl `test_results`, `bootstrap_ci` | 4.2 |
| 4.2 | With the `dev` features, cross-validation also gives a high score. | CV F1-macro 0.903 | S2-abl `cbr_best` | 4.2 |
| 4.3 | With the `dev` features, Revise rejects fewer wrong diagnoses. | 64.0% rejected | S2-abl `revise` | 4.2 |
| 4.4 | With the `dev` features, Revise labels fewer Normal test rows as Normal. | 74.8% | S2-abl `revise` | 4.2 |

The ablation explains the choice in 0.4.
The `dev` features use a 600 s window.
This window crosses the 120-row gap.
The advantage of CBR-KNN in 4.1 therefore comes from leakage.

## Claim 5: Post-hoc analysis

| # | Claim | Value | Run | Paper |
|---|---|---|---|---|
| 5.1 | The recall per scenario of the detector is shown in Figure 2b. | per scenario | S3 `figure2b_recall_per_scenario` | 4.1, Figure 2b |
| 5.2 | The score margin of the missed events lies below the threshold. | per event | S3 `event_score_margin`, `threshold_position` | 4.4 |
| 5.3 | The linear contributions of LR and the TreeSHAP values of the XGB hybrid point to the attacked sensor groups. | per group | S3 `linear_groups_lr`, `shap_groups_xgb_hybrid` | 4.4 |
| 5.4 | The attacked sensors exceed their normal range in part of the events. | per event | S3 `range_exceedance` | 4.4 |
| 5.5 | Stage 3 reproduces the Stage 1 scores from the saved model. | check passed | S3 `score_check` | Data availability |

## Limits of the claims

- The test period contains nine attack events. The detection results are therefore uncertain.
- All runs use one dataset (SWaT A1, December 2015).
- The reported runs used all CPU cores. A rerun with another core count can give small differences.
