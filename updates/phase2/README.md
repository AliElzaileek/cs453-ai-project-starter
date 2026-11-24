# CS453 Project Phase 2 v1.0 - Knowledge and Uncertainty

Begin after the guided Lab 08 and Lab 09 cores. Continue your SAME project and SAME private repository. Do not use the template button again and do not replace your completed project.ipynb.

## Get the update

1. Commit your current Phase 1 work and record the commit link.
2. Download [phase2_reasoning_STARTER.ipynb](phase2_reasoning_STARTER.ipynb) from this folder. Use the file's Raw/Download control to obtain the notebook, not the GitHub page HTML.
3. Upload it to the root of your EXISTING private repository as `phase2_reasoning.ipynb`.
4. Open that new notebook in Colab. Copy only your OWN Phase 1 graph/setup and needed search functions into its first code cell. It must run independently; two Colab notebooks do not share variables.
5. Follow Parts A-E, update your README with run steps for both notebooks, and commit progress.
6. Restart/run-all, verify the committed version in a fresh Colab session, and submit your repository URL + NEW final commit URL in the Phase 2 Classroom assignment. The professor announces the deadline and assessment allocation. No new repository, pull request or merge is required.

A repository created from a template does not automatically receive template changes. For later corrections, read the change note and copy only the identified new instructions/cells; never replace your working notebook wholesale.

## What to implement

**Part B - Knowledge:** 3-5 positive AND rules as data, a forward-chaining engine (adapt the lab with citation), at least one two-step inference and a chronological explanation trace. Use the conclusion to change an actual decision: proceed, replan, postpone or request permission. Show normal, confirmed-restriction and missing-observation scenarios. Missing is unknown, not false; use explicit facts and avoid contradictory statuses.

**Parts C-D - Uncertainty:** define the event as one modeled extra mission delay. Use a single noisy alert, with toy prior .10, hit rate .80 and false-alarm rate .20. Implement Bayes and expected time. For a known-permitted mission, compare proceed = route moves + posterior*6 against verify_first = route moves +1. The toy verification action resolves this one modeled delay before starting. Change only the prior to .01 and show the action changes. Do not override known restrictions, treat an alert as a confirmed closure, or put probability into the old A* heuristic.

Use one existing chosen project:

| Choice | Facts/rule outcome | Noisy event |
|---|---|---|
| Delivery | Confirmed corridor closure -> replan on a copied graph | Extra mission delay |
| Cleaning | Confirmed room occupancy -> postpone | Extra mission delay |
| Retrieval | Confirmed access restriction -> request permission | Extra mission delay |

A positive permission observation may allow proceeding; a missing one requires checking. The numeric uncertainty exercise uses the same small action-cost model for all three choices so the workload is comparable. If no legal route exists, report no route instead of pretending the mission takes zero time. An already completed task needs no new action.

## Evidence and workload

Show runnable demonstrations and short explanations within the notebook, with printed rule traces, posterior values, expected times and chosen actions. There is no separate ten-case table, long results report, Day 7 checkpoint or restoration of old deleted Tasks 3/7/8/9. Plan about 4-6 hours after the two guided lab cores; the instructor adjusts for actual class progress. Phase 2 contributes to the existing final project rather than adding an unannounced assessment.

## Study references

- [Easy Lab 08](../../references/expert-systems-easy.ipynb): five small code cells, original lecture cases, forward chaining.
- [Easy Lab 09](../../references/uncertainty-easy.ipynb): four small code cells, lecture detector counts, Bayes and action choice.

These are complete teaching references, not completed Phase 2 submissions. Cite adaptations and explain your own work. No external packages, GPU, API, new dataset or hidden runtime state is needed. Teacher notebooks and project solutions are not public attachments.
