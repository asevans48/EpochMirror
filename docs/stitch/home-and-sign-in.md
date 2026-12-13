# Stitch prompts to add: home, repositories, sign-in and sessions

Status: Draft
Last updated: 2026-12-12

The prompts added for the landing screen and for sign-in, on their own, for pasting into a Stitch project that already holds the screens from prompts 1 to 55.

Nothing has been taken out of [the main Stitch prompts](../design/stitch-prompts.md). That file still holds every prompt, including these. The new screens and the refinement prompts below are exact copies; if one is edited, edit it there and copy it here again. The four updates in part 1 exist only in this file, because they are needed only by a project made before the change.

Each prompt is under 5,000 characters. Paste one at a time.

## Order

| Step | What to paste | Why |
|---|---|---|
| 1 | Updates A and B | The new screens say "keep the navigation rail, with Home selected" and name the new settings entries. The existing project has neither yet. |
| 2 | Prompts 56 to 62, in any order | The seven new screens |
| 3 | Updates C and D | Two counts on existing screens. Small; can be left until last or skipped. |
| 4 | The six refinement prompts, as wanted | States of the new screens, and two additions to existing ones |

Do not paste prompt 1 again into the existing project. It has changed in the main file (Home in the rail, the avatar at its foot), but pasting it again would produce a second workspace screen. Update A makes the same change to the screen that is already there.

## Part 1 — Updates to screens already in the project

Stitch may change only the screen that is selected when a prompt is pasted. If the rail or the settings sub-navigation is still the old one on some screen afterwards, select that screen and paste the same update again.

### Update A — Navigation rail: Home and the avatar

```
On the main workspace of EpochMirror, update the slim navigation rail at the far left. Add a Home icon as the first entry, above Dashboard, so the rail reads from the top: Home, Dashboard, Runs, Workspace, Playground, Evaluation, Data, Registry, Compute, Pipelines, Billing, Settings. Keep Workspace selected. At the foot of the rail add the user's round avatar with initials; it opens a small menu with "Account" and "Sign out". Use this rail on every screen of the app from now on. Change nothing else.
```

### Update B — Settings: two new entries in the sub-navigation

```
On the Settings screen of EpochMirror, update the left sub-navigation so that it reads, from the top: Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log. Keep the entry that is selected now selected. Use this sub-navigation on every Settings screen from now on. Change nothing else.
```

### Update C — Health rules: the count of system rules

```
On the Health rules and limits screen, in the left list of rule groups, change "System 12" to "System 14". Change nothing else.
```

### Update D — Assistant settings: the count of health rules indexed

```
On Settings, Assistant, the tab "Agents and documentation", in the card "What is indexed", change the row "Health rules, 87, 1.4" to "Health rules, 89, 1.4". Change nothing else.
```

## Part 2 — New screens

| Prompt | Screen | Follows |
|---|---|---|
| 56 | Home: models from chosen repositories, building now, errors | [The home screen and repositories](../design/home.md) |
| 57 | Sign in | [Sign-in and sessions](../design/sign-in-and-sessions.md) |
| 58 | The second step, and setting one up | Sign-in and sessions |
| 59 | Account: sessions and security | Sign-in and sessions |
| 60 | Repositories: choose for home, connect in settings | The home screen and repositories |
| 61 | An error opened | The home screen and repositories |
| 62 | Settings: sign-in and session policy | Sign-in and sessions |

The numbers are the same as in the main file.

### Prompt 56 — Home

