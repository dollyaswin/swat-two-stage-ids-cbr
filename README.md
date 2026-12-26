# Two-Stage Intrusion Detection and Case-Based Attack Diagnosis for Industrial Control Systems

This repository contains the code and the results of the paper
"A Two-Stage Intrusion Detection and Case-Based Attack Diagnosis for a Water Treatment Industrial Control System".

The pipeline is evaluated on two datasets:

- **SWaT** (Secure Water Treatment, version A1, December 2015): the main dataset.
- **HAI 22.04** (HIL-based Augmented ICS): a second testbed with a boiler, a steam turbine, a water treatment process and a hardware-in-the-loop power simulation.

Both datasets use the same method and the same evaluation protocol.
Only the data loading and the attack list differ.

The pipeline has these parts:

1. **Stage 1** detects attacks. A binary model scores each row. A 3-of-5 alarm rule turns the scores into alarms. The threshold follows a budget of 1 false alarm per hour and is set on out-of-fold scores. The primary model is chosen by cross-validation: logistic regression for SWaT, LightGBM for HAI 22.04.
2. **Stage 2** diagnoses the alarmed rows. A case-based reasoning model (CBR-KNN) retrieves the nearest cases and assigns an attack scenario. A Revise step labels a diagnosis as Normal or unknown when the nearest cases are too far away. Stage 2 also evaluates the full pipeline end to end, with baselines at false-alarm budgets of 1, 2 and 5 per hour.
3. **Stage 3** (SWaT) analyses the Stage 1 and Stage 2 results after the runs. It produces Figure 2 and the supporting tables.
4. **Post-hoc tests** (SWaT and HAI 22.04) read the finished runs and add statistical tests: events detected at the same false-alarm budget, CBR-KNN against random forest on the scenarios with a full gap, convergence of logistic regression, and the shift of normal operation in HAI 22.04.

## Repository structure

```
.
├── README.md
├── .gitignore                    # keeps the sensor data and large model files out of the repository
├── CLAIMS.md                     # claims of the paper and the files that support them
├── data/
│   ├── swat_attack_list.csv      # SWaT attack scenarios and ground truth (from Goh et al., 2016)
│   ├── hai_22.04_attack_list.csv # HAI 22.04 attacks: intervals, targets, primitives, controllers
│   └── build_hai_attack_list.py  # builds hai_22.04_attack_list.csv from the HAI 22.04 documentation
├── environment/
│   ├── DATA.md                   # dataset sources and expected files
│   └── requirements.txt          # library versions
├── notebooks/
│   ├── 01_IDS_ICS_SWaT_Stage1_Binary.ipynb
│   ├── 02_IDS_ICS_SWaT_Stage2_CBR.ipynb
│   ├── 03_IDS_ICS_SWaT_Stage3_post_analysis.ipynb
│   ├── 11_IDS_ICS_HAI_Stage1_Binary.ipynb
│   ├── 12_IDS_ICS_HAI_Stage2_CBR.ipynb
│   └── 20_IDS_ICS_posthoc_tests.ipynb
└── results/
    ├── stage1_20261120_004551/        # SWaT Stage 1, main run
    ├── stage2_20261224_045114/        # SWaT Stage 2, main run (dev features excluded)
    ├── stage2_20261130_223843/        # SWaT Stage 2, leakage ablation (dev features kept)
    ├── stage2_20261130_143952/        # SWaT Stage 2 run read by Stage 3
    ├── stage3_20261202_142752/        # SWaT Stage 3, post-analysis and Figure 2
    ├── stage1_hai_20261223_045406/    # HAI 22.04 Stage 1, main run
    ├── stage2_hai_20261224_112516/    # HAI 22.04 Stage 2, run A (known attacks)
    ├── stage2_hai_20261224_131036/    # HAI 22.04 Stage 2, run B (new attacks on known control loops)
    └── posthoc_<timestamp>/           # post-hoc tests, SWaT and HAI 22.04
```

The Stage 3 run reads `stage2_20261130_143952`.
The Stage 2 tables that Stage 3 reads (`revise`, `revise_tradeoff`) have the same values in `stage2_20261224_045114`.

## Requirements

The notebooks run on Google Colab.
The reported runs used Python 3.13.18 on a Colab CPU runtime.
`environment/requirements.txt` lists the library versions.
All runs of both datasets used these versions.
Each notebook installs the packages that Colab does not provide.
Each run writes the full package list to `requirements_lock.txt`.

## Working directory on Google Drive

All notebooks share data through Google Drive.
Each notebook mounts Google Drive and uses this working directory:

```
WORKDIR = /content/drive/MyDrive/RSBP
```

Stage 1 writes its run folder and the processed dataset to `WORKDIR`.
Stage 2 reads the Stage 1 run from `WORKDIR` and writes its own run folder there.
Stage 3 and the post-hoc tests read the run folders and write their output to `WORKDIR`.
Google Drive keeps these folders between Colab sessions.

