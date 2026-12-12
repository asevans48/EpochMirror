# examples

## Purpose

Worked examples that show users how to do real tasks. Each one follows a primary workflow from [01 — Scope](../docs/scope/01-scope.md) and matches an exit scenario in [05 — Roadmap](../docs/scope/05-roadmap.md).

Each example will hold a small dataset or a pointer to one, a model spec or build, and a walkthrough of the steps in the frontend.

## Planned examples

| Example | Shows | Phase |
|---|---|---|
| Linear regression, iteration by iteration | Build, train, step, watch the coefficients move, predict | 1 |
| Inside an MLP | Pause at a layer, read activations and gradients, snapshot, rewind | 1 |
| Bring your own model | Run an unmodified PyTorch model | 1 |
| Rescue a diverging run | Breakpoint on NaN, rewind, lower the learning rate on a branch | 2 |
| Laptop to cloud | Start a run locally, move it to a cloud GPU, step it there, let it park | Platform 1 |
| A retraining pipeline | New data triggers a pipeline; a gate fails; open the failed stage and step through it | Platform 2 |
| Gradient boosting, round by round | See each new tree and the error after it | Model 1 |
| Choosing between three models | Split once, train a logistic regression, a boosted model and an MLP, compare on the leaderboard, set the threshold | 2 |
| Cross-validate and search | Five folds, a random search over depth and learning rate, adopt the best, see which features matter | Model 1 |
| Watching a model drift | Send in prediction records and later outcomes for a model used elsewhere; see input drift rise before performance falls; let drift trigger a retrain | Platform 2 |
| A rule of our own | Define a rule on recall for one segment, try it against last month, run it in observe mode, switch it on | 2 |
| Ask which model to use | From the question box, ask which model fits a dataset; read the sources; open the new-run form filled in; start the run | Assistant 1 |
| Choosing the assistant's models | Connect a self-hosted model, run it against the tool-call check set, give tool calls to one model and answers to another | Assistant 1 |
| Ask the documentation | Ask how to do something in your own words; read the passages that were brought in and their scores; see what happens when the documentation does not cover it | Assistant 1 |
| Let the assistant rescue a run | Plan first; then approve a rewind and a lower learning rate on a new branch; undo it from the conversation | Assistant 2 |
| CI/CD set up by an agent | Describe the retraining you want; the pipelines agent drafts the pipeline, triggers and gate; review it in the editor; approve the first run | Assistant 3 |
| When the data changes | A new dataset version drifts; the dashboard warns; a data gate stops the retrain | Platform 2 |
| Chat, token by token | Pause a reply inside a block and inspect attention | Model 2 |
| An LLM from the ground up | Train a tokeniser, define the architecture, pretrain, chat with snapshots along the way | Model 2 |
| Fine-tune by replacing the head | Strip the head, add layers, freeze the rest, train, chat | Model 3 |
| New deep layers in a pretrained LLM | Insert blocks, confirm output is unchanged, train only the new blocks | Model 3 |
| LLM into classifier | Build a chain, step stage by stage, drill into a stage | Model 4 |
| An online learning layer | Attach to a trained model, send feedback, step one update, roll back | Model 4 |
| A bandit on an LLM layer | Tap a layer, define four actions, send rewards, step a decision and read each action's expected reward and uncertainty | Model 4 |
| Base against fine-tuned | Step two models in lockstep and find where they diverge | Model 4 |
| When a new layer will not train | A failure rule trips; a tuning study finds settings that work | Model 5 |

## Status

Not started.
