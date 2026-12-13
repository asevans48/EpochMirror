# Bias, variance and tuning: splits, and error as parameters change

Status: Draft for review
Last updated: 2026-12-12

Every machine learning model sits somewhere between too simple and too flexible. This note puts that trade-off into the machine learning views: a tool for making validation and test sets, and a view, reachable from any model, of how error moves as a parameter is tuned. It describes behaviour, not implementation.

## Short answer

- **Training error and validation error are always shown together.** The gap between them is the first thing a user reads.
- **A split creator** makes the training, validation and test sets, or folds, and checks them for the mistakes that make every later number wrong.
- **The test set is protected.** Tuning uses the validation set or folds. Each look at the test set is counted.
- **A tuning view**, opened from any model: error against one parameter, for training and for validation, with the best value marked and the two sides labelled as too simple and too flexible.
- **Every model's parameters are ordered from simpler to more flexible**, so the picture reads the same way for a lasso, a forest and a network.
- **The product gives a reading**: high bias, high variance, or neither, with the numbers behind it and what usually helps.

## The trade-off, in the product's terms

| | What it is | How it shows |
|---|---|---|
| **Bias** | Error from a model too simple to capture the pattern | Training error and validation error are both high, and close together |
| **Variance** | Error from a model flexible enough to fit the accidents of its training data | Training error is low, and validation error is much higher |
| **Noise** | Error no model can remove | A floor that neither error goes below |

Making a model more flexible lowers bias and raises variance. Validation error falls, reaches a lowest point, and rises again. Tuning is finding that point. The product's job is to make the curve visible.

"Variance" here is the variance of a model's predictions across different training sets. It is not the covariance between features, which the dataset profile shows separately.

## Making the sets: the split creator

Three sets have three jobs, and mixing them up is the commonest way to fool oneself.

| Set | Used for | Looked at |
|---|---|---|
| Training | Fitting the model | Constantly |
| Validation | Choosing between settings and between models | As often as wanted |
| Test | One honest estimate at the end | As rarely as possible |

### What the user chooses

| Choice | Options |
|---|---|
| Proportions | Any, with 70, 15 and 15 offered first |
| Method | **Random.** **Stratified:** each set keeps the balance of the target, or of a chosen column. **Grouped:** all rows that share a value, such as one customer's, stay in one set. **Time-ordered:** the latest rows are held out, so the model is tested on what came after its training. |
| Folds | In place of one validation set: k folds, made by the same methods. A test set is held out first, and the folds are made from the rest. |
| Seed | Recorded, so the split can be made again |

The product suggests a method from the dataset's profile: stratified when the target is unbalanced, grouped when a column looks like an identifier that repeats, time-ordered when there is a date column and the task is about the future. It says why.

Before saving, the user sees the size of each set, the balance of the target in each, and the results of the checks.

### Checks on a split

| Check | What goes wrong without it |
|---|---|
| The same row in two sets | The model is tested on rows it trained on |
| A group in two sets | The model recognises the customer, not the pattern |
| Training rows later than validation rows, in a time-ordered split | The model has seen the future |
| A set too small to measure with | A real two-point change cannot be told from chance. The product says how many rows would be enough. |
| A class missing from a set | Some measures cannot be computed at all |
| Target balance differs between sets | Measures are not comparable |

A failed check does not block saving, except for the first. It is stated on the split and on every result that uses it.

### A split is a thing with a name

A split is saved with a version, like a dataset. Models are compared on a leaderboard only when they used the same split. A split lists the models that use it.

### The test set is protected

- Searches, studies and the tuning view never use the test set.
- Evaluating on the test set is a deliberate act, asked for by name.
- Every such evaluation is recorded: who, when, which model.
- After the test set has been used several times to decide between models, the product says that its estimate is no longer clean and suggests drawing a new one from newer data.

A test set consulted twenty times has become a second validation set. The product cannot stop that; it can make it visible.

## Error while training

Wherever error is drawn over iterations, rounds or epochs:

- Training error and validation error are on the same chart, on one scale.
- The gap between them is shaded and its size stated.
- The step with the lowest validation error is marked.
- **Stop at the best.** A run can be set to stop when validation error has not improved for a set number of steps. The snapshot at the lowest point is kept and marked, and the run can be rewound to it. Because any run can be rewound, a user can also simply move back to that point afterwards and branch.

## The tuning view

Opened from any machine learning model, by the button "Tune".

```
 error
  |  \                                    training   ---
  |   \   .                               validation ===
  |    \    ' .                     . '
  |     \       ' . _         _ . '
  |      \            ' - * '              * lowest validation error
  |       '-.
  |           '-._
  |                '--.._____
  +----------------------------------------> parameter
     too simple        ^        too flexible
                    chosen
```

| Part | Detail |
|---|---|
| The parameter | Chosen from those the model's entry in the catalogue marks as controlling flexibility. The axis runs from simpler to more flexible, whichever way the number itself runs. |
| Two lines | Training error and validation error at each value tried. With folds or seeds, each point has its spread. |
| The best value | Marked. Also marked: the simplest value whose validation error is within the noise of the best, which is often the better choice. |
| The two sides | Labelled "too simple" and "too flexible", from the shape of the curve. |
| Where the points come from | Every run and study trial of this model on this split that differs only in this parameter. Missing values are filled by a sweep the view can start, which is an ordinary study. |
| Each point | Opens the run that produced it, which can be stepped like any other. |
| A second parameter | Shown as a grid of validation error, light to dark, with the number in each cell. |

The view never shows test error.