Outside Colab, the notebooks read `WORKDIR` from the environment variable `WORKDIR`.
The default value is the current folder.

## Data

The sensor data of both datasets is not part of this repository.
`environment/DATA.md` explains how to obtain the data.
The attack lists are part of this repository (`data/`).

### SWaT

The SWaT data is provided by iTrust, Singapore University of Technology and Design, upon request.
The iTrust license does not allow redistribution.
Place the two input files here:

```
/content/drive/MyDrive/RSBP/dataset/merged.csv
/content/drive/MyDrive/RSBP/dataset/swat_attack_list.csv
```

The reported runs used files with these SHA-256 hashes:

| File | SHA-256 |
|---|---|
| `merged.csv` | `5472928b8faf51430f4490628c6fe99487d58d5826a41460ab26aee69dde22a4` |
| `swat_attack_list.csv` | `b39eae72edd00745ce52bc1662b6e53fa3aa6031d3082c9a910e2e5eab119d15` |

### HAI 22.04

HAI 22.04 is published at https://github.com/icsdataset/hai.
The pipeline uses the four files with attacks (`test1.csv` to `test4.csv`).
These files hold 58 attacks in 361,200 rows (one row per second, 86 tags).
The HAI Stage 1 notebook downloads the files into the dataset folder.
Copy `data/hai_22.04_attack_list.csv` to the same folder:

```
/content/drive/MyDrive/RSBP/dataset/hai-22.04/test1.csv … test4.csv
/content/drive/MyDrive/RSBP/dataset/hai-22.04/hai_22.04_attack_list.csv
```

The reported runs used files with these SHA-256 hashes:

| File | SHA-256 |
|---|---|
| `test1.csv` | `19627f5dac40c3a5039e7468cfd6c6e4ccd37a85055671e8c349b6bce5f50ed1` |
| `test2.csv` | `b2ba5d6665deee1c86870a3970417b51a3e640a2cc18b9f8de2d6d8a21979923` |
| `test3.csv` | `f253f1c78a4a4654d843f8f670a24caa7a72ac91e4418b4505009822b3c55940` |
| `test4.csv` | `2d2e99ed3364d75d27ab84f0a6523496f7295decf363c90b8a1b9b84e1070376` |
| `hai_22.04_attack_list.csv` | `57296911349e704d465a042a451662625019675f086f2d7f73c0c388f2faf8c9` |

`hai_22.04_attack_list.csv` takes the attack intervals from the summary files of HAI 22.04 and the targets from the attack table of the HAI technical documentation.
The column `note` lists the corrections of obvious transcription errors in that table.

Stage 1 writes the hashes of its input files to `repro_log.json`.
Compare them with the values above before you use the results.

## How to run

Run the notebooks in the order below.
Each notebook runs from top to bottom without manual steps.
The notebooks are stored without cell outputs.
The outputs of the reported runs are in `results/`.

### SWaT

**1. Stage 1.**
Open `01_IDS_ICS_SWaT_Stage1_Binary.ipynb` and run all cells.
The notebook creates `stage1_<timestamp>/` and `shared_dataset_attack_period/` in `WORKDIR`.

**2. Stage 2, main run.**
Open `02_IDS_ICS_SWaT_Stage2_CBR.ipynb`.
Use these settings in `CONFIG`:

```python
"stage1_dir": "stage1_<timestamp>",   # folder from step 1
"exclude_groups": ["dev"],
"allow_leaky_gap": False,
"run_end_to_end": True,
```

Run all cells.
The notebook creates `stage2_<timestamp>/` in `WORKDIR`.
This run provides the Stage 2 results and the end-to-end results of the paper.

**3. Stage 2, leakage ablation.**
Run the same notebook a second time with these settings:

```python
"exclude_groups": [""],
"allow_leaky_gap": True,
"run_end_to_end": False,
```

This run keeps the `dev` feature group.
The `dev` features use a 600 s window.
This window reaches across the 120-row gap between the case base and the test rows.
The run therefore measures the effect of this leakage.

**4. Stage 3.**
Open `03_IDS_ICS_SWaT_Stage3_post_analysis.ipynb`.
Set `stage1_dir` and `stage2_dir` in `CONFIG` and run all cells.
The notebook creates `stage3_<timestamp>/` in `WORKDIR`.

### HAI 22.04

**5. Stage 1.**
Open `11_IDS_ICS_HAI_Stage1_Binary.ipynb` and run all cells.
The notebook downloads the data, then creates `stage1_hai_<timestamp>/` and `shared_dataset_hai_test_files/` in `WORKDIR`.

**6. Stage 2, run A (known attacks).**
Open `12_IDS_ICS_HAI_Stage2_CBR.ipynb`.
Use these settings in `CONFIG`:

