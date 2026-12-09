# Goals and scope

**Status:** working scope, simplified after reviewing the initial design. A first local [Titanic pilot](Titanic-Pilot) has been run.

## Mission

Help us reach a trustworthy baseline quickly, run experiments we can explain and reproduce, and carry useful knowledge into the next competition.

## What the base layer must do

| Need | Minimum useful provision |
|---|---|
| Start work | Documented environment, a short checklist, and a baseline notebook or script. |
| Trust comparisons | A stated metric and validation design, with preprocessing fitted inside training folds. |
| Reproduce a result | Code and dependency versions, data identity, split/seed, parameters, and recorded scores. |
| Submit correctly | Checks for columns, passenger or row IDs, prediction validity, and row count. |
| Learn and reuse | One competition page with an experiment table, decisions, and a few lessons. |

## Simplified workflow

```mermaid
flowchart LR
    S["Small starter<br/>Environment, checklist<br/>Baseline notebook or script"]
    C["Competition workspace<br/>Inspect, validate, train<br/>Record results and prepare submission"]
    K["Kaggle"]

    S -->|Copy and adapt| C
    C -->|Upload submission| K
    K -->|Score feedback| C
    C -.->|Reviewed reusable improvements| S
```

These are working areas, not separate services. Training, evaluation, and prediction can share one script. Data and outputs can use ordinary local folders. Results can use a CSV table and a small run report.

## Scope rules

- Begin with one baseline for the actual task at hand. Classification and regression do not need parallel frameworks in advance.
- Keep competition-specific features, validation choices, and model settings in its folder.
- Keep templates optional; one notes page is sufficient to begin.
- Extract shared utilities after repeated use reveals what they should contain.
- Keep local validation and leaderboard feedback distinct.

## Add only when needed

- A dashboard, database, or experiment-tracking service.
- Compute/storage adapters, cloud orchestration, or distributed training.
- Automated submissions and extensive model or feature searches.
- A general modeling package or specialist image, text, and audio workflows.

There is no commitment to build these later. Each needs a concrete problem to justify it.

## First acceptance criterion

**Rerun a defensible baseline and regenerate a valid submission file for one competition.**

The local Titanic pilot met this criterion: two runs produced identical predictions and scores, and the 418-row submission passed local checks. An official Kaggle submission and a fresh-clone reproduction remain separate, unfinished steps.

Reuse will be tested on the next competition. Friction there will guide changes to the starter.
