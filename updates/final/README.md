# Final Phase - Integrate, Evaluate and Explain (v1.3 draft)

> **Status: DRAFT, not yet released.** Start only when the professor announces this stage in Google Classroom. Deadlines and marks are announced there, not in this file.

This is the last stage. Keep the same student ID and automatically generated Phase 3 data version; no new allocation is required. Keep your Phase 1 map variant unchanged. You bring your search code (Phase 1) and your delay classifier (Phase 3) together, test the whole system and explain it. Allow about 6-8 hours. You keep your own map, your own variant and your own classifier.

## What the system does

For a mission, your agent plans a route with A*, counts its moves, and shows an **advisory delay warning** from your Phase 3 classifier next to the route. The warning never changes the route and never overrides a restriction.

## Acceptance criteria

- **F-1 Integration:** shown for three missions on your map: one predicted delayed, one not, one with no route using the temporary disconnected-goal fixture described in the notebook.
- **F-2 Tests:** at least ten tests as a table (name, expected, actual, pass/fail), with expected values written first. They must include: start equals goal; unreachable goal; invalid location; a closed-road case from your variant; an already-completed task; repeated service; and at least four more. Both BFS and A* are covered.
- **F-3 BFS against A*:** at least eight different start-goal pairs on your own map, the same pairs for both, with cost and expanded nodes, and an explanation of up to two differing pairs and one equal pair if present; otherwise explain honestly why those cases do not occur.
- **F-4 Learned warning:** your Phase 3 baseline and provisional classifier VALIDATION correct counts and accuracy restated in one table. Validation guided the choice; this is not a final test result. Test data remain reserved. No recall or confusion matrix is required.
- **F-5 Failures and limits:** three real failures (input, what happened, why, a possible fix); a limitations paragraph; a short responsible-use note.
- **F-6 Reproducibility:** README for all notebooks with exact run steps; fresh restart and run-all works; sources and AI help disclosed; at least four real commits over time (or four dated progress snapshots under the technical fallback); final commit URL or fallback file submitted.
- **F-7 Demo (3-5 minutes):** one mission from input to route to warning, then the BFS-against-A* table.
- **F-8 Oral (8-10 minutes):** you explain one function, one result and one failure, then make a small live change after predicting its outcome (for example setting `h = 0`, closing another road, or changing k). If you cannot explain your code or make the change, the oral explanation is capped at 2 of its 5 points.

## How this is marked

The final project is worth 40 points (professor confirms the allocation in Classroom). The planned map: Problem and plan 3, Working baseline 5, Improved AI method 10, Testing and comparison 7, Error analysis and limitations 4, Code quality and reproducibility 3, Demonstration 3, Individual oral explanation 5. Evidence for these comes from all phases; this stage supplies the testing, comparison, error analysis, demonstration and oral evidence.

## Get the notebook into your existing repository

1. Download [final_STARTER.ipynb](final_STARTER.ipynb) (open the file and use **Download raw file**), open it in Colab through the Upload tab, and complete it.
2. Save it as **final_project.ipynb** in your own private repository beside your earlier notebooks (Colab: Save a copy in GitHub, or download it and use GitHub **Add file > Upload files**).
3. Update README, verify a fresh restart and run all, and submit your repository URL and **new final commit URL** in Google Classroom. Keep `AliElzaileek` invited and select Turn in.

**If GitHub does not work for you:** upload the completed `.ipynb` to Classroom and share a Colab link privately with the professor's announced Google account (Viewer). Do not make it public. There is no penalty for the GitHub technical failure; the same work and explanation criteria apply. Include dated progress evidence if GitHub history is unavailable.

## Rules

Individual work; do not share code, outputs or screenshots. AI assistants may explain and review; disclose the tool, the help and how you checked it. Do not use the test labels to choose anything. No physical robot, website, paid API or GPU is needed.
