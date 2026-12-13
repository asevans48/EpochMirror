# frontend / features / account

## Purpose

Everything about who the user is: signing in, the second step, and their sessions.

## Shows

- The sign-in screen: the installation's name and the ways to sign in that an administrator has enabled (Google; email and password). Nothing else about the installation.
- The second step: a code from an authenticator app, a passkey or security key, or a recovery code
- Setting up a second step for the first time, with recovery codes shown once
- Messages that give nothing away: a failed sign-in does not say whether the account exists; a locked account says when to try again
- Signing in again in place: a panel over the dimmed screen when a session has ended, leaving the screen, selection and drafts as they were
- "Verify it's you" before a sensitive action
- The account page: how the user signs in, their second-step methods, their recovery codes remaining
- Their sessions: device and browser, approximate place, started, last active, and which is this one
- Their recent sign-ins and failed attempts
- Accepting an invitation; resetting a password

## User actions

- Sign in with Google, or with email and password
- Complete the second step; choose to remember this device where policy allows
- Set up, replace or remove a second-step method; make new recovery codes
- Sign out; sign out one other session, or all others
- Change a password; ask for a reset

## How it fits with other features

The shell in [app](../../app/README.md) decides when these screens appear: before anything else when there is no session, over the current screen when one has ended, and before a sensitive action. Administrators set the policy for sign-in, the second step and sessions in [settings](../settings/README.md). No other feature handles credentials.

The frontend never stores a password, a code or a session secret where the page's own scripts could read it back.

## Requirements

SGN-2 to SGN-6, SGN-8, SGN-9, SGN-11, SGN-14, SGN-15, SGN-17

## Phase

Platform 3, or straight after Platform 1 if a shared server is wanted sooner

Described in [Sign-in and sessions](../../../../docs/design/sign-in-and-sessions.md).

## Status

Not started.