```
Add a new screen to EpochMirror in the same style: Home, the screen a user lands on after signing in. It covers every project the user belongs to. They pick a model to work on, see what has failed and see what is building. Keep the navigation rail, with Home selected, and the top bar with the bell and the question box. Status is always an icon and a word, never colour alone. Lists, not charts.

Header row: the title "Home". Then "Repositories:" and two chips, "churn-models · main" and "support-llm · main", each with a small branch icon and a dropdown arrow, then a link "+ Choose". On the right a search field "Find a model…", filters "Project", "Family", "Status", and a rows-or-cards toggle with rows selected.

Under it, four stat tiles in a row, each a link: "Models 14"; "Building now 5", with the small line "4 running, 1 queued"; "Errors, last 24 h 3"; "Needs attention 4", with the small line "3 alerts, 1 gate waiting for you".

Main area, left 58%: "Models", in three groups, each with a header line.

Group "churn-models · main · 6 models · read 4 min ago at a41c9e2". Columns: Model, From, Latest version, Health, Activity. Show four rows and a link "2 more":
- a pin icon, "gbm-churn · gradient boosting" · "models/gbm · a41c9e2" · "version 3 · production" · green tick "Healthy" · "retraining in pipeline run 43"
- "mlp-churn · neural network" · "models/mlp · a41c9e2" · "version 2 · staging" · amber icon "Warning: input drift on 2 features" · "paused at step 1,842"
- "mlp-churn-wide · neural network" · "models/mlp-wide · a41c9e2" · "no version yet" · red icon "Failing: last run ended with an error" · "failed 14 min ago"
- "linreg-baseline · linear regression" · "models/linreg · a41c9e2" · "version 5 · archived" · grey icon "Unknown: not run for 30 days" · "last ran 3 Nov"
The second row is hovered and shows its actions: "Open", "New run", "Pipeline", and a pin.

Group "support-llm · main · 3 models", with an amber icon and the words "Last read failed 2 h ago. Showing commit 7be21f0." Two rows: "support-llm-head · LLM, new head" · "version 4 · staging" · "Healthy" · "training, epoch 2 of 3"; "gpt2-small · LLM" · "version 1 · development" · "Healthy" · "last ran yesterday".

Group "In this installation · 5 models", collapsed, with the grey note "not in a repository".

Right column, 42%, two stacked cards.

Card "Building now · 5". Each row has a kind icon, a name, progress, then a grey line: who or what started it · where it runs · time elapsed and left · estimated spend so far.
- Pipeline run "retrain-churn · run 43": a strip of five stages, Build, Train, Evaluate, Gate, Register; two done, Train current. "source change a41c9e2 · cloud-gpu · 18 min, about 25 min left · est. $0.36"
- Training run "support-llm-head": a bar at 58%, "epoch 2 of 3". "Dana Okafor · cloud-gpu · 2 h 10 min, about 1 h 30 min left · est. $2.60"
- Study "study 13 · gbm-churn": a bar, "14 of 40 trials". "Sam Rivera · rack-01 · 41 min · no charge"
- Image build "env-torch-2.5": "step 6 of 9, installing packages". "pipeline retrain-llm · build-01 · 4 min"
- Batch job "score-customers": a grey clock icon and "Queued: waiting for cloud-gpu, 1 job ahead". "Assistant, for Dana Okafor"
Under a divider, "Finished in the last 24 hours", three compact rows: green tick "Completed · retrain-churn run 42 · 09:40"; red icon "Failed · mlp-churn-wide, training · 13:58"; green tick "Completed · study 12 · yesterday 22:15".

Card "Errors · 3". Each row: a red icon and the word "Failed", what failed, the reason in monospace, then "first seen · last seen · count", and the actions "Open", "Ask about this", "Rerun", "Mark as dealt with".
- "Run mlp-churn-wide, training" · "loss is NaN at mlp-churn-wide/hidden_3 · epoch 2 · step 912" · "09:12 · 13:58 · 3 times"
- "Pipeline retrain-churn, gate" · "accuracy 0.871 is below the gate 0.880" · "yesterday 16:20 · 08:05 · 2 times"
- "Repository support-llm" · "could not be read: manifest line 14, unknown field" · "2 h ago · once"

Bottom strip, full width: "Continue where you left off", four link chips: "mlp-churn · paused at step 1,842", "Evaluation · gbm-churn version 3", "Assistant · Which model for churn?", "Billing · last 30 days".
```

### Prompt 57 — Sign in

