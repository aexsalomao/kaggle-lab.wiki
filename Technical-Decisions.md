# Technical decisions

Keep confirmed choices separate from proposals. Add a dated entry when a consequential choice is made or changed; retain the earlier rationale when superseding it.

## Accepted decisions

### D001 - Code workspace first

- **Date:** 2026-12-09
- **Status:** accepted
- **Decision:** start with a code workspace and add a dashboard later.
- **Reason:** establish useful workflows and reliable experiment records before building a presentation layer.
- **Consequence:** structured outputs should support a future dashboard, while its application architecture remains deferred.
- **Update:** D004 makes a dashboard conditional on a demonstrated need, rather than a planned deliverable.

### D002 - Tabular competitions first

- **Date:** 2026-12-09
- **Status:** accepted
- **Decision:** initial reusable workflows focus on tabular data.
- **Reason:** keep the first foundation narrow enough to demonstrate and reuse.
- **Consequence:** specialist image, text, and audio workflows are deferred.

### D003 - Public GitHub wiki

- **Date:** 2026-12-09
- **Status:** accepted
- **Decision:** use the free wiki on the public `aexsalomao/kaggle-lab` repository.
- **Reason:** provide a shared web knowledge base with Markdown files and Git history.
- **Consequence:** wiki documentation is public. GitHub stores it in its own Git repository; a local working copy lives in `wiki/` and is excluded from the main repository.
- **Boundary:** bulk dataset and model storage is a separate decision.

### D004 - Keep the foundation small

- **Date:** 2026-12-09
- **Status:** accepted direction, following the instruction to streamline and avoid overengineering
- **Decision:** begin with one repository, a small starter, and one folder per competition. Combine experimentation and results recording in that workspace.
- **Reason:** the initial layer diagram introduced interfaces and infrastructure before we had a repeated need.
- **Consequence:** use ordinary folders, a notebook or script, and compact result records. Extract shared code when a second competition demonstrates reuse. Templates remain optional.
- **Revisit when:** actual work reveals a recurring problem that the current arrangement does not handle well.

## Pilot choices already exercised

These are observed [Titanic pilot](Titanic-Pilot) choices, not universal requirements for every competition.

| Topic | Pilot implementation |
|---|---|
| Environment | uv-managed standalone script, locked dependencies, Python 3.12.13. |
| Modeling | pandas 3.1.2 and scikit-learn 1.9.1; logistic regression with fold-local preprocessing. |
| Configuration | Small command-line arguments and explicit settings recorded in the run report. |
| Results | Score and fold tables, validation predictions, submission file, and a JSON report. |
| Storage | Local input/output folders excluded from the main Git repository. |
| Execution | Local CPU run; five stratified folds with seed 42. |

## Open decisions

| Topic | What needs to be decided |
|---|---|
| Pilot code publication | Whether to publish the existing local pilot branch to the main GitHub repository. |
| Kaggle access and submission | How to authenticate or perform a signed-in upload of the checked submission. |
| Reuse | Which parts deserve shared code after another competition exercises them. |
| Remote artifact storage | Choose it when a real sharing or backup need exceeds local folders. |

## Entry template

- **ID and title:** TBD
- **Date:** YYYY-MM-DD
- **Status:** proposed / accepted / superseded
- **Context:** what problem requires a decision?
- **Decision:** what do we choose?
- **Alternatives:** which realistic options were considered?
- **Consequences:** benefits, tradeoffs, and follow-up work.
- **Revisit when:** evidence or a change that would justify reconsidering it.
