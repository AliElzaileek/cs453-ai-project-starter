# Phase 3 mission data — Lab 11-aligned workflow

The four existing synthetic versions A–D and their CSVs are unchanged: 603 raw rows, 600 unique mission IDs, three exact duplicates; fixed stratified 360 training / 120 validation / 120 reserved test IDs. Version seeds are 45330/45340/45350/45360, with split seed = data seed + 1.

Inputs are route_moves (planned moves), workload_count (waiting tasks), service_effort (pre-mission estimate 1–5), busy_period (yes/no). mission_id is an identifier; delayed is the recorded yes/no target. Neither enters X. These are generic synthetic scenarios, not actual simulator logs or evidence of real-world reliability.

Planned duration = route_moves + service_effort. Actual duration = max(0, planned + .30*workload + 1.5*busy + Gaussian noise SD 1.0), rounded to two decimals. Delayed means actual > planned + 2 toy units. Preserve recorded labels; do not reconstruct them. The older Phase 2 data used 100 missions and noise SD 2.0; its completed work remains unchanged.

Distinct training missions contain five missing route counts, five negative workload counts, five missing effort estimates and five inconsistent busy formats. Duplicates repeat two faulty records, so raw row counts can show six missing routes/negative workloads. Fixed cleaning leaves five unknowns in each numeric column among development rows. SimpleImputer learns replacement medians from TRAINING only inside each pipeline, exactly as in Lab 11. KNN then uses MinMaxScaler fitted on those imputed training features; trees are not scaled.

Only training and validation rows are prepared/used for development. Test IDs are counted for split integrity; test features, labels, predictions and scores are not constructed or used. The source CSV contains all rows, so this is a teaching protocol, not access control. Editing test values must not affect development results. Repeated validation experiments can also weaken development evidence: use only the four prescribed candidates.

The notebook embeds byte-identical CSV copies. Uploaded copies with matching names take precedence. Do not substitute another file or mix versions. No metric beyond accuracy and correct counts, extra parameter search, test evaluation or new data collection is required. Any later independent test evaluation requires a separate teaching/release decision; already-viewed old test scores cannot become unseen again.