```python
"stage1_dir": "stage1_hai_<timestamp>",   # folder from step 5
"label_level": "attack",                  # 58 classes, one per attack
"split_mode": "within_scenario",          # the last part of each attack is the test part
"exclude_groups": ["dev"],
"allow_leaky_gap": False,
"e2e_baselines": True,
```

Run all cells.
The notebook creates `stage2_hai_<timestamp>/` in `WORKDIR`.
This run uses the same protocol as the SWaT main run.

**7. Stage 2, run B (new attacks on known control loops).**
Run the same notebook a second time with these settings:

```python
"label_level": "loop",                    # 25 classes, one per attacked control loop
"split_mode": "by_attack",                # the last attack of each loop is the test part
"e2e_baselines": False,
"check_cbr_configs": {},
```

This run tests whether Stage 2 recognises an attack it has not seen on a control loop it has seen.

One notebook covers both runs.
Only the `CONFIG` values differ.

### Post-hoc tests

**8.** Open `20_IDS_ICS_posthoc_tests.ipynb`.
Set the run folders in `P`:

```python
"hai_stage2_dir": "stage2_hai_<timestamp>",   # HAI run A from step 6
"swat_stage2_dir": "stage2_<timestamp>",      # SWaT main run from step 2
"swat_stage1_dir": "stage1_<timestamp>",      # SWaT Stage 1 from step 1
```

Run all cells.
The notebook creates `posthoc_<timestamp>/` in `WORKDIR`.
It does not train the CBR or rerun a pipeline.
Each part first reproduces a value of the original run and stops if the value differs.

## Repeating a reported run

Each run folder contains `config.json`.
Set `CONFIG_FROM` in the second code cell to this file.
The notebook then uses the stored configuration.

| Run | `CONFIG_FROM` |
|---|---|
| SWaT Stage 1 | `results/stage1_20261120_004551/config.json` |
| SWaT Stage 2, main | `results/stage2_20261224_045114/config.json` |
| SWaT Stage 2, ablation | `results/stage2_20261130_223843/config.json` |
| HAI 22.04 Stage 1 | `results/stage1_hai_20261223_045406/config.json` |
| HAI 22.04 Stage 2, run A | `results/stage2_hai_20261224_112516/config.json` |
| HAI 22.04 Stage 2, run B | `results/stage2_hai_20261224_131036/config.json` |

Copy the `results/` folders to `WORKDIR` before the run.
Stage 2 needs the Stage 1 run folder and the shared dataset folder of the same dataset.
Stage 3 needs the SWaT Stage 1 run folder and a SWaT Stage 2 run folder.
The post-hoc tests need the run folders listed in `P`, the two shared dataset folders and `models/cbr_model.joblib` of HAI run A.

A Stage 2 run can skip the CBR parameter search.
Set `best_params_from` to the `repro_log.json` of an earlier Stage 2 run.

The reported runs used all CPU cores (`n_jobs = None`).
Colab recorded two cores.
Set `n_jobs` to a fixed value for bit-identical reruns.
Small differences can occur on other hardware or with other library versions.

## Output of each run

Each run folder has the same layout:

| Item | Content |
|---|---|
| `config.json` | Configuration of the run |
| `repro_log.json` | Library versions, input hashes, selected parameters and timing |
| `requirements_lock.txt` | Output of `pip freeze` |
| `tables/` | All result tables as CSV files |
| `tables/results_index.csv` | List of all tables and figures with captions |
| `results_all.xlsx` | All tables in one workbook |
| `figures/` | Figures at 300 dpi |
| `models/` | Trained models (Stage 1 and Stage 2) |

Model files larger than 50 MB are not part of this repository.
GitHub does not accept files larger than 100 MB.
The notebooks recreate these files when they run.
`models/cbr_model.joblib` is not part of this repository.
Stage 2 recreates it; the post-hoc tests need the file of HAI run A.

Tables marked as exploratory use the test set for a choice.
The paper does not report these tables as results.

## Results and the paper

`CLAIMS.md` lists each claim of the paper.
For each claim, `CLAIMS.md` gives the value, the run folder and the table.

## Runtime

All runs used a Colab CPU runtime with 2 cores.
Each run writes its wall time per step to `tables/stage_times.csv`.

| Run | Wall time | Peak memory |
|---|---|---|
| SWaT Stage 1 | about 2.5 h | 5 GB |
| SWaT Stage 2, main | about 2.7 h | 3 GB |
| HAI 22.04 Stage 1 | about 6.1 h | 7 GB |
| HAI 22.04 Stage 2, run A | about 1.7 h | 3 GB |
| HAI 22.04 Stage 2, run B | about 0.7 h | 2 GB |
| Post-hoc tests | about 10 min | – |

Stage 1 is the longest stage because of the Optuna search, the multi-seed runs and the leave-scenario-group-out evaluation.
In both Stage 2 main runs, most of the time goes to the end-to-end baselines.

## License and citation

The license and the citation follow after the review.
The SWaT dataset remains under the iTrust license.
HAI 22.04 remains under the license of its publisher.
