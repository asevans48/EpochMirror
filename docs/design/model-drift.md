# Model drift

Status: Draft for review
Last updated: 2026-12-12

The product owner wants to be able to look at model drift. The scope had drift between dataset versions and a few health rules that touch on it, but no place to see how a model itself is changing over time. This note designs that. It describes behaviour, not implementation.

## Short answer

A model drift view for every model version shows six kinds of drift on one shared time axis. Four are about the model in use: what goes in, what comes out, how right it is, and whether the relationship it learned still holds. Two are particular to this product, because it can see inside models: how a model's behaviour changed from one version to the next, and how far its internals have moved.

Drift needs a record of what the model was asked and what it answered. Predictions made in the product are recorded. For a model used somewhere else, the records can be sent in. That is the one change to the earlier position that health is measured only inside the product.

## The six kinds

| Kind | Question | Needs | Measured by |
|---|---|---|---|
| Input drift | Is the model seeing different data? | Inputs | Drift score per feature, between a reference and the current window |
| Output drift | Is the model answering differently? | Predictions | Drift score of the predictions; for a classifier, share of each class |
| Performance drift | Is the model less right? | Predictions and the outcomes that later arrive | The key measure per period, with its noise |
| Concept change | Has the relationship between inputs and outcome changed? | All of the above | A reading of the other three: performance falling while inputs are steady |
| Behaviour change | How differently does this version act from the last? | A fixed reference set | Share of predictions that differ between two versions |
| Internal drift | How far have the model's insides moved? | A reference snapshot and a fixed reference set | Per layer: change in weights, and change in activations |

### Input and output drift

These use the same score and the same reading as dataset drift: below 0.1 low, 0.1 to 0.25 moderate, above 0.25 high. They need no outcomes, so they are available at once and are the early signal.

They say that something has changed. They do not say the model is worse. A model can be fine on shifted inputs, and can fail on inputs that look the same.

### Performance drift

This is the one that says the model is worse, and it is the slowest to arrive, because it needs outcomes: whether the customer did churn, what the house did sell for.

- Outcomes are matched to predictions by an id when they arrive.
- Each period shows what share of its predictions have an outcome yet. A period with few outcomes is drawn as provisional.
- Every value is shown with its noise, so a dip within the noise is not read as a fall. See [Health rules and limits](health-rules.md) for how noise sets the limits.

### Concept change

Concept change means the world changed: the same inputs now lead to different outcomes. It cannot be measured directly. The product reads it from the other three:

| Inputs | Performance | Reading shown |
|---|---|---|
| Steady | Steady | No drift |
| Drifting | Steady | Inputs have shifted; the model is coping. Worth re-evaluating. |
| Drifting | Falling | The model is meeting data it was not trained on |
| Steady | Falling | Likely concept change: the relationship itself has moved |

Where performance is falling, the view also shows where the errors concentrate: by segment, by feature range, by time. That is usually the fastest route to the cause.

This reading is a guide, not a diagnosis. The product says "likely", and shows the evidence.

### Behaviour change between versions

Two versions can score the same and still disagree on many individual cases. That matters to whoever is on the receiving end of the predictions.

On a fixed reference set, the view shows the share of predictions that differ between two versions, which way they moved, and the cases themselves. For a classifier this is the share of decisions that flipped. For a regression it is the share that moved by more than the smallest change that matters.

### Internal drift

This is for models that keep changing: online learning layers, bandit layers, a model fine-tuned again and again. Against a reference snapshot:

- **Weights**: how far each layer's weights have moved, as a share of their size.
- **Activations**: on a fixed reference set, how different each layer's output now is.

Shown per layer down the stack, it says where the change is happening. A model whose last two blocks have moved and whose first ten have not is being adapted. A model whose early blocks are moving is being rewritten.

There is no default limit on internal drift, because no single number is right across models. It is a view, and a signal that projects can write their own rules on.

## Reference and current

Every drift measure compares a current window with a reference.

| Setting | Default | Alternatives |
|---|---|---|
| Reference for inputs | The model's training data | A named dataset version; a past period |
| Reference for outputs | Predictions on the validation set at promotion | A past period |
| Reference for performance | The key measure at promotion | The previous version |
| Reference for internals | The snapshot at promotion | Any snapshot |
| Current window | The last 7 days, or the last 1,000 predictions if that covers more time | Any range |
| Period shown | Daily | Weekly; per dataset version |

A window with fewer than 500 records has no drift score. The view says so; it does not draw a line through noise.

## Where the records come from

| Source | What is recorded |
|---|---|
| Playground predictions and chat | Input, output, version, any rating or correction |
| Batch prediction jobs | Inputs and outputs, as an artifact |
| A model's endpoint in the product | Input, output, version |
| Online learning and bandit layers | Already recorded as feedback and decisions |
| A model used elsewhere | Sent in through the API, or registered as a dataset: inputs, outputs, and outcomes when known |

