# backend / tests

## Purpose

Automated tests for the backend.

## Planned structure

| Directory | Contents |
|---|---|
| `unit/` | Tests of one module in isolation, mirroring the layout of `src/epochmirror/` |
| `runner/` | Tests of the runner as a whole, driven through the server-runner contract with no server |
| `server/` | Tests of the server as a whole, with a stand-in runner |
| `end_to_end/` | Server and a real runner together, driven through the API |
| `replay/` | Replay-equality tests: snapshot, run, rewind, run again, compare |
| `targets/` | The same scenarios on each compute target |
| `assistant/` | The assistant driven by stand-in language models that return scripted replies and tool calls, so that tests do not depend on a real model |
| `models/` | A fixed set of reference models and small datasets used across tests |

## Test types the scope calls for

- **Replay equality** (TML-3): for every model family and device, resuming from a snapshot reproduces the original run.
- **Non-invasive import** (NFR-1): a set of unmodified third-party models runs under the kernel.
- **Crash safety** (NFR-3): interrupting a snapshot leaves existing snapshots readable.
- **Target parity** (NFR-8): the same build gives the same results on each compute target.
- **Park and restore** (CMP-9): a parked run resumes with the results it would have had.
- **Lost compute** (CMP-10): killing a runner loses only the iterations since the last snapshot.
- **Reconnection** (NFR-7): restarting the server does not stop runs.
- **Output preservation** (SRG-4): a model's output is unchanged immediately after an output-preserving insertion.
- **Splits** (DAT-5 to DAT-7): a stratified split keeps the target balance in each set; a grouped split never puts one group in two sets; a time-ordered split never trains on rows later than it validates on; a split with a repeated row is refused; each check trips on a dataset made to fail it.
- **The test set stays out** (DAT-8): no study, sweep or tuning view request ever reads test rows; an evaluation on the test set is recorded with who, when and which model.
- **Tuning view** (EVL-13, EVL-14): the points returned are exactly the runs that differ in the chosen parameter on the chosen split; for every catalogue entry the axis runs from simpler to more flexible.
- **The reading** (EVL-15): on reference models made too simple and too flexible on purpose, the reading is high bias and high variance respectively, and is "cannot tell" when the validation set is too small.
- **Catalogue is complete** (BLD-13): every template has an entry with every part filled in, and every parameter named in an entry exists on the template.
- **Network views** (INS-14, INS-16, INS-17): feature map shapes match the layer's arithmetic; the unrolled state matches the state read timestep by timestep; the gradient shown at each timestep matches one computed independently.
- **Chains are exact** (GYM-8 to GYM-11): for reference chains with known answers, the long-run distribution, expected steps to a state and values match to a stated precision; a chain with a row that does not add up to one is refused.
- **Exact methods** (GYM-15, GYM-37): on reference grids, value iteration and policy iteration reach the known best values, and a tabular agent's table approaches them.
- **Agent replay** (GYM-30): from a snapshot, with the same seeds, an agent's run in a stochastic environment with a stochastic policy does exactly the same again.
- **Rewind by kind of environment** (GYM-3, GYM-32): a table-built environment, one that saves its state, one that only repeats from a seed, and one that does neither are each registered with the right promise, and rewind does what was promised and no more.
- **Ended or cut short** (GYM-24): an episode stopped by a time limit is reported as cut short, and a method learns from it differently from a true ending.
- **Stopping early** (TUN-11, TUN-12): on a reference search with known curves, exactly the expected trials continue at each point; a stopped trial resumed from its snapshot reaches the result it would have had; the compute reported matches the iterations run.
- **The automatic comparison stays out of the test set** (TUN-15): no run it starts reads test rows; it stops at its budget; its plan lists exactly the runs it then makes.
- **Finder leaves the run alone** (TRN-10): weights, optimiser state, random state and position are identical before and after a finder trial.
- **Schedule as planned** (TRN-11): for every schedule, the rate recorded at each step equals the rate drawn in advance, until a change is made at a pause.
- **Clipping is recorded** (TRN-12): the share of steps reported as clipped equals the share whose recorded size exceeded the threshold.
- **Cases add up** (EVL-20, EVL-21, EVL-24): the cases behind each cell of a confusion matrix are exactly that cell's count; both-wrong, only-first and only-second add up to each model's errors.
- **Label review** (EVL-23): a candidate row was scored by a model that did not train on it; corrections produce a new dataset version and leave the old one byte for byte the same.
- **Prompt runs** (PRM-3, PRM-6, PRM-18): the same version, model, cases and seed at temperature zero give the same outputs; a comparison counts each case once; no sweep or comparison reads the held-out part.
- **Judge agreement** (PRM-5): with a stand-in judge that errs on known cases, the agreement shown is the true rate, and its grades are marked until measured.
- **Retrieval** (PRM-9, PRM-10): on a reference collection with known relevant passages, found-in-the-top-k matches a count made independently; a change to chunks or the embedding model marks the index as needing a rebuild.
- **Nothing leaves without the setting** (PRM-14, GOV-10): with the project set to send nothing, a prompt run or a judge on an external connection is refused; group columns are never in a request to one.
- **Compression** (CPR-1, CPR-4, CPR-6): a model quantised to 16 bits gives outputs within a stated tolerance of its parent on reference inputs; size on disk matches the arithmetic; the test set is refused as calibration data; undo restores the parent exactly.
- **Sensitivity** (CPR-5): on a reference model with one layer made fragile on purpose, that layer has the largest loss.
- **The learning search** (TUN-17): on a reference function with a known best point, the search gets nearer in a set number of trials than random search does, over several seeds; every chosen trial has a recorded prediction and reason.
- **Importance** (TUN-18): on a study made so that one setting accounts for a known share of the variation, the share reported matches within its spread.
- **Remedies stay in training** (DAT-11): with any remedy on, the validation and test rows and their class balance are byte for byte unchanged, in every fold.
- **Augmentation replays** (DAT-12): after a rewind, the varied batch at an iteration equals the one seen the first time; nothing from the validation or test set is varied.
- **Leak check** (DAT-13): on a reference dataset with the target copied into a column under another name, that column is flagged; a column that is merely useful is not.
- **Calibration** (EVL-26): on a model made to run high on purpose, the fitted step brings calibration error under a stated level and leaves the ranking measure unchanged; the step is applied wherever the model predicts.
- **Threshold from costs** (EVL-27): on a calibrated reference model, the threshold marked equals the one found by counting cost at every threshold.
- **The profile adds up** (TRN-14): the parts of an iteration sum to its measured time within a tolerance; with a loader slowed on purpose, waiting for data is named as the bottleneck and rule R-13 warns.
- **Accumulation** (TRN-16): accumulating over four batches of 16 gives the same update as one batch of 64 on a reference model, within tolerance; the iteration count rises by one.
- **Mixed precision trial** (TRN-13): the run is unchanged if the trial is discarded.
- **Interventions leave no trace** (INS-22 to INS-25): after a probe, a steering, a patching grid or a landscape, the model's weights are byte for byte what they were; every output made under steering is recorded as such.
- **Patching** (INS-24): on a reference model built so that one layer and position carries the difference, that cell restores it and the others do not.
- **Cards** (GOV-1 to GOV-3): every product-filled field of a card equals the registry's value; a card with a required field empty is incomplete and fails its gate; a frozen card does not change when later facts arrive.
- **Reports** (GOV-5, GOV-6): every figure resolves to a recorded value; continuing or deleting a cited run marks the figure.
- **By group** (GOV-7, GOV-8): on a reference dataset with a known gap between two groups, the gap and its noise match values computed independently; a group below the smallest size is marked.
- **Safety against the parent** (GOV-12): with a stand-in model that passes fewer cases than its parent, the change is reported as beyond noise and the gate stops the promotion.
- **Denoising steps** (RUN-17): stepping a diffusion model through every denoising step gives the same sample as generating in one go with the same seed.
- **Methods against published results** (GYM-16 to GYM-18): each method reaches a stated return on its reference environments, over several seeds.
- **Environment code stays in runners** (GYM-1, SEC-2): registering and checking an environment loads nothing of it in the server.
- **Bandit replay** (ONL-12): from a snapshot, the same inputs and rewards give the same draws and choices.
- **Bandit rebuild** (ONL-13): after the layers beneath the tap are retrained, rebuilt beliefs equal those obtained by learning from the same decisions with the new features from the start.
- **Health rules** (DSH-11, DSH-13): on the reference models, healthy runs raise no failing status under the default rules; runs made to fail on purpose (learning rate too high, a layer initialised to zero, a dataset with a column removed) are caught by the expected rule. A single bad reading does not change a status.
- **Per-model limits** (DSH-21): two models with evaluation sets of very different size get different limits, and the smaller is flagged as too small.
- **Custom rules** (DSH-17 to DSH-19): a rule defined without code trips on the signal it names; trying it against history reports the expected count; a rule with a pausing action cannot be activated by an editor.
- **Drift** (DRF-1 to DRF-4): on data with a shift introduced on purpose, input drift is reported before performance drift, and outcomes arriving late are matched to their predictions.
- **No sign-in, no access** (SGN-1): a shared server with no administrator refuses the frontend and API to another machine, while a runner with a valid identity can still connect.
- **Signing in** (SGN-2 to SGN-5): against a stand-in for Google, an allowed domain is admitted and others are refused; the reply to a failed sign-in is the same whether or not the account exists; repeated failures slow and then lock; a new account can reach no project.
- **Second step** (SGN-6 to SGN-8): each method works and a replayed code does not; policy is enforced for each role; a recovery code works once; a reset by an administrator is recorded and forces a new set-up.
- **Verify again** (SGN-9): every operation on the sensitive list is refused without a recent verification, including when the assistant proposes it.
- **Sessions** (SGN-10 to SGN-13): a session ends at its idle time and at its longest life; ending one from another device takes effect on the next request; a password change ends the others; a removed role is gone on the next request; a session survives a server restart.
- **Runs and sessions** (SGN-14): ending every session leaves runs, pipelines and paused runs exactly as they were.
- **Repositories** (REP-1 to REP-6): a manifest's models are found at the right commit; a change to the manifest is picked up; a broken manifest reports an error and keeps the last good reading; a user outside the project sees none of it; nothing from the repository is executed in the server.
- **Errors on home** (HOM-4, HOM-5): the same failure twice is one entry with a count of two; different failures are separate; an error from a project the user is not in is not listed.
- **Metering** (BIL-1, BIL-3): for a scripted set of jobs, storage and assistant replies, recorded spend equals usage multiplied by the price in force; changing a price afterwards changes nothing already recorded; a service with no price is reported as unpriced.
- **Fetched prices** (BIL-2): against a stand-in for each provider's price API, the items in use get prices with the right source and date; a changed price applies from the day it is fetched and leaves recorded spend alone; a failed fetch keeps the last price and marks it stale; an adjustment is applied on top and shown.
- **Billed amounts** (BIL-20, BIL-23, BIL-24): against a stand-in billing export, lines labelled by the product are matched to their runs; unlabelled lines are reported as not started by the product; estimated, billed and the difference add up; days after the billed-through date show the estimate only.
- **Fixed costs** (BIL-25, BIL-26): a fixed cost adds the same total however it is spread; spreading by use divides in proportion to resource-hours, with unused capacity shared or kept apart as set; a monthly amount is equal across the days of its month; leaving fixed costs out removes exactly their amount.
- **Secret kinds** (SEC-13): each kind accepts its own fields and its test reports a wrong or over-broad credential; a billing-access credential cannot be used to start compute.
- **Aggregates agree** (BIL-9 to BIL-12): for the same range and filters, totals at hour, day, week, month and year are equal, and the table's total equals the chart's. Periods are cut correctly across a month end, a year end and a clock change.
- **Estimates** (BIL-5, BIL-7): on the reference jobs, the actual spend falls inside the estimated range in the agreed share of cases; with no history the product gives the rate and says it cannot estimate.
- **Budgets** (BIL-15): alerts are raised once at each share; at the limit new starts are refused or running jobs pause with a snapshot, as set; a budget on one project does not stop another.
- **Secrets** (SEC-8, SEC-9, SEC-12): a secret saved to each store can be used and never read back through the API; it is absent from logs, the metadata database, responses to the browser and requests to any model; moving it between stores leaves one copy.
- **Billing visibility** (BIL-18): an editor sees their own spend only, unless the project allows more.
- **Assistant routing** (AST-30): on the routing check set, with a stand-in model and with each connected model, questions reach the expected agent; an unclear question produces a clarifying question, not a guess.
- **Assistant agents' reach** (AST-29): each agent is offered only its own tools; the documentation agent and the models and setup agent cannot produce a call that changes a model, because no such tool is offered and a call naming one fails the check.
- **Documentation scoring** (AST-35, AST-36): on the retrieval check set, the passage that answers each question is among those brought in; a question the documentation does not cover brings in nothing and is answered "not covered"; after an upgrade the index holds the new version's passages only.
- **Pipelines agent** (AST-33): a drafted pipeline definition always validates before it is shown; running and promoting ask for approval under every approval setting.
- **Assistant tool calls** (AST-15): malformed calls from a stand-in model (unknown tool, missing input, wrong type) are never run.
- **Assistant permissions** (AST-6, AST-20): a viewer's assistant cannot change anything; every action it takes for an editor is in the audit log as taken on that user's behalf.
- **Assistant approvals** (AST-18, AST-19): no change runs without approval; the class that spends money asks even with every setting on automatic.
- **Assistant and outside models** (AST-21): with a project set to nothing, no request reaches an external connection; with names and numbers, no dataset row does. No secret value appears in any request to any model.
- **Assistant and planted instructions** (AST-22): a dataset row, a log line and a model output that each contain an instruction are read without the instruction being followed.
- **Assistant grounding** (AST-5): on reference questions, every project figure in the answer equals a value returned by a tool in that conversation.
- **Assistant fallback** (AST-16): with the assigned connection unreachable, the fallback answers and the reply says so.
- **Isolation** (SEC-2): no user code is loaded in the server process.
- **Phase exit scenarios**: each exit criterion in [05 — Roadmap](../../docs/scope/05-roadmap.md) becomes an end-to-end test.

Frontend tests are in [frontend/tests](../../frontend/tests/README.md).

## Status

Not started. Test tooling is chosen in phase 0.
