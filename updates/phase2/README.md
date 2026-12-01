# Phase 2 — Prepare Mission Data (v2.0)

This replaces the earlier rules/Bayes Phase 2. Complete this stage after **Lab 10: Machine Learning Foundations**. Keep your Phase 1 project, chosen story and private repository. The original two-week schedule describes Phase 1; the professor announces the Phase 2 deadline and assessment arrangements in Google Classroom.

## Your task

Prepare supplied synthetic mission records for a future delay classifier. Use the same delivery, cleaning or retrieval story as Phase 1. You do not need to collect data or change your map. All choices use the same small dataset and requirements. Allow approximately 2–3 hours after the lab, with extra time if you need to review pandas.

1. Explain the prediction question: predict a mission's recorded delay from information known before execution. Identify four inputs, the label and the identifier.
2. Inspect training examples, columns, missing measurements and exact duplicates.
3. Complete `prepare_data`: work on a copy, remove exact duplicates, reject conflicting IDs, normalize busy-period formatting and replace invalid numeric measurements with missing values. Do not guess missing values or labels.
4. Run the supplied split helper. Keep 70 training, 15 validation and 15 test missions with no shared IDs. Do not change the supplied split.
5. Draw one clearly labelled chart using training data only and explain it in 2–3 sentences.
6. Answer the short questions, disclose sources/help, update your README and verify a fresh run.

No classifier, accuracy score, rules engine, Bayes calculation, long report, separate test table or Day 7 checkpoint is required for this replacement stage. Later model-training work will reuse the fixed split after the classification lab.

## Get the update into your existing repository

Template-created repositories do **not** receive this update automatically. Do not create another repository or use Sync Fork.

1. Download [phase2_data_STARTER.ipynb](phase2_data_STARTER.ipynb) (open the file and use **Download raw file**).
2. Open it through Colab's Upload tab. Rename your working copy **phase2_data.ipynb**, enter your name/ID and Phase 1 commit URL, and complete it.
3. The notebook includes an identical embedded copy of both CSV files, so it works without extra uploads. If using CSV files explicitly, use only the supplied [mission records](data/mission_records_raw.csv) and [split manifest](data/mission_split_manifest.csv); upload both into the Colab session or its `data/` folder before running setup. Colab uploads disappear when the runtime resets.
4. Save the completed notebook to your **own private repository**, beside `project.ipynb`, using Colab's Save a copy in GitHub, or download the notebook and use GitHub **Add file → Upload files**. Drive autosave does not commit to GitHub. Include the CSVs under `data/` if your instructions rely on external files; otherwise document the embedded fallback.
5. Update README with both notebook names and exact run steps. Reopen the committed notebook in a fresh Colab session and run all cells. An untouched starter printing PENDING messages is incomplete.
6. Submit your existing repository URL and **new final commit URL** in the Google Classroom assignment. Keep professor `AliElzaileek` invited and select Turn in.

Keep `project.ipynb` and its original submitted commit. You do not need to complete `phase2_reasoning.ipynb` for this replacement assignment. If you already worked on it, retain that work and its history; follow the professor's Classroom announcement about credit and deadlines.

## Acceptance criteria

- Individual work, identity and the same Phase 1 project recorded.
- Prediction task explained; mission_id and delayed excluded from the four pre-mission inputs.
- Training examples inspected and one correction explained.
- Prepared copy contains 100 unique missions; raw data remain unchanged; the three unknown/invalid measurements remain missing.
- Fixed 70/15/15 split prints with no ID overlap; held-out labels are not used to choose features or charts.
- One training-only chart with readable title/axes and a short interpretation acknowledging synthetic data.
- Short questions, sources/help disclosure and README completed.
- Notebook runs after a fresh restart; final code and visible outputs saved in the same private repository; repository and final commit submitted.

Use [data notes](DATA_NOTES.md) and the [Lab 10 study notebook](../../references/ml-foundations.ipynb). This assignment is data preparation; the study notebook uses a different email dataset to teach the techniques.
