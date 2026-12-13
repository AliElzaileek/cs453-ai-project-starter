# Phase 3 — Classification following Lab 11 (v2.0 draft)

> **Status: DRAFT, not yet released.** Start only when the professor announces this stage in Google Classroom. Deadlines and marks are announced there, not in this file.

Complete after **Lab 11: Supervised Classification**. Keep your Phase 1 project, Phase 2 notebook and existing private repository. Allow about 3–4 hours, adapting the lab's supplied patterns.

## Scope: the same methods as Lab 11

| Lab 11 | Phase 3 application |
|---|---|
| Synthetic emails | Supplied synthetic mission records |
| Feature inputs X and recorded spam answers y | Four pre-mission inputs X and recorded delayed answers y |
| Constant-no DummyClassifier baseline | Same constant-no baseline on validation |
| Pipeline + SimpleImputer(strategy="median") | Same training-fitted imputation for both classifiers |
| Depth-1/depth-3 trees | Same two tree settings |
| K=1/K=5 KNN with MinMaxScaler | Same K values, uniform votes and brute-force lookup |
| Training and validation correct counts/accuracy | Same comparison and provisional validation choice; first listed wins ties |
| New emails without recorded labels | Three supplied unlabelled mission inputs and one changed input |
| Test examples reserved | Test examples reserved; no predictions or scores on them |

No test evaluation, recall, confusion matrix, three-error report, extra setting search, StandardScaler, manual imputation helpers, or additional written-question/checklist section is required. Tree/neighbour inspection code is supplied as in the lab. Model accuracy need not beat a reference threshold; report the actual results honestly.

## Required work

1. Enter your official student ID as quoted text in Section 0, preserving leading zeros. It automatically selects data version A–D. Everyone now compares BOTH classifiers and the SAME four candidates; the older assigned model and starting setting are withdrawn. Your data version and Phase 1 map remain unchanged for the same ID.
2. Reuse your Phase 2 preparation function, or cite the supplied fallback. The supplied helper separates 360 training / 120 validation / 120 reserved test IDs and prepares only development rows. Do not inspect or use the reserved test measurements/labels.
3. Use the supplied Lab 11-style encoding. Keep mission_id and delayed out of X; match each feature row with its recorded answer in y.
4. Fit the constant-no baseline, then tree depth=1 and KNN K=5 pipelines, using training examples only; print validation correct counts/accuracy. Run the supplied inspection code.
5. Compare exactly Tree depth=1, Tree depth=3, KNN K=1, KNN K=5 in that order, as in Lab 11. Print training/validation correct counts and accuracy. Choose provisionally by validation accuracy and the declared first-listed tie rule; retain the fitted selected_model.
6. Predict the three supplied unlabelled missions with the fitted pipeline and run the supplied single-input-change practice. Do not calculate accuracy for unlabelled examples or fit again.

**Data continuity:** use the existing 600-mission file and its fixed manifest. Reuse your Phase 2 cleaning function, not its 100-mission data/split. This explicitly supersedes the old future split-reuse plan; do not redo or overwrite Phase 2. No new data collection or simulator is needed. The label is an advisory teaching prediction, not a calibrated real-world probability.

## Save and submit

Template copies do not update automatically. Use your SAME private repository; do not create a new repository or Sync Fork.

1. Download [phase3_classifier_STARTER.ipynb](phase3_classifier_STARTER.ipynb), open it in Colab, enter your ID and complete it. Both CSVs are embedded; optional files are under [data/](data).
2. Save as **phase3_classifier.ipynb**, beside project.ipynb and phase2_data.ipynb. Explicitly save to GitHub, or download/upload the completed file; Drive autosave does not update GitHub.
3. Update README with exact run steps. Restart/run all and save the completed notebook and visible outputs. Submit your repository URL and new final commit URL in Google Classroom; keep AliElzaileek invited and select Turn in. Deadlines are announced there.

**Already started?** Keep your old work/history. Use the refreshed notebook as a reference and adapt your working copy to the six tasks above. Your ID's data version is unchanged. Replace the older model assignment/search/test-scoring code with the four Lab 11 candidates and validation-only workflow. Old test scores are not required or assessed; do not use them to choose a new model. The currently reserved records may already have been seen in older work, so do not later claim they are an untouched final evaluation without arranging a fresh independent test with the professor.

If GitHub fails, upload the completed notebook to Classroom and share the Colab link privately with the professor's announced Google account (Viewer). No public sharing is required. There is no penalty for the technical failure itself; the same work/explanation criteria apply.

## Acceptance criteria

- **P3-1:** Your ID generates the data version; supplied split counts and ID separation are correct; the test partition remains unused.
- **P3-2:** X/y use the declared feature schema; preparation matches Phase 2 or cites the fallback; no identifier/target leaks into inputs.
- **P3-3:** Constant-no baseline and both initial classifiers run; imputation/scaling fit on training only; tree/neighbour inspection runs.
- **P3-4:** The exact four Lab 11 candidates are compared on the same validation rows using correct counts and accuracy; provisional selection follows the declared tie rule.
- **P3-5:** New unlabelled predictions and the single-input-change example run without retraining or an invented correctness score.
- **P3-6:** The saved notebook runs from a fresh session; README/run steps, source/help disclosure and submission are complete. No extra short-answer section is assigned.

Individual work. Cite adapted lab code and the fallback if used, and disclose permitted AI assistance and verification. Keep assessment work private. Use [data notes](DATA_NOTES.md) and the [Lab 11 study reference](classifier_warmup.ipynb); the reference uses email data, while your project uses missions.
