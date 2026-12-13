# Search insight: a search that learns, what mattered, and quality against cost

Status: Draft for review
Last updated: 2026-12-12

Grid and random search try settings without looking at what earlier trials found. A study's table of trials says which trial won and not why. And the best score is rarely the only thing that matters: a model that is slightly better and ten times slower may be the wrong choice. This note adds three things to studies. It describes behaviour, not implementation.

## Short answer

- **A search can learn from its own trials.** After a few random trials, each new trial's settings are chosen from a model of the results so far. This is often called Bayesian optimisation.
- **Every chosen trial says why it was chosen**: to explore where little is known, or to refine near the best. Its predicted score is shown beside what it then scored.
- **Any study shows which settings mattered**: how much of the difference between trials each setting accounts for, and the score against each setting's value.
- **Any leaderboard or study can be viewed against a second measure**: time per prediction, size, or cost to train. The models that nothing beats on both counts are marked.

## A search that learns

### How it works

1. The study starts with a handful of random trials, as a random search would.
2. From those results the product fits a simple model: for any settings, the score it expects and how sure it is.
3. It picks the next settings where the expected gain is highest. That is either near the best so far, or somewhere it knows little about.
4. The trial runs, the model is refitted, and the cycle repeats.

It is a study like any other: trials are branches, there is a budget, trials can be stopped early (TUN-11), and the best can be adopted.

### What is shown

| For | Shown |
|---|---|
| Each chosen trial | Why it was chosen: "exploring: little is known here" or "refining: near the best so far" |
| Each chosen trial | The score predicted, with its uncertainty, beside the score it got |
| The study | The best score so far, by trial |
| The study | How well predictions have matched results. A search whose predictions are poor is a random search with extra steps, and the product says so. |

### When it helps, and when it does not

| Situation | Better choice |
|---|---|
| Few settings, cheap trials | Random search. It is nearly as good, and simpler to reason about. |
| Many settings, or each trial is costly | A search that learns |
| Trials run many at a time | Random search, or a search that learns in batches, which learns less per trial |
| Settings that are categories with many values | Random search often holds its own |

The product says this when a study is set up, with the number of settings and the cost of a trial in view. It does not present the learning search as simply better.

Because it follows the validation score closely, a learning search fits the validation set more tightly than a random search with the same number of trials. The protected test set (DAT-8) is what keeps that honest.

## What mattered

After any study, grid, random or learning, the product can say which settings the result depended on.

| View | What it shows |
|---|---|
| Importance | For each setting, the share of the variation in score between trials that it accounts for. A remainder is shown for combinations and for noise. |
| Score against one setting | Every trial as a point: the setting's value across, the score up |
| Two settings together | A grid or scatter of score against both, where the trials cover it |

Worked example, a study of gradient boosted trees over three settings:

| Setting | Share of the variation |
|---|---|
| Learning rate | 0.52 |
| Depth | 0.31 |
| Share of rows | 0.06 |
| Combinations and noise | 0.11 |

The next study should search learning rate and depth more finely and can fix the share of rows.

Three cautions the product states:

- Importance is **within the ranges searched**. A setting searched over a narrow range will look unimportant.
- It describes **this study**, not the model in general.
- With few trials the figures are rough. Each carries a spread, and under about twenty trials the product says the estimate is weak.

This is importance of settings. Importance of the data's features is a different thing (EVL-5).

## Quality against cost

Any leaderboard, study or automatic comparison can be redrawn with a second measure:

| Second measure | Read from |
|---|---|
| Time per prediction | Measured on a named compute target, as for compression |
| Size | The stored model |
| Time or cost to train | The run's own record and metered cost |

The chart has the second measure across and quality up, on one vertical scale, with one point per model. A model is marked when **no other model is both better and cheaper**. Those are the only sensible choices; which of them to take is the user's decision, and depends on what a millisecond or a megabyte is worth to them.

A user can set a limit ("under 5 ms") and the leaderboard ranks only what meets it.

A search that optimises two measures at once, and returns the whole set of unbeaten trials, is later work (TUN-20).

## Later

- Two objectives optimised together (TUN-20).
- A new study started from an earlier one's results on the same model and split, so that it does not begin from nothing (TUN-21).

## Where this is computed

All of this belongs to the server's `tuner`, which already runs studies and holds their results. The model it fits over trials is small and ordinary; fitting it is arithmetic over a table of results, not loading a machine learning framework, so the rule that the server loads none (SEC-2) holds. If the chosen method needs a framework after all, the fitting moves to a runner. Design question D59.

## Limits to be honest about in the product

- **A learning search is not magic.** On small problems it ties with random search.
- **Its model can be wrong.** Predicted against actual is always shown.
- **Importance is a summary of one study.**
- **Speed depends on where it is measured.** Every figure names its compute target.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| TUN-17 | A study can use a search that learns from its earlier trials, with each trial's reason and its predicted and actual score shown | P1 |
| TUN-18 | For any study: how much each setting mattered, and the score against each setting | P1 |
| TUN-19 | Any leaderboard or study viewed against time per prediction, size or cost, with the unbeaten models marked | P1 |
| TUN-20 | A search that optimises two measures together | P2 |
| TUN-21 | A study started from an earlier study's results | P2 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- Which method the learning search uses, and whether its model can be fitted on the server. Design question D59.
- How importance is computed, and how its spread is estimated. Design question D60.
- How a learning search and stopping early work together, when most trials have only an early score.
- Whether the second measure can be a figure the project defines.

## Related

- [Search and training set-up](search-and-training-setup.md): grid and random search, stopping early, the automatic comparison
- [Bias, variance and tuning](bias-variance-and-tuning.md): the tuning view, which shows one setting at a time on a fixed split
- [Compression](compression.md): the same quality against size and speed, for variants of one model
- [Stitch prompts](stitch-prompts.md), prompts 98 and 99; on their own in [Stitch prompts to add: insight and performance](../stitch/insight-and-performance.md)
- Server component: [tuner](../../backend/src/epochmirror/server/tuner/README.md). Frontend feature: [tuning](../../frontend/src/features/tuning/README.md)
