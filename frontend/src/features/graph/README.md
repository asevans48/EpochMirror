# frontend / features / graph

## Purpose

Draws the model's structure and shows where the run is.

## Shows

- Nodes with name, type, shape and parameter count
- The current position; nodes already run and not yet run in this pass
- Breakpoints, frozen layers, the head, inserted layers, online learning layers
- Collapsed and expanded blocks, so an LLM with many blocks stays readable
- For classic models: trees and splits, or clusters

## User actions

- Select a node to inspect it
- Set or clear a breakpoint on a node
- Expand and collapse blocks
- Start a surgery from a node

## Requirements

BLD-3, RUN-3, RUN-11

## Phase

1

## Status

Not started.
