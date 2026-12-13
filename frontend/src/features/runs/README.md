# frontend / features / runs

## Purpose

Lists every run and lets the user find and compare them.

## Shows

- All runs with model, job type, status, cursor, compute target, cost and last snapshot
- Search and filters by name, tag, measure and status
- Side-by-side comparison of measures and parameters
- Later (INT-7): runs brought in from another experiment tracker, read-only, each with the mark "imported" and the tracker it came from. They can be compared and ranked; they cannot be opened in the workspace, since they have no snapshots.
- When starting a new model: the task and dataset first, then the model catalogue filtered and ordered by the dataset's profile. Each entry says what the model suits, what it needs first, how it is stepped and what to watch for. A suggested set to compare, starting with a baseline.

## User actions

- Open a run in the workspace
- Start a new run from a template, a spec, an import or a pretrained model
- Choose a model from the catalogue; put two entries side by side; ask the assistant which suits the data
- Resume a parked run; restore a lost one
- Stop or delete runs

## Requirements

REG-1, REG-5, CMP-2, BLD-13, BLD-16, BLD-18, INT-7

## Phase

1, extended in phase 2; Reach for imported runs

## Status

Not started.
