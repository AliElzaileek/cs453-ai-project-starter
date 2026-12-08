# Phase 3 changelog

## Workbook simplification

- Removed notebook Section 8 (Explain, disclose and submit), its extra written questions and duplicated checklist. Required notebook work now ends at Section 7.
- Kept the test-scoring task in Section 7 and the general save/submission workflow in README.
- Removed the written-question acceptance criterion; reproducibility/submission is now P3-7.

## v1.2 draft - Variants generated from student IDs

- Students enter their own official ID in the notebook; the deterministic helper generates the data version, model and starting setting. Leading zeros remain significant. No individual allocation from the professor is needed.
- Uses the same SHA-256 mapping as the previous instructor allocation script, preserving any already-issued assignment for the same exact ID.
- Existing students download the refreshed starter, copy the supplied Section 0 generator into their existing phase3_classifier.ipynb, enter their ID and rerun it. Keep completed work and their earlier notebooks/commits; do not overwrite their solution with the whole blank starter.

## v1.1 draft - Reviewed classifier stage

- Resolves review findings: safe pending-ID execution, explicit dataset transition, fixed three-setting scope, corrected statistical wording and private submission fallback.
- Adds `phase3_classifier_STARTER.ipynb` (saved by students as `phase3_classifier.ipynb`), four 600-mission dataset versions A-D with fixed 360/120/120 manifests, and data notes.
- Reuses the Phase 2 preparation step; includes a clearly labelled fallback function for students whose Phase 2 function does not run.
- Phase 1 and Phase 2 notebooks, projects and commits are unchanged.
- Existing template copies do not update automatically; follow README to add the notebook to the same private repository.
- No marks or deadlines are assigned in the repository; the professor announces them in Classroom.
