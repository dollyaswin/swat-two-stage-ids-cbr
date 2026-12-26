# Data

The experiments use two datasets:

- **SWaT** (Secure Water Treatment), version A1 (December 2015): the main dataset.
- **HAI 22.04** (HIL-based Augmented ICS): the second dataset.

This repository does not contain the sensor data of either dataset.
The attack lists of both datasets are part of this repository (`data/`).

## Working directory

Place the files in the dataset folder of the working directory:

```
/content/drive/MyDrive/RSBP/
└── dataset/
    ├── merged.csv                      # SWaT
    ├── swat_attack_list.csv            # SWaT, copy of data/swat_attack_list.csv
    └── hai-22.04/
        ├── test1.csv … test4.csv       # HAI 22.04 (downloaded by the HAI Stage 1 notebook)
        └── hai_22.04_attack_list.csv   # HAI 22.04, copy of data/hai_22.04_attack_list.csv
```

---

## SWaT

### Source

iTrust, Singapore University of Technology and Design, provides the dataset upon request:
https://itrust.sutd.edu.sg/itrust-labs_datasets/

The reported runs use `merged.csv` from the Kaggle copy of the dataset:
https://www.kaggle.com/datasets/vishala28/swat-dataset-secure-water-treatment-system

The iTrust license does not allow redistribution.

The attack list (`data/swat_attack_list.csv`) is based on the attack table in Goh et al. (2016):
J. Goh, S. Adepu, K. N. Junejo and A. Mathur, "A dataset to support research in the design of secure water treatment systems," CRITIS 2016.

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

### Data selection

The reported runs use `data_source = "attack_period"`.
This setting keeps the rows from `2015-12-28 10:00:00` onward.
All 51 sensors are complete in this period.
Stage 1 links each attack row to a scenario through the `start` and `end` columns.
Attack rows of one scenario that are less than 10 s apart form one event.

### Integrity check

The reported runs used these files:

| File | SHA-256 |
|---|---|
| `merged.csv` | `5472928b8faf51430f4490628c6fe99487d58d5826a41460ab26aee69dde22a4` |
| `swat_attack_list.csv` | `b39eae72edd00745ce52bc1662b6e53fa3aa6031d3082c9a910e2e5eab119d15` |

---

## HAI 22.04

### Source

HAI 22.04 is published on GitHub:
https://github.com/icsdataset/hai

The files are in the folder `hai-22.04/` of that repository.
The repository stores the data files with Git LFS.
HAI 22.04 remains under the license of its publisher; see the repository above.

### Files used

The pipeline uses the four files with attacks:

| File | Rows | Attack rows | Start | End |
|---|---|---|---|---|
| `test1.csv` | 86,400 | 885 | 2021-07-10 00:00:01 | 2021-07-11 00:00:00 |
| `test2.csv` | 82,800 | 2,881 | 2021-07-13 16:00:01 | 2021-07-14 15:00:00 |
| `test3.csv` | 62,400 | 3,841 | 2021-07-14 17:40:01 | 2021-07-15 11:00:00 |
| `test4.csv` | 129,600 | 4,423 | 2021-07-15 12:00:01 | 2021-07-17 00:00:00 |

The files `train1.csv` to `train6.csv` hold Normal operation only.
The reported runs do not use them (`data_source = "test_files"`).

Each file has one row per second and 88 columns:

- `timestamp`
- 86 sensor and actuator tags of the four processes P1 (boiler), P2 (turbine), P3 (water treatment) and P4 (hardware-in-the-loop power simulation)
- `Attack` (0 = Normal, 1 = attack)

### Download

The HAI Stage 1 notebook downloads the files into `dataset/hai-22.04/`.
`download_files` in `CONFIG` sets which files it downloads:

| Value | Files |
|---|---|
| `"all"` | `test1`–`test4` and `train1`–`train6` (about 770 MB) |
| `"used"` | only the files of `data_source` (`test1`–`test4`, about 205 MB) |
| `"none"` | no download; the files must already be in the folder |

A file downloaded from GitHub without Git LFS is a small text pointer instead of the data.
The notebook detects such a pointer, downloads the real file from the LFS server, and checks its SHA-256 hash and size against the pointer.
The table `data_download` of the run lists each file and the result of this check.

### Loading rules

