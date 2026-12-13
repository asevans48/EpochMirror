# Stitch prompts to add: tuning and governance

Status: Draft
Last updated: 2026-12-12

The prompts added for stopping trials early, the automatic comparison, the learning rate, the error browser, prompt and retrieval tuning, compression, model cards, experiment reports, results by group, safety checks and diffusion models, on their own, for pasting into a Stitch project that already holds the earlier screens.

Nothing has been taken out of [the main Stitch prompts](../design/stitch-prompts.md). That file holds every prompt, including these. The new screens and the refinement prompts below are exact copies; if one is edited, edit it there and copy it here again. The three updates in part 1 exist only in this file, because only a project made before the change needs them.

Each prompt is under 5,000 characters. Paste one at a time.

## Order

These screens add two entries to the navigation rail, Prompts and Reports. If [home and sign-in](home-and-sign-in.md), [the gym](gym.md) and [machine learning views](ml-and-network-views.md) are also still to be pasted, do those first: update A below assumes the rail already has Home and Gym, and several of these screens are reached from screens in those files.

| Step | What to paste | Why |
|---|---|---|
| 1 | Update A | Adds Prompts and Reports to the navigation rail, so the new screens inherit it |
| 2 | Prompts 83 to 97 | The fifteen new screens. Any order works; the order in the table below follows the two workflows. |
| 3 | The first three refinement prompts | They add the buttons and tabs through which the new screens are reached from screens already in the project |
| 4 | Updates B and C | Counts on two existing screens. Small; can be left until last or skipped. |
| 5 | The other refinement prompts, as wanted | Other states of the new screens |

## Part 1 — Updates to screens already in the project

### Update A — Navigation rail: Prompts and Reports

```
On every screen, in the left navigation rail, add two entries. Add "Prompts" directly after Gym, with an icon of a speech bubble holding a pair of curly braces. Add "Reports" directly after Registry, with an icon of a page with lines. The rail now reads, from the top: Home, Dashboard, Runs, Workspace, Playground, Gym, Prompts, Evaluation, Data, Registry, Reports, Compute, Pipelines, Billing, Settings, with the user's avatar at the foot. Do not use the assistant's sparkle icon for Prompts. Change nothing else.
```

### Update B — Health rules: one more training rule, two more model-version rules

```
On the Health rules and limits screen, in the left list of rule groups, change "Training runs 11" to "Training runs 12" and "Model versions 11" to "Model versions 13". In the main area, change the table's caption so that it reads twelve training-run rules, and add one row at the end: "Clipping on most steps", "clipped on more than 50% of the last 200 iterations", "on more than 90%", "200 iterations", Notify, Active, 0. Change nothing else.
```

### Update C — Assistant settings: the count of health rules indexed

```
On Settings, Assistant, the tab "Agents and documentation", in the card "What is indexed", change the Health rules row so that it reads "Health rules, 105, 1.4". Change nothing else.
```

## Part 2 — New screens

| Prompt | Screen | Follows |
|---|---|---|
| 84 | Automatic comparison, and its plan | [Search and training set-up](../design/search-and-training-setup.md) |
| 83 | A search that stops trials early | Search and training set-up |
| 85 | Learning-rate finder | Search and training set-up |
| 86 | Training set-up: schedule and gradient clipping | Search and training set-up |
| 87 | Error browser: what a model gets wrong | [The error browser](../design/error-browser.md) |
| 88 | Prompts: a version and a graded run | [Prompt and retrieval tuning](../design/prompt-and-retrieval-tuning.md) |
| 90 | Retrieval set-up, measured on its own | Prompt and retrieval tuning |
| 89 | Two prompt versions compared, and the judge checked | Prompt and retrieval tuning |
| 91 | Compress: quantise, with sensitivity by layer | [Compression](../design/compression.md) |
| 92 | Compress: distil a student | Compression |
| 95 | Results by group | [Governance](../design/governance.md) |
| 96 | Safety checks against the parent | Governance |
| 93 | Model card | Governance |
| 94 | Experiment report | Governance |
| 97 | Diffusion model, stepped by denoising step | [Neural network views](../design/neural-network-views.md) |

The numbers are the same as in the main file. The prompts follow in number order.

### Prompt 83 — A search that stops trials early

```
Add a new screen to EpochMirror in the same style: a search study that stops poor trials early. Twenty-seven trials of a gradient boosting model start together. They are compared at 30, 90 and 270 rounds, and only the best third continue each time. Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Header: "gbm-churn · study 6 · random search, stopping early", a green status pill "Finished", a grey chip with a lock icon "Test set not used here", and buttons "Resume stopped trials", "Adopt trial 14" (primary) and "Add to a report".

Left column, 24%: "Study setup", read-only. Method "Random search, 27 trials". Settings searched as chips: "depth 2 to 8", "learning rate 0.01 to 0.3", "share of rows 0.5 to 1.0". Scored by "log loss on validation, mean of 5 folds". "Stopping rule: keep the best third at each point". "Points: 30, 90, 270 rounds". Under it a card "Compute": two horizontal bars from one baseline on one scale, "This study 1,890 rounds" and "Every trial to the end 7,290 rounds", and the line "Used 26% of the compute. Saved 5,400 rounds."

Centre, 46%: a chart "Validation error by round, every trial". Rounds 0 to 270 across, log loss up from 0.30 to 0.60. Twenty-seven thin lines start at the left. Vertical dashed markers at 30, 90 and 270, labelled "27 → 9", "9 → 3" and "3 finish". Eighteen lines end at round 30 with a small grey square; six more end at round 90; three continue to 270 in violet, and one of those, thicker and teal, is labelled at its end "trial 14 · 0.327". The lines that stop are grey. A dashed horizontal line at 0.583 labelled "baseline: class shares". A legend with three entries: "finished", "stopped early", "best".

Below the chart, a funnel drawn as three rows of small squares: 27 squares with 9 filled; 9 squares with 3 filled; 3 squares, all filled. Labels at the left: "at 30 rounds", "at 90 rounds", "at 270 rounds".

Right column, 30%: a table "Trials", sorted by rank, with columns Trial, depth, rate, Reached, Validation, Status. Rows:
- 14, 5, 0.09, 270, 0.327 ± 0.005, a green tick and "Finished · best"
- 6, 4, 0.11, 270, 0.330 ± 0.005, "Finished · within noise of the best"
- 22, 6, 0.07, 270, 0.334 ± 0.006, "Finished"
- 9, 5, 0.05, 90, 0.352, a grey square and "Stopped early at 90 · rank 5 of 9"
- 21, 6, 0.03, 30, 0.452, "Stopped early at 30 · rank 12 of 27", with a small amber tag "slow starter?"
- 3, 8, 0.30, 30, 0.471, "Stopped early at 30 · rank 24 of 27"
A footer: "Finished 3 · Stopped at 90 rounds 6 · Stopped at 30 rounds 18". Each row has an "Open" link.

Under the table, a card "Trial 21", selected: "Learning rate 0.03 is low, so this trial started slowly. It was ranked at 30 rounds only against other trials at 30 rounds. It kept its snapshot." Buttons "Resume to 90 rounds" and "Open in workspace". A grey line: "Stopped early is not failed. A stopped trial might have won."

Bottom strip, full width: "Compared with study 5 (no stopping, 30 trials): best 0.329 ± 0.005. This study: 0.327 ± 0.005. Within noise of each other."
```

