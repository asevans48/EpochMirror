# Traditional machine learning models: what the scope was missing

Status: Draft for review
Last updated: 2026-12-11

The scope already let users build classic models, step them by their own iteration, and look at trees, splits and clusters. This note lists what was missing for that work to be complete, and what has been added. It describes behaviour, not implementation.

## Short answer

Seven things were missing. For traditional models, stepping matters less than it does for an LLM, and these matter more:

1. **Evaluation**: measures and diagnostic charts that fit the task.
2. **Splits and cross-validation**: without a held-out set, no measure means anything.
3. **Fitted preprocessing**: scaling and encoding that travel with the model.
4. **Explanations**: which features matter, overall and for one prediction.
5. **Hyperparameter search**: ordinary grid and random search.
6. **Data profile and drift**: what the data looks like and whether it has changed.
7. **More model families, and honesty about which can be stepped.**

All seven are now in the requirements. The first two are added to the first release, because a model trained with no held-out measure is not usable.

## 1. Evaluation that fits the task

The scope had "run an evaluation at any pause point" and recorded loss. It did not say what an evaluation contains.

| Task | Measures | Diagnostic charts |
|---|---|---|
| Regression | Root mean squared error, mean absolute error, R² | Predicted against actual; residuals against predicted; distribution of residuals |
| Classification | Accuracy, precision, recall, F1, area under the ROC curve | Confusion matrix; ROC curve; precision-recall curve; calibration curve |
| Clustering | Within-cluster spread, silhouette score | Spread against number of clusters; cluster sizes; clusters in two dimensions |
| Forecasting | Error per horizon | Forecast against actual over time; error by horizon |

Two additions matter in daily use:

- **Threshold.** A classifier's output becomes a decision at a threshold. The user moves it and sees precision, recall and the confusion matrix change. The chosen threshold is saved with the model version, so predictions in the playground and in pipelines use it.
- **Leaderboard.** Every model version trained for the same task on the same dataset version, ranked by a chosen measure. This is how a user decides between a logistic regression, a boosted model and a small network.

Because every run can be paused, these are available at any pause point and at any snapshot, not only at the end. A user can see the confusion matrix after round 37 of 200.

## 2. Splits and cross-validation

- **Splits.** Data is divided into training, validation and test sets. The split is recorded (method, proportions, seed, and whether it was stratified or time-ordered) so it can be reproduced and so two models can be compared on exactly the same rows.
- **Cross-validation.** The data is divided into k folds, and k runs are made, each holding out one fold. The product treats these as a study: related runs with per-fold and combined measures. Any fold can be opened and stepped like any other run, which is useful when one fold behaves differently from the rest.

## 3. Fitted preprocessing

The scope excluded "data labelling, cleaning and feature engineering", on the basis that users bring prepared data. That is right for labelling and cleaning tools. It is wrong for steps such as scaling, encoding categories and filling missing values, because those are fitted: they learn values from the training data, and the same values must be applied at prediction.

If they live outside the product, two things break. Predictions in the playground are wrong unless the user repeats the preprocessing by hand. And fitting them on all the data before splitting leaks information from the test set into training.

So fitted preprocessing steps are now in scope. They are fitted on the training split only, stored with the model, and applied identically wherever the model is used. When chains arrive, each step becomes a stage of a chain. Labelling, cleaning tools and feature stores stay out.

## 4. Explanations

For an LLM, the product shows what each layer contributed. The equivalent for a tabular model is what each feature contributed.

