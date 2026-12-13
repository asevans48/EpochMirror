# frontend / features / workspace

## Purpose

The main screen for one run. It hosts the step controls and cursor, and arranges the graph, inspector, timeline and playground panels around them.

## Shows

- Step controls and the step unit selector, opened at the model family's default unit
- The cursor
- The run's status, compute target and cost while paused
- The panels, arranged to suit the model family: a neural network shows iterations and a loss curve; an LLM that is generating shows the token sequence; an agent in the gym shows its environment, the timestep and the episode, with panels supplied by [gym](../gym/README.md); a boosting model shows rounds

## User actions

- Start, pause, resume, stop
- Step by any available unit; drill in and out
- Set an interval to run
- Take a snapshot; rewind
- Move the run to another compute target

## Requirements

RUN-1 to RUN-12, TML-1, TML-2, INT-2, GYM-23, RUN-17

## Phase

1, extended in every phase

## Status

Not started.
