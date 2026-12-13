# frontend / features

One directory per area of the product. Each feature owns its screens and panels, uses [api](../api/README.md) to reach the backend, [state](../state/README.md) for shared selection, and [components](../components/README.md) for shared visuals.

| Feature | Purpose | Requirements |
|---|---|---|
| [home](home/README.md) | The landing screen: models from the user's chosen repositories, errors, and what is building. | HOM-1 to HOM-12, REP-4, REP-5, REP-7 |
| [account](account/README.md) | Signing in, the second step, and the user's sessions. | SGN-2 to SGN-6, SGN-8, SGN-9, SGN-11, SGN-14, SGN-15, SGN-17 |
| [workspace](workspace/README.md) | The main screen for one run. It hosts the step controls and cursor, and arranges the graph, inspector, timeline and playground panels around them. | RUN-1 to RUN-12, TML-1, TML-2, INT-2 |
| [graph](graph/README.md) | Draws the model's structure and shows where the run is. | BLD-3, RUN-3, RUN-11, INS-18 |
| [inspector](inspector/README.md) | Shows the values at the selected address, in the form that fits the layer: numbers, feature maps, state through time. Experiments on a model: concept probes, steering, activation patching, the loss landscape. | INS-1 to INS-17, INS-19 to INS-26 |
| [timeline](timeline/README.md) | Shows the history of a run and lets the user go back. | TML-1 to TML-8 |
| [playground](playground/README.md) | Where users use a model: predictions for predictive models, chat for language models. | INF-1 to INF-10 |
| [runs](runs/README.md) | Lists every run and lets the user find and compare them. | REG-1, REG-5, CMP-2, BLD-13, BLD-16, BLD-18, INT-7 |
| [registry](registry/README.md) | Shows what exists and where it came from. | REG-1 to REG-8, PIP-7 |
| [compute](compute/README.md) | Shows where runs execute and what that costs. | CMP-1 to CMP-14 |
| [pipelines](pipelines/README.md) | Shows model CI/CD. | PIP-1 to PIP-11 |
| [settings](settings/README.md) | Administration of a shared server, and the assistant's models. | SEC-3, SEC-4, SEC-6, SEC-7, AST-11 to AST-14, AST-19, AST-21, AST-23, AST-24, AST-35, AST-37 to AST-39, BIL-2, BIL-15 to BIL-18, BIL-25, BIL-26, SEC-8 to SEC-13, SGN-7, SGN-10, SGN-12, REP-1 to REP-3, REP-6 |
| [surgery](surgery/README.md) | Plans, checks and applies structural edits to a model. | SRG-1 to SRG-11 |
| [compare](compare/README.md) | Puts two things side by side and shows where they differ. | INS-5, XMD-1 to XMD-5 |
| [chains](chains/README.md) | Builds chains of models and steps through them. | CHN-1 to CHN-7 |
| [online](online/README.md) | Shows an online learning layer at work. | ONL-1 to ONL-15 |
| [tuning](tuning/README.md) | Shows failure rules and studies, including trials stopped early and the automatic comparison; the learning-rate finder, schedules and gradient clipping; what a study learned, quality against cost; the profiler, mixed precision and the batch-size finder. | TUN-1 to TUN-9, TUN-11 to TUN-21, TRN-10 to TRN-17 |
| [gym](gym/README.md) | Environments, Markov chains and agents: building them, stepping an agent by timestep and episode, values on states, what else could have happened. | GYM-1 to GYM-38, GYM-40 to GYM-43 |
| [prompts](prompts/README.md) | Prompt and retrieval tuning for language models: prompt versions, evaluation cases, graded runs, comparison case by case, retrieval set-ups and their measures. | PRM-1 to PRM-18 |
| [compression](compression/README.md) | Quantising, pruning and distilling a model, with sensitivity by layer, the before and after, and the variants side by side. | CPR-1 to CPR-10 |
| [governance](governance/README.md) | Model cards, experiment reports, results by group and safety checks. | GOV-1 to GOV-16 |
| [dashboard](dashboard/README.md) | Shows how everything is going at a glance: health, build statuses, key measures, charts and model drift. Health rules are seen, changed and defined here. | DSH-1 to DSH-21, DRF-1 to DRF-9 |
| [evaluation](evaluation/README.md) | Shows how good a model is, why it predicts what it does, and whether it is too simple or too flexible: the tuning view and the learning curve. The error browser: what a model gets wrong. Calibration, a threshold from costs, dependence curves and what-if. | EVL-2 to EVL-28, TUN-10, DAT-8 |
| [assistant](assistant/README.md) | The chat assistant, opened from the question box at the top right of every screen: which agent is answering, answers, sources, plans and proposed actions. | AST-1 to AST-10, AST-16 to AST-21, AST-25, AST-28, AST-30 to AST-34, AST-36, AST-40 to AST-42 |
| [billing](billing/README.md) | Shows what things cost: the billing dashboard by tool and service at any aggregate, estimates before starting, spend while running. | BIL-4 to BIL-15, BIL-18 to BIL-26 |
| [data](data/README.md) | Shows what a dataset looks like and whether it has changed, and makes the training, validation and test sets. Remedies for a rare class, the augmentation preview, leaking features. | EVL-1, DAT-1 to DAT-14 |

## Rules

- A feature never talks to the backend directly.
- A feature does not import another feature. What two features share goes in `components` or `state`. This holds for the assistant too: other features offer "Ask about this" through a shared control, and the assistant learns what is selected from `state`.
- Every feature README lists what it shows, what the user can do there, and the requirements it serves.
