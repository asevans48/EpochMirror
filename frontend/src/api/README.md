# frontend / api

## Purpose

The only part of the frontend that talks to the backend. Features call this; they never make requests themselves.

## Responsibilities

- Requests to the backend API for every capability.
- The live stream: run events, cursor updates, watch values, chat tokens, pipeline progress. Reconnecting when it drops, and catching up on what was missed.
- Fetching tensor summaries, and full tensor data only when a user asks for it.
- Types that match the published API, kept in step with it.
- Turning backend errors into messages that name the address, the cursor position and the reason.

## Not responsible for

- Deciding what to show. See [state](../state/README.md) and the features.

## Requirements

INT-4: the frontend uses only the published API.

## Open design points

- How the types are kept in step with the backend: generated from the API description, or written by hand.
- How a step feels instant when the backend is far away: showing the request as pending, then the result.

## Status

Not started.