Stage 1 detects the column separator of each file.
Stage 1 sorts the rows of each file by time and joins the files in time order.
Stage 1 stops if two files overlap in time.
Stage 1 removes identical duplicate timestamps and stops if one timestamp occurs with different values.
Stage 1 removes a tag that is empty in part of the data as a column, never as rows.
The HAI files start in steady operation, so no rows are dropped at the start of a file (`startup_drop_s = 0`).

### hai_22.04_attack_list.csv

`hai_22.04_attack_list.csv` lists the 58 attacks of the four test files.
`data/build_hai_attack_list.py` builds the file:

- the attack intervals come from the summary files of HAI 22.04 (`hai-22.04/summary/`);
- the attack primitives, the controllers and the targets come from the attack table of the HAI technical documentation.

The column `note` lists the corrections of obvious transcription errors in that table.
Each attack is one scenario.

Stage 1 requires these columns:

| Column | Content |
|---|---|
| `scenario_id` | Scenario number (1–58) |
| `attack_id` | Attack number in the HAI documentation (`A101` … ) |
| `start`, `end` | Start time and end time of the attack |
| `targets` | Attacked tags |
| `attack_type` | Attack type (actuator manipulation, setpoint manipulation, manipulation + sensor spoofing, combined) |
| `stages` | Attacked processes |
| `primitive_kind` | Single attack primitive or combined primitives |
| `duration_class` | Duration class of the attack |

The file also has these columns:

| Column | Content |
|---|---|
| `file`, `index_in_file` | Test file of the attack and its number in the summary file |
| `duration_s` | Duration from the summary file |
| `primitives`, `primitives_n` | Attack primitives (`AP01` … `AP39`) and their number |
| `controllers` | Attacked control loops (for example `P1-PC-CO1`) |
| `intent_met` | Not given for HAI 22.04 (`n/a`) |
| `note` | Corrections of the documentation |

Stage 2 run B uses the control loop in `controllers` as the class label (`label_level = "loop"`).
Each Stage 1 run copies the attack list to `<run folder>/inputs/`.

### Expected counts

Stage 1 reports these counts for the files of the reported runs (`tables/data_ledger.csv`, `tables/attack_link_check.csv`):

| Item | Value |
|---|---|
| Files | 4 |
| Raw rows | 361,200 |
| Tags | 86 |
| Identical duplicate timestamps removed | 0 |
| Tags removed as columns | 0 |
| Rows used | 361,200 |
| Attack rows | 12,030 |
| Attack rows outside every attack interval | 0 |
| Attack events | 58 |
| Attacks present | 58 |
| Listed targets that are not tags of the data | none |

Other counts mean different input files.

### Data selection

The reported runs use `data_source = "test_files"` and `split_by = "rows"`.
Stage 1 splits the joined rows chronologically: the first 80% for training and the last 20% for testing, with a gap of 600 rows.
The split puts 45 attacks in the training part and 13 attacks in the test part.
Attack rows of one attack that are less than 10 s apart form one event.

### Integrity check

The reported runs used these files:

| File | SHA-256 |
|---|---|
| `test1.csv` | `19627f5dac40c3a5039e7468cfd6c6e4ccd37a85055671e8c349b6bce5f50ed1` |
| `test2.csv` | `b2ba5d6665deee1c86870a3970417b51a3e640a2cc18b9f8de2d6d8a21979923` |
| `test3.csv` | `f253f1c78a4a4654d843f8f670a24caa7a72ac91e4418b4505009822b3c55940` |
| `test4.csv` | `2d2e99ed3364d75d27ab84f0a6523496f7295decf363c90b8a1b9b84e1070376` |
| `hai_22.04_attack_list.csv` | `57296911349e704d465a042a451662625019675f086f2d7f73c0c388f2faf8c9` |

---

## Checking the files

Compute the hash of a file with `sha256sum <file>`.
A different hash means a different file.

Stage 1 computes the SHA-256 hash of each input file and of the attack list.
Stage 1 writes these hashes to `repro_log.json`.
Stage 1 also writes a fingerprint of the processed dataset to the shared dataset folder.
Stage 2 uses this fingerprint to find a matching Stage 1 run.
A different input file gives a different hash and a different fingerprint.

## Derived data

Stage 1 writes the processed dataset of each dataset to the working directory:

| Dataset | File |
|---|---|
| SWaT | `WORKDIR/shared_dataset_attack_period/dataset.parquet` |
| HAI 22.04 | `WORKDIR/shared_dataset_hai_test_files/dataset.parquet` |

Stage 2 and the post-hoc tests read these files.
These files are derived from the sensor data and are therefore not part of the repository.
