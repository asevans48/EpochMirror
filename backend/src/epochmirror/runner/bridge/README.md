# runner / bridge

## Purpose

Operations between models that are held in the same runner: comparing them and moving state from one to another.

## Responsibilities

- Lockstep: advancing several runs together so they pause at matching boundaries.
- Comparison of different models at matching addresses.
- Grafting: copying weights from an address in one model to a compatible address in another.
- Activation injection: placing values captured in one run into another.
- Training one model from another's outputs.

## Not responsible for

- Connecting models so one feeds the next. See [chains](../chains/README.md).
- Comparing two states of one model. See [probes](../probes/README.md).
- Structural change to the receiving model. See [surgery](../surgery/README.md).

## Depends on

graph, frameworks, kernel, probes, timeline, surgery, training

## Requirements

| Id | Phase |
|---|---|
| XMD-2, XMD-3, XMD-4, XMD-5 | Model 4 |

## Open design points

- The intended meaning of "push back across models" (assumption A2).
- How addresses in two different architectures are matched.
- How lineage records a change whose source is another model.

## Status

Not started.