```
Add a new screen to EpochMirror in the same style: the sign-in screen for a server shared by a team. Nothing of the product is shown: no navigation rail, no top bar, no question box, no model names. Dark slate background, one centred card 400px wide.

The card, top to bottom:
- The "EpochMirror" wordmark, and under it in grey the installation's name, "Northwind ML".
- A full-width button with the Google mark: "Continue with Google".
- A thin divider with the word "or".
- A field "Email" and a field "Password" with a show-or-hide eye icon.
- A full-width primary button "Sign in".
- A link "Forgot your password?"
Under the card, one grey line: "Access is by invitation. Ask an administrator of this installation." Nothing else: no sign-up link, no list of users, no version number.

Also design three more frames of the same card.

Frame 2, a failed sign-in: above the fields, a red icon and the words "That did not work. Check your email and password and try again." Both fields keep the same plain border; neither is marked as the wrong one. The message is the same whatever the cause.

Frame 3, too many attempts: the fields and both buttons are disabled, and the notice reads, with an amber icon, "Too many attempts. Try again at 14:32." and the grey line "If this was not you, tell an administrator."

Frame 4, Google is the only way in: the card shows the wordmark, the installation's name, the "Continue with Google" button and the grey line "Sign in with your example.com Google account." No email or password fields.

All four frames must be usable by keyboard alone, with a visible focus ring on the focused control.
```

### Prompt 58 — The second step, and setting one up

```
Add a new screen to EpochMirror in the same style: the second step of signing in, and setting one up for the first time. Same bare layout as the sign-in screen: no navigation rail, no top bar, one centred card on a dark slate background. Design four frames.

Frame 1, entering a code. A card 400px wide: the wordmark; the title "Verify it's you"; the grey line "Signed in as dana@example.com" with a link "Not you?"; the label "Code from your authenticator app"; six separate digit boxes in monospace, the first three filled; a primary button "Verify"; a checkbox "Remember this device for 30 days". Under a divider, two links: "Use a passkey or security key instead" and "Use a recovery code".

Frame 2, a passkey. The same card: the title "Verify it's you", a large key icon, the line "Use your passkey or touch your security key", a primary button "Use passkey", the grey note "Your browser will ask you to confirm", and the links "Use an authenticator app instead" and "Use a recovery code".

Frame 3, setting up for the first time. A wider card, 640px. At the top a thin amber notice with an icon: "This installation requires a second step before you continue." A stepper with three steps: "1 Choose", "2 Set up" (current), "3 Save recovery codes".
Left half, "Choose a method", two option cards: "Authenticator app" (selected), with the line "A six-digit code that changes every 30 seconds"; and "Passkey or security key", with a small tag "Strongest" and the line "Fingerprint, face or a hardware key. Protects against fake sign-in pages."
Right half, for the authenticator app: a square QR code placeholder; under it "Or enter this key by hand" with a monospace key in groups of four and a copy icon; then "Enter the code the app shows" with six digit boxes and a button "Confirm".
A grey note at the foot: "Codes by text message are not offered."

Frame 4, recovery codes. The same 640px card with the stepper on step 3. The title "Save your recovery codes". The line "Each code works once. They are the way back in if you lose your phone or key. They are shown only now." A grid of ten codes in monospace, two columns of five, each like "7KQ2-M9XD". Buttons "Download", "Copy", "Print". A checkbox "I have saved these codes somewhere safe", unticked, and a primary button "Continue", disabled until the box is ticked.
```

### Prompt 59 — Account: sessions and security