- **Feature importance**, for the model as a whole. Tree models have their own measure. A second measure that works for every model family (how much the result worsens when a feature's values are shuffled) is offered alongside, so that models of different families can be compared.
- **Per-prediction explanation**: for one input, how much each feature pushed the prediction up or down. Shown in the playground next to the prediction.

Both carry a caution in the product: they describe what the model does, not what is true of the world, and correlated features share or swap credit.

## 5. Hyperparameter search

The scope had a reinforcement learning tuner, aimed at a failing run. It did not have the plain search that every traditional workflow uses: try these depths and these learning rates and keep the best.

A study can now use grid search or random search over ranges the user sets, on any run, failing or not. It reuses everything a tuning study already has: trials as branches, a budget, trials on several machines at once, adopting the best. Combined with cross-validation, each trial is scored across folds.

This does not reopen broad architecture search, which stays out of scope. It is search over a model's settings within bounds the user gives.

## 6. Data profile and drift

- **Profile.** When a dataset is registered, the product computes, per column: type, share missing, range, distribution, and for the target the balance of classes. Shown before training, this catches most data problems.
- **Drift.** Two dataset versions, or the training data and recent prediction inputs, compared column by column with a drift score. A pipeline gate can stop a retrain when the new data looks unlike the old.
- **Data checks as gates.** Expected columns and types present, missing values within limits, drift within limits.

These are computed in a runner, next to the data, so that training data still never passes through the server.

## 7. More families, and what can be stepped

More families are added. Not all of them can be paused part-way, and the product should say which.

| Family | Step unit | Can fitting be paused part-way? |
|---|---|---|
| Linear and logistic regression by gradient descent | Iteration | Yes |
| Regularised linear models (ridge, lasso, elastic net) | Solver pass | Expected, by running one pass at a time. To be confirmed per algorithm. |
| Gradient boosting | Round | Yes |
| Random forest | Tree | Yes, one tree added at a time |
| Single decision tree | Split | Not during fitting. The finished tree is replayed split by split. |
| k-means | Iteration | Yes |
| Gaussian mixture | Iteration | Expected. To be confirmed. |
| Support vector machine | None | No. One step. |
| Naive Bayes, nearest neighbours, principal components, linear regression in closed form | None | No. One step. |
| Forecasting models | Timestamp, during walk-forward evaluation | Fitting is one step; evaluation is stepped |

The "expected" entries depend on what the underlying libraries allow and must be confirmed when the second framework adapter is designed.

**For one-step models the product does not pretend.** The run shows a single step and says why. What the user still gets is everything around the fit: recorded splits, evaluation, explanations, snapshots, the leaderboard, provenance, predictions, pipelines.

### Forecasting and "timestamp by timestamp"

Forecasting models are evaluated by walking forward through time: forecast the next point, reveal the actual value, move on, and refit now and then. Stepping this one timestamp at a time is natural and useful.

The original brief said "timestamp by timestamp". We read that as tokens and sequence positions. It may instead, or also, have meant this. Assumption A1 now asks. If it did, forecasting should move up from priority P2.

## What traditional models already had

For completeness, unchanged by this note:

- Building from templates and running through a second framework adapter (BLD-7).
- Stepping by the algorithm's own iteration (RUN-13).
- Viewing trees, splits and cluster centres (INS-7).
- Breakpoints on conditions, which cover early stopping ("validation error rises three rounds running").
- Snapshots, rewind and branches.
- Ensembles by stacking, through chains that branch and merge (CHN-7).
- Predictions in the playground, batch prediction, pipelines, registry and provenance.

## Requirements added by this note

Added to [02 — Requirements](../scope/02-requirements.md).

| Id | Requirement | Priority |
|---|---|---|
| EVL-1 | Recorded, reproducible data splits | P0 |
| EVL-2 | Standard measures for the task on each split | P0 |
| EVL-3 | Diagnostic charts by task | P1 |
| EVL-4 | Cross-validation as a study of related runs | P1 |
| EVL-5 | Feature importance | P1 |
| EVL-6 | Per-prediction explanation | P1 |
| EVL-7 | Adjustable, saved classification threshold | P1 |
| EVL-8 | Leaderboard for a task and dataset version | P1 |
| EVL-9 | Measures by segment of the data (raised from P2 with [the error browser](error-browser.md)) | P1 |
| EVL-10 | Measure against training-set size (raised to P1 by the later note on bias and variance) | P1 |
| DAT-1 | Dataset profile | P1 |
| DAT-2 | Drift between dataset versions and against prediction inputs | P1 |
| DAT-3 | Fitted preprocessing stored with the model | P1 |
| DAT-4 | Data checks as pipeline gates | P1 |
| BLD-11 | Further classic families | P1 |
| BLD-12 | Forecasting models | P2 |
| RUN-15 | One-step models are shown as such | P1 |
| RUN-16 | Walk-forward evaluation stepped by timestamp | P2 |
| TUN-10 | Grid and random search as a study | P1 |

## Open design points

- Which library computes per-prediction explanations, and its cost on large models (design question D18).
- Which classic algorithms can be paused part-way in the libraries we adopt.
- Whether a one-step model's fit can still be watched through the library's own progress output.
- How preprocessing steps are defined: a fixed set of built-in steps, or any transformer from the underlying library.
- How drift is scored, and what default limits are.
- Whether cross-validation folds run one after another or at the same time on several machines by default.

## Since this note

Later notes build on this one:

- [Bias, variance and tuning](bias-variance-and-tuning.md) turns the split in section 2 into a split creator with checks and a protected test set, and adds the tuning view, the learning curve (EVL-10, now P1) and the bias and variance reading.
- [The model catalogue](model-catalogue.md) plans each model in section 7 individually, and says how the assistant helps choose.
- [Neural network views](neural-network-views.md) adds views for convolutional and recurrent networks.
- [Search and training set-up](search-and-training-setup.md) lets the searches in section 5 stop poor trials early, and adds an automatic comparison of the suggested models.
- [The error browser](error-browser.md) opens the charts in section 1 as cases, and raises the breakdown by segment (EVL-9) to P1.
- [Governance](governance.md) adds results by group, model cards and experiment reports.
- [Search insight](search-insight.md) adds a search that learns to the grid and random search in section 5, and shows which settings mattered.
- [Imbalance, augmentation and calibration](imbalance-augmentation-and-calibration.md) adds remedies for a rare class, a fitted calibration step behind the calibration chart in section 1, a threshold chosen from costs, and a check for leaking features.
- [Interpretability](interpretability.md) adds dependence curves and what-if to the explanations in section 4.

## Related

- [Dashboard design](dashboard.md): where these measures and charts are brought together.
- [Seeing inside an LLM, layer by layer](llm-layer-view.md): the equivalent "what contributed" views for an LLM.
