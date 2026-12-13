# frontend / features / compute

## Purpose

Shows where runs execute and what that costs.

## Shows

- Compute targets: local, containers, virtual machines, cloud, each with status and resources
- The queue of waiting jobs
- For each target, its rate from the price list, and what is running on it with spend so far
- A link to [billing](../billing/README.md) for usage and cost per run and per project, and budgets
- Parked runs and the idle time setting

## User actions

- Register and check a compute target
- Choose a target and resources when submitting a job
- Set the idle time before parking
- Move a run between targets

## Requirements

CMP-1 to CMP-14

## Phase

Platform 1

## Status

Not started.
