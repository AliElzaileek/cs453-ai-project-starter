# Large mission dataset notes (Phase 3)

Instructor-generated toy data for teaching. They are not real measurements, student simulator logs or evidence of real-world performance.

| Field | Meaning |
|---|---|
| mission_id | Unique identifier (N0001-N0600), not a prediction input |
| route_moves | Planned route moves, 0-7 in generated clean records |
| workload_count | Existing waiting tasks, 0-8 in generated clean records |
| service_effort | Pre-mission service estimate on a toy 1-5 scale |
| busy_period | Known schedule category: yes/no |
| delayed | Recorded yes/no outcome, never a prediction input |

There are four versions (A-D), each a separate generated file with its own seeds (data seed 45330 / 45340 / 45350 / 45360; split seed = data seed + 1). Each has 600 distinct missions and a fixed stratified split: 360 training, 120 validation, 120 test, with both labels in every partition.

Generation follows the Phase 2 rule with one change. Planned duration = route moves + service effort. Actual duration = max(0, planned + 0.30 x workload + 1.5 x busy + Gaussian noise), rounded to two decimals, and **the noise standard deviation is 1.0 (it was 2.0 in Phase 2)**. Delayed means actual duration exceeds planned duration by more than 2 toy units. About 40% of missions are delayed, so the majority label is "no". Actual duration is never supplied. Students must not try to reconstruct labels from this description.

The larger sample makes comparison less unstable, and lower noise makes this teaching task easier. Under the Phase 2 generating distribution, the best expected accuracy from complete inputs is about 66.4%, versus a population majority baseline of about 55%; these are expectations, not limits on a particular sample score. Fifteen missions can show a difference but provide a coarse, uncertain estimate. With noise 1.0 the best expected accuracy is about 77.1%, versus about 58% for majority prediction. These are not required student scores. A few percentage points on 120 missions may reflect sampling variation; there is no universal significance cutoff for the difference between two models.

Each raw file has 603 rows: 600 missions plus three exact duplicates. Deliberate issues sit in training records only, counted over distinct missions: 5 missing route counts, 5 negative workload counts, 5 missing effort values, 5 inconsistent busy-period formats (the duplicate rows repeat two faulty records, so raw row counts can show 6). After the fixed Phase 2 cleaning there are 600 rows with 5 missing values in each numeric column. Missing values stay missing until the training-only median step of Phase 3. Conflicting IDs would need source verification and do not occur.

The notebook embeds identical copies of the CSV files; if uploaded copies with the same names exist they are read first. Do not mix versions or substitute other data.
