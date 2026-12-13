# Imbalance, augmentation and calibration

Status: Draft for review
Last updated: 2026-12-12

Three routine jobs sit between a dataset and a model that can be trusted: dealing with a target where one class is rare, making more of the training data by varying it, and making a model's probabilities mean what they say. Each is easy to do wrongly in a way that flatters the result. This note plans them so that the wrong way is hard. It describes behaviour, not implementation.

## Short answer

- **Imbalance**: when one class is rare the product says so, offers class weights or resampling, and applies them to training rows only. Validation and test sets keep the true balance.
- **Augmentation**: varied copies of training examples, chosen by the user, previewed before training, never applied to validation or test data, and replayed exactly from a seed.
- **Calibration**: a fitted step that corrects a model's probabilities, kept with the model, with the before and after shown.
- **A threshold from costs**: given what each kind of mistake costs, the product shows expected cost against the threshold and marks the cheapest.
- **A check for leaking features**: a feature that predicts the target almost alone, or was recorded after the outcome, is flagged before training.

## Imbalance

### What the product does first

The dataset profile already gives the balance of classes (DAT-1). When one class is rare, the new-model screen says three things before any remedy:

- Accuracy is the wrong measure. A model that always predicts the common class scores 98.8% when the rare class is 1.2%. Measures that look at the rare class are put first: precision, recall, and the area under the precision and recall curve.
- The split should be stratified (DAT-5), so that every set holds enough of the rare class.
- How many rare cases the validation set holds, and what that means for noise. Recall measured on 360 cases is rougher than accuracy on 30,000.

### Remedies

| Remedy | What it does | Caution |
|---|---|---|
| **Nothing** | Often right. Many models cope, and the threshold does the rest. | Always on the comparison, as the reference |
| **Class weights** | Mistakes on the rare class count for more in the loss | Predicted probabilities run high afterwards |
| **Fewer of the common class** | Trains on all rare rows and a sample of the common ones | Throws data away; probabilities run high |
| **More of the rare class** | Repeats rare rows, or makes new ones between neighbours | Can overfit the rare rows; probabilities run high |

Two rules are fixed, because breaking either gives a result that will not hold:

- **Only training rows are reweighted or resampled.** Validation and test sets are never touched. Inside cross-validation, resampling happens within each fold's training part, after the split, never before it.
- **Probabilities are not trusted after a remedy.** Every remedy except "nothing" shifts them. The product says so and offers calibration, below.

The remedies are compared on the same split like any models, on the measures above. Often the honest finding is that none beats doing nothing and moving the threshold.

## Augmentation

Varying training examples teaches a model what should not matter: that a digit shifted two pixels is the same digit. It is one of the strongest ways to reduce overfitting, and its settings are particular to the data.

### What can be varied

| Data | Variations |
|---|---|
| Images | Shift, rotate, scale, crop, flip, brightness and contrast, noise, patches blanked out |
| Sequences and signals | Shift in time, scale, noise, sections masked |
| Text | Words dropped or swapped; later, rewording by a model |
| Tables | Small noise on numeric columns. Rarely worth it, and the product says so. |

### How it behaves

- **A preview before training.** For a sample of real examples, the product shows each beside several varied copies at the chosen settings. This is where a user sees that flipping a "2" does not give a "2", or that the rotation is strong enough to turn a "6" into a "9". The product cannot know which variations keep the label; the preview is how the user checks.
- **Training only.** Validation and test data are never varied.
- **Seeded and in snapshots.** The random source for augmentation is one of the run's seeded sources. Rewinding and replaying gives the same varied batch again.
- **Visible while stepping.** At a paused iteration the batch shown (INS-4) is the batch as the model saw it, with each example's original one click away.
- **A flexibility setting.** More augmentation makes a model behave as a simpler one. Its strength is a parameter in the [tuning view](bias-variance-and-tuning.md), with stronger on the "simpler" side.

Mixing two examples into one, and augmentation whose settings are searched automatically, are later work (DAT-14).

## Calibration

A model is calibrated when, of the cases it gives 0.2, about one in five turn out positive. Ranking measures such as the area under the ROC curve do not show whether that holds. The calibration chart does (EVL-3), and a health rule watches it (M-4). This adds the fix.

### The fix

A small step is fitted that maps the model's scores to corrected probabilities.

| Method | Suits |
|---|---|
| A two-number curve (Platt scaling) | Small validation sets; scores that are too extreme or too timid in a regular way |
| A stepped curve (isotonic) | Larger validation sets; any monotone distortion |
| One temperature | Neural networks with several classes |