```
Add a new screen to EpochMirror in the same style: Account, where a user sees how they sign in and every place they are signed in. Keep the navigation rail with nothing selected and the avatar at its foot highlighted, and the top bar with the bell and the question box. Status is always an icon and a word.

Header: an avatar, "Dana Okafor", "dana@example.com", and the grey line "Editor in churn · Viewer in support". On the right a button "Sign out".

A thin amber notice under the header, with an icon: "New device: Firefox on Windows signed in yesterday at 21:14. Was this you?" with buttons "Yes, it was me" and "No, sign it out".

Left column, 40%, two cards.

Card "How you sign in": two rows. "Google · dana@example.com", a green tick and the word "Connected", "last used today 08:55". "Password", "Not set", with a link "Set a password".

Card "Second step": a grey line "Required by this installation." Then three rows:
- "Authenticator app" · "added 3 Oct" · "last used 5 Dec" · "Remove".
- "Passkey · MacBook Touch ID" · "added 12 Nov" · "last used today 08:55" · "Remove".
- "Recovery codes" · "7 of 10 left" · a button "Make new codes", with the grey note "Making new codes cancels the old ones."
A button "Add a method". A grey note: "You must keep at least one method."

Right column, 60%, two cards.

Card "Where you are signed in · 3 sessions", with a button on the right "Sign out all others". A table with columns Device and browser, Roughly where, Started, Last active:
- "Chrome on macOS" with a teal tag "This one" · "Leeds, UK" · "today 08:55" · "now"
- "Safari on iPad" · "Leeds, UK" · "10 Dec 19:30" · "yesterday 22:40" · a button "Sign out"
- "Firefox on Windows" with an amber tag "New device" · "Manchester, UK" · "yesterday 21:14" · "yesterday 21:50" · a button "Sign out"
Under the table, a grey line: "Sessions end after 8 hours without activity, and 7 days after sign-in. Places are a rough guess from the network address."

Card "Recent sign-ins": a compact table with columns When, How, Device, Result. Five rows:
- "today 08:55 · Google, passkey · Chrome on macOS" · green tick "Signed in"
- "yesterday 21:14 · Google, authenticator app · Firefox on Windows" · green tick "Signed in"
- "yesterday 21:13 · Google · Firefox on Windows" · red icon "Failed: wrong code"
- "10 Dec 19:30 · Google, recovery code · Safari on iPad" · amber icon "Signed in with a recovery code"
- "5 Dec 09:02 · Google, authenticator app · Chrome on macOS" · green tick "Signed in"
A link "Full history".

A grey footer line: "Runs, pipelines and paused runs carry on when you sign out."
```

### Prompt 60 — Repositories: choose for home, connect in settings

```
Add to EpochMirror in the same style two frames about source repositories, where a team keeps the definitions of its models. Status is always an icon and a word.

Frame 1, choosing repositories for home. Show the Home screen behind, dimmed, with the navigation rail and Home selected. Over it a dialog 640px wide titled "Repositories on your home screen", with the grey line "Your choice. It changes nothing for anyone else."
A list of four rows, each with a drag handle, a checkbox, the repository's name, its project as a small tag, a branch dropdown, the number of models found, and when it was last read:
- ticked · "churn-models" · churn · "main" · "6 models" · "4 min ago"
- ticked · "support-llm" · support · "main" · "3 models" · an amber icon and the words "Last read failed 2 h ago"
- unticked · "forecasting" · churn · "main" · "4 models" · "1 h ago"
- unticked · "experiments" · churn · the branch dropdown shown open with "main", "wider-mlp", "new-tokeniser" · "9 models" · "1 h ago"
Under the list, a switch "Also show models in this installation that are in no repository", on. A grey line: "Missing a repository? A project administrator connects it in Settings, Repositories." Buttons "Save" and "Cancel".

Frame 2, connecting a repository. Settings, with the navigation rail and Settings selected, and the settings sub-navigation (Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log) with Repositories selected. The level control reads "Project: churn".
Main area: "Repositories connected to project churn", with a button "Connect repository". A table with columns Name, Address, Credential, Default branch, Last read, Models found, Status:
- "churn-models" · "git.example.com/ml/churn-models" · "git read token" with a tag "API" · "main" · "4 min ago, a41c9e2" · "6" · green tick "Read"
- "forecasting" · "git.example.com/ml/forecasting" · "git read token" · "main" · "1 h ago, 19d04bc" · "4" · green tick "Read"
- "experiments" · "git.example.com/ml/experiments" · "git read token" · "main" · "1 h ago, e77a310" · "9" · amber icon "Warning: 2 entries skipped", with a link "See why"
Each row has "Read again", "Edit" and "Disconnect".
On the right, a panel 380px wide, "Connect repository", open: a field "Address"; a dropdown "Credential" showing "git read token" and a link "Add a secret"; a grey line "Needs only: read the repository"; a field "Default branch: main"; a choice "Read again": "When the repository changes" (ticked), "Every hour" (ticked); a button "Test" with the result, a green tick and the words "Readable. Manifest found: 6 models."; then a list of the six model names in monospace with their paths. Buttons "Connect" and "Cancel".
A grey note at the foot: "EpochMirror reads the manifest file and writes nothing to the repository. Model code runs on runners, never on the server."
```