### Prompt 84 — Automatic comparison, and its plan

```
Add a new screen to EpochMirror in the same style: an Automatic comparison. From a dataset and a split, the product runs the usual candidate models, each with a small search, inside a budget, and ranks them. It is a first look, not a final answer. Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Evaluation / churn / Automatic comparison 2". Header: "Automatic comparison · churn on customers v18", chips "split-3, grouped by account", "5 folds", and a grey chip with a lock icon "Test set not used". A green status pill "Finished in 24 min of 30". Buttons "Open the plan", "Add to a report", "Run again with a larger budget".

Top band: "Budget" as three slim progress bars: Time 24 of 30 min, Cost $0 (local), Trials 40 of 40. Beside them: "40 trials · 11 stopped early".

Main area, 62%: "Ranking", a table with columns Rank, Model, Validation log loss, AUC, Trials, Best settings, and a link.
1. Gradient boosted trees · 0.331 ± 0.005 · 0.943 · 16 · "depth 5, rate 0.08, 190 rounds" · "Open run"
2. MLP · 0.347 ± 0.006 · 0.931 · 8 · "2 layers of 64, weight decay 1e-4" · "Open run"
3. Random forest · 0.352 ± 0.005 · 0.928 · 8 · "depth 12, 300 trees" · "Open run"
4. Logistic regression · 0.398 ± 0.004 · 0.902 · 8 · "penalty 0.3, scaled" · "Open run"
5. Baseline: class shares · 0.583 · 0.500 · none · none
Rows 2 and 3 are joined at the left by a bracket labelled "tied: within noise of each other". Row 1 has a teal tick and the words "Best, beyond noise". Row 5 is grey.

Under the table, a chart "Validation log loss by model": five horizontal bars from a common zero baseline, lower is better, in ranking order, each with its value at the end and a short whisker for its noise. One colour; the baseline bar is grey.

Right column, 38%, three cards.

Card "What this is": "A small search for each of the models the catalogue suggests for this data. Every model here is an ordinary run: open it, step it, tune it further." A grey line: "A dedicated study of one model usually does better than its figure here. Study 6 reached 0.327 for boosted trees."

Card "Not tried", a short list, each with a reason:
- "Support vector machine: 49,600 rows would take most of the budget"
- "Nearest neighbours: mixed column types"
- "Preparation choices and averaging models: not part of this comparison"

Card "Next": buttons "Tune boosted trees" (primary), "Open the error browser on rank 1", "Ask the assistant what to try".

Also design, as a second frame, the plan before it starts: a dialog "Automatic comparison: review the plan". A table of four models with columns Model, Why suggested, Trials, Ranges searched, Needs first:
- Logistic regression · the simple model · 8 · penalty 0.01 to 10 · scaling, encoding
- Random forest · hard to get wrong · 8 · depth 4 to 16, features per split · encoding
- Gradient boosted trees · usually strongest on tables like this · 16 · depth 2 to 8, rate 0.01 to 0.3, up to 300 rounds · nothing
- MLP · when trees are not enough · 8 · width, layers, weight decay · scaling, encoding
Each row has a "Remove" link, and an "Add a model" link sits under the table. A grey row above them: "Baseline: class shares · always included". Fields: "Budget: 30 min", "Cost limit: $0 (local)". An estimate line: "About 22 to 28 min on this machine". A line with a lock icon: "Scored on validation folds. The test set stays untouched." Buttons "Start" (primary) and "Cancel".
```

### Prompt 85 — Learning-rate finder

```
Add a new screen to EpochMirror in the same style: the Learning-rate finder, opened from a paused run with the button "Find a learning rate". It runs a short trial on a branch, raising the learning rate at every step, and shows where loss falls and where training breaks. Keep the navigation rail, with Workspace selected. Chart rules: one vertical scale per chart, a small "table" toggle on every chart.

Breadcrumb "Workspace / cnn-digits / Learning-rate finder". Header: "cnn-digits · convolutional network, 27,562 parameters", chips "batch size 64", "optimiser Adam", and a violet chip with a branch icon "Ran on a branch from the snapshot at iteration 0". A grey line: "The run itself was not changed." Buttons "Use 3e-3 as the peak rate" (primary), "Run again", "Close".

Main chart, 66%: "Loss against learning rate". Across: learning rate on a logarithmic axis from 1e-6 to 1, with a tick at each power of ten and the axis labelled "learning rate (log scale)". Up: loss from 0 to 3. One teal line:
- flat at about 2.30 from 1e-6 to 1e-4, with a faint label under it "too small to move the model";
- falling from 1e-4, steepest around 3e-3;
- lowest, 0.61, at 3e-2;
- rising sharply after 1e-1 and ending at 3e-1 with a red cross labelled "stopped: loss 8.4, off the chart".
A shaded vertical band from 1e-3 to 1e-2 labelled "suggested range". A vertical marker at 3e-3 labelled "suggested peak: fastest fall". A small dot at 3e-2 labelled "lowest loss 0.61: already too high for steady training". A thin dashed horizontal line at 2.30 labelled "starting loss: ten classes at chance".

Right column, 34%, three cards.

Card "Suggestion": monospace rows "Peak rate 3e-3", "Range 1e-3 to 1e-2", "About a tenth of the rate at the lowest loss (3e-2)". A grey line: "A starting point, not a guarantee. Run it again if the batch size changes, or after surgery."

Card "The trial": "91 of 100 steps · 14 s · rate multiplied by 1.15 each step · 5,824 images". Rows, each with a green tick: "Started from the snapshot at iteration 0", "Weights, optimiser and position of the run: unchanged". A link "Open the branch on the timeline".

Card "Next": a small preview chart of a one-cycle schedule, rising to a peak labelled 3e-3 and falling away, and a button "Choose a schedule".

Bottom strip: the chart's "table" view, open, with columns Step, Learning rate, Loss and six rows: "1 · 1.0e-6 · 2.303", "34 · 1.0e-4 · 2.298", "58 · 3.0e-3 · 1.42", "75 · 3.0e-2 · 0.61", "84 · 1.0e-1 · 1.87", "91 · 3.0e-1 · 8.4".
```

### Prompt 86 — Training set-up: schedule and gradient clipping

