# frontend / state

## Purpose

Holds what the frontend knows at any moment, and keeps it consistent across panels.

## Responsibilities

- Data cached from the backend: runs, model graphs, timelines, summaries.
- Live run state fed by the stream: status, cursor, latest measures.
- Selection shared across panels: the current run, the selected address, the selected snapshot. Selecting a node in the graph updates the inspector; selecting a snapshot updates the timeline and the comparison.
- The current step unit and detail profile for each run.
- State local to a screen that should survive navigation, such as a surgery plan not yet applied.
- What must survive a session ending: the current screen, selection and drafts, held so that signing in again in place restores them, and cleared if a different user signs in. Never a password, a code or a session secret.
- For the assistant: the open conversation, whether the panel is open, pinned or wide, and what the user is looking at (project, screen, selection), so that it can be attached to a question.

## Not responsible for

- Talking to the backend. See [api](../api/README.md).
- The truth. The backend holds it; this is a view of it.

## Open design points

- Library choice (design question D15).
- How much history of a long run is kept in the browser.

## Status

Not started.
