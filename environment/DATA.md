# Data

## Source

The experiments use the Secure Water Treatment (SWaT) dataset, version A1 (December 2015).
iTrust, Singapore University of Technology and Design, provides the dataset upon request:
https://itrust.sutd.edu.sg/itrust-labs_datasets/

The reported runs use `merged.csv` from the Kaggle copy of the dataset:
https://www.kaggle.com/datasets/vishala28/swat-dataset-secure-water-treatment-system

This repository does not contain the sensor data.
The iTrust license does not allow redistribution.

The attack list (`data/swat_attack_list.csv`) is part of this repository.
The attack list is based on the attack table in Goh et al. (2016):
J. Goh, S. Adepu, K. N. Junejo and A. Mathur, "A dataset to support research in the design of secure water treatment systems," CRITIS 2016.

## Expected files

Place `merged.csv` in the dataset folder of the working directory.
Copy `data/swat_attack_list.csv` from this repository to the same folder:

```
/content/drive/MyDrive/RSBP/
└── dataset/
    ├── merged.csv
    └── swat_attack_list.csv
```

### merged.csv

`merged.csv` is the file `merged.csv` from the Kaggle dataset above.
Use the file without changes.
The file joins the SWaT Normal records and the SWaT Attack records.
The file has one row per second.
The file has these columns:

- `Timestamp`
- 51 sensor and actuator columns (`FIT101` … `P603`)
- `Normal/Attack`

Stage 1 accepts three timestamp formats:
`%d/%m/%Y %I:%M:%S %p`, `%Y-%m-%d %H:%M:%S` and `%d/%m/%Y %H:%M:%S`.
Stage 1 strips spaces from column names.
Stage 1 normalises the label `A ttack` to `Attack`.
Stage 1 removes identical duplicate timestamps.
Stage 1 stops if one timestamp occurs with different values.

### swat_attack_list.csv

`swat_attack_list.csv` lists the attack scenarios of the SWaT Attack file.
Stage 1 requires these columns:

| Column | Content |
|---|---|
| `scenario_id` | Scenario number |
| `attack_id` | Attack number in the iTrust attack list |
| `start`, `end` | Start time and end time of the scenario |
| `targets` | Attacked sensors or actuators |
| `attack_type` | Attack type |
| `stages` | Attacked process stages |
| `intent_met` | Whether the attack reached its intent |

The file also has columns that Stage 1 does not read:

| Column | Content |
|---|---|
| `n_rows`, `n_blocks`, `duration_s` | Attack rows, row blocks and duration of the scenario in the data |
| `gap_from_prev_s` | Time since the end of the previous scenario |
| `description`, `impact` | Description and impact from Goh et al. (2016) |
| `target_types`, `n_targets` | Type and number of the targets |
| `targets_missing_in_dataset` | Targets without a column in the data |
| `targets_dropped_in_v6` | Targets removed as columns in an earlier notebook version |
| `stage1_test_event` | Number of the scenario in the Stage 1 test period |

Each Stage 1 run copies the attack list to `<run folder>/inputs/`.
The SHA-256 hash of the attack list used in the reported runs is:

```
b39eae72edd00745ce52bc1662b6e53fa3aa6031d3082c9a910e2e5eab119d15
```

### Expected counts

Stage 1 reports these counts for the file of the reported runs (`tables/data_ledger.csv`):

| Item | Value |
|---|---|
| Raw rows | 1,441,719 |
| Raw columns | 53 |
| Column names with spaces | 8 |
| Identical duplicate timestamps removed | 495,000 |
| Rows before `attack_period_start` removed | 496,800 |
| Rows used | 449,919 |
| Sensors used | 51 |
| Attack rows | 54,621 |
| Attack events | 36 |
| Scenarios present | 34 |

Other counts mean a different input file.

## Data selection

The reported runs use `data_source = "attack_period"`.
This setting keeps the rows from `2015-12-28 10:00:00` onward.
All 51 sensors are complete in this period.
Stage 1 links each attack row to a scenario through the `start` and `end` columns.
Attack rows of one scenario that are less than 10 s apart form one event.

## Integrity check

The reported runs used these files:

| File | SHA-256 |
|---|---|
| `merged.csv` | `5472928b8faf51430f4490628c6fe99487d58d5826a41460ab26aee69dde22a4` |
| `swat_attack_list.csv` | `b39eae72edd00745ce52bc1662b6e53fa3aa6031d3082c9a910e2e5eab119d15` |

Compute the hash of a downloaded file with `sha256sum merged.csv`.
A different hash means a different file.

Stage 1 computes the SHA-256 hash of `merged.csv` and of `swat_attack_list.csv`.
Stage 1 writes both hashes to `repro_log.json`.
Stage 1 also writes a fingerprint of the processed dataset to `shared_dataset_attack_period/`.
Stage 2 uses this fingerprint to find a matching Stage 1 run.
A different input file gives a different hash and a different fingerprint.

## Derived data

Stage 1 writes the processed dataset to `WORKDIR/shared_dataset_attack_period/dataset.parquet`.
Stage 2 reads this file.
This file is derived from SWaT and is therefore not part of the repository.