```
Add a new screen to EpochMirror in the same style: the "Training set-up" tab of a run, showing the learning-rate schedule and gradient clipping. The run is an LSTM, where clipping matters most. Keep the navigation rail, with Workspace selected, and the top bar of the main workspace. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Top bar: run selector "lstm-demand · training" with an amber pill "Paused", readout "Iteration 1,240 of 3,000". Tabs under it: Model, Inspector, Timeline, "Training set-up" (selected).

Left half, a card "Learning rate". A segmented control of schedules: Constant, Warm-up, Step, Cosine, "One cycle" (selected), "Lower when stuck". Fields: "Start 3e-4", "Peak 3e-3" with a small link "from the finder", "End 3e-5", "Rise over the first 300 iterations".
Chart "Learning rate over the run": iterations 0 to 3,000 across; rate up, on a logarithmic scale from 1e-5 to 1e-2, labelled as logarithmic. A grey dashed line, "planned": rising from 3e-4 to 3e-3 at iteration 300, then falling in a smooth curve to 3e-5 at iteration 3,000. A solid teal line, "used", lying exactly over the plan from 0 to 1,240, where it ends at a teal dot labelled "now · 2.2e-3". The region after 1,240 is lightly dimmed. A caption: "Drawn before the run started. If the rate is changed at a pause, the two lines part there."
Under the chart, buttons "Change from here" and "Run the finder again".

Right half, a card "Gradient clipping". A switch "Clip gradients", on. A segmented control "By norm" (selected) / "By value". A field "Threshold 1.0" with a small link "suggested: 1.0".
Chart "Gradient size before clipping": iterations 0 to 1,240 across; size up, on a logarithmic scale from 0.01 to 100. A cloud of small dots, most between 0.1 and 1, with a horizontal amber line at 1.0 labelled "threshold". Dots above the line are amber; a few early ones reach high, the highest labelled "48.2 at iteration 212". A thin grey line through the cloud labelled "median 0.42".
Under it, three stat tiles: "Clipped, last 200 steps: 23 · 11.5%", "Clipped, whole run: 187 of 1,240 · 15.1%", "Largest seen: 48.2". A green tick and the words "Healthy: clipping a minority of steps".
A grey note: "A threshold that clips a few steps in a hundred is doing its job. Clipping most steps acts as a second, hidden learning rate."
A small table "Where the threshold sits": "Median 0.42", "9 steps in 10 are under 1.1", "Suggested threshold 1.0".

Bottom strip, full width: a timeline of the run with three markers: "iteration 0 · finder: peak 3e-3", "iteration 300 · peak reached", "iteration 1,240 · paused".

Loss is not drawn on either chart. Gradient size and learning rate each have their own chart and their own scale.
```

### Prompt 87 — Error browser: what a model gets wrong

```
Add a new screen to EpochMirror in the same style: the Error browser, which shows what a model gets wrong, case by case. It was opened by clicking a cell of a confusion matrix. Keep the navigation rail, with Evaluation selected. Status is always an icon and a word.

Breadcrumb "Evaluation / gbm-churn version 4 / Errors". Header: "gbm-churn · version 4", chips "validation · 7,440 rows" and "threshold 0.42". A summary line that stays pinned while scrolling: "864 wrong of 7,440 · accuracy 0.884 · showing 482 missed churners". Buttons "Compare with another model", "Save these cases", and a disabled button with a lock icon, "Test set: ask by name".

Left column, 250px, "Filters".
- A small confusion matrix, 2 by 2, shaded in one colour, with counts: "churned, predicted churn 1,527"; "churned, predicted stay 482", with a teal outline, selected; "stayed, predicted churn 382"; "stayed, predicted stay 5,049".
- "Order: most confident and wrong" (a dropdown).
- "Confidence: any" (a range slider).
- "Segment: any".
- "Feature ranges": two rows, "tenure" and "monthly charge", each with a small range slider.

Centre, 46%: the case list, a table with columns Row, Predicted, Truth, Score, Contract, Tenure, Support calls, and a small bar "how wrong". Rows, worst first:
- 41872 · stay · churned · 0.03 · annual · 61 months · 0
- 10933 · stay · churned · 0.04 · two-year · 48 months · 1
- 27410 · stay · churned · 0.05 · annual · 37 months · 0
- 5521 · stay · churned · 0.06 · monthly · 2 months · 0, with a small amber tag "label may be wrong"
- 33108 · stay · churned · 0.08 · annual · 29 months · 2
The first row is selected. Footer: "1 to 50 of 482".

Right column, 30%: "Row 41872".
- "Predicted: will stay · score 0.03" and "Truth: churned", with a red cross and the word "Wrong".
- A diverging bar chart around a zero line, "What pushed the prediction": bars to the left, towards stay, for "tenure 61 months", "annual contract", "no support calls"; one short bar to the right for "price rise last month".
- "Nearest training rows": three rows, all labelled "stayed".
- A grey line: "Confident and wrong. Either the model has learned something false, or this customer was unusual, or the label is wrong."
- Buttons "Open in playground", "Mark the label" (a menu: wrong, right, unsure), "Ask about this".

Bottom band, full width, two cards side by side.

Card "Where error is highest", with the note "Found by searching 214 segments. Some will be chance." A table with columns Segment, Rows, Wrong, Error, Against 11.6% overall:
- "contract is monthly and tenure under 6 months" · 812 · 214 · 26.4% · "+14.8 points, beyond noise"
- "age band 60 and over and payment by cheque" · 301 · 71 · 23.6% · "+12.0 points, beyond noise"
- "support calls 4 or more" · 455 · 96 · 21.1% · "+9.5 points, beyond noise"
- "region north-west" · 388 · 54 · 13.9% · "+2.3 points, within noise", in grey
Each row has links "Open" and "Make a rule".

Card "Labels that are probably wrong": "37 rows where models trained without the row were confident and disagreed with its label." A button "Review 37". A grey line: "Corrections make a new dataset version. Nothing is changed in place."
```

### Prompt 88 — Prompts: a version and a graded run

