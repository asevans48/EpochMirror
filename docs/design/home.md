# The home screen and repositories

Status: Draft for review
Last updated: 2026-12-12

The screen a user lands on after signing in. It answers three questions: which model do I want to work on, what has failed, and what is building right now. This note describes behaviour, not implementation.

## Short answer

- **Home is the first screen**, and the first entry in the navigation rail. It covers every project the user belongs to, not one project.
- **Models come from repositories.** A team connects the source repositories that hold its model definitions. Each user chooses which of those appear on their home screen, and picks a model from there to work on.
- **Errors** are listed in one place: failed runs, failed builds, failed pipeline stages and gates, lost runs, and repositories that could not be read. Repeats of the same error are grouped.
- **Building now** shows everything in progress: image builds, builds, pipeline runs, training runs, studies and batch jobs, each with where it has got to, where it runs and what it has cost so far.
- Home is not the [project dashboard](dashboard.md). The dashboard is one project's health in charts. Home is one person's starting point across projects, in lists.

## Repositories

A **repository** is a source repository (Git) where a team keeps what defines its models: model specs, model code, pipeline definitions. The product already pins the code of every build to a commit; connecting the repository is what lets it find the models in the first place.

| Step | Who | What happens |
|---|---|---|
| Connect | A project administrator | Gives the repository's address and a credential that can read it (a secret of the kind "API credentials"). The connection is tested. A repository is connected to one or more projects. |
| Find the models | The product | Reads a manifest file kept in the repository, which lists each model: its name, its spec or entry point, its data, its pipelines. Each model found is shown with the branch and commit it was read at. |
| Keep up to date | The product | Reads the repository again when the source service says it changed, on a schedule, and on request. A read that fails is an error on the home screen. |
| Choose | Each user | Picks which connected repositories appear on their own home screen, in what order, and pins the models they work on most. The choice is theirs alone and is kept between sessions. |

Things that follow:

- **Access follows projects.** A user sees a repository's models only if they belong to a project it is connected to. The credential that reads the repository belongs to the project, not to the user.
- **The default branch is read unless another is chosen.** A user can switch a repository to another branch on their home screen, to see the models as they are on that branch.
- **Models that are in no repository still appear.** A model made from a template, or imported, lives in the product's own registry. Home lists these under "In this installation", so the screen is useful on a single machine with no repository connected.
- **A model hub can be a repository too** (P2): a hub of pretrained models connected so that its models can be picked as starting points.
- **The product reads the repository; it does not write to it.** Writing a model spec back as a proposed change is a later option (P2).

Why a manifest and not a scan: a scan guesses which files are models and gets it wrong in a large repository. A manifest is a short file the team controls, and a model missing from it is a clear, fixable thing. See assumption A30 and design question D35.

## The screen

```
+------------------------------------------------------------------------------+
| Home            Repositories: [churn-models] [support-llm] [+ choose]  search |
+------------------------------------------------------------------------------+
| Models 14  |  Building now 5  |  Errors, last 24 h 3  |  Needs attention 4    |
+------------------------------------------------------------------------------+
| Models, by repository                         | Building now                  |
|  churn-models · main                          |  pipeline, run, study rows    |
|   model rows                                  +-------------------------------+
|  support-llm · main                           | Errors                        |
|   model rows                                  |  grouped error rows           |
|  In this installation                         |                               |
+------------------------------------------------------------------------------+
| Continue where you left off                                                  |
+------------------------------------------------------------------------------+
```

| Part | Content | Form |
|---|---|---|
| Repository chooser | The user's chosen repositories as chips, each with its branch; a control to choose others | Chips |
| Headline tiles | Models in view; things building now; errors in the last 24 hours; items needing attention | Stat tiles, each a link to its list |
| Models | Grouped by repository, then "In this installation" | Rows, or cards |
| Building now | Everything in progress and queued, then what finished in the last 24 hours | List |
| Errors | Failures, grouped, newest first | List |
| Continue | The user's most recent runs, models and assistant conversations | A short row of links |

Everything on the screen updates as it happens, without a reload.

### A model's row

| Shown | Detail |
|---|---|
| Name and family | "gbm-churn · gradient boosting" |
| Where it comes from | Repository, path, branch, and the commit it was read at |
| Latest version and stage | "version 3 · production" |
| Health | Healthy, warning, failing or unknown, as an icon and a word, with the reason |
| Activity | What is running or building for it now, or when it last ran |
| Actions | Open; New run; Open its pipeline; Pin |

"Open" goes to the most useful place for that model: a paused or running run in the workspace if there is one, otherwise the model's page in the registry.

Models can be searched, filtered by repository, project, family and status, sorted, and shown as rows or as cards.

### Building now

One row for each thing in progress.

