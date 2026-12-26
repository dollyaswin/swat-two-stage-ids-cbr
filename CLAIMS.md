# Claims

This file lists the claims of the paper.
Each claim gives the value, the run that produces it and the table that holds the value.
All values come from the test period unless the claim says otherwise.
Differences of two F1 values are point differences; the confidence interval comes from a paired block bootstrap (1,000 resamples, blocks of 30 rows).

Run folders:

- **S1**: `results/stage1_20261120_004551` (SWaT Stage 1)
- **S2**: `results/stage2_20261224_045114` (SWaT Stage 2, main run, `dev` features excluded)
- **S2-abl**: `results/stage2_20261130_223843` (SWaT Stage 2, leakage ablation, `dev` features kept)
- **S3**: `results/stage3_20261202_142752` (SWaT Stage 3, post-analysis)
- **H1**: `results/stage1_hai_20261223_045406` (HAI 22.04 Stage 1)
- **H2-A**: `results/stage2_hai_20261224_112516` (HAI 22.04 Stage 2, run A: known attacks)
- **H2-B**: `results/stage2_hai_20261224_131036` (HAI 22.04 Stage 2, run B: new attacks on known control loops)
- **PH**: `results/posthoc_<timestamp>` (post-hoc tests, SWaT and HAI 22.04)

Each run folder lists its tables in `tables/results_index.csv`.

## SWaT

### Setup

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| 0.1 | The data split is chronological. | 80% training, 20% test, 600-row gap | S1 | `split_and_folds` |
| 0.2 | Model selection uses forward-chaining cross-validation. | 5 folds; fold 0 not used (< 12 h of Normal rows in training) | S1 | `split_and_folds` |
| 0.3 | Cross-validation selects the feature configuration. | base+drift, 206 features | S1 | `feature_config_selection` |
| 0.4 | The test period holds 23.7 h of normal operation. | 23.7 h; 23.5 h counted for false alarms (60 s recovery after each event) | S1 | `split_and_folds`, `test_results` |
| 0.5 | Stage 2 uses the features without the `dev` group. | 178 features | S2 | `feature_sets` |
| 0.6 | The case base holds up to 100 cases per scenario. | 3,143 cases | S2 | `case_base_size`, `latency` |
| 0.7 | A gap separates the case base from the test rows. | 120 rows; full gap in 32 of 34 scenarios | S2 | `input_split`, `split_per_scenario` |

### Claim 1: Stage 1 detection

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| 1.1 | Logistic regression is the primary detector. | threshold θ = 14.866 (logit), 3-of-5 rule | S1 | `primary_selection_rule`, `handoff` |
| 1.2 | LR detects two of nine test events at the 1 FA/h budget. | 2/9 events, 0.04 FA/h | S1 | `test_results`, `test_events` |
| 1.3 | The median detection delay of LR is 193 s. | 193 s | S1 | `test_events` |
| 1.4 | LR raises alarms during a small share of normal operating time. | 0.10% | S1 | `test_results` (`Normal alarm time (%)`) |
| 1.5 | A higher false-alarm budget detects more events. | 0.5 / 1 / 2 / 5 FA/h: 2 / 2 / 4 / 9 events | S3 | `figure2_source_data` |
| 1.6 | The test false-alarm rate stays low up to the 2 FA/h budget. | 0.04 FA/h up to 2 FA/h; 0.93 FA/h at 5 FA/h | S3 | `figure2_source_data` |
| 1.7 | The XGB hybrid has the highest PR-AUC but detects no event at the main operating point. | PR-AUC 0.384, 0 events | S1 | `test_results` |
| 1.8 | LR detects attacks of scenarios absent from training. | 16/36 events, 0.12 FA/h | S1 | `strategy_c_summary`, `strategy_c_events` |
| 1.9 | All LR fits converge with `max_iter = 1000`. | 16 of 16 CV fits and the final model; at most 904 iterations; C, θ and detected events unchanged with `max_iter = 5000` | PH | `p3_lr_cv_convergence`, `p3_lr_decision`, `p3_lr_verdict` |