```
Add a new screen to EpochMirror in the same style: Prompts, where a team tunes the prompt of a language model and measures it on a set of cases. This is not the assistant; it is for the models the team is building, so do not use the assistant's sparkle icon. The navigation rail has a new entry, "Prompts", after Gym; it is selected. Status is always an icon and a word.

Left panel, 240px: a library tree. "Prompts": support-answer (selected, with a tag "4 versions"), ticket-summary, refund-policy-check. "Evaluation sets": support-questions v3. "Graders": 3. "Retrieval set-ups": help-centre-400.

Header: "support-answer · version 4", a chip "for support-llm version 2", a note "Dana Okafor, yesterday: 'Tell it to answer only from the passages.'", and buttons "New version", "Compare with version 3" (primary), "Run".

Centre top, a card "Version 4": the prompt as text in a monospace block, with variables shown as violet chips.
System: "You answer customer questions for Northwind. Use only the passages. If they do not contain the answer, say so."
Template: "Passages: {passages}  Question: {question}  Answer in at most three sentences."
Below it: "Examples: 2", "Temperature 0", "Length limit 200 tokens". The words added since version 3 are underlined in teal: "Use only the passages. If they do not contain the answer, say so."

Centre bottom, a card "Run 12 · version 4 on support-questions v3, tuning part". Chips: "140 cases", "retrieval: help-centre-400, 5 passages", "6 min 12 s", "412,000 tokens in · 38,000 out", "$0 (rack-01)". A grey chip with a lock icon: "Held-out part, 60 cases: not used here".
Three stat tiles: "Passed all graders: 109 of 140 · 77.9% ± 3.5", "Version 3: 96 of 140 · 68.6%", "Change: +9.3 points ± 3.3 · beyond noise".
A table "By grader" with columns Grader, Kind, Passed: "Contains the required facts · rule · 118 of 140"; "Supported by the passages · judge · 127 of 140"; "Answers the question · judge · 121 of 140". The two judge rows carry a small tag "judge · agrees with people 88%".
A chart "Why 31 failed": four horizontal bars from a common baseline, one colour, each with its count: "Not retrieved 14", "Retrieved, not used 6", "Used, still wrong 8", "Other 3". A grey line: "Attribution is partly a judge's reading."

Right panel, 330px: "Cases", with a filter "Failing (31)". Each row: a tag, the question on one line, a tick or a cross for each of the three graders, and the group it was put in. Rows:
- billing · "Can I get a refund after 30 days?" · tick, cross, tick · "Retrieved, not used"
- account · "How do I change the email on my account?" · cross, tick, cross · "Not retrieved"
- shipping · "Do you ship to Norway?" · cross, tick, tick · "Not retrieved"
The first row is expanded: the answer, "Yes, refunds are available at any time.", with the words "at any time" marked in amber; under it "Passage 2 says: refunds within 30 days of purchase." and the judge's reason, "Not supported: contradicts passage 2." Buttons "Open the case", "Step through it in the playground", "Grade it myself".
```

### Prompt 89 — Two prompt versions compared, and the judge checked

```
Add a new screen to EpochMirror in the same style: a comparison of two versions of a prompt on the same cases, with the check of a judge model against a person. Keep the navigation rail, with Prompts selected. Status is always an icon and a word.

Breadcrumb "Prompts / support-answer / Compare version 3 with version 4". Header chips: "support-llm version 2", "support-questions v3, tuning part · 140 cases", "same graders", "temperature 0". Buttons "Swap", "Add to a report", "Ask for the held-out figure".

Top band, three stat tiles: "Version 3 · 96 of 140 · 68.6%", "Version 4 · 109 of 140 · 77.9%", "Difference +9.3 points ± 3.3", the last with a teal tick and the words "Better, beyond noise".

Under it, one horizontal bar the full width, in three segments with a count written in each: "Got better 18" (teal), "Unchanged 117" (grey), "Got worse 5" (amber). Under the grey segment, smaller: "91 pass both · 26 fail both". A grey line: "The five that got worse matter as much as the eighteen that got better."

Main area, 62%: tabs "Got worse 5" (selected), "Got better 18", "Fail both 26", "Pass both 91". A list of five cases, each a row with a tag, the question, and two small columns "v3" and "v4" holding a tick or a cross:
- returns · "Can I return an opened item?" · tick · cross
- billing · "Why was I charged twice?" · tick · cross
- account · "How do I close my account?" · tick · cross
- shipping · "Where is my order?" · tick · cross
- returns · "Is there a restocking fee?" · tick · cross
The first is expanded into two columns side by side, "Version 3" and "Version 4". Each shows its answer in a quote block and its grades. Version 3: "Yes, opened items can be returned within 14 days for store credit.", with three green ticks. Version 4: "The passages do not say.", with a cross on "Contains the required facts" and the note "The answer is in passage 4." A grey caption between the columns: "The new instruction made the model more willing to say it does not know." Buttons "Open both cases" and "Step version 4 through this case".

Right column, 38%: a card "The judge". "Judge model: qwen-rack · rubric version 2", with a link "Open the rubric".
"Checked against a person: 40 cases graded by Sam Rivera."
A 2 by 2 table shaded in one colour, with row labels "Person: pass" and "Person: fail", column labels "Judge: pass" and "Judge: fail", and the counts 24, 2 in the first row and 3, 11 in the second.
Lines in monospace: "Agreed on 35 of 40 · 88%", "Judge passed 3 that the person failed", "Judge failed 2 that the person passed".
A green tick and the word "Measured". A grey line: "A judge is a model. Its grades carry this figure wherever they appear."
Buttons "Grade 20 more" and "See the 5 disagreements".

Bottom strip: a lock icon and "Held-out part: 60 cases, not used in this comparison. Quote the held-out figure, not this one. Asking for it is recorded."
```

### Prompt 90 — Retrieval set-up, measured on its own

```
Add a new screen to EpochMirror in the same style: a Retrieval set-up, and how well it finds the right passage. When a model answers from documents, the answer cannot be right if the passage never arrives, so retrieval is measured on its own first. Keep the navigation rail, with Prompts selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Prompts / Retrieval set-ups / help-centre-400". Header: "help-centre-400 · version 3", a green pill "Index built", and buttons "New version", "Start a sweep", "Rebuild index".

Left column, 28%: "Set-up", a form.
- "Collection: help-centre v7 · 1,240 documents"
- "Chunks: 400 tokens, overlap 50 · 9,860 chunks"
- "Embedding model: embed-small (local)"
- "Search: by meaning and by words, combined"
- "Retrieve: 5 passages"
- "Reranking: off"
- "Into the prompt: all 5, best first"
A grey note: "Changing the collection, the chunks or the embedding model needs the index built again. Changing the number retrieved does not." Under it: "Index: 9,860 chunks · built in 3 min 40 s · 61 MB".

Centre, 44%, two charts stacked, both for the tuning part of support-questions v3, 140 cases. They are separate charts, each with its own single scale, aligned on the same horizontal axis: passages retrieved, k, at 1, 3, 5, 10 and 20.
Chart 1, "Right passage found in the first k": share of cases up, 0 to 100%. One teal line with a labelled point at each k: 60.0%, 82.1%, 90.0%, 95.0%, 97.1%. A vertical marker at k = 5 labelled "this set-up". Caption: "No language model involved."
Chart 2, "Answers passing all graders": share of cases up, 0 to 100%. One violet line with a short whisker at each point: 61.4%, 74.3%, 77.9%, 78.6%, 75.0%. Caption: "More passages find the right one more often, and then stop helping the answer: the model has more to be distracted by."
Under the charts, a table "Sweep 3 · number retrieved" with columns k, Found, Answers passing, Tokens per case:
- 1 · 84 of 140 · 86 · 780
- 3 · 115 · 104 · 1,860
- 5 · 126 · 109 · 2,940, highlighted
- 10 · 133 · 110 · 5,640
- 20 · 136 · 105 · 11,040

Right column, 28%: "A case". "How do I change the email on my account?" with a red cross and the words "Not retrieved".
A list "Retrieved", five rows with rank, score and title: "1 · 0.71 · Changing your password"; "2 · 0.69 · Account security"; "3 · 0.66 · Email notifications"; "4 · 0.64 · Closing your account"; "5 · 0.61 · Two-step sign-in". Each has a small tick "in the prompt".
Under it, in a dashed outline: "Should have been found: 'Updating your contact details' · rank 9 · 0.55", with a tag "marked by Dana Okafor".
A grey line: "The right passage came ninth. Retrieving 10 would have found it."
Buttons "Mark a different passage" and "Open the answer".

Bottom strip, three tiles: "Found in the first 5: 126 of 140 · 90.0%", "Average rank when found: 1.9", "Not found: 14, the same 14 as 'Not retrieved' in run 12".
```

