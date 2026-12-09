# Competition playbook

Use one competition page and a notebook or script to begin. The templates are optional prompts; add detail only where it changes a decision or makes the work reproducible.

## 1. Frame the problem

- Write a short brief on the competition page; the [brief template](Competition-Brief-Template) can supply useful prompts.
- Identify the prediction target, unit of observation, metric, and whether higher or lower is better.
- Review competition rules, deadlines, allowed data, resource limits, and submission format.
- Set an initial time and compute budget.

**Output:** a brief with uncertainties and a concrete baseline objective.

## 2. Assess the data

- Record source/version, files, row counts, schema, and a data fingerprint where practical.
- Inspect missingness, duplicates, target distribution, and relationships between rows.
- Look for entities, groups, time ordering, and features unavailable at prediction time.
- Compare train/test schemas and distributions without using test labels.

**Output:** a concise assessment and a list of data-quality or leakage concerns.

## 3. Design validation

| Situation | Starting point to assess |
|---|---|
| Rows are plausibly independent | Random splitting; consider stratification for classification. |
| Multiple rows belong to one entity | Keep entities separated between training and validation. |
| Predictions concern future observations | Respect time order and consider a gap when label availability requires one. |
| Multiple dependencies coexist | Design a problem-specific split and document what it approximates. |

- Define the evaluation metric and prediction format explicitly.
- Fit learned preprocessing only on each training fold.
- Keep validation labels out of training and feature construction; use validation results to guide model selection.
- Record split configuration and seeds. Freeze the comparison procedure before extensive experimentation.

**Output:** a validation plan and metric calculation that can be inspected independently of the model.

## 4. Establish a baseline

- Start with a trivial reference such as a constant prediction, then a simple model.
- Execute the full path from input data to validation predictions and submission output.
- Record runtime, configuration, and baseline results before adding complexity.
- Check sample-submission columns, identifiers, row order, prediction shape, missing/infinite values, and required ranges.

**Output:** a reproducible baseline and a submission file that passes local format checks.

## 5. Run hypothesis-driven experiments

- Add a row to the competition's experiment table; use the [experiment template](Experiment-Template) when a longer record is useful.
- State what should improve and why; choose a bounded change.
- Compare against the same baseline and validation protocol.
- Inspect fold variation, error slices, and resource cost as well as the aggregate metric.
- Record negative results and decide whether to keep, reject, or investigate the change.

**Output:** evidence that supports the next decision.

## 6. Submit deliberately

- Select candidates using documented local evidence.
- Record the run and artifact associated with each submitted file.
- Record public leaderboard feedback separately from local validation.
- Investigate disagreement between local and leaderboard results before repeated tuning to leaderboard feedback.

**Output:** a traceable submission history and an explicit model-selection rationale.

## 7. Capture lessons

- Add a few lessons to the same competition page. The [retrospective template](Retrospective-Template) is available for a larger review.
- Identify reusable methods, utilities, and failure patterns.
- Keep competition-specific assumptions visible when transferring an idea.

## How we collaborate

- Start each work session with the objective, current baseline, and unresolved questions.
- Prefer small changes with a reviewable diff and a stated reason.
- Label proposals, decisions, assumptions, and observed results clearly.
- Keep plans, results, and decisions current in the wiki; chat replies should link to the relevant page.
- Finish a session with the current state, relevant run/artifact identifiers, and next action.
- Update this playbook when actual use reveals a better practice.