### Claim 2: Stage 2 diagnosis

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| 2.1 | CBR-KNN reaches an F1-macro comparable to random forest (RF). | 0.861 [0.792, 0.900] vs 0.852 | S2 | `test_results`, `bootstrap_ci` |
| 2.2 | The F1-macro difference between CBR-KNN and RF is not significant. | +0.008, 95% CI [−0.064, 0.054] | S2 | `test_results`, `bootstrap_ci` |
| 2.3 | The difference stays non-significant on the scenarios with a full gap. | 32 scenarios: +0.009 [−0.067, 0.057]; per scenario 13 CBR better, 12 RF better, Wilcoxon p = 0.79 | PH | `p2_full_gap_bootstrap`, `p2_full_gap_scenario_test` |
| 2.4 | CBR-KNN is better than LightGBM and logistic regression. | LightGBM 0.766, LR 0.526; both CIs of the difference exclude 0 | S2 | `bootstrap_ci` |
| 2.5 | The Revise score separates new attacks from known attacks better than RF with a Normal class. | AUROC 0.957 vs 0.910 | S2 | `revise_unknown_summary` |
| 2.6 | Revise keeps most diagnoses, and almost all kept diagnoses are correct. | 87.2% kept, 99.9% of kept correct | S2 | `revise`, `revise_tradeoff` |
| 2.7 | Revise rejects most wrong diagnoses. | 98.2% rejected | S2 | `revise` |
| 2.8 | Revise labels most Normal test rows as Normal. | 84.5% | S2 | `revise` |
| 2.9 | The retrieved precedent mostly comes from the correct scenario. | 95.2% | S2 | explanation tables (`explain_*`) |
| 2.10 | One diagnosis takes a few milliseconds. | 3.2 ms (median) | S2 | `latency` |

### Claim 3: End-to-end pipeline

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| 3.1 | Stage 1 forwards a small share of rows to Stage 2. | 522 of 89,983 rows (0.58%) | S2 | `e2e_compute` |
| 3.2 | The median latency of both stages on an alarmed row is 8.5 ms (Stage 1: 5.3 ms, Stage 2: 3.2 ms). | 8.5 ms | S2 | `e2e_compute` |
| 3.3 | The Stage 1 filter reduces the batch diagnosis time of the test period. | 146.2 s → 0.85 s | S2 | `e2e_compute` |
| 3.4 | Revise labels alarmed attack rows of unseen behaviour as unknown or Normal (Protocol B). | 58.7% unknown, 41.3% Normal | S2 | `e2e_baselines`, `e2e_normal_update` |
| 3.5 | Revise reduces false-alarm rows that receive a scenario label (Protocol B). | 100% → 3.3% | S2 | `e2e_baselines` |
| 3.6 | Updating the Normal library from the 30 min before each alarm does not help on SWaT. | false-alarm rows labelled Normal (Protocol A): 38.6% → 39.5%; 36.7% of the added rows are attack rows | S2 | `e2e_normal_update`, `e2e_normal_update_info` |
| 3.7 | At the same false-alarm budget, the pipeline detects more events than the baselines, but the difference is not significant. | 1 FA/h: 2/9 vs 1/9 (CBR only) and 0/9 (single-stage LightGBM); Holm p = 1.0 for both | S2, PH | `e2e_budget_comparison`, `p1_events_detected_binomial` |
| 3.8 | At 5 FA/h, Stage 1 alarms on almost all test rows. | 9/9 events; 98.0% of rows go to the diagnoser | S2 | `e2e_budget_comparison` |

### Claim 4: Leakage ablation

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| 4.1 | With the `dev` features, CBR-KNN appears better than Random Forest. | 0.925 vs 0.791; difference 0.134, CI [0.077, 0.187] | S2-abl | `test_results`, `bootstrap_ci` |
| 4.2 | With the `dev` features, cross-validation also gives a high score. | CV F1-macro 0.903 | S2-abl | `cbr_best` |
| 4.3 | With the `dev` features, Revise rejects fewer wrong diagnoses. | 64.0% rejected | S2-abl | `revise` |
| 4.4 | With the `dev` features, Revise labels fewer Normal test rows as Normal. | 74.8% | S2-abl | `revise` |

