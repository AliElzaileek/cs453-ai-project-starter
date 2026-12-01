# Mission dataset notes

Instructor-generated toy data for teaching. These are not real measurements, student simulator logs or evidence of real-world performance. Use the same data for delivery, cleaning and retrieval; explain the meaning of service effort for your chosen story. A zero-move mission can still require a service action.

| Field | Meaning |
|---|---|
| mission_id | Unique mission identifier, not a prediction input |
| route_moves | Planned route moves, 0–7 in generated clean records |
| workload_count | Existing waiting tasks, 0–8 in generated clean records |
| service_effort | Pre-mission service estimate on a toy 1–5 scale |
| busy_period | Known schedule category: yes/no |
| delayed | Recorded yes/no outcome, never a prediction input |

Generation seed: 45320. Each unique record samples route, workload, effort and busy status. Planned duration equals route moves + service effort. Actual duration is max(0, planned + 0.30 × workload + 1.5 × busy + Gaussian noise with mean 0 and standard deviation 2), rounded to two decimals. Delayed means actual duration exceeds planned duration by more than 2 toy time units. Actual duration and its components as outcomes are not supplied as input features. This formula describes synthetic provenance; students must preserve observed labels, not reconstruct them or build a rule classifier.

The raw CSV has 101 rows, including one exact duplicate, representing 100 missions. Deliberate issues: one missing route count, one negative workload count, one missing effort estimate, and one busy category with uppercase/spaces. After the fixed cleaning rules there are 100 rows, with one missing value in each numeric feature. Keep these unknowns missing. Conflicting mission IDs require source verification rather than arbitrary deletion.

The provided manifest assigns each ID exactly once using seed 45321 and a stratified fixed allocation: 70 training, 15 validation, 15 test. Both labels appear in every partition. The instructor fixed the allocation before release. Students use training examples for exploration and decisions; validation supports future development, test supports future final evaluation. Do not choose a split based on its results. Fixed schema cleaning can apply to all partitions; any future learned imputation/scaling statistics must be fitted on training data only.

No imputation, encoding, model fitting, scoring, external datasets, GPU or paid API is required. The notebook embeds byte-equivalent copies of both public CSVs for a simple Colab fallback. If uploaded CSVs are present, setup reads them first; do not mix versions or substitute other data.
