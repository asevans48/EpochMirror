---
name: "EpochMirror"
description: "A dense, calm, dark-theme developer workbench for building, training, stepping through, and inspecting machine learning models."
---

## Overview

EpochMirror is a precision engineering workbench for machine learning engineers—combining the control of a code debugger with the temporal navigation of a nonlinear timeline. The interface is dense, calm, and strictly functional: near-black slate surfaces, slightly lighter panel containers, and crisp 1px borders establish clear spatial hierarchy without decorative gradients, shadows, or illustrations.

Color is reserved exclusively for semantic meaning: teal marks the current execution position and active focus, amber signals breakpoints and warnings, violet identifies branches, trials, and newly inserted layers, and green/red are used only for health and validation status paired with an icon and a word.

## Colors

All colors are calibrated for a low-glare dark workspace. Neutral slate tiers separate the canvas background from docked panels and elevated controls. Semantic accent roles follow strict contrast pairing (`on-*` against its base role).

```yaml
colors:
  primary: "#4FDBC8"
  on-primary: "#003731"
  primary-container: "#005048"
  on-primary-container: "#71F8E4"
  secondary: "#D0BCFF"
  on-secondary: "#3C0091"
  secondary-container: "#5516BE"
  on-secondary-container: "#E9DDFF"
  tertiary: "#FFB95F"
  on-tertiary: "#472A00"
  tertiary-container: "#653E00"
  on-tertiary-container: "#FFDDB8"
  success: "#34D399"
  on-success: "#022C22"
  success-container: "#064E3B"
  on-success-container: "#A7F3D0"
  error: "#FFB3AD"
  on-error: "#68000A"
  error-container: "#930013"
  on-error-container: "#FFDAD7"
  teal: "#4FDBC8"
  on-teal: "#003731"
  teal-container: "#005048"
  on-teal-container: "#71F8E4"
  amber: "#FFB95F"
  on-amber: "#472A00"
  amber-container: "#653E00"
  on-amber-container: "#FFDDB8"
  violet: "#D0BCFF"
  on-violet: "#3C0091"
  violet-container: "#5516BE"
  on-violet-container: "#E9DDFF"
  background: "#0D141E"
  on-background: "#DCE3F2"
  surface: "#0D141E"
  surface-dim: "#070E19"
  surface-bright: "#333A45"
  surface-container-lowest: "#070E19"
  surface-container-low: "#151C27"
  surface-container: "#19202B"
  surface-container-high: "#232A35"
  surface-container-highest: "#2E3541"
  on-surface: "#DCE3F2"
  surface-variant: "#2A313C"
  on-surface-variant: "#A5ABBA"
  outline: "#859490"
  outline-variant: "#2E3541"
  inverse-surface: "#DCE3F2"
  inverse-on-surface: "#151C27"
  inverse-primary: "#006B5F"
```

## Typography

A disciplined three-family system balances structural clarity with numeric precision. **Albert Sans** handles panel titles and section headers, **Commissioner** renders UI labels and body copy at a crisp 13px baseline, and **Spline Sans Mono** is mandatory for all numbers, tensor shapes, layer addresses, timestamps, and metrics (always with `tabular-nums`).

```yaml
typography:
  headline-lg:
    fontFamily: "Albert Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Albert Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Albert Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  mono-xs:
    fontFamily: "Spline Sans Mono"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0px
```

## Layout & Spacing

EpochMirror uses a fixed-shell desktop workbench grid anchored by a 56px left navigation rail, a 48px full-width top bar, docked side panels (240px left, 360px–400px right), a fluid center canvas, and a docked bottom timeline (200px). Spacing follows a strict 4px base grid to keep dense inspector tables and node graphs aligned.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
```

## Elevation & Depth

Hierarchy relies on tonal surface stepping (`surface` → `surface-container-low` → `surface-container` → `surface-container-high`) paired with crisp 1px `outline-variant` borders. Drop shadows, ambient glows, backdrop blurs, and gradients are prohibited. Active focus and paused execution states use 1px or 2px solid `teal` outlines rather than elevation shadows.

## Shapes

Corners are tight and technical across all panels, buttons, inputs, and graph nodes, avoiding pill shapes except for compact status indicators.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 4px
  md: 6px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are immediate and mechanical. Only color, opacity, and transform animate; layout geometry never animates.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  panel-toggle:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is plain-spoken, terse, and technical—written in sentence case for labels, headings, and buttons. Action buttons name the exact operation (`Snapshot`, `Rewind`, `Add watch`, `Set breakpoint`). Status indicators always pair an icon or dot with a concrete word (`Paused`, `Running`, `Completed`). Numbers use `tabular-nums` and exact engineering notation (`1,842`, `[64, 64]`, `0.042`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
