# frontend / features / surgery

## Purpose

Plans, checks and applies structural edits to a model.

## Shows

- The model graph with the proposed change drawn on it
- A form for the operation: replace head, insert, remove, replace, resize, freeze, attach adapter
- Validation results: shapes, output preserved, snapshot taken first
- Parameter counts before and after, total and trainable
- Before-and-after output on a set of inputs, at insertion and at any later snapshot
- For each added layer during training: contribution over time, training health, and a with-and-without toggle

## User actions

- Strip the head and add new layers and a new head
- Insert blocks at a position
- Choose initialisation
- Choose what is trainable afterwards
- Apply; undo from the timeline

## Requirements

SRG-1 to SRG-11

## Phase

Model 3

## Status

Not started.
