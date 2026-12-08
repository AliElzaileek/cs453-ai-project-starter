# Phase 3 - Predict Mission Delay (v1.2 draft)

> **Status: DRAFT, not yet released.** Start only when the professor announces this stage in Google Classroom. Deadlines and marks are announced there, not in this file.

Complete this stage after the **Lecture 9 classification lab** and **Lecture 10 (evaluation)**. If you need an API refresher, first run the supplied [classifier warm-up](classifier_warmup.ipynb) with your professor (about 25–30 minutes). Keep your Phase 1 project, your chosen story, your private repository and your Phase 2 notebook. Allow about 4-5 hours.

## Your task

**Dataset update:** earlier Phase 2 instructions anticipated reusing the 100-mission split. This stage supersedes that future plan: use the NEW 600-mission file and its own fixed 360/120/120 manifest. Keep your completed Phase 2 notebook, data and submitted commit unchanged. Reuse your preparation FUNCTION, not its 70/15/15 split or held-out records. There is no need to redo Phase 2.

Use a larger synthetic mission file (600 missions) to train ONE classifier that predicts, before a mission starts, whether it will be delayed. Compare it honestly with a baseline that always guesses the most common label.

1. Enter your **own official student ID** as quoted text in Section 0, preserving leading zeros. Run the supplied generator to obtain your data version A–D, model and starting setting. Keep the generated values and record them in your README. No professor-issued allocation is required; the same ID always gives the same assignment.
2. Reuse your Phase 2 `prepare_data` on the new file. (A fallback version is supplied if yours does not run; cite it.)
3. Use the fixed 360 / 120 / 120 split. No ID may appear twice.
4. Report the **majority baseline** on the validation missions.
5. Fill missing numbers with **training** medians, map `busy_period` to 1/0, and train your assigned model.
6. Compare exactly **three settings** on validation, choose one and explain why.
7. Show **three validation errors** and say why each may have been hard.
8. Score the **test set once**. Report baseline and model on the same test missions.
9. Answer the short questions, disclose sources and help, update your README and verify a fresh run.

No new simulator, no new data collection, no hyperparameter search beyond three settings, no long report. This stage uses scikit-learn.

## Get the notebook into your existing repository

Template-created repositories do not update automatically. Do not create another repository or use Sync Fork.

**Already started Phase 3?** Download the refreshed starter for reference and replace only the old manual value-entry cell in your existing notebook with the supplied Section 0 student-ID generator. Enter your own ID and keep the generated assignment. The mapping matches the earlier allocation for the same exact ID, so keep your completed answers, original map, data and commit history. Do not replace your completed notebook with the whole blank starter.

1. Download [phase3_classifier_STARTER.ipynb](phase3_classifier_STARTER.ipynb) (open the file and use **Download raw file**).
2. Open it through Colab's Upload tab, enter your student ID, run the variant generator and complete the notebook. The data are embedded, so no extra upload is needed. (If you prefer files, the CSVs are in [data/](data); upload the two files of your version.)
3. Save the notebook as **phase3_classifier.ipynb** in your own private repository, beside `project.ipynb` and `phase2_data.ipynb` (Colab: Save a copy in GitHub, or download it and use GitHub **Add file > Upload files**). Drive autosave does not update GitHub.
4. Update README with all three notebook names and exact run steps. Restart and run all in a fresh Colab session.
5. Submit your repository URL and the **new final commit URL** in Google Classroom. Keep professor `AliElzaileek` invited and select Turn in.

**If GitHub does not work for you:** upload the completed `.ipynb` file itself to the Classroom assignment and add a Colab link shared privately with the professor's announced Google account (Viewer). Test that the professor can access it; do not make it public. There is no penalty for the GitHub technical failure; the same work and explanation criteria apply. Tell the professor so the repository link is not expected.

## Acceptance criteria

- **P3-1** Your official ID generates the data/model/starting-setting assignment without manual overrides; the printed assignment is recorded. Your Phase 2 preparation (or the cited fallback) runs on the new file; 600 unique prepared missions; 360 / 120 / 120 printed with no ID overlap.
- **P3-2** Majority baseline reported on validation before any model is fitted.
- **P3-3** Your assigned model is trained with an assigned setting; medians (and any scaling) are fitted on training data only; `mission_id` and `delayed` are not inputs.
- **P3-4** Exactly three settings compared on validation; the final setting is chosen from validation results and explained. The test set is scored once, after the choice.
- **P3-5** Accuracy, recall for the delayed class and a confusion matrix reported for baseline and model on the same missions.
- **P3-6** Three validation errors shown, each with a one-sentence explanation.
- **P3-7** Written answers state that the predicted label is a warning and not a calibrated probability, and that the data are synthetic.
- **P3-8** README updated; notebook runs after a fresh restart; new final commit (or uploaded file) submitted; sources and AI help disclosed.

## Rules

Individual work. You may discuss ideas but not share code, outputs or screenshots. AI assistants may explain and review; disclose the tool, the help and how you checked it. Do not use the test results to change your model, features or setting.
