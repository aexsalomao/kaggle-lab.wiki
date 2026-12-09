# Goals and scope

**Status:** initial working draft. The code-first approach, tabular focus, and GitHub wiki are confirmed; the detailed v0 scope below is proposed for refinement.

## Mission

Help us reach a trustworthy baseline quickly, run experiments we can explain and reproduce, and carry useful knowledge into the next competition.

## Goals and objectives

| Goal | Objective | Evidence of success |
|---|---|---|
| Start efficiently | Give each competition a consistent setup, brief, and project structure. | A new competition can use the starter without changing shared utilities. |
| Trust evaluation | Choose a defensible validation design, implement the metric correctly, and check for leakage. | Each reported result links to its metric definition and validation plan. |
| Learn from experiments | Record hypotheses, changes, results, and decisions. | We can explain why a change was kept or rejected. |
| Reproduce work | Preserve code, environment, data references, configuration, and artifacts. | A recorded experiment can be rerun, with any variability explained. |
| Accumulate knowledge | Capture useful patterns and recurring mistakes. | A second competition benefits from the first without inheriting its assumptions. |

## Proposed v0 deliverables

1. **Competition brief and checklists:** problem, metric, data, constraints, validation, budget, and submission requirements.
2. **Project starter:** consistent places for configuration, source code, exploratory notebooks, tests, run records, and outputs.
3. **Data assessment:** schema, missing values, duplicates, target distribution, suspicious features, and train/test differences.
4. **Validation guidance:** when to use random, stratified, grouped, or time-based splits; how to keep preprocessing inside training folds.
5. **Baseline workflows:** one simple classification baseline and one simple regression baseline, from data loading through submission checks.
6. **Experiment records:** machine-readable run metadata plus a short explanation of the hypothesis, result, and next decision.
7. **Collaboration conventions:** how we plan work, review evidence, record decisions, and resume between sessions.
8. **A small reference exercise:** demonstrate the complete workflow before adapting it to a real competition.

## Design principles

- Standardize the workflow while allowing competition-specific metrics, validation, features, and models.
- Start with small, inspectable components. Introduce shared abstractions when repeated use justifies them.
- Use notebooks for exploration and move repeatable execution into source code.
- Give runs stable identifiers and structured metadata that a future dashboard can consume.
- Record uncertainties and failed experiments alongside improvements.

## Deferred scope

- Web dashboard, authentication, and multiuser application features.
- Cloud orchestration, distributed training, and automatic infrastructure provisioning.
- Large automated model or feature searches.
- Specialist image, text, or audio pipelines.
- A universal modeling framework.

Leaderboard targets, competition-specific features, and advanced models belong to individual competition plans.

## Definition of done for the base layer

- [ ] A fresh checkout can be set up using documented instructions.
- [ ] A small reference dataset completes the baseline workflow and produces a checked submission file.
- [ ] An experiment can be rerun from its recorded configuration, with any variability explained.
- [ ] Its validation method, results, artifacts, and conclusions can be inspected without reconstructing notebook history.
- [ ] A second competition can use the starter without changes to the shared foundation.

The first milestone is a reliable workflow. Competition performance is evaluated separately.
