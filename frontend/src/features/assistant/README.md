# frontend / features / assistant

## Purpose

The chat assistant: a question box at the top right of every screen that opens into a chat panel. Users ask which model to build, which settings and parameters to use, why something failed and how the product works, and approve the actions the assistant proposes.

This is not the [playground](../playground/README.md), where a user chats with their own model.

## Shows

- The question box in the top bar, on every screen, with a keyboard shortcut
- The chat panel: docked to the right edge over the content, pinned beside it, or widened to half the screen
- What the assistant is looking at: the project, screen and selection, as removable chips
- Which agent is answering (model builder, pipelines, models and setup, documentation), on every reply, and a line where one agent hands over to another
- Replies as they are written, each with the connection that wrote it, a mark when that connection is external, and the text used and time taken
- Under each reply, what it was based on: runs, datasets and rules as links, and passages of documentation with their relevance scores
- "The documentation does not cover this" when no passage scores well enough
- The tools used in a turn, collapsed, each openable to see what was asked and what came back
- A plan, as numbered steps
- Proposed actions as cards: what will be done, to what, with which values, where, and what it may cost. A drafted pipeline is a card that opens in the pipeline editor.
- The result of each action, with "Undo" where the product can undo it
- A notice when the fallback answered, when a reply is queued, and when no model is set up
- The list of earlier conversations

## User actions

- Ask from the box; ask about a specific chart, status, error, layer or rule with "Ask about this"
- Attach something else by mention; remove what is attached
- Choose an agent in place of the router's choice, or leave it on automatic
- Answer the router's clarifying question
- Switch between plan mode and act mode
- Approve, edit or decline a proposed action
- Apply a suggestion as a filled-in draft: a new run, a study, a rule, a hyperparameter change
- Stop a reply or a sequence of actions
- Choose the model for this conversation, from what the project allows
- Reopen, rename, delete and, later, share a conversation

## How it fits with other features

The question box is part of the shell in [app](../../app/README.md). The panel is this feature. "Ask about this" is a shared control in [components](../../components/README.md), so that other features can offer it without importing this one. What is selected comes from [state](../../state/README.md). Connections, the model for each task, approval settings and the external-data setting are edited in [settings](../settings/README.md).

## Requirements

AST-1 to AST-10, AST-16 to AST-21, AST-25, AST-28, AST-30 to AST-34, AST-36, AST-40 to AST-45

## Phase

Assistant 1 for asking, Assistant 2 for acting, Assistant 3 for the pipelines agent, Reach for sharing and watching

Described in [The assistant](../../../../docs/design/assistant.md).

## Status

Not started.
