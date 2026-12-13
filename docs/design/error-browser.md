# The error browser: what a model gets wrong

Status: Draft for review
Last updated: 2026-12-12

A measure says how often a model is wrong. It does not say where, or why. The fastest way to improve a model is usually to read the cases it got wrong, and most tools make that awkward. This note plans a browser for them. It describes behaviour, not implementation.

## Short answer

- **Any evaluation can be opened as cases**: the rows, images or texts the model got wrong, worst first.
- **Every chart leads to cases.** A cell of a confusion matrix, a bar of a residual chart, a bin of a calibration chart or a segment opens the browser on exactly those cases.
- **The product proposes where to look**: segments of the data where error is highest, with their size and the noise.
- **Some "errors" are wrong labels.** The browser lists the rows whose label most likely is wrong, and lets a person say so.
- **Two models' errors can be compared**: the cases both get wrong, and the cases only one does.
- **A set of cases can be saved** and followed from one model version to the next.

## Opening the cases

The browser opens on one evaluation: a model version, at a snapshot, on a set.

| Part | What it shows |
|---|---|
| Summary | How many cases, how many wrong, and the measure they add up to |
| Filters | Wrong or right; by true class and predicted class; by segment; by a range of any feature; by how confident the model was |
| Order | Worst first. For a classifier, the most confident wrong predictions; for a regression, the largest errors; for any model, the highest loss. |
| The list | One row per case: the input in short form, what the model said, the truth, and how wrong |
| A case, opened | The full input, the prediction and its score, the truth, the per-prediction explanation (EVL-6), the nearest training rows, and "open in the playground" to step the model on this input |

The browser fits the model, like the evaluation screen does: rows of a table for tabular models; thumbnails for image models, with what mattered in the image one click away; text with the tokens for language classifiers; the forecast against the actual for forecasting models.

Confident and wrong is the most useful order. A model that is unsure and wrong is behaving sensibly. A model that is sure and wrong has learned something false, or the label is wrong.

## From charts to cases

Diagnostic charts already exist (EVL-3). Each now leads somewhere.

| Chart | What a click opens |
|---|---|
| Confusion matrix | The cases in that cell: true class A, predicted B |
| Residual chart | The cases in that range of error |
| Calibration chart | The cases in that bin of predicted probability |
| Error by segment | The cases in that segment |
| Tuning view, a point | The cases for the model at that parameter value |

## Where error is highest

Breaking a measure down by segment (EVL-9) needs the user to guess the segment. The product can look.

It searches segments defined by one column or two, and lists those where the error is furthest above the overall error, each with:

- its definition in plain words ("contract is monthly and tenure is under 6 months"),
- how many cases it holds,
- its error, the overall error, and the difference,
- the noise in that difference.

Two cautions are built in. A search over many segments will find some that look bad by chance, so the list says how many segments were tried and marks those not clearly beyond noise. And a segment is a place to look, not a cause.

A segment can be opened in the browser, saved, or made into a health rule ("error for this segment stays under 0.20").

## Labels that are probably wrong

Among the cases a model gets confidently wrong, some are the label's fault. The product finds candidates by training across folds, so that every row is scored by a model that did not see it, and listing the rows where the prediction is confident and disagrees with the label.

A person reviews each candidate and marks it: the label is wrong, the label is right, or unsure. Then:

- Marks are kept, with who and when.
- Corrected labels make a **new dataset version**. Nothing is changed in place, and every earlier result still refers to the version it used.
- **Test set labels are never changed quietly.** Candidates in the test set are listed separately, and correcting them is a named action, because it changes what every earlier test result meant.
- The product does not correct a label itself.

## Comparing two models' errors

Two models with the same accuracy can be wrong about different cases. On the same split, the browser shows:

| Group | Meaning |
|---|---|
| Both wrong | The hard cases, or the wrong labels |
| Only the first wrong | What the second model learned that the first did not |
| Only the second wrong | The reverse |

Each group opens as cases. The same comparison between two versions of one model shows what a change fixed and what it broke, which is behaviour change (DRF-5) read case by case.

## Saved sets of cases

A filtered list can be saved with a name: "confident misses on monthly contracts". A saved set:

- shows, for each later model version, how many of its cases are now right;
- can be used as an evaluation set and as a gate in a pipeline ("no more than 5 of these 40 wrong");
- records the dataset version its cases came from.

A saved set drawn from the validation set is no longer neutral once models are tuned against it. The product says so on the set.

## Where this is computed

The cases, their order, the segment search and the label candidates are computed in the runner's `evaluation` component, next to the data. The server keeps saved sets and marks in the registry. Rows are shown to a user only if their role allows them to see the dataset.

## Limits to be honest about in the product

- **Reading cases is not a measure.** Twenty striking errors can come from a model that is right 99 times in 100. The summary line stays in view.
- **Proposed segments are found by search.** Some will be chance.
- **A likely wrong label is a candidate.** A model's confidence is not evidence about the truth on its own.
- **The validation set wears out.** Every decision made from its cases fits the model to it a little more. The test set stays out of the browser unless asked for by name, and that use is counted (DAT-8).

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| EVL-9 | Measures broken down by segment (raised from P2) | P1 |
| EVL-20 | An error browser on any evaluation: cases filtered and ordered worst first, each opened in full | P1 |
| EVL-21 | Every diagnostic chart opens the browser on the cases behind the part clicked | P1 |
| EVL-22 | The product proposes the segments where error is highest, with size, difference and noise | P1 |
| EVL-23 | Rows whose label is likely wrong are listed for review; corrections make a new dataset version | P1 |
| EVL-24 | Two models' errors compared on the same split: both wrong, only one wrong | P1 |
| EVL-25 | A set of cases saved, followed across versions, and usable as an evaluation set and a gate | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- How label candidates are found, and how corrections become a dataset version. Design question D57.
- How many segments are searched, and how the list allows for the number tried.
- What "nearest training rows" means for each family.
- Whether the browser can show cases from a dataset the user may not see in full.
- How cases are shown for an agent in an environment. An episode is the natural case; nothing is planned yet.

## Related

- [Traditional machine learning models](traditional-ml.md): measures, diagnostic charts and explanations
- [Bias, variance and tuning](bias-variance-and-tuning.md): the protected test set
- [Model drift](model-drift.md): behaviour change between versions
- [Governance](governance.md): results by group, which use the same breakdown
- [Interpretability](interpretability.md): what-if on a case opened from the browser
- [Imbalance, augmentation and calibration](imbalance-augmentation-and-calibration.md): the threshold and the calibration that decide which cases count as wrong
- [Prompt and retrieval tuning](prompt-and-retrieval-tuning.md): the same idea for a language model's answers
- [Stitch prompts](stitch-prompts.md), prompt 87; on its own in [Stitch prompts to add: tuning and governance](../stitch/tuning-and-governance.md)
- Runner component: [evaluation](../../backend/src/epochmirror/runner/evaluation/README.md). Frontend feature: [evaluation](../../frontend/src/features/evaluation/README.md)
