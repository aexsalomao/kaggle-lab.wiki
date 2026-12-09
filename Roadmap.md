# Roadmap

Keep the next step small and let actual competition work determine what we build.

| Work | Outcome | Status |
|---|---|---|
| Shared wiki | A place for our scope, decisions, results, and lessons. | Established |
| Simplify the approach | One repository, a small starter, and one folder per competition. | Working direction |
| Titanic local pilot | One trainable baseline, reference predictions, five-fold validation, repeatability, and submission checks. | Completed locally |
| Review the pilot | Decide what helped, what was unnecessary, and what to change next. | Current discussion |
| Publish the pilot implementation | Make the existing local code accessible from the GitHub repository. | Open |
| Submit to Kaggle | Upload the checked file and record the returned score. | Open; Kaggle access is needed |
| Try another competition | Copy the useful parts and observe where adaptation is difficult. | Later |

## What we need to decide next

- Does the [Titanic pilot record](Titanic-Pilot) give us enough evidence to understand and reproduce the work?
- Should the next practical step be code publication, a Kaggle submission, or another experiment?
- Which parts should remain competition-specific until a second competition tests reuse?

Record consequential choices in [Technical decisions](Technical-Decisions). A dashboard, tracking service, and shared modeling framework have no scheduled milestone; a demonstrated need must come first.

The local pilot's completion does not imply that its code is published, that a fresh clone was tested, or that Kaggle returned a score. The [pilot page](Titanic-Pilot) tracks those boundaries explicitly.