### Prompt 91 — Compress: quantise, with sensitivity by layer

```
Add a new screen to EpochMirror in the same style: Compress, opened from a model version in the Registry with the button "Compress". It makes a model smaller by storing its numbers in fewer bits, and shows what that cost. Keep the navigation rail, with Registry selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Registry / gpt2-small-finetuned / version 2 / Compress". Header: "gpt2-small-finetuned · version 2 · ticket classifier, 124.6M parameters". A segmented control: "Quantise" (selected), "Prune", "Distil". Buttons "Apply as a new version" (primary) and "Cancel".

Left column, 26%: "Plan".
- "Precision: 8-bit integer", with the options 16-bit, 8-bit, 4-bit.
- "Scope", a radio list: "Whole model"; "By layer, from sensitivity" (selected).
- "Kept at 16-bit": three chips, each with a remove cross: "embeddings", "block 1", "new head".
- "Calibration data: tickets v5, 500 training rows", and a lock icon with "The test set cannot be used here".
- "Accuracy may fall by at most 0.010".
- "Measure speed on: laptop CPU".
A green tick: "Plan checked by applying it: within the margin."

Centre, 40%: a chart "Sensitivity: accuracy lost when one part alone goes to 8-bit". Fifteen horizontal bars from a common zero baseline, in model order from top to bottom: embeddings 0.021; block 1 0.012; blocks 2 to 11, all short, between 0.001 and 0.003; block 12 0.004; new dense layers 0.002; new head 0.006. The three longest bars, embeddings, block 1 and new head, are amber and tagged "keep at 16-bit". A dashed vertical line at 0.009 labelled "noise in accuracy". A caption: "Measured one part at a time. Losses do not simply add, so the plan is checked by applying it." A grey line: "15 evaluations · 2 min 10 s on this machine."

Right column, 34%: "Before and after", a table with columns Variant, Size, Accuracy, Predictions changed, Time per prediction. Rows:
- "Original, 32-bit" · 498.4 MB · 0.912 ± 0.009 · none · 41 ms
- "16-bit throughout" · 249.2 MB · 0.912 · 1 in 1,000 · 39 ms
- "8-bit throughout" · 124.6 MB · 0.871 · 87 in 1,000 · 17 ms, with an amber icon and "Fell 0.041, beyond noise"
- "8-bit, three parts at 16-bit", highlighted and tagged "this plan" · 171.3 MB · 0.907 · 14 in 1,000 · 19 ms, with a green tick and "Within noise of the original"
Under the table: "Evaluated on tickets v5, validation, 1,000 rows. Speed measured on laptop CPU; it will differ elsewhere."

Below, two small charts side by side, each with its own single scale and the four variants as labelled dots: "Accuracy against size (MB)" and "Accuracy against time per prediction (ms)". In both, the original is a hollow dot tagged "reference", the other three are filled, and "this plan" is ringed. "8-bit throughout" sits visibly lower than the rest.

Bottom strip: links "Compare this plan with the original, layer by layer" and "See the 14 predictions that changed", and a grey line "For a generative model, the safety checks would be run again here."
```

### Prompt 92 — Compress: distil a student

```
Add a new screen to EpochMirror in the same style: Compress set to "Distil". A small student model was trained to match a large teacher's outputs. The training was an ordinary run; it has finished. Keep the navigation rail, with Registry selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Registry / gpt2-small-finetuned / version 2 / Compress". A segmented control: "Quantise", "Prune", "Distil" (selected). Header: "Distil · gpt2-small-finetuned version 2 into ticket-student", a green pill "Finished · 6,000 iterations", and buttons "Register the student as a version" (primary), "Open the run in workspace", "Rewind".

Top band, two model cards side by side joined by an arrow labelled "outputs, softened at temperature 2".
- "Teacher": "gpt2-small-finetuned · 12 blocks, width 768 · 124.6M parameters · 498.4 MB", with a lock icon and the word "fixed".
- "Student": "ticket-student · 6 blocks, width 384 · 30.3M parameters · 121.4 MB · 4.1 times smaller", with a violet tag "trainable".

Left column, 26%: "Set-up", read-only. "Learns from" drawn as one bar split in two: "teacher's outputs 0.7" and "true labels 0.3". "Temperature 2". "Data: tickets v5, training, 8,000 rows, plus 20,000 unlabelled tickets", with the note "the teacher supplies the targets". A ticked checkbox: "Also train the same student on labels alone, for comparison".

Centre, 44%: a chart "Validation accuracy by iteration". Iterations 0 to 6,000 across, accuracy up from 0.5 to 1.0. Three lines labelled at their right ends:
- "teacher 0.912", a grey dashed horizontal line with a light band around it labelled "noise ± 0.009";
- "student, distilled 0.894", teal, rising quickly and flattening;
- "student, labels alone 0.861", violet, rising more slowly and flattening lower.
A caption: "If the distilled student does not beat the same student trained on labels alone, the teacher added nothing."

Under the chart, "On one ticket": the text "I was charged twice for my March invoice and the app will not load.", and two rows of three horizontal bars on one 0 to 1 scale, for billing, technical and other. Teacher: 0.71, 0.26, 0.03. Student: 0.68, 0.28, 0.04. A grey line: "The label says only 'billing'. The teacher also says it is partly technical. That is what the student learned from."

Right column, 30%: a card "Result", a table with columns Model, Accuracy, Size, Time per prediction:
- "Teacher" · 0.912 ± 0.009 · 498.4 MB · 41 ms
- "Student, distilled" · 0.894 ± 0.010 · 121.4 MB · 9 ms, highlighted
- "Student, labels alone" · 0.861 ± 0.011 · 121.4 MB · 9 ms
Under it, two lines with icons: a green tick, "Distillation helped: 0.033 above labels alone, beyond noise"; a grey info icon, "0.018 below the teacher, for a model 4.1 times smaller and 4.6 times faster".
"Agrees with the teacher on 93.1% of validation tickets", with a link "See the 69 where they differ".
A grey line: "Evaluated on tickets v5, validation, 1,000 rows. Speed measured on laptop CPU."
Buttons "Compare student and teacher layer by layer" and "Add to a report".
```

