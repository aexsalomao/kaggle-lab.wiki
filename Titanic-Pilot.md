# Titanic pilot

**Recorded:** 2026-12-09. **Status:** completed locally; submission prepared; no Kaggle score yet.

## Purpose

Test the [minimal workflow](Goals-and-Scope) on a real tabular competition: inspect the inputs, evaluate a simple baseline, rerun it, and regenerate a valid submission file.

The task is [Kaggle Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic): predict the binary `Survived` label. The metric is accuracy.

## What we ran

- One standalone script in `competitions/titanic/pilot.py` with an adjacent dependency lockfile.
- 891 labeled training passengers and 418 unlabeled test passengers.
- Five stratified, shuffled folds with seed 42. Each training passenger receives one out-of-fold prediction.
- Two simple references: the training-fold majority class and a rule predicting survival for female passengers only.
- One trainable baseline: logistic regression, `C=1`, `solver=lbfgs`, `max_iter=1000`.
- Numeric inputs: `Age`, `SibSp`, `Parch`, `Fare`; median imputation followed by standardization.
- Categorical inputs: `Pclass`, `Sex`, `Embarked`; mode imputation followed by one-hot encoding.

All learned preprocessing was fitted inside each training fold. `PassengerId`, `Name`, `Ticket`, and `Cabin` were excluded from modeling. The final logistic model was refitted on all training labels to generate the submission.

## Results

| Method | Correct out-of-fold predictions | Accuracy | Fold standard deviation |
|---|---:|---:|---:|
| Training-fold majority class | 549 / 891 | 61.62% | 0.26 percentage points |
| Sex-only rule | 701 / 891 | 78.68% | 2.10 percentage points |
| Logistic regression | 710 / 891 | **79.69%** | 1.63 percentage points |

The logistic model adds nine correct predictions over the sex-only rule. This modest local gain does not establish a reliable improvement on future data. Fold standard deviations are descriptive, not confidence intervals.

Random passenger folds can split relatives or passengers sharing a ticket between training and validation. The result is an initial passenger-level estimate, not evidence of performance on entirely unseen families.

## Checks completed

- Two runs, `pilot-001` and `pilot-002`, produced byte-identical score tables, fold metrics, validation predictions, and submission files.
- Scores were independently recalculated from the saved validation predictions.
- The submission contains 418 rows, exactly the test passenger IDs in their original order, columns `PassengerId,Survived`, and integer predictions of 0 or 1.
- Source and lockfile snapshots, input hashes, parameters, and environment versions were recorded with the run.
- Lint and formatting checks passed.

The checked environment was Python 3.12.13, pandas 3.1.2, and scikit-learn 1.9.1 on this local machine. Cross-environment repeatability has not been tested.

## Data source

The recorded files came from [Aurelien Geron's public Titanic mirror at commit 0366cd1](https://github.com/ageron/data/tree/0366cd1ba5d538e1fe807e7527d848f9585f9959/titanic). Official downloading returned HTTP 401 because Kaggle authentication was not configured in the workspace.

```text
SHA-256
train.csv  14769fb1850e2d26d8e6db0ee49c213878040432827e39b13caaa15603c6598f
test.csv   d88facfbcf53fe855b1c15290521aee9c61b3a6283631fa953983a95bacf1399
```

Input assessment found 177 missing training ages, 687 missing training cabins, two missing training embarkation values, and one missing test fare.

## Where the implementation and outputs are

The pilot code and raw run artifacts are currently **local** on branch `codex/titanic-pilot`; they have not been published to the GitHub code repository. This wiki page publishes the documented findings. A fresh GitHub clone does not yet contain the pilot implementation.

In the existing local workspace, run:

```powershell
uv run --locked --python 3.12 competitions/titanic/pilot.py
```

Recorded final outputs are under `competitions/titanic/runs/pilot-002/`:

| File | Purpose |
|---|---|
| `submission.csv` | Checked prediction file ready for a Kaggle upload. |
| `scores.csv`, `fold_metrics.csv` | Method comparisons and fold variation. |
| `validation_predictions.csv` | Actual labels, fold membership, and predictions for error review. |
| `report.json` | Input/source hashes, environment, settings, scores, diagnostics, and checks. |
| `pilot.py`, `pilot.py.lock` | Snapshots of the executed script and locked dependencies. |

The source snapshot SHA-256 is `753c9db9ccbb13ec15a661e1e63e474a16e80430e13c579a1a6007fc9aadc2b3`. The run records a dirty working tree, so the source snapshot identifies the executed code more precisely than the recorded Git commit alone.

The submission SHA-256 is `95c093f57ee5639112965f7fa6241e39b349de2530c2593784228dc929f14954`. It has **not been uploaded to Kaggle**; no leaderboard result is claimed.

## What this tells us about the foundation

Keep fold-local preprocessing, reference predictions, a compact result table, recorded settings, and submission checks. These directly helped us evaluate and reproduce the work.

Keep Titanic-specific features and schema in its folder. We have not demonstrated a need for shared modeling code, a tracking service, compute adapters, or a dashboard.

The first practical friction was data access. Publishing the implementation and making an official Kaggle submission are concrete next options. Further modeling can start with error review rather than a broad parameter search.
