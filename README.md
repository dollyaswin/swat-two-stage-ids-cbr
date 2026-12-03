# Two-Stage Intrusion Detection and Case-Based Attack Diagnosis for SWaT

This repository contains the code and the results of the paper
"A Two-Stage Intrusion Detection and Case-Based Attack Diagnosis for a Water Treatment Industrial Control System".

The pipeline has three stages:

1. **Stage 1** detects attacks. A logistic regression model scores each row. A 3-of-5 alarm rule turns the scores into alarms. The threshold follows a budget of 1 false alarm per hour.
2. **Stage 2** diagnoses the alarmed rows. A case-based reasoning model (CBR-KNN) retrieves the three nearest cases and assigns an attack scenario. A Revise step labels a diagnosis as Normal or unknown when the nearest cases are too far away.
3. **Stage 3** analyses the results of Stage 1 and Stage 2 after the runs. It produces Figure 2 and the supporting tables.

## Repository structure

```
.
├── README.md
├── .gitignore                 # keeps the SWaT data out of the repository
├── CLAIMS.md                  # claims of the paper and the files that support them
├── data/
│   └── swat_attack_list.csv   # attack scenarios and ground truth (from Goh et al., 2016)
├── environment/
│   ├── DATA.md                # dataset source and expected files
│   └── requirements.txt       # library versions
├── notebooks/
│   ├── 01_IDS_ICS_SWaT_Stage1_Binary.ipynb
│   ├── 02_IDS_ICS_SWaT_Stage2_CBR.ipynb
│   └── 03_IDS_ICS_SWaT_Stage3_post_analysis.ipynb
└── results/
    ├── stage1_20261120_004551/   # Stage 1, main run
    ├── stage2_20261130_143952/   # Stage 2, main run (dev features excluded)
    ├── stage2_20261130_223843/   # Stage 2, leakage ablation (dev features kept)
    └── stage3_20261202_142752/   # Stage 3, post-hoc analysis and Figure 2
```

## Requirements

The notebooks run on Google Colab.
The reported runs used Python 3.13.18 on a Colab CPU runtime.
`environment/requirements.txt` lists the library versions.
Each notebook installs the packages that Colab does not provide.
Each run writes the full package list to `requirements_lock.txt`.

## Working directory on Google Drive

The three stages share data through Google Drive.
Each notebook mounts Google Drive and uses this working directory:

```
WORKDIR = /content/drive/MyDrive/RSBP
```

Stage 1 writes its run folder and the processed dataset to `WORKDIR`.
Stage 2 reads the Stage 1 run from `WORKDIR` and writes its own run folder there.
Stage 3 reads both run folders and writes its output to `WORKDIR`.
Google Drive keeps these folders between Colab sessions.

Outside Colab, the notebooks read `WORKDIR` from the environment variable `WORKDIR`.
The default value is the current folder.

## Data

The SWaT sensor data is not part of this repository.
`environment/DATA.md` explains how to obtain the data.
The attack list is part of this repository (`data/swat_attack_list.csv`).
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

Stage 1 writes both hashes to `repro_log.json`.
Compare them with the values above before you use the results.

## How to run

Run the notebooks in this order.
Each notebook runs from top to bottom without manual steps.
The notebooks are stored without cell outputs.
The outputs of the reported runs are in `results/`.

### 1. Stage 1

Open `01_IDS_ICS_SWaT_Stage1_Binary.ipynb` and run all cells.
The notebook creates these items in `WORKDIR`:

- `stage1_<timestamp>/`: configuration, models, tables, figures, test predictions and the hand-off to Stage 2.
- `shared_dataset_attack_period/`: the processed dataset and its fingerprint.

### 2. Stage 2, main run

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

### 3. Stage 2, leakage ablation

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
Section 4.2 of the paper reports this run.

One notebook covers both runs.
Only the `CONFIG` values differ.

### 4. Stage 3

Open `03_IDS_ICS_SWaT_Stage3_post_analysis.ipynb`.
Set the run folders in `CONFIG`:

```python
"stage1_dir": "stage1_<timestamp>",
"stage2_dir": "stage2_<timestamp>",   # main run from step 2
```

Run all cells.
The notebook creates `stage3_<timestamp>/` in `WORKDIR`.

## Repeating a reported run

Each run folder contains `config.json`.
Set `CONFIG_FROM` in the second code cell to this file.
The notebook then uses the stored configuration.

| Run | `CONFIG_FROM` |
|---|---|
| Stage 1 | `results/stage1_20261120_004551/config.json` |
| Stage 2, main | `results/stage2_20261130_143952/config.json` |
| Stage 2, ablation | `results/stage2_20261130_223843/config.json` |

Copy the `results/` folders to `WORKDIR` before the run.
Stage 2 needs the Stage 1 run folder and `shared_dataset_attack_period/`.
Stage 3 needs the Stage 1 run folder and the main Stage 2 run folder.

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
| `figures/` | Figures at 300 dpi |
| `models/` | Trained models (Stage 1 and Stage 2) |

Model files larger than 50 MB are not part of this repository.
GitHub does not accept files larger than 100 MB.
The notebooks recreate these files when they run.

Tables marked as exploratory use the test set for a choice.
The paper does not report these tables as results.

## Results and the paper

`CLAIMS.md` lists each claim of the paper.
For each claim, `CLAIMS.md` gives the value, the run folder and the section of the paper.

## Runtime

Stage 1 is the longest stage because of the Optuna search and the leave-scenario-group-out evaluation.
The reported Stage 1 run took about 148 minutes on a Colab runtime with 2 CPU cores and used up to 5 GB of memory.
Stage 2 and Stage 3 run faster.
Each run writes its wall time per step to `tables/stage_times.csv`.

## License and citation

The license and the citation follow after the review.
The SWaT dataset remains under the iTrust license.