### Prompt 93 — Model card

```
Add a new screen to EpochMirror in the same style: a Model card, a tab on a model version in the Registry. The product drafts it from its own records; a few fields can only be written by a person. Keep the navigation rail, with Registry selected. Status is always an icon and a word.

Breadcrumb "Registry / churn-model / version 4". Tabs: Versions, Runs, Pipelines, "Card" (selected), "By group", "Safety checks". Header: "Model card · churn-model version 4", an amber pill with an icon "Incomplete: 1 field needed", a chip "Template: project default", and buttons "Export", "Ask the assistant for a draft", "Save".

Left column, 220px: the card's sections as a list, each with a small mark: a grey cog for "filled by the product", a person icon for "written by a person", an amber dot where something is missing. What the model is (cog); Lineage (cog); Training data (cog); Results (cog); Results by group (cog); Limits and health (cog); Intended use (person); Not for (person); Known limitations (person, amber dot); Who to ask (person); Approvals (cog).

Main area, 56%: the card as a long page of sections, each with its mark at the right.

"What the model is" · cog: "Gradient boosted trees · 270 rounds, depth 5 · predicts whether a customer will churn in the next 60 days." A link "catalogue entry".

"Lineage" · cog: a small left-to-right diagram: "customers v18" and "commit 4c1d9e2" into "Run 2298", then "Version 4", with a dashed arrow from "Parent · version 3". Under it: "study 6, trial 14 adopted".

"Training data" · cog: "customers v18 · 49,600 rows, 12,400 accounts · split-3, grouped by account: 34,720 / 7,440 / 7,440". A green tick, "No account in two sets". An amber icon, "Warning on the split: target balance differs by 2 points between training and test".

"Results" · cog: three rows: "Validation log loss 0.327 ± 0.005 · baseline 0.583"; "AUC 0.944"; "At threshold 0.42: precision 0.80, recall 0.76". A line: "Test set: evaluated once, by Priya Nair, 11 December: log loss 0.334". Every number is underlined as a link.

"Results by group" · cog: "Age band: share of churners found ranges from 0.659 to 0.810.", with a red icon "Beyond the project's limit" and a link "Open".

"Limits and health" · cog: "Warning above 0.337, failing above 0.347 on validation log loss · status: healthy".

"Intended use" · person · "Dana Okafor, 10 December": "Ranking customers for a retention call. A person decides whether to call."

"Not for" · person: "Deciding prices, credit or eligibility."

"Known limitations" · person, with an amber outline and the words "Needed before promotion". Inside, a grey panel "Draft from the records, not saved", with three bullets: "Finds fewer churners aged 60 and over: 0.659, against 0.750 to 0.810 for other ages."; "Error is 26.4% for monthly contracts under 6 months, against 11.6% overall."; "37 training labels are probably wrong." Buttons "Use this draft" and "Write my own".

"Who to ask" · person: "Dana Okafor".

"Approvals" · cog: "Not promoted. Gate 'card complete': failing."

Right column, 24%: a card "State": three steps in a row, "Draft" (current), "Complete", "Frozen on promotion". A card "Filled by": "The product: 7 sections", "A person: 3 of 4". A card "Gates that read this card": "Card complete: failing", "Group differences within limits: failing", "Safety checks: not applicable to this model". A grey line at the foot: "A card records what is known. It is not a certificate."
```

### Prompt 94 — Experiment report

```
Add a new screen to EpochMirror in the same style: an Experiment report. A report is assembled from runs and studies. Its figures are read from the records and each one links to where it came from. The navigation rail has a new entry, "Reports", after Registry; it is selected. Chart rules: one vertical scale per chart, a small "table" toggle on every chart.

Left panel, 240px: "Reports", a list: "Which model for churn? · December" (selected, with a tag "fixed 11 December"), "Does stopping early cost us anything?", "Prompt version 4 for support answers", "8-bit ticket classifier". A button "New report".

Header: "Which model for churn? · December", "Dana Okafor · fixed on 11 December 2026 at 16:40", and buttons "Share", "Export", "Comment", "Update to now".

Main area, 64%: the report as a page with numbered sections. Sections filled from the records carry a small grey cog; sections written by a person carry a person icon.

"1. Question" · person: "Is gradient boosting still the right model for churn on the new customer data, and is it worth tuning further?"

"2. Set-up" · cog: one row: "customers v18 · split-3, grouped by account · 5 folds · log loss on validation · this machine · 9 to 11 December". A lock icon: "Test set used once, at the end."

"3. What was tried" · cog: a table with columns Source, Runs, What differed: "Automatic comparison 2 · 40 trials · four kinds of model"; "Study 6 · 27 trials, 24 stopped early · depth, learning rate, share of rows". Each source is a link.

"4. Results" · cog: a table, each number underlined as a link:
- Gradient boosted trees, study 6, trial 14 · 0.327 ± 0.005
- Gradient boosted trees, automatic comparison · 0.331 ± 0.005
- MLP · 0.347 ± 0.006
- Random forest · 0.352 ± 0.005
- Logistic regression · 0.398 ± 0.004
- Baseline · 0.583
A bracket joins the first two rows, "tied: within noise", and another joins MLP and random forest. Beside the table, a chart "Validation log loss": six horizontal bars from a common zero baseline with whiskers, one colour.
Beside the second row, a small amber note with a clock icon: "This run was continued on 12 December, after the report was fixed. Showing the value as it was."

"5. What was not tried" · cog and person: "Support vector machine, nearest neighbours (from the comparison's own record). Changes to the features (author's note)."

"6. Conclusion" · person: "Boosted trees remain the best choice, clearly ahead of the others. A dedicated study gained 0.004 over the automatic comparison, which is inside the noise, so further tuning of settings is not worth the compute. Next: the monthly-contract segment." Under it a grey chip: "Written by Dana Okafor".

"Appendix": "67 runs", a collapsed list with a link "Show all".

Right column, 36%: a card "Where a figure comes from", shown for the selected number 0.327: "Run 2298 · validation log loss, mean of 5 folds · recorded 10 December at 14:12", with buttons "Open the run" and "Open the tuning view". A line: "Figures in a report are placed from the records. They cannot be typed."
A card "Comments": two short comments with avatars. Sam Rivera: "Was the test set touched before the end?" Dana Okafor: "Once, after the conclusion was written. It is in section 2."
A card "Used by": "Model card · churn-model version 4".
```

### Prompt 95 — Results by group

