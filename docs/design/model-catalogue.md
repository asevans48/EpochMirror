# The model catalogue

Status: Draft for review
Last updated: 2026-12-12

The plan named model families but did not plan the models. This note lists each built-in machine learning model: what it is for, the parameters that matter, which way each one bends the model between too simple and too flexible, how it is stepped, and what can be seen inside it. The same list is what the product shows when a user chooses a model, and what the assistant reads when it is asked which to use.

## Short answer

- **Every built-in model has a catalogue entry**, in one form.
- **The entry is used in three places:** the screen where a model is chosen, the [tuning view](bias-variance-and-tuning.md), which needs to know which parameters control flexibility and in which direction, and the assistant's index.
- **A baseline comes first.** Every comparison includes the simplest thing that could work.
- **The assistant recommends a short list**, with reasons tied to facts about the data, and says what it would not use and why.

## What an entry holds

| Part | Example, for gradient boosted trees |
|---|---|
| What it does | Adds small trees one after another, each correcting the errors of those before |
| Tasks | Regression, classification |
| Suits | Tabular data with mixed column types; usually the strongest choice there |
| Parameters that control flexibility | Rounds, depth, learning rate, each with its direction |
| Other parameters | Share of rows and of columns used by each tree, smallest leaf |
| Starting values | A sensible default for each, and a range to search |
| Needs scaling | No |
| Missing values and categories | Handled without preparation in the histogram-based form |
| Stepped by | Round |
| Seen inside | Each new tree; training and validation error after each round |
| Cost | Rises with rounds and depth; modest |
| Explanations | Its own feature importance, and per-prediction contributions |
| Watch for | Overfits quietly when rounds are many and the rate is high; use "stop at the best" |

## The models

### Linear models

| Model | What it adds | Flexibility | Stepped by | Seen inside |
|---|---|---|---|---|
| Linear regression | The baseline for regression: a weighted sum of the features | None to tune. More features, or polynomial terms, make it more flexible. | Iteration by gradient descent; one step in closed form | Coefficients; fit against data; residuals |
| Ridge regression | A penalty that shrinks all coefficients towards zero | Regularisation strength: smaller is more flexible | Solver pass | Coefficients against strength |
| Lasso regression | A penalty that drives some coefficients exactly to zero, so it also chooses features | Regularisation strength: smaller is more flexible | Solver pass | Coefficients against strength, and which features drop out and when |
| Elastic net | Both penalties, mixed | Strength, and the mix between the two | Solver pass | As lasso |
| Logistic regression | The baseline for classification, with either penalty | Regularisation strength | Iteration | Coefficients; the decision boundary in two features |
| Generalised linear models (later) | Counts and skewed targets | Regularisation strength | Solver pass | Coefficients |

All of these need scaled features when a penalty is used, since the penalty treats every coefficient alike. The product says so when a penalised model is given unscaled data.

**Ridge or lasso?** Ridge when most features carry a little signal, or when features are correlated: it shares weight among them. Lasso when few features matter and a short list is wanted: it picks one of a correlated group and drops the rest, which makes its choice among them unstable. Elastic net when unsure.

### Trees and ensembles of trees

| Model | What it adds | Flexibility | Stepped by | Seen inside |
|---|---|---|---|---|
| Decision tree | Splits the data by one feature at a time. Easy to read; unstable alone. | Depth; smallest leaf | Not during fitting. The finished tree is replayed split by split. | The tree |
| Random forest | Many deep trees, each on a resample of the rows and a random choice of features, averaged. Averaging lowers variance. | Depth; features tried at each split. More trees steadies the result and does not overfit. | Tree | Any tree; error as trees are added; error on the rows each tree did not see |
| Gradient boosted trees | Many shallow trees in sequence, each fixing what is left. Lowers bias step by step. | Rounds, depth, learning rate | Round | Each new tree; training and validation error by round |
| Extremely randomised trees, AdaBoost (later) | Variations on the two ideas above | As above | Tree or round | As above |

**Forest or boosting?** A forest is hard to get wrong and needs little tuning: a good second baseline. Boosting usually scores higher on tabular data and needs care with rounds and rate. The two fail in opposite directions, which is why the product shows them on the same axes: a forest's validation error flattens as trees are added; a boosted model's turns back up.

### Other classic models