The ablation explains the choice in 0.5.
The `dev` features use a 600 s window.
This window crosses the 120-row gap.
The advantage of CBR-KNN in 4.1 therefore comes from leakage.

### Claim 5: Post-analysis

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| 5.1 | The recall per scenario of the detector is shown in Figure 2b. | per scenario | S3 | `figure2b_recall_per_scenario` |

## HAI 22.04

### Setup

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| H0.1 | The data are the four HAI 22.04 files with attacks. | test1–test4: 361,200 rows, 58 attacks, 86 tags | H1 | `data_files`, `events_all` |
| H0.2 | The data split is chronological by rows. | 80% training (288,360 rows, 45 attacks), 20% test (72,240 rows, 13 attacks), 600-row gap | H1 | `split_and_folds` |
| H0.3 | The test period holds 19.4 h of normal operation. | 19.4 h; 19.2 h counted for false alarms | H1 | `split_and_folds`, `test_results` |
| H0.4 | Cross-validation selects the feature configuration. | base+drift, 332 features | H1 | `feature_config_selection`, `handoff` |
| H0.5 | Stage 2 uses the features without the `dev` group. | 256 features | H2-A | `feature_sets` |
| H0.6 | The case base holds up to 100 cases per attack. | 2,194 cases | H2-A | `case_base_size`, `latency` |
| H0.7 | Most attacks are too short for the full 120-row gap. | full gap in 17 of 58 attacks; reduced gap in 41 | H2-A | `split_per_scenario` |

### Claim H1: Stage 1 detection

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| H1.1 | LightGBM (tuned) is the primary detector. | threshold 0.477, 3-of-5 rule | H1 | `primary_selection_rule`, `handoff` |
| H1.2 | LightGBM detects all test events at the 1 FA/h budget. | 13/13 events, 0.47 FA/h | H1 | `test_results`, `test_events` |
| H1.3 | The median detection delay is 19 s. | 19 s | H1 | `test_results` |
| H1.4 | LightGBM raises alarms during a small share of normal operating time. | 0.11% | H1 | `test_results` (`Normal alarm time (%)`) |
| H1.5 | The PR-AUC of the primary detector. | 0.597 [0.357, 0.785] | H1 | `bootstrap_ci` |
| H1.6 | LightGBM detects attacks of scenarios absent from training. | 40/58 events, 0.46 FA/h | H1 | `strategy_c_summary` |
| H1.7 | At the same false-alarm budget, the pipeline detects significantly more events than the baselines. | 1 FA/h: 13/13 vs 2/13 (CBR only) and 3/13 (single-stage LightGBM); Holm p = 0.002 for both | H2-A, PH | `e2e_budget_comparison`, `p1_events_detected_binomial` |