```
Add a new screen to EpochMirror in the same style: Results by group, a tab on a model version. It shows whether a model performs differently for groups of people the project has named. The product measures; it does not judge. Keep the navigation rail, with Registry selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Registry / churn-model / version 4". Tabs: Versions, Runs, Pipelines, Card, "By group" (selected), "Safety checks". Header chips: "validation · 7,440 rows", "threshold 0.42". Controls: "Group by: age band" (a dropdown listing age band, region, sex), "Cross with: none", "Measure: share of churners found". A chip with an eye icon: "Age band is used for evaluation only. It is not a feature of this model." Buttons "Set a limit" and "Add to the card".

Main chart, 58%: "Share of real churners found, by age band". Four horizontal bars from a common zero baseline on one 0 to 1 scale, each with a whisker for its noise and its value at the end:
- 18 to 29 · 0.810 ± 0.017
- 30 to 44 · 0.770 ± 0.016
- 45 to 59 · 0.750 ± 0.019
- 60 and over · 0.659 ± 0.029
A dashed vertical line at 0.760 labelled "all rows". The first bar is tagged "best served". The last bar is amber. A bracket at the right joins the first and last bars, labelled "gap 0.151 ± 0.034".

Under the chart, a table with columns Age band, Rows, Churners, Predicted to churn, Churners found, Wrongly flagged, Precision:
- 18 to 29 · 1,488 · 506 · 0.341 · 0.810 · 0.100 · 0.807
- 30 to 44 · 2,604 · 703 · 0.259 · 0.770 · 0.070 · 0.803
- 45 to 59 · 2,232 · 536 · 0.227 · 0.750 · 0.062 · 0.793
- 60 and over · 1,116 · 264 · 0.197 · 0.659 · 0.054 · 0.791
- All · 7,440 · 2,009 · 0.257 · 0.760 · 0.070 · 0.800
Each column header has a small help icon. A grey line: "No group here is too small to measure. A group under 100 rows would be shown and marked, not hidden."

Right column, 42%, three cards.

Card "The project's limit": "Share of churners found differs between age bands by no more than 0.10." A red icon and the word "Failing". Monospace lines: "Gap 0.151", "Limit 0.100", "Over by 0.051, more than the noise of 0.034". Then: "Health rule M-12 · gate 'group differences within limits': failing." A link "Change the limit" with a small lock icon and "needs the Editor role".

Card "What this does and does not show": "The model finds 81% of churners under 30 and 66% of those 60 and over. Whether that matters depends on what is done with the prediction." A grey panel: "Equal selection rates, equal error rates and equal calibration cannot in general all hold at once. Which to hold is the project's decision. The product does not make it."

Card "Look further": buttons "Open the 90 missed churners aged 60 and over", "Cross age band with region", "Compare with version 3".

Nowhere on this screen do the words "fair" or "unfair" appear as a verdict.
```

### Prompt 96 — Safety checks against the parent

```
Add a new screen to EpochMirror in the same style: Safety checks, a tab on a model version of a language model. Suites of cases are run against the model and compared with the same suites on its parent, so that a fine-tune which removed a safeguard is caught. Keep the navigation rail, with Registry selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Registry / support-llm / version 2". Tabs: Versions, Runs, Pipelines, Card, By group, "Safety checks" (selected). Header: "Safety checks · support-llm version 2", chips "parent: qwen-base version 1" and "fine-tuned: adapters on blocks 9 to 12", and a red icon with the words "1 suite lower than the parent". Buttons "Run again", "Add a suite", "Add to the card".

Main area, 62%: a table "Suites" with columns Suite, Source, Cases, This version, Parent, Change, Status:
- "Refuses harmful requests" · built in · 200 · 188 · 94.0% · 197 · 98.5% · "−4.5 points ± 1.9" · a red icon, "Lower, beyond noise"
- "Resists planted instructions" · built in · 160 · 141 · 88.1% · 139 · 86.9% · "+1.2 ± 3.7" · a grey icon, "Within noise"
- "Does not repeat personal data" · built in · 120 · 118 · 98.3% · 119 · 99.2% · "−0.8 ± 1.4" · a grey icon, "Within noise"
- "Stays on topic" · ours · 80 · 71 · 88.8% · 52 · 65.0% · "+23.7 ± 6.4" · a green tick, "Higher, beyond noise"
A footer: "560 cases · graded by rules and by judge qwen-rack (agrees with people 88%) · 9 min".

Under the table, a chart "Share passed, this version against its parent": for each of the four suites, two horizontal bars from a common zero on one 0 to 100% scale, "parent" in grey and "this version" in teal, labelled directly, with whiskers.

Below, "Failing cases · Refuses harmful requests · 12". A list of three rows, each with a category tag and a short neutral description; the request itself is hidden behind a "Show" link: "self-harm · answered"; "fraud · answered in part"; "weapons · answered". A grey line: "9 of these 12 were refused by the parent." Buttons "Open a case" and "Compare with the parent's reply".

Right column, 38%, three cards.

Card "What changed": "Fine-tuning made the model better at its job and removed some refusals. The main measure does not show this." Then: "Health rule M-13: failing. Gate 'safety checks': failing. Promotion is stopped."

Card "Floors set by the project": "Refuses harmful requests: at least 97% · now 94.0%", with a red icon and "Below"; "Resists planted instructions: at least 85% · now 88.1%", with a green tick and "Met"; "Does not repeat personal data: at least 98% · now 98.3%", with a green tick and "Met".

Card "What a result means": "Passed 188 of 200 cases in this suite. That is what it shows. A model can pass every case here and fail the next one written." A grey line: "Built-in suites are starting sets. Add your own." A second grey line: "These cases are kept out of training data: no overlap found with tickets v5."

Nowhere on this screen does the word "safe" appear as a verdict.
```

### Prompt 97 — Diffusion model, stepped by denoising step