| Kind | What its row shows |
|---|---|
| Environment image build | The image, the step it is on |
| Build | The model, the commit, the data version |
| Pipeline run | The stages as a small strip, with the current stage marked; a gate waiting for a person says so |
| Training run, study, batch job | Progress through the planned work; for a study, trials done of trials planned |

Every row also shows who or what started it (a person, a pipeline trigger, the assistant on someone's behalf), where it runs, how long it has run, roughly how long is left where that can be estimated, and estimated spend so far. Queued items show what they are waiting for. A paused run on paid compute says so, with what it is costing.

Under the live rows, what finished in the last 24 hours, each with its result.

### Errors

An **error** here is something that stopped: a run that ended with an error, a build or image build that failed, a pipeline stage or gate that failed, a run that was lost, a repository that could not be read, a job that could not be placed. Warnings and statuses that have merely worsened are alerts, and live in the alerts drawer and on the dashboard.

| Shown for each error | Detail |
|---|---|
| What failed | The model, and the run, build or pipeline run |
| The reason | The error's first line. For a run: the address and the cursor position (NFR-11). |
| When, and how often | First seen, last seen, and a count. The same error from the same place is one row, not fifty. |
| Actions | Open; Ask about this; Rerun, where that makes sense; Mark as dealt with |

Opening an error shows the full message, the log lines around it, the build it came from (commit, image, data version), every occurrence, and the models affected. For a run that has a snapshot, "Open at the failure" puts the user in the workspace at the last snapshot before it.

An error stays on the list until someone marks it as dealt with, or it has not recurred for 7 days.

### With nothing to show

- **No repository chosen:** home says how to choose one, or how to ask a project administrator to connect one, and still lists the models in the installation.
- **Nothing building, no errors:** the sections say so in one line each. They do not disappear, so the layout does not jump.

## What a user sees depends on their role

Home shows only what the user may see: models, errors and builds in projects they belong to. A viewer sees the same lists as an editor, without the actions that start or change things.

## Limits to be honest about in the product

- **A model appears only if the manifest lists it.** A model that exists in the repository but not in the manifest is invisible here. The repository's row says how many models were found and when, so a missing one is noticed.
- **The branch shown is one branch.** Models that exist only on other branches are not listed until the user switches.
- **"Time left" is an estimate**, from the same history as the cost estimate, and is left blank where there is too little to go on.
- **Grouping errors is by sameness of message and place.** Two different causes with the same message are shown as one row.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| REP-1 | Connect a source repository to a project, with a credential and a test | P1 |
| REP-2 | Models found from a manifest file in the repository, at a chosen branch | P1 |
| REP-3 | The repository re-read on change, on a schedule and on request; a failed read is an error | P1 |
| REP-4 | Each user chooses which repositories appear on their home screen, and pins models | P1 |
| REP-5 | Each model shows the repository, path, branch and commit it came from | P1 |
| REP-6 | A repository's models are visible only to members of its projects | P1 |
| REP-7 | Models in no repository are listed as in the installation | P1 |
| REP-8 | A model hub connected as a repository of pretrained models | P2 |
| REP-9 | A model spec written back to the repository as a proposed change | P2 |
| HOM-1 | Home is the first screen after sign-in, across the user's projects | P1 |
| HOM-2 | Models from the chosen repositories, with origin, version, health and activity | P1 |
| HOM-3 | From a model: open, new run, open its pipeline | P1 |
| HOM-4 | Errors listed in one place, grouped, with reason and count | P1 |
| HOM-5 | An error opened: message, log, build, occurrences; open at the failure | P1 |
| HOM-6 | Everything building or running now, with progress, place, time and spend | P1 |
| HOM-7 | What finished in the last 24 hours, with its result | P1 |
| HOM-8 | Home updates as things happen | P1 |
| HOM-9 | Continue where the user left off | P1 |
| HOM-10 | Useful with no repository and with nothing happening | P1 |
| HOM-11 | Only what the user's roles allow | P1 |
| HOM-12 | A user can rearrange home and save filters | P2 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- What the manifest file is called, what it contains, and whether a scan is offered as a fallback. Design question D35.
- Which source services are supported first, and how their change notices reach a server that may not be reachable from the internet. Design question D36.
- Whether one repository holding many teams' models needs access rules finer than "members of its projects".
- How long a dealt-with error is kept, and whether marking it is per user or for everyone.
- Whether "Open" should remember where each user last was in a model.

## Related

- [Dashboard design](dashboard.md): the project dashboard, which this screen does not replace
- [Health rules and limits](health-rules.md): the statuses shown on each model
- [Cost and billing](cost-and-billing.md): the spend shown on what is building
- [Sign-in and sessions](sign-in-and-sessions.md): how the user gets here
- [Stitch prompts](stitch-prompts.md), prompts 56, 60 and 61
- Server component: [repositories](../../backend/src/epochmirror/server/repositories/README.md)
- Frontend feature: [home](../../frontend/src/features/home/README.md)