### Prompt 61 — An error opened

```
Add a new screen to EpochMirror in the same style: one error from the home screen, opened. Keep the navigation rail, with Home selected, and the top bar with the bell and the question box. Status is always an icon and a word.

Breadcrumb: "Home / Errors / mlp-churn-wide". Header: a red icon and the word "Failed", then the title "Run mlp-churn-wide, training, ended with an error". Under it in monospace: "loss is NaN at mlp-churn-wide/hidden_3 · epoch 2 · step 912 · forward". Then a grey line: "First seen today 09:12 · last seen 13:58 · 3 times · project churn".
On the right of the header, buttons: "Open at the failure" (primary), "Rerun", "Ask about this", "Mark as dealt with".

Under the header, a thin teal notice: "A snapshot exists at step 900, 12 steps before the failure. Open at the failure puts you in the workspace there."

Left column, 60%, two cards.

Card "Message": the full error in a monospace block, six lines, the first reading "FloatingPointError: loss is NaN" and the others naming the layer, the tensor shape [128, 256] and "NaN 4,096 of 32,768 values".

Card "Log around it": a monospace log view of twelve lines with times and line numbers. The failing line is highlighted with a red left border. Three lines above it are amber and read like "step 909 grad norm 48.1 (limit 10.0)", "step 910 grad norm 212.7", "step 911 grad norm 9,840.2". A toggle "Wrap lines" and a link "Open full log".

Right column, 40%, three cards.

Card "Every occurrence · 3": a small table with columns When, Run, Step, Started by:
- "13:58 · run 3 · step 912 · Dana Okafor" (selected)
- "11:31 · run 2 · step 912 · Dana Okafor"
- "09:12 · run 1 · step 908 · pipeline retrain-wide"
A grey line: "Grouped because the message and the place are the same."

Card "The build it came from": rows of label and value in monospace: "Repository churn-models · main", "Commit a41c9e2", "Path models/mlp-wide", "Image env-torch-2.5", "Data customers version 7", "Compute cloud-gpu", "Seed 1234". A link "Open build".

Card "Models affected": one row, "mlp-churn-wide · no version yet" with a red icon and the word "Failing", and the grey line "No other model uses this build."

At the foot, a grey line: "This error stays on home until it is marked as dealt with, or it has not happened again for 7 days."
```

### Prompt 62 — Settings: sign-in and session policy

