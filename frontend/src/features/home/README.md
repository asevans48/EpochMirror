# frontend / features / home

## Purpose

The landing screen. A user arrives here after signing in, picks a model to work on from the repositories they follow, sees what has failed, and sees what is building.

## Shows

- The user's chosen repositories, each with its branch
- Headline counts: models in view, things building now, errors in the last 24 hours, items needing attention
- Models, grouped by repository and then "In this installation": name and family; repository, path, branch and commit; latest version and stage; health with its reason; what is running or building for it, or when it last ran
- Building now: image builds, builds, pipeline runs with their current stage, training runs, studies and batch jobs, each with progress, who or what started it, where it runs, time elapsed and left, and estimated spend so far; queued items with what they wait for
- What finished in the last 24 hours, with its result
- Errors, grouped: what failed, the reason, first and last seen, how many times
- One error opened: the full message, the log around it, the build it came from, every occurrence, the models affected
- The user's most recent runs, models and assistant conversations
- A clear message when no repository is chosen, and when nothing is building or failing

## User actions

- Choose which repositories appear, their order and branch; pin a model
- Search, filter and sort models; switch between rows and cards
- Open a model, start a new run on it, open its pipeline
- Open an error; rerun; mark it as dealt with; ask the assistant about it; open the workspace at the last snapshot before the failure
- Open anything that is building
- Continue where they left off

## How it fits with other features

Home is the first entry in the navigation rail and the screen shown after sign-in, which the shell in [app](../../app/README.md) decides. It is not the [dashboard](../dashboard/README.md): that is one project's health in charts; this is one person's starting point across projects, in lists. Status, spend and "Ask about this" use the shared controls in [components](../../components/README.md).

## Requirements

HOM-1 to HOM-12, REP-4, REP-5, REP-7

## Phase

2 without repositories; Platform 2 with repositories, builds and pipelines

Described in [The home screen and repositories](../../../../docs/design/home.md).

## Status

Not started.