| Model | Suits | Flexibility | Stepped by |
|---|---|---|---|
| Nearest neighbours | Small data, when "similar rows have similar answers" is plausible | Number of neighbours: fewer is more flexible | One step |
| Support vector machine | Medium-sized data with a clear margin; text | Penalty; kernel and its width | One step |
| Naive Bayes | Text and counts; a fast baseline | Smoothing | One step |
| k-means | Grouping rows without labels | Number of clusters | Iteration |
| Gaussian mixture | Soft grouping, clusters of different shapes | Number of components; shape allowed | Iteration |
| Principal components | Fewer, uncorrelated features | Number kept | One step |
| Isolation forest | Finding unusual rows | Number of trees; share expected to be unusual | Tree |
| Local outlier factor | Unusual rows judged against their own neighbours, where "unusual" differs from one region of the data to another | Number of neighbours | One step |
| Quantile regression | A range in place of one number: the value the answer will be under nine times in ten | The quantile is chosen, not tuned; regularisation strength | Solver pass |
| Polynomial and interaction terms | A preparation step, not a model: lets any linear model bend and lets features combine | Degree: higher is more flexible, and quickly so | One step |
| Linear and quadratic discriminant analysis | Classification when each class is roughly bell-shaped; a fast and often strong baseline | Shrinkage; the quadratic form is the more flexible | One step |
| Hierarchical clustering | Grouping when the number of groups is not known in advance; small data | Where the tree of merges is cut | Merge |
| Density-based clustering | Groups of any shape, with rows that belong to none left unassigned | Neighbourhood size; smallest group | One step |
| Forecasting models (later) | Series through time | By model | Timestamp, in walk-forward evaluation |
| Gaussian process regression (later) | Small data where the uncertainty of each prediction matters | Kernel and its length scale; noise level | One step |
| Generalised additive models (later) | One readable curve per feature, added together: more flexible than a linear model and still explainable | Smoothness of each curve | Solver pass |
| Survival models (later) | Time until an event, when for some rows the event has not happened yet | Regularisation strength; by model | Solver pass, or round for the boosted form |
| Matrix factorisation (later) | Recommendations from who chose what | Number of factors; regularisation strength | Iteration |

Forecasting, when it arrives, starts with four: the two baselines below, exponential smoothing, ARIMA, and boosted trees on lagged values of the series. The last is an ordinary boosted model on features made from the past, and is often the strongest.

### Neural networks

| Model | Suits | Flexibility | Stepped by | Seen inside |
|---|---|---|---|---|
| MLP | Tabular data when trees are not enough; the body of other things | Width, depth, training time; weight decay, dropout | Iteration | Layers |
| Convolutional network | Images, and signals with local structure | Filters, depth, kernel size | Iteration | Feature maps and filters |
| Recurrent network, LSTM, GRU | Sequences | Hidden size, layers, sequence length | Iteration; timestep along a sequence | State at each timestep |
| Transformer | Language; long sequences | Blocks, width, heads | Iteration; token | The layer views |
| Diffusion model | Generating images and other continuous data, by removing noise a little at a time | Size of the denoising network; number of denoising steps | Iteration when training; denoising step when generating | The sample at every step, and the noise the network predicted |
| Variational autoencoder, GAN (later) | Generating; compact representations | Size of the bottleneck; balance between the two networks of a GAN | Iteration | Reconstructions and samples |
| Vision transformer (later) | Images, with enough data or a pretrained start | Blocks, width, patch size | Iteration | The layer views, with attention drawn over the image |
| Embedding model trained by contrast (later) | Search and retrieval: similar things placed near each other | Width; temperature | Iteration | Nearest neighbours; the embedding in two dimensions |

The views for these are in [Neural network views](neural-network-views.md) and [Seeing inside an LLM, layer by layer](llm-layer-view.md).

### Baselines

| Task | Baseline |
|---|---|
| Regression | Predict the average of the training target |
| Classification | Predict the most common class; and the class shares, for measures that need a score |
| Forecasting | Predict the last value; predict the value one season ago |

A baseline is on every leaderboard, placed automatically. A model that does not beat it has learned nothing, and the product says so.

## Choosing: what the product shows

When a user starts a new model, the first screen is the task and the dataset, not a list of algorithms. From the dataset's profile the product shows the catalogue filtered and ordered:

- Models that fit the task.
- For each, how well it suits this data: its size, its column types, whether it has missing values, whether the target is unbalanced.
- What each would need first: scaling, encoding, filling missing values.
- A suggested set to compare: a baseline, a simple model, and one or two stronger ones.
- A button to run that set as an [automatic comparison](search-and-training-setup.md): a small search for each, inside a budget, ranked on the leaderboard.

Two models can be put side by side from the catalogue before either is trained.

## Choosing: what the assistant does

The model builder agent reads the catalogue, the dataset's profile, and what has already been tried in the project.

| Asked | It answers with |
|---|---|
| "Which model should I use?" | A short list: a baseline, a first choice and an alternative. Each with a reason tied to a fact about the data ("48,000 rows, 23 columns, mixed types, 27% positive: boosted trees are the usual best here; start with logistic regression as the baseline"). And what it would not use here, and why. |
| "Ridge or lasso?" | The difference in terms of this data: how many features, how correlated the profile shows them to be, whether a short list of features is wanted. |
| "Why is my forest worse than boosting?" | The two models' errors on the same split, the reading for each, and whether the difference is larger than the noise. |
| "It's overfitting. What now?" | The reading from the [tuning view](bias-variance-and-tuning.md) with its figures, and the next step as a draft: a stronger penalty, a sweep of one parameter, a simpler model. |
| "How should I split this?" | A split method chosen from the profile, with the reason, as a draft the user reviews. |

The usual rules for the assistant hold: every figure it gives was read in that conversation, it lists what it read, and what it suggests arrives as a draft the user reviews before anything starts. Which model is best is decided by the leaderboard, not by the assistant; it says so.

## Limits to be honest about in the product

- **Guidance is a starting point.** "Boosted trees usually win on tabular data" is true often, not always. The catalogue says what is typical; the leaderboard says what happened.
- **Stepping varies by model.** Several models here fit in a single step. Each entry says so.
- **Defaults are not tuned for anyone's data.** They are where a search starts.
- **Two families are left out on purpose.** Networks on graph data and linear programming were considered and set aside for now.
- **Lasso's choice of features is not a finding.** Among correlated features it keeps one more or less by chance. The entry and the view both say this.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| BLD-13 | A catalogue entry for every built-in model, in one form, shown when choosing a model and indexed for the assistant | P1 |
| BLD-14 | Further classic models: extremely randomised trees, AdaBoost, generalised linear models | P2 |
| BLD-16 | Further classic models: quantile regression, polynomial and interaction terms, discriminant analysis, hierarchical and density-based clustering, local outlier factor | P1 |
| BLD-17 | Later classic models: Gaussian process regression, generalised additive models, survival models, matrix factorisation | P2 |
| BLD-18 | Diffusion models, from a template or pretrained | P1 |
| BLD-19 | Templates for variational autoencoders, GANs, vision transformers and embedding models trained by contrast | P2 |
| INS-12 | For penalised linear models: coefficients against regularisation strength | P1 |
| INS-13 | For ensembles of trees: error as trees or rounds are added, and for a forest the error on rows each tree did not see | P1 |
| AST-40 | The model builder recommends a short list from the catalogue, with reasons from the data | P1 |
| AST-41 | The model builder reads a trained model's errors and gives the bias and variance reading, with a next step as a draft | P1 |
| AST-42 | The model builder proposes a split and explains a split's warnings | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md). Baselines on the leaderboard are EVL-16.

## Open design points

- Where catalogue entries are kept, so that the screen, the tuning view and the assistant's index all read one source.
- Whether a team can add entries for its own models.
- How "suits this data" is worked out without pretending to more certainty than there is.
- Which library's implementation of each model is used, which decides what can be stepped. Design question D12.

## Related

- [Bias, variance and tuning](bias-variance-and-tuning.md): the views that use the flexibility parameters
- [Traditional machine learning models](traditional-ml.md): which models can be paused part-way
- [Neural network views](neural-network-views.md), including diffusion models stepped by denoising step
- [Search and training set-up](search-and-training-setup.md): the automatic comparison, which runs the suggested set
- [The assistant](assistant.md): the model builder agent
- [Stitch prompts](stitch-prompts.md), prompts 77, 78 and 82; on their own in [Stitch prompts to add: machine learning views](../stitch/ml-and-network-views.md)
- Runner component: [builders](../../backend/src/epochmirror/runner/builders/README.md)