### Which way is "more flexible"

| Model | Parameter | More flexible when |
|---|---|---|
| Ridge, lasso, elastic net | Regularisation strength | Smaller |
| Polynomial features | Degree | Larger |
| Decision tree | Depth; smallest leaf | Deeper; smaller leaves |
| Random forest | Depth of trees; features tried at each split | Deeper; more features. More trees does not add flexibility; it steadies the result. |
| Gradient boosted trees | Rounds; depth; learning rate | More rounds; deeper; a larger rate for the same rounds |
| Nearest neighbours | Number of neighbours | Fewer |
| Support vector machine | Penalty; kernel width | Larger penalty; narrower kernel |
| Neural network | Width, depth, training time; weight decay, dropout | Wider, deeper, longer; less decay, less dropout |

The full list is in [The model catalogue](model-catalogue.md). The catalogue is what tells the view which way to draw each axis.

## More data, or a different model? The learning curve

The second picture: error against the amount of training data, for training and for validation.

| The curves | Reading | What helps |
|---|---|---|
| Meet early, at a high error | High bias | A more flexible model, better features. More data will not help. |
| Far apart, validation still falling | High variance | More data, or a simpler model, or stronger regularisation |
| Close together, at a low error | Neither | Stop tuning |

The view states what the last doubling of data bought, in the measure's own units.

## The reading

For any trained model the product says what the evidence points to:

| Reading | When | Said with |
|---|---|---|
| High bias | Training and validation error are both well above the best seen for this data, and within noise of each other | Both errors, the noise, the best seen |
| High variance | Validation error is above training error by much more than the noise, and a simpler setting scored as well or better | The gap, the noise, the simpler setting |
| Neither | Validation error is within noise of the best, and the gap is small | The same figures |
| Cannot tell | Too few points, or a validation set too small | What is missing |

It is a reading, not a verdict, and is worded that way. The assistant uses the same figures when asked what to try next.

## Measuring it directly (later)

For squared error, bias and variance can be estimated separately: refit the model on many resampled training sets, and see how much its predictions vary (variance) and how far their average is from the truth (bias). It costs many fits, and is offered as a study for models cheap enough to refit. It is marked as an estimate (P2).

## Limits to be honest about in the product

- **The curve is only as good as the validation set.** With a small one, the lowest point moves by chance. The spread is drawn so this is seen.
- **Tuning on a validation set overfits to it, slowly.** That is what the test set is for.
- **One parameter at a time is a slice.** Parameters interact; the best depth depends on the learning rate. The grid shows two; a search covers more.
- **The neat U-shape is not guaranteed.** Very large neural networks can improve again past the point where they fit the training data exactly. The product draws what was measured and does not force the labels onto a curve that does not have that shape.
- **A grouped or time-ordered split gives a higher error than a random one** on the same data, and it is the truer one.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| DAT-5 | A split creator with random, stratified, grouped and time-ordered methods, and a preview | P1 |
| DAT-6 | Folds made by the same methods, with a test set held out first | P1 |
| DAT-7 | A split is checked when made, and the results stay with it | P1 |
| DAT-8 | The test set is kept out of tuning, and each use of it is counted | P1 |
| DAT-9 | Splits are named and versioned; models are compared only on the same split | P1 |
| DAT-10 | A new test set drawn from newer data; nested cross-validation | P2 |
| EVL-10 | Error against the amount of training data, for training and validation (raised from P2) | P1 |
| EVL-12 | Training and validation error together, with the gap and the best step marked | P1 |
| EVL-13 | The tuning view: error against a parameter, opened from any model | P1 |
| EVL-14 | Every parameter's axis runs from simpler to more flexible | P1 |
| EVL-15 | A reading of high bias, high variance or neither, with its figures | P1 |
| EVL-16 | A trivial baseline on every leaderboard | P1 |
| EVL-17 | Two parameters shown as a grid | P1 |
| EVL-18 | Bias and variance estimated separately by refitting | P2 |
| EVL-19 | Stop at the best: the snapshot at the lowest validation error kept and marked | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- How the "simplest value within noise of the best" is chosen when the noise itself is uncertain.
- How many uses of a test set bring the warning, and whether it counts per model or per project. Design question D46.
- Whether a suggested split method is applied by default or only offered.
- How the tuning view gathers points from runs that differ in more than one parameter.
- Which column is taken to be a group or a date when the profile is unsure.

## Related

- [The model catalogue](model-catalogue.md): each model's parameters and which way they bend
- [Traditional machine learning models](traditional-ml.md): evaluation, cross-validation and search, which this builds on
- [Health rules and limits](health-rules.md): overfitting (R-5), large gap (C-2), and the rules for splits (D-8, D-12 to D-14)
- [The assistant](assistant.md): which uses the reading to suggest what to try
- [Search and training set-up](search-and-training-setup.md): searches that stop poor trials early, and the automatic comparison, both of which rank on the validation error shown here
- [The error browser](error-browser.md): from a point in the tuning view to the cases the model got wrong there
- [Search insight](search-insight.md): which of several settings mattered, where the tuning view shows one at a time
- [Imbalance, augmentation and calibration](imbalance-augmentation-and-calibration.md): augmentation strength as one more flexibility setting; remedies that stay inside the training part of each fold
- [Stitch prompts](stitch-prompts.md), prompts 74 to 76; on their own in [Stitch prompts to add: machine learning views](../stitch/ml-and-network-views.md)
- Frontend features: [evaluation](../../frontend/src/features/evaluation/README.md), [data](../../frontend/src/features/data/README.md)