```
Add a new screen to EpochMirror in the same style: Settings, Sign-in and sessions, where an administrator decides how people sign in and how long they stay signed in. Keep the navigation rail, with Settings selected, and the settings sub-navigation (Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log) with Sign-in and sessions selected. Status is always an icon and a word.

Header: "Sign-in and sessions", and on the right a grey chip with a tick, "You verified 2 min ago". A grey line: "These settings apply to the whole installation."

Left column, 60%, three cards.

Card "Ways to sign in":
- "Google", a switch, on. "Allowed domains: example.com" as a chip with an "Add" link. "Sign-in client: registered", a green tick and the word "Working", "secret kept as: google sign-in client", and a button "Test".
- "Email and password", a switch, on. "At least 12 characters. Checked against known breached passwords."
- "Another identity provider", greyed, with a tag "Later".
A grey line: "At least one way must stay on."

Card "Second step":
- "Who must have one": a segmented control "Everyone" (selected), "Administrators only", "Chosen projects".
- "For people who sign in with Google": two rows. "Administrators" with a dropdown reading "Also ask for EpochMirror's". "Everyone else" with a dropdown reading "Accept Google's". Under them an amber icon and the note: "EpochMirror cannot see whether Google asked for a second step. Accept Google's only if your organisation requires it there."
- "Methods offered": ticked "Authenticator app", ticked "Passkey or security key", and a greyed line "Text message: not offered".
- "Remember a device for": "30 days", and a ticked box "Never for administrators".
- "A new account must set one up": "Before doing anything".

Card "Sessions": four fields in a row: "End after no activity for: 8 hours", "End after: 7 days", "Sessions at once: No limit", "Ask again before sensitive actions after: 15 minutes". A link "Which actions ask again?" A button "Save changes", and a grey line: "Saving ends sessions that no longer meet the policy. Runs are not affected."

Right column, 40%, two cards.

Card "People": a table with columns Name, Signs in with, Second step, Sessions, Last sign-in:
- "Priya Nair · Administrator" · "Google" · green tick "Passkey" · "2" · "today 09:10"
- "Dana Okafor · Editor" · "Google" · green tick "App, passkey" · "3" · "today 08:55"
- "Sam Rivera · Editor" · "Password" · amber icon "Not set up" · "0" · "never, invited 10 Dec"
- "Lee Chen · Viewer" · "Google" · green tick "App" · "1" · "yesterday 16:02"
Each row has a menu, shown open on the second row: "End sessions", "Reset second step", "Disable account".
Under the table: "6 active sessions" and a button "End all sessions but mine".

Card "Last 24 hours": four lines, each with an icon and a word: "Signed in 7", "Failed 2", "Locked 0", "New devices 1", and a link "Open in audit log".
```

## Part 3 — Refinement prompts

Use one at a time, after the screens in part 2 exist.

```
On the main workspace, show a session that has ended while the user was working. The whole screen stays exactly as it was but dimmed, and the transport controls are disabled. Over it, a centred card 400px wide: the title "Sign in again to continue", the grey line "Your session ended after 8 hours without activity. Nothing on this screen has been lost. The run is still paused.", the line "Signed in as dana@example.com", a button "Continue with Google", and a link "Sign in as someone else".
```

```
On the registry screen, show "Verify it's you" before a sensitive action: a small dialog over the dimmed screen with the title "Verify it's you", the line "Promoting churn-model version 3 to production needs a recent verification.", six digit boxes for an authenticator code, a link "Use a passkey instead", and buttons "Verify and promote" and "Cancel".
```

```
On the home screen, show the state with no repository chosen: the Models area has one centred block with a branch icon, the line "No repositories on your home screen yet", buttons "Choose repositories" and "Ask an administrator to connect one", and under it the group "In this installation · 5 models" expanded. The Building now and Errors cards stay in place and read "Nothing is building" and "No errors in the last 24 hours".
```

```
On the home screen, switch the models from rows to cards: three cards per row inside each repository group, each card with the model's name and family, its latest version and stage, its health as an icon and a word, a one-line activity, and "Open" and "New run" buttons.
```

```
On the home screen, show what a viewer sees: the same lists, with "New run", "Rerun" and "Mark as dealt with" removed, and a grey chip beside the title reading "Viewer in churn and support".
```

```
On the Members tab of settings, add columns "Signs in with", "Second step" (an icon and a word: "Set up" or "Not set up") and "Last sign-in" to the members table.
```

## What to check in the results

- **Prompts 57 and 58 show nothing of the product.** If Stitch adds the navigation rail, a sign-up link or sample model names, remove them with a follow-up.
- **Status is an icon and a word**, never colour alone, on every new screen.
- **Home has no charts.** If Stitch draws one, ask for the list back.
- **The figures agree.** In prompt 56, 6, 3 and 5 models make the 14 on the tile, five rows are building, and three errors are listed. Prompt 61 opens the first of those errors. The four people in prompt 62 have 6 sessions between them, and the three sessions in prompt 59 are the second person's.
- **The Google button** in prompt 57 is a placeholder. The real one follows Google's own rules for that button when it is built.
- The session lengths, lockout numbers and second-step policy shown are proposed defaults (design question D37 in [06 — Open questions and risks](../scope/06-open-questions.md)).