### Claim H2: Stage 2 diagnosis, run A (known attacks)

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| H2.1 | CBR-KNN reaches an F1-macro comparable to RF over all attacks. | 0.858 [0.806, 0.902] vs 0.909; difference −0.052, CI [−0.117, 0.005] | H2-A | `test_results`, `bootstrap_ci` |
| H2.2 | On the attacks with a full gap, RF is better than CBR-KNN. | 17 attacks: 0.781 vs 0.906; difference −0.124, CI [−0.232, −0.016] | PH | `p2_full_gap_bootstrap` |
| H2.3 | On the attacks with a reduced gap, CBR-KNN and RF are equal. | 41 attacks: 0.904 vs 0.914; difference −0.010, CI [−0.078, 0.059] | PH | `p2_full_gap_bootstrap` |
| H2.4 | CBR-KNN is better than LightGBM and logistic regression. | LightGBM 0.523, LR 0.561; both CIs of the difference exclude 0 | H2-A | `bootstrap_ci` |
| H2.5 | CBR-KNN identifies the attacked component and stage of most rows. | component 0.906, stage 0.959 | H2-A | `test_results` |
| H2.6 | Revise keeps fewer diagnoses than on SWaT, and almost all kept diagnoses are correct. | 46.4% kept, accuracy 0.993 | H2-A | `revise` |
| H2.7 | Revise rejects most wrong diagnoses. | 97.2% rejected | H2-A | `revise` |
| H2.8 | The Revise score separates new attacks from known attacks better than RF with a Normal class. | 96.6% of new attacks flagged; AUROC 0.758 vs 0.588 | H2-A | `revise_unknown_summary` |
| H2.9 | Revise labels few Normal rows of the test period as Normal. | 85.5% of Normal rows of the training period; 7.8% of the test period | H2-A | `revise` |
| H2.10 | The Normal rows of the test period lie far from the Normal library, not close to an attack. | median distance to the nearest Normal case 59.0 → 121.1; to the voted attack 117.7 → 118.0 | PH | `p4_normal_shift_overview` |
| H2.11 | The shift is a change of operating level, spread over many features. | 18 of 256 features give 50% of the added distance; raw and short-mean features 90.6%; Spearman(MI weight, added distance) 0.64 | PH | `p4_top_shift_features`, `p4_shift_by_group`, `p4_shift_summary` |
| H2.12 | The explanation names an attacked tag more often than chance. | hit@3 0.276 vs 0.064 | H2-A | `explain_attacked_point_summary` |
| H2.13 | One diagnosis takes a few milliseconds. | 3.5 ms (median) | H2-A | `latency` |

### Claim H3: End-to-end pipeline, run A

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| H3.1 | Stage 1 forwards a small share of rows to Stage 2. | 1,189 of 72,240 rows (1.65%) | H2-A | `e2e_compute` |
| H3.2 | The median latency of both stages on an alarmed row is 15.2 ms (Stage 1: 11.7 ms, Stage 2: 3.5 ms). | 15.2 ms | H2-A | `e2e_compute` |
| H3.3 | The Stage 1 filter reduces the batch diagnosis time of the test period. | 160.5 s → 2.6 s | H2-A | `e2e_compute` |
| H3.4 | With the test attacks in the case base, the kept diagnoses are correct (Protocol A). | 65.6% diagnosed, accuracy 1.000 | H2-A | `e2e_summary` |
| H3.5 | With a case base from the training period only, the pipeline names the attacked stage but rarely the component (Protocol B). | 56.9% diagnosed, 34.0% unknown, 9.1% Normal; stage accuracy 0.901, component accuracy 0.290; 4/13 events isolated | H2-A | `e2e_summary`, `e2e_baselines` |
| H3.6 | Revise reduces false-alarm rows that receive a scenario label. | Protocol A: 28.7%; Protocol B: 100% → 57.4% | H2-A | `e2e_false_alarms`, `e2e_baselines` |
| H3.7 | Updating the Normal library raises the share of false-alarm rows labelled Normal without cost on attack rows (Protocol A). | 0.8% → 12.3%; attack rows unchanged | H2-A | `e2e_normal_update` |

### Claim H4: Stage 2 diagnosis, run B (new attacks on known control loops)

| # | Claim | Value | Run | Table |
|---|---|---|---|---|
| H4.1 | No model recognises a new attack on a known control loop. | CBR-KNN 0.106 [0.069, 0.151]; best model LR (default) 0.234; dummy (stratified) 0.053 | H2-B | `test_results`, `bootstrap_ci` |
| H4.2 | Cross-validation scores all validation classes, but tuning does not transfer to the test attacks. | 9 / 9 / 6 of 9 / 9 / 6 validation classes scored; test F1-macro of CBR-KNN: default 0.135, tuned 0.106 (difference significant) | H2-B | `cv_folds`, `bootstrap_ci` |
| H4.3 | Revise needs accurate diagnoses to work. | 93.5% kept, 7.2% of wrong diagnoses rejected, accuracy on kept 0.149; AUROC 0.548 | H2-B | `revise`, `revise_unknown_summary` |
