# plugins

## Purpose

Lets third parties extend EpochMirror without changing the core. This is part of how "anything should be possible" is met.

## Responsibilities

- Discovering installed extensions.
- Registering them with the component they extend.
- Checking an extension against the contract it claims to implement.

## Extension points

| Extension | Extends | Side |
|---|---|---|
| Framework adapter | [runner/frameworks](../runner/frameworks/README.md) | Runner |
| Probe or summary | [runner/probes](../runner/probes/README.md) | Runner |
| Step unit and detail profile | [runner/kernel](../runner/kernel/README.md) | Runner |
| Model template | [runner/builders](../runner/builders/README.md) | Runner |
| Kind of online learning layer | [runner/online](../runner/online/README.md) | Runner |
| Compute provider | [server/compute](../server/compute/README.md) | Server |
| Gate | [server/pipelines](../server/pipelines/README.md) | Server |
| Health rule | [server/monitoring](../server/monitoring/README.md) | Server |
| Measure | [runner/evaluation](../runner/evaluation/README.md) | Runner |

Runner-side extensions must be present in the environment image.

## Not responsible for

- Defining the contracts. Each extended component owns its own.

## Depends on

Nothing.

## Requirements

| Id | Phase |
|---|---|
| INT-6 | Reach |

The plugin interface is built late, but the contracts it exposes are designed from phase 1. Built-in components use the same contracts that plugins will.

## Open design points

- Discovery mechanism.
- Versioning of contracts so extensions keep working across releases.
- How the frontend shows a plugin's step units and probes without a frontend plugin system.

## Status

Not started.