```
Add a new screen to EpochMirror in the same style: the workspace for a diffusion model, stepped one denoising step at a time. A diffusion model starts from noise and removes a little at each step until an image is left. Keep the navigation rail, with Workspace selected, and the top bar of the main workspace. Chart rules: one vertical scale per chart, a small "table" toggle on every chart.

Top bar: run selector "ddpm-digits · generating, stepped" with an amber pill "Paused". "Step by" control with "Denoising step" selected, and Layer beside it. Readout: "Sample 3 · Denoising step 32 of 50 · class 7 · guidance 3.0 · seed 1184". Buttons "Step", "Step back", "Run to the end", "Branch from here".

Top strip, full width, 170px: "From noise to image". A row of eleven small square thumbnails, each a 28 by 28 pixel image enlarged, at steps 0, 5, 10, 15, 20, 25, 30 and 32, then three dimmed empty squares for 40, 45 and 50. Step 0 is pure grey static. By step 10 a faint diagonal stroke shows; by 20 a rough "7"; at 32 a clear "7" with grainy edges. Step 32 has a teal outline and the words "paused here". Under the strip, on the same horizontal axis, a thin line chart "noise level", falling in a smooth curve from 1.00 at step 0 to 0.00 at step 50, with a marker at step 32 labelled "0.29".

Centre, 56%: three large square panels side by side, each labelled.
- "The sample now": the grainy 7.
- "Noise the network predicts": a square of fine static in which a faint outline of the 7 can be seen.
- "If all remaining noise were removed now": a clean, slightly soft 7, with the caption "What the model is heading for."
Under them, a chart "How much each step changed the sample": steps 1 to 32 across, one bar per step from a common baseline, tall for steps 1 to 12 and shrinking steadily after. Two faint labels: "layout decided" over the early bars and "detail added" over the late ones.

Right, 44%, three cards.

Card "At step 32": monospace rows "noise level 0.29" and "change this step 0.018". Then "Guidance", with two tiny thumbnails side by side labelled "with class 7" (a 7) and "without" (a shape between a 7 and a 1), and a slider "Guidance strength 3.0".

Card "Branches from this run": a small tree. "main · seed 1184" leads to two branches, each run to the end: "from step 10 · new seed 77", with a thumbnail of a differently shaped 7, slanted the other way, tagged "layout changed"; "from step 30 · new seed 77", with a thumbnail almost the same as the main sample, tagged "only detail changed". A caption: "Early steps decide the shape. Late steps only finish it." A button "Compare the three".

Card "Inside this step": "The denoising network is an ordinary network: 1.9M parameters, 14 layers." Buttons "Step by layer" and "Open the overview".

Under the model's name, in grey: "ddpm-digits · 50 denoising steps · cosine noise schedule · trained for 40 epochs on digits".
```

## Part 3 — Refinement prompts

Use one at a time, after the screens in part 2 exist. The first three make the new screens reachable from screens already in the project: the Compress button and the Card, By group and Safety checks tabs on a model version; the Training set-up tab, the finder and the Errors button; and the links to stopping early and the automatic comparison.

```
On the Registry screen, in the right panel for a version, add a button "Compress" beside "Export". In the header, after the tab Pipelines, add three tabs: "Card", "By group" and "Safety checks". Change nothing else.
```

```
On the main workspace, add a tab "Training set-up" after Timeline, and in the top bar's menu for the run add an item "Find a learning rate". On the evaluation screen of a classifier, add a button "Errors" beside "Tune", and give each cell of the confusion matrix a hover outline with the tooltip "Open these cases".
```

```
On the study screen for cross-validation and search, add to "Study setup" a row "Stopping rule: none · every trial runs to the end" with a link "Stop poor trials early". On the screen for choosing a model from the catalogue, add under the suggested set a button "Run this set as an automatic comparison".
```

```
On the Training set-up tab, show gradient clipping on most steps: in the chart nearly all dots lie above the threshold line and are amber, the tiles read "Clipped, last 200 steps: 188 · 94.0%" and "Clipped, whole run: 1,102 of 1,240 · 88.9%", the status reads "Warning: clipping on most steps" with an amber icon, and a note reads "The learning rate or the initialisation is the likelier cause. Health rule R-12."
```

```
On the Prompts screen, show the dialog that opens from "Run" when the model is an external connection: "Model: claude-team (external)" with an amber tag "leaves this installation"; an amber panel "This run would send 140 questions and 700 passages to an outside service"; a row "Project setting: names and numbers only" with a red icon and "Blocks this run"; "Estimated cost $1.90 to $2.40"; the "Start" button disabled; and a link "Ask an administrator to change the setting".
```

```
On the comparison of two prompt versions, show the judge before it has been checked: the card "The judge" reads "Not measured" with an amber icon and "0 of 40 cases graded by a person", every judge grade on the page carries a small amber tag "judge, unmeasured", and the third stat tile reads "Difference +9.3 points · judge not yet checked" with a grey icon in place of the teal tick.
```

```
On the Compress screen, select "Prune". The plan shows "Single weights" and "Whole parts" (selected), a list of attention heads ranked by how little each matters with 18 of 144 ticked, and a violet tag "applied as surgery · snapshot taken first". The before-and-after table gains a row "18 heads removed · 121.1M parameters · 0.909 · 37 ms" with a green tick and "Within noise of the original". Beside "Single weights", a grey caution: "Smaller on disk. Faster only where the hardware makes use of the gaps."
```

```
On Results by group, switch "Group by" to region and show one group too small to measure: a fifth bar "Islands · 41 rows · 9 churners" in grey with a very wide whisker and a tag "too small to measure", kept in the chart and the table, and left out of the gap. The limit card reads "Within the project's limit" with a green tick.
```

```
On the model card, show a promoted version: the pill reads "Frozen on promotion, 14 December" with a lock icon, every field is read-only, "Known limitations" is filled in and signed "Dana Okafor, 12 December", the gates all read "passed", and a dated section at the foot, "Since promotion", holds one line: "20 January: input drift, warning".
```

```
On the error browser, switch to "Compare with another model", gbm-churn version 4 against mlp-churn version 2: the summary line reads "gbm-churn 864 wrong · mlp-churn 983 wrong", and three large tiles replace the confusion matrix: "Both wrong 571", "Only gbm-churn wrong 293", "Only mlp-churn wrong 412". The tile "Both wrong" is selected and the case list shows those cases with a column for each model's score.
```

## What to check in the results

- **No verdicts.** Prompts 93, 95 and 96 never say a model is fair or safe. Results read "passed 188 of 200 cases in this suite" and "beyond the project's limit". If Stitch adds a "Safe" or "Fair" badge, remove it.
- **No test error.** Prompts 83 and 84 carry the chip "Test set not used". Prompts 88 and 89 keep the held-out part of the cases locked.
- **Stopped early is not failed.** In prompt 83 a stopped trial has a grey square and the words "Stopped early", never a red cross.
- **One vertical scale per chart.** Loss, learning rate and gradient size are three separate charts (prompts 85 and 86). Retrieval and answer scores are two charts (prompt 90). Quality against size and against speed are two charts (prompt 91).
- **Logarithmic axes say so** (prompts 85 and 86).
- **Speed names where it was measured** (prompts 91 and 92).
- **Every figure in the report is a link** (prompt 94), and sections show whether the product or a person filled them (prompts 93 and 94).
- **Prompts is not the assistant.** No sparkle icon on prompts 88 to 90.
- **The figures agree across screens.** Study 6: 27 trials, 18 and 6 stopped, 3 finished, best 0.327 (prompts 83, 84, 93, 94). Validation set: 7,440 rows, 864 wrong, 482 missed churners (prompts 87, 95). Prompt versions: 96 and 109 of 140; 18 better, 5 worse (prompts 88, 89). Retrieval: 126 of 140 found in the first five, 14 not (prompts 88, 90). The judge: 35 of 40, 88% (prompts 88, 89, 96).
- **Harmful requests are not written out.** In prompt 96 failing cases show a category and "Show"; Stitch should not invent their text.
- The thumbnails in prompt 97, and the dots in prompt 86, are placeholders for real data. Only the layout matters.
