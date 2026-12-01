# Synthetic email data for CS453 Lab 10

## Source and purpose

Created by the instructor's lab-authoring script for classroom use; no real email, people or personal records are used. The six-row warm-up table follows Lecture 8 and is separate from the main dataset. This material teaches table/schema/split concepts; it does not demonstrate real-world spam detection.

## Columns

| Column | Meaning / allowed values | Role |
|---|---|---|
| email_id | E001-E100; unique per email after exact-copy removal | Identifier; exclude from X |
| links | Nonnegative integer, or missing | Feature available before prediction |
| urgent | yes/no | Feature |
| known_sender | yes/no | Feature |
| length_words | Positive integer for this nonempty-email schema, or missing | Feature |
| spam | yes/no recorded category | Label y; exclude from X |

## How it was generated

Python's seeded random generator uses data seed 45308. There are 100 unique IDs with 50 recorded yes labels and 50 no labels. Labels were assigned for the toy exercise; features were drawn from overlapping ranges/probabilities conditional on the assigned label. They are not perfectly separating rules. This design is artificial and not a prevalence estimate. IDs are arbitrary record names, not predictive inputs.

A separate seed, 45309, fixes partition membership within each label group. Counts are 70 training, 15 validation and 15 test. The training labels are 35/35; held-out examples are reserved for later evaluation rather than feature/parameter choice. Do not regenerate a split to get a better score.

## Deliberate raw-data issues

The raw CSV has 101 rows: one exact repeated record, an unknown link count, a negative link count, an unknown message length and inconsistent case/whitespace in two yes/no fields. These injected feature issues occur in training IDs so the core can inspect them without exploring held-out labels. The instructor retains the exact issue map privately.

Remove fully identical copies. If the same ID has conflicting records, stop for source verification. Normalize fixed yes/no spelling. A negative link count becomes missing; it does not become zero or its absolute value. Missing features remain missing in the core. All supplied labels are retained; do not infer new labels from an assumed rule.

After the demonstrated preparation there are 100 unique rows, two missing link values and one missing message length. Missing-value filling is optional follow-up: fit a statistic on training data only, then reuse it unchanged for other partitions. A filled value is an estimate, not a recovered observation.

## Loading and reproducibility

Both notebooks first look for `data/emails_raw.csv` / `data/split_manifest.csv`, then filenames in the working directory, then identical embedded CSV text. The fallback contains the same raw data and manifest, not the private source measurements. It permits fresh Colab execution without uploads, downloads or account linking.

No model, accuracy score, fairness result or calibration claim is provided by this lab. One training-label chart is descriptive only.
