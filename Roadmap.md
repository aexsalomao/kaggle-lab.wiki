# Roadmap

Milestones are ordered by dependency. Dates and effort estimates remain open until we agree on the implementation scope and available time.

| Milestone | Outcome | Status |
|---|---|---|
| 0. Establish the knowledge base | Wiki, working charter, playbook, decisions, and reusable templates. | Initial pages published; scope review next. |
| 1. Define the workspace | Project layout, environment setup, configuration, data/artifact conventions, and execution commands. | Planned |
| 2. Demonstrate a trusted baseline | Reference classification and regression exercises with explicit metrics, validation, and submission checks. | Planned |
| 3. Make runs reproducible | Structured run records, configuration snapshots, data identity, code versions, and artifact references. | Planned |
| 4. Test reuse | Adapt the starter to a second dataset or competition; document friction and refine only what is needed. | Planned |
| 5. Build on actual usage | Choose useful dashboard views from the run records and decisions we already use. | Deferred |

## Next decisions

- Refine the [v0 deliverables and completion criteria](Goals-and-Scope).
- Choose the Python toolchain and initial data/model libraries.
- Choose local and remote storage for datasets and run artifacts.
- Define the initial compute and experiment budgets.
- Choose the reference datasets and evaluation tasks.

Record accepted choices in [Technical decisions](Technical-Decisions). Detailed setup instructions will live in the main repository as implementation begins.

## Working backlog

| Item | Completion evidence | Status |
|---|---|---|
| Review the working charter | Scope and unresolved questions recorded. | Next |
| Specify the starter layout | Each directory has a clear purpose and example usage. | Planned |
| Specify a run record | A sample record captures enough information to rerun and interpret a baseline. | Planned |
| Specify submission checks | Required columns, row alignment, output types, and prediction validity are explicit. | Planned |

This backlog is a starting point, not a record of completed implementation.
