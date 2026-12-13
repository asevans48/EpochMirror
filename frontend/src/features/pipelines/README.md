# frontend / features / pipelines

## Purpose

Shows model CI/CD.

## Shows

- Pipeline definitions and their triggers
- Pipeline runs: each stage with status, timing, logs and artifacts
- Gate results and the reason a gate failed
- Approvals waiting for a person
- Promotion history
- Gate conditions for a prompt's score, a compressed version's margin from its parent, a complete model card, group differences within limits, and safety checks

## User actions

- Run a pipeline by hand
- Open a training stage in the workspace to pause and step it
- Approve or reject at a gate
- Promote a version, or promote a previous one again

The assistant's pipelines agent drafts definitions that open here for review (AST-33). This feature does not import the assistant; the draft arrives through `state`.

## Requirements

PIP-1 to PIP-11, PRM-15, CPR-8, GOV-4

## Phase

Platform 2; delivery and rollback in Platform 3

## Status

Not started.