- It is fitted on rows the model was not trained on, across folds, so that each row is corrected by a step that did not see it.
- It is a **fitted step kept with the model**, like scaling or encoding (DAT-3), and applied wherever the model predicts.
- The before and after are shown on one calibration chart, with the calibration error and its noise.
- It does not change the order of the scores. The product says that ranking measures are unchanged, so nobody expects it to make a model better at telling classes apart.

### A threshold from costs

The threshold slider (EVL-7) asks the user to pick a point. Often they know something more useful: what each mistake costs.

The user gives the cost of a missed positive and the cost of a false alarm, or a capacity ("we can review 700 a day"). The product then shows, on the validation set:

- expected cost against the threshold, with the lowest point marked;
- at that point, the confusion matrix, precision, recall and how many are flagged;
- the cost of flagging nothing and of the current threshold, for comparison.

Worked example. Payments, 30,000 in the validation set, 360 fraudulent. A missed fraud costs £120. A false alarm costs £12, the price of a review that finds nothing.

| Threshold | Frauds caught | False alarms | Cost per 1,000 payments |
|---|---|---|---|
| Flag nothing | 0 | 0 | £1,440 |
| 0.50 | 198 | 96 | £686 |
| 0.20 | 247 | 207 | £535 |
| **0.09** | **281** | **435** | **£490** |
| 0.05 | 301 | 715 | £522 |
| 0.02 | 322 | 1,334 | £686 |

For a calibrated model the cheapest threshold is the cost of a false alarm divided by the two costs added together, here 12 ÷ 132, or 0.09. That only holds if the probabilities are right, which is why calibration comes first. The threshold is saved with the model version, with the costs it was chosen from.

## A check for leaking features

A model that scores almost perfectly has usually been shown the answer. The health rule for a result that is too good (C-5) catches it after training. This check looks before.

| Check | Flags |
|---|---|
| One feature alone | A feature that by itself predicts the target almost perfectly |
| Recorded afterwards | Where the dataset has dates: a feature whose value is recorded after the outcome it is meant to predict |
| The target in disguise | A feature that is the target under another name, or a simple function of it |

A flag is a warning with the evidence, not a block. Some features really are that good. Health rule D-15 carries it onto the dataset.

## Where this is computed

Resampling, class weights, augmentation and the leak check belong to the runner's `data` component, next to the data. The calibration step and the cost curve belong to the runner's `evaluation` component. The seeded source for augmentation is held with the run's state by `training`.

## Limits to be honest about in the product

- **No remedy for imbalance creates information.** If there are 40 rare cases, there are 40.
- **The product cannot tell which variations keep the label.** The preview is the safeguard.
- **Calibration is fitted on the data it has.** When the mix of cases changes in use, it drifts, and the health rule says so.
- **Costs are the user's estimate.** The curve is only as good as the two numbers put in. The product shows how far the best threshold moves if they are wrong by half.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| DAT-11 | Remedies for a rare class, applied to training rows only and within folds, compared on measures that fit | P1 |
| DAT-12 | Augmentation chosen by the user, previewed, applied to training only, seeded and replayed exactly | P1 |
| DAT-13 | A check for features that leak the target, before training | P1 |
| DAT-14 | Mixing examples, searched augmentation settings, rewording text by a model | P2 |
| EVL-26 | A fitted calibration step kept with the model, with the before and after | P1 |
| EVL-27 | A threshold chosen from the costs of each mistake, or from a capacity | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- Which variations are built in first, and how augmentation done on a GPU is replayed exactly. Design question D61.
- How rows made "between neighbours" are recorded, so that a made-up row is never mistaken for a real one.
- How small a validation set makes the stepped calibration curve unreliable, and what the product does then.
- How the leak check handles a dataset with no dates.

## Related

- [Bias, variance and tuning](bias-variance-and-tuning.md): the split creator, and augmentation strength as a flexibility setting
- [Traditional machine learning models](traditional-ml.md): diagnostic charts, the threshold, fitted preprocessing
- [The error browser](error-browser.md): the calibration chart's bins open as cases
- [Health rules and limits](health-rules.md): calibration (M-4), too good (C-5), a leaking feature (D-15)
- [Stitch prompts](stitch-prompts.md), prompts 100 and 101; on their own in [Stitch prompts to add: insight and performance](../stitch/insight-and-performance.md)
- Runner components: [data](../../backend/src/epochmirror/runner/data/README.md), [evaluation](../../backend/src/epochmirror/runner/evaluation/README.md). Frontend features: [data](../../frontend/src/features/data/README.md), [evaluation](../../frontend/src/features/evaluation/README.md)
