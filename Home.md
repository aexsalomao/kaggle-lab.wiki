# Kaggle Lab

Our shared working space for planning Kaggle work, recording results, and deciding what to reuse.

**Mission:** reach trustworthy baselines quickly, run experiments we can explain and reproduce, and carry useful knowledge into the next competition.

## Starting direction

- One repository, a small starter, and one folder per competition.
- Tabular competitions first.
- Extract shared code when another competition demonstrates a repeated need.
- Add tooling when it solves a problem we have actually encountered.

## Current work

The [Titanic pilot](Titanic-Pilot) completed local validation and generated a checked submission file. Logistic regression reached **79.69%** out-of-fold accuracy; the submission has not been uploaded to Kaggle.

Our next discussion is what the pilot tells us about the foundation, before adding more machinery or chasing a higher score.

## Start here

| Page | Purpose |
|---|---|
| [Goals and scope](Goals-and-Scope) | The minimal foundation, simplified diagram, and success criteria. |
| [Titanic pilot](Titanic-Pilot) | Method, measured results, reproducibility checks, and lessons. |
| [Roadmap](Roadmap) | Completed work and a short list of next choices. |
| [Competition playbook](Competition-Playbook) | A compact checklist for running a competition. |
| [Technical decisions](Technical-Decisions) | Confirmed directions, pilot choices, and open questions. |

## Optional prompts

- [Competition brief](Competition-Brief-Template)
- [Experiment record](Experiment-Template)
- [Retrospective](Retrospective-Template)

Use the relevant prompts within a single competition page. A short experiment table and a few lessons are sufficient; separate pages are useful only when the notes grow.

## How we work here

- Keep plans, evidence, decisions, and lessons in this wiki so we can discuss the same material.
- Label proposed work, observed results, and accepted decisions clearly.
- Update the relevant page as work progresses and use chat for a short explanation and link.
- Keep code and execution instructions with the implementation; record its publication status on the competition page.

The wiki holds documentation. Datasets and generated artifacts remain in the working environment, with references and hashes where useful. This wiki is public; competition-specific material belongs here only when its sharing is permitted.

## Maintaining this wiki

Pages can be edited on GitHub or through the local `wiki/` Git working copy. Before editing locally, pull the latest changes; after reviewing the diff, commit and push to the wiki's default branch. A push publishes the changes immediately.

The [main repository](https://github.com/aexsalomao/kaggle-lab) is the code project's home. The [Titanic pilot](Titanic-Pilot) records which implementation files are currently local and what is available online.
