# Technical decisions

Keep confirmed choices separate from proposals. Add a dated entry when a consequential choice is made or changed; retain the earlier rationale when superseding it.

## Accepted decisions

### D001 - Code workspace first

- **Date:** 2026-12-09
- **Status:** accepted
- **Decision:** start with a code workspace and add a dashboard later.
- **Reason:** establish useful workflows and reliable experiment records before building a presentation layer.
- **Consequence:** structured outputs should support a future dashboard, while its application architecture remains deferred.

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

## Open decisions

| Topic | What needs to be decided |
|---|---|
| Python toolchain | Supported Python version, environment management, formatting, linting, and checks. |
| Baseline libraries | Data handling, preprocessing, and initial estimators. |
| Configuration | File format, overrides, and the snapshot saved for each run. |
| Experiment records | Minimal schema, artifact layout, and whether a tracking service is useful. |
| Data and artifact storage | Local paths, remote backup/sharing, access, and retention. |
| Execution environment | Local-first workflow and when Kaggle-hosted execution is needed. |
| Reference exercise | Classification/regression datasets and metrics that demonstrate the foundation. |

## Entry template

- **ID and title:** TBD
- **Date:** YYYY-MM-DD
- **Status:** proposed / accepted / superseded
- **Context:** what problem requires a decision?
- **Decision:** what do we choose?
- **Alternatives:** which realistic options were considered?
- **Consequences:** benefits, tradeoffs, and follow-up work.
- **Revisit when:** evidence or a change that would justify reconsidering it.
