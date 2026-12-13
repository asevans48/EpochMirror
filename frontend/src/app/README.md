# frontend / app

## Purpose

The application shell: what surrounds every screen.

## Responsibilities

- Navigation between features, with Home first, the Gym, Prompts and Reports among them, and the project switcher. Home is the screen shown after sign-in.
- The user's avatar at the foot of the navigation rail, opening their account page and sign out.
- Page layout and routing. Every run, snapshot, model version and pipeline run has its own link that can be shared.
- Guarding every screen on a shared server: with no session, the sign-in screens from [account](../features/account/README.md) are shown and nothing else is loaded. None of this in single-machine mode.
- When a session ends while the user is working: keeping the screen, selection and drafts, dimming it, and showing sign-in over it; restoring everything when the same user signs in, and clearing it when a different one does.
- Asking the user to verify again before a sensitive action, then carrying the action out.
- Showing or hiding actions according to the user's role.
- The question box at the top right of the top bar, on every screen, with its keyboard shortcut. It opens the [assistant](../features/assistant/README.md) panel, which the shell docks to the right edge or pins beside the content.
- Global notices: a failure rule tripped, a gate waiting for approval, a run parked or lost.
- The list of panels the workspace can arrange, to which features such as [gym](../features/gym/README.md) add theirs, so that features do not import each other. In the same way, the list of tabs on a model version, to which [compression](../features/compression/README.md) and [governance](../features/governance/README.md) add theirs.
- Light and dark themes.

## Not responsible for

- Anything specific to one area of the product. See [features](../features/README.md).

## Requirements

INT-2 (phase 1). HOM-1 (phase 2). AST-1 (Assistant 1). SGN-1, SGN-9, SGN-13, SGN-14 (Platform 3). Sign-in and roles follow SEC-3 (Platform 3).

## Status

Not started.
