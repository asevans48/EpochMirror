# frontend / features

One directory per area of the product. Each feature owns its screens and panels, uses [api](../api/README.md) to reach the backend, [state](../state/README.md) for shared selection, and [components](../components/README.md) for shared visuals.

| Feature | Purpose | Requirements |
|---|---|---|
| [workspace](workspace/README.md) | The main screen for one run. It hosts the step controls and cursor, and arranges the graph, inspector, timeline and playground panels around them. | RUN-1 to RUN-12, TML-1, TML-2, INT-2 |
| [graph](graph/README.md) | Draws the model's structure and shows where the run is. | BLD-3, RUN-3, RUN-11 |
| [inspector](inspector/README.md) | Shows the values at the selected address. | INS-1 to INS-11 |
| [timeline](timeline/README.md) | Shows the history of a run and lets the user go back. | TML-1 to TML-8 |
| [playground](playground/README.md) | Where users use a model: predictions for predictive models, chat for language models. | INF-1 to INF-10 |
| [runs](runs/README.md) | Lists every run and lets the user find and compare them. | REG-1, REG-5, CMP-2 |
| [registry](registry/README.md) | Shows what exists and where it came from. | REG-1 to REG-8, PIP-7 |
| [compute](compute/README.md) | Shows where runs execute and what that costs. | CMP-1 to CMP-14 |
| [pipelines](pipelines/README.md) | Shows model CI/CD. | PIP-1 to PIP-11 |
| [settings](settings/README.md) | Administration of a shared server, and the assistant's models. | SEC-3, SEC-4, SEC-6, SEC-7, AST-11 to AST-14, AST-19, AST-21, AST-23, AST-24, AST-35, AST-37 to AST-39 |
| [surgery](surgery/README.md) | Plans, checks and applies structural edits to a model. | SRG-1 to SRG-11 |
| [compare](compare/README.md) | Puts two things side by side and shows where they differ. | INS-5, XMD-1 to XMD-5 |
| [chains](chains/README.md) | Builds chains of models and steps through them. | CHN-1 to CHN-7 |
| [online](online/README.md) | Shows an online learning layer at work. | ONL-1 to ONL-15 |
| [tuning](tuning/README.md) | Shows failure rules and tuning studies. | TUN-1 to TUN-9 |
| [dashboard](dashboard/README.md) | Shows how everything is going at a glance: health, build statuses, key measures, charts and model drift. Health rules are seen, changed and defined here. | DSH-1 to DSH-21, DRF-1 to DRF-9 |
| [evaluation](evaluation/README.md) | Shows how good a model is and why it predicts what it does. | EVL-2 to EVL-11, TUN-10 |
| [assistant](assistant/README.md) | The chat assistant, opened from the question box at the top right of every screen: which agent is answering, answers, sources, plans and proposed actions. | AST-1 to AST-10, AST-16 to AST-21, AST-25, AST-28, AST-30 to AST-34, AST-36 |
| [data](data/README.md) | Shows what a dataset looks like and whether it has changed. | EVL-1, DAT-1 to DAT-4 |

## Rules

- A feature never talks to the backend directly.
- A feature does not import another feature. What two features share goes in `components` or `state`. This holds for the assistant too: other features offer "Ask about this" through a shared control, and the assistant learns what is selected from `state`.
- Every feature README lists what it shows, what the user can do there, and the requirements it serves.