Outcomes can arrive through the API at any later time, or in a later dataset version.

The last row is how the product looks at drift for a model it does not serve. Production serving stays out of scope; receiving its records does not need it.

Records can hold personal data. Retention follows the project's rules, and a project can choose to keep only what drift needs: feature values, the prediction and the outcome, without free text.

## The view

One screen per model version.

| Part | Content | Form |
|---|---|---|
| Header | Model, version, overall drift status with its reason, the reading from the concept table | — |
| Filters | Reference, current window, period, segment | One row |
| Headline tiles | Input drift (features high, of how many), output drift, key measure against promotion, share of predictions with outcomes | Stat tiles |
| Drift over time | Three charts on one shared time axis: input drift (the worst few features), output drift, the key measure with its noise band | Lines, one chart each |
| Markers on the time axis | Promotions, dataset versions, retrains, rule changes | Markers |
| Features | Drift per feature, ranked, with the limit marked and each feature's importance beside it | Ranked bars |
| One feature | Reference and current distributions overlaid | Histogram |
| Feature by period | Where and when drift appeared | Grid shaded in one colour |
| Where errors concentrate | Error by segment, largest first | Ranked bars |
| Behaviour change | Share of predictions that differ from the previous version, and the list of cases | Tile and table |
| Internal drift | Per layer, change in weights and change in activations since the reference | Two bars per layer |

The three charts over time are separate, never one chart with several scales, and share a single cursor so the user can see that input drift rose two weeks before performance fell.

Drift on an important feature matters more than drift on one the model barely uses, which is why importance sits beside the drift bars.

## For language models

The same six kinds apply, measured differently.

| Kind | For an LLM |
|---|---|
| Input drift | Change in the prompts, measured on their representation at a chosen layer; change in prompt length and language |
| Output drift | Change in reply length, in how often it declines, in which tokens it favours |
| Performance drift | Results on the evaluation set over time; ratings from the playground |
| Behaviour change | Share of evaluation prompts answered differently between versions |
| Internal drift | Per block, as above |

Measuring prompt drift through a layer's representation is approximate. It detects that the mix of prompts has changed; it does not say how. The view shows example prompts from the current window that are furthest from the reference, which usually does.

## What the user can do from here

- Re-evaluate now on the newest labelled data.
- Start a retraining pipeline, or set drift to trigger one.
- Use a drift limit as a pipeline gate.
- Compare the current version with the previous one.
- Roll back to a previous version.
- Open a segment in the evaluation screen.
- Write a rule on any drift measure shown.

## Limits to be honest about in the product

- Input and output drift are early signals, not verdicts.
- Performance drift is only as current as the outcomes. Where outcomes take months, so does this.
- "Likely concept change" is a reading of evidence, and other causes fit the same evidence: a data pipeline fault, a change in how outcomes are recorded, a shift in which predictions get outcomes at all.
- Outcomes that arrive only for some predictions (only for loans that were approved, say) bias the measure. The view shows the share with outcomes; it cannot correct the bias.
- Drift scores are noisy on small windows and on features with many categories.

## Requirements added by this note

Added to [02 — Requirements](../scope/02-requirements.md).

| Id | Requirement | Priority |
|---|---|---|
| DRF-1 | Input, output and performance drift over time for any model version | P1 |
| DRF-2 | Prediction records kept for predictions in the product, and accepted for models used elsewhere | P1 |
| DRF-3 | Outcomes matched to predictions; share with outcomes shown | P1 |
| DRF-4 | A reading of likely concept change, with where errors concentrate | P1 |
| DRF-5 | Behaviour change between two versions on a fixed reference set | P1 |
| DRF-6 | Internal drift per layer against a reference snapshot | P1 |
| DRF-7 | Drift as a pipeline trigger and as a gate | P1 |
| DRF-8 | Drift for language models: prompts, replies, evaluation results | P2 |
| DRF-9 | Drift by segment | P2 |

## Open design points

- Which drift score to use for small windows and for features with many categories.
- How outcomes are matched when the model's user does not keep prediction ids.
- How much of a prediction record is kept by default, given that inputs can hold personal data.
- The fixed reference set for behaviour change and internal drift: chosen by the user, or drawn from the validation set at promotion.
- Whether a drift score on activations is comparable across layers of different width.

## Related

- [Health rules and limits](health-rules.md): the rules that turn drift into a status.
- [Dashboard design](dashboard.md): the model health dashboard this view sits beside.
- [Traditional machine learning models](traditional-ml.md): dataset profiles and drift between dataset versions.
- [Imbalance, augmentation and calibration](imbalance-augmentation-and-calibration.md): a calibration step is fitted on one mix of cases and drifts with it; rule M-4 watches it.
- [Seeing inside an LLM, layer by layer](llm-layer-view.md): the per-layer views that internal drift builds on.
