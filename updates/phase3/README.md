# Phase 3 — Build a Mission Delay Predictor (v2.1 draft)

> **Status: DRAFT, not yet released.** Start only when the professor announces this stage in Google Classroom. Deadlines and marks are announced there, not in this file.

Your agent can plan a route. Can it also warn when a mission might be delayed? Build an advisory predictor using the classification and Python tools already covered in the course. Keep your Phase 1 project, Phase 2 notebook and existing private repository. Allow about 3–4 hours.

## Your task

1. Enter your official student ID as quoted text, preserving leading zeros. It selects data version A–D. Use the supplied 600-mission file and fixed manifest: 360 training, 120 validation and 120 reserved test IDs. Everyone compares the four candidates below; your ID selects data only.
2. Reuse your Phase 2 preparation function, or cite the supplied fallback. Use the supplied encoding to form X from route_moves, workload_count, service_effort and busy_period. The recorded answer y is delayed. Keep mission_id, scenario names and delayed out of X. Preparation learns medians/ranges from training data only.
3. Implement a constant-no DummyClassifier baseline, then build and fit a depth-1 decision tree and K=5 KNN. Use Pipeline and SimpleImputer(strategy="median") for both; include MinMaxScaler for KNN, with uniform votes and brute-force lookup. Use random_state=SEED for trees. Report validation accuracy and run the supplied tree/neighbour inspection.
4. Construct your own candidates dictionary, in this order: Tree depth=1, Tree depth=3, KNN K=1, KNN K=5. Reuse your two initial pipelines and construct the other two with the same preparation. Write one loop that reports training/validation correct counts and accuracy on the same rows. Choose the highest validation accuracy, keeping the first listed candidate on a tie; retain selected_name and the fitted selected_model.
5. Design three named missions that fit your delivery, cleaning or retrieval story. Use route_moves 0–7, workload_count 0–8, service_effort 1–5 and busy_period yes/no; include both busy-period values and at least two workload levels. Encode and predict without refitting. Print the names, inputs and predictions. There are no recorded answers for these missions, so do not calculate accuracy.
6. Choose one mission and change exactly one input. Record an expected yes/no prediction before running the changed case, then print the original/changed inputs, predictions and expectation. Keep the fitted model fixed. An unchanged prediction or an incorrect expectation is acceptable; report the actual behaviour.

Loading, split integrity, feature encoding and inspection helpers are supplied. You write the model pipelines, comparison/selection code and mission experiments. All methods are within the classification material already taught. Use only the four declared candidates; no additional algorithms, metrics or parameter search are required. Test data remain reserved. A good synthetic score is not evidence of real-world reliability, and the warning is advisory.

**Data continuity:** reuse the existing 600-mission data and fixed manifest. Reuse your Phase 2 cleaning function, not its 100-mission file/split. This supersedes the earlier future split-reuse plan; keep completed Phase 2 work intact. No new data collection or simulator is needed.

## Save and submit

Template copies do not update automatically. Use your SAME private repository.

1. Download [phase3_classifier_STARTER.ipynb](phase3_classifier_STARTER.ipynb), open it in Colab, enter your ID and complete it. CSVs are embedded; optional files are under [data/](data).
2. Save as **phase3_classifier.ipynb**, beside project.ipynb and phase2_data.ipynb. Explicitly save to GitHub, or download/upload the file; Drive autosave does not update GitHub.
3. Update README with exact run steps. Restart/run all and save the completed notebook with visible outputs. Submit your repository URL and new final commit URL in Google Classroom; keep AliElzaileek invited and select Turn in. Deadlines and marks are announced there.

**Already started?** Preserve your work/history and adapt your working copy using the refreshed starter. Your ID's data version is unchanged. Everyone now uses the four declared candidates and validation-only selection. Old test scores are not required or assessed; do not use them to choose a new model or later describe previously viewed records as an untouched final evaluation. A later independent test would require fresh arrangements with the professor.

If GitHub fails, upload the completed notebook to Classroom and share Colab privately with the professor's announced Google account (Viewer). No public sharing is required. There is no penalty for the technical failure itself; the same work/explanation criteria apply.

## Acceptance criteria

- **P3-1:** ID-generated data version, correct fixed split counts and separated IDs; reserved test rows unused.
- **P3-2:** Correct preparation and X/y schema; no identifier, scenario name or target leakage; training-only fitted preprocessing.
- **P3-3:** Constant-no baseline and both initial classifier pipelines run; validation results and supplied inspection are visible.
- **P3-4:** Student-written four-candidate dictionary and shared comparison loop; correct counts/accuracy and declared validation selection/tie rule.
- **P3-5:** Three student-designed named missions satisfy the stated ranges/variation; one input-change experiment shows expectation and actual behaviour without retraining or invented accuracy.
- **P3-6:** Fresh run works; notebook outputs, README/run steps, source/help disclosure and submission are complete.

Individual work. Cite course code and the fallback if adapted, and disclose permitted AI assistance and how you checked it. Keep assessment work private. See [data notes](DATA_NOTES.md) for the schema and dataset limits. No additional written-question or checklist section is assigned.
