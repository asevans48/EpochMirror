# EpochMirror documentation

## Scope documents

Read in order.

| Document | Answers |
|---|---|
| [00 — Vision](scope/00-vision.md) | What are we building, for whom, and why? |
| [01 — Scope](scope/01-scope.md) | What is in, what is out, what are the primary workflows, and what is in the first release? |
| [02 — Requirements](scope/02-requirements.md) | What exactly must the product do? |
| [03 — Architecture](scope/03-architecture.md) | What are the frontend, the server and the runner, and how do they fit together? |
| [04 — Glossary](scope/04-glossary.md) | What do our terms mean? |
| [05 — Roadmap](scope/05-roadmap.md) | In what order do we build it? |
| [06 — Open questions and risks](scope/06-open-questions.md) | What needs confirming, what is undecided, and what could go wrong? |

## Decisions

[Architecture decision records](adr/README.md) hold each significant technical decision, with its context and alternatives.

## Design

- [Seeing inside an LLM, layer by layer](design/llm-layer-view.md): how a user views an individual layer, and what they see when adding layers.
- [Neural linear bandits on LLM layers](design/neural-linear-bandits.md): how a bandit attaches to a layer, what the user sets up and sees, and its limits.
- [Traditional machine learning models](design/traditional-ml.md): evaluation, splits, preprocessing, explanations, search, data drift, and which models can be stepped.
- [Bias, variance and tuning](design/bias-variance-and-tuning.md): the creator for training, validation and test sets, the tuning view of error against a parameter, the learning curve, and the reading of which way a model errs.
- [The model catalogue](design/model-catalogue.md): each built-in model planned out (linear, ridge, lasso, trees, forests, boosted trees and others), and how the assistant helps choose.
- [Neural network views](design/neural-network-views.md): feature maps for convolutional networks, state and gradient through time for recurrent networks, an overview for any network, and diffusion models stepped by denoising step.
- [Search and training set-up](design/search-and-training-setup.md): stopping poor trials early, the light automatic comparison of the usual models, the learning-rate finder, schedules and gradient clipping.
- [The error browser](design/error-browser.md): what a model gets wrong, as cases; the segments where it does worst; labels that are probably wrong.
- [Prompt and retrieval tuning](design/prompt-and-retrieval-tuning.md): versioned prompts measured on cases with graders, comparison case by case, and retrieval measured on its own and end to end.
- [Compression](design/compression.md): quantisation, pruning and distillation, sensitivity by layer, and the before and after.
- [Governance](design/governance.md): model cards, experiment reports, results by group and safety checks.
- [Search insight](design/search-insight.md): a search that learns from its trials, which settings mattered, and quality against cost.
- [Imbalance, augmentation and calibration](design/imbalance-augmentation-and-calibration.md): remedies for a rare class, augmentation with a preview, a calibration step, a threshold from costs, and a check for leaking features.
- [Training performance](design/training-performance.md): the profiler, mixed precision, the batch-size finder and gradient accumulation.
- [Interpretability](design/interpretability.md): concept probes, steering, activation patching, the loss landscape, and dependence curves and what-if for tabular models.
- [Dashboard design](design/dashboard.md): project, model health and run dashboards; health statuses; which chart for which measure.
- [Health rules and limits](design/health-rules.md): the default rules for runs, added layers, online and bandit layers, pipelines, model versions, data and the system, and how they will be validated.
- [Model drift](design/model-drift.md): six kinds of drift for a model version, where the records come from, and what the view shows.
- [The assistant](design/assistant.md): the chat assistant opened from the question box; what it answers and does; the models behind it and how one is chosen for each task.
- [Cost and billing](design/cost-and-billing.md): what is metered, estimates before and during a job, the billing dashboard by tool and service, budgets, billing settings, and where credentials are kept.
- [The home screen and repositories](design/home.md): the landing screen, how models are found in connected repositories, errors, and what is building.
- [Sign-in and sessions](design/sign-in-and-sessions.md): signing in with Google or a password, the second step, sessions, and asking again for sensitive actions.
- [The gym](design/gym.md): reinforcement learning in its own right. Environments through the Gymnasium interface, Markov chains, agents with exact, tabular and approximated methods, deterministic and stochastic, and how an agent is stepped and rewound.
- [Stitch prompts](design/stitch-prompts.md): prompts that generate first visual designs of the React frontend in Google Stitch.
- [Stitch prompts to add: home, repositories, sign-in and sessions](stitch/home-and-sign-in.md): prompts 56 to 62 on their own, with the updates an existing Stitch project needs first. A copy; the main file above still holds everything.
- [Stitch prompts to add: the gym](stitch/gym.md): prompts 63 to 73 on their own, with the updates an existing Stitch project needs first. Also a copy.
- [Stitch prompts to add: machine learning views](stitch/ml-and-network-views.md): prompts 74 to 82 on their own: the tuning view, the split creator, the model catalogue and the network views. Also a copy.
- [Stitch prompts to add: tuning and governance](stitch/tuning-and-governance.md): prompts 83 to 97 on their own: stopping early, the automatic comparison, the learning rate, the error browser, prompts and retrieval, compression, cards, reports, fairness, safety checks and the diffusion model. Also a copy.
- [Stitch prompts to add: insight and performance](stitch/insight-and-performance.md): prompts 98 to 107 on their own: search insight, quality against cost, a threshold from costs, the augmentation preview, the profiler, and the interpretability experiments. Also a copy.

## Development

[Development guide](development/README.md) explains how the repository is organised, the boundaries between the applications, and how work moves from requirement to merged change.

## The skeleton

- [Backend](../backend/README.md): the server, the runner, and what they share.
- [Frontend](../frontend/README.md): the React application, organised by feature.
- [Examples](../examples/README.md): planned worked examples, one per primary workflow.
