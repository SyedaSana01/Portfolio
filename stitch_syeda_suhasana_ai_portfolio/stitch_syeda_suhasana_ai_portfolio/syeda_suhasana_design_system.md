---
name: "Syeda Suhasana — AI Engineering Studio"
description: "A precision-crafted, dark-first technical design system with electric violet and cool blue accents, engineered for an AI Systems Developer portfolio."
---

## Overview

The design system embodies the precision of a principal engineer's personal product studio, drawing from Linear's refined density, Vercel's typographic hierarchy, Stripe's architectural storytelling, and Raycast's tactile interactions. It pairs deep charcoal neutral surfaces with crisp white typography, restrained electric violet and cool blue accents, hairline borders, and subtle technical grids. Designed primarily for dark mode with full light-mode parity, the system avoids decorative neon glows, excessive gradients, and generic marketing flourishes in favor of verifiable engineering clarity.

## Colors

The palette anchors on a deep charcoal surface hierarchy in dark mode (`#131316` base, `#0E0E11` recessed, `#1F1F22` elevated cards) and clean alabaster in light mode (`#FBF8FC` base, `#FFFFFF` cards). Electric Violet (`primary`) drives primary actions and active architecture nodes, while Cool Blue (`secondary`) differentiates secondary data flows and retrieval paths. Semantic `success` and `warning` tokens are reserved strictly for live availability indicators, evaluation status badges, and system telemetry.

```yaml
colors:
  light:
    primary: "#630ED4"
    on-primary: "#FFFFFF"
    primary-container: "#7C3AED"
    on-primary-container: "#EDE0FF"
    secondary: "#0058BE"
    on-secondary: "#FFFFFF"
    secondary-container: "#2170E4"
    on-secondary-container: "#FEFCFF"
    tertiary: "#7D3D00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#A15100"
    on-tertiary-container: "#FFE0CD"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF8FC"
    on-background: "#1B1B1E"
    surface: "#FBF8FC"
    surface-dim: "#DCD9DD"
    surface-bright: "#FBF8FC"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F6F2F7"
    surface-container: "#F0EDF1"
    surface-container-high: "#EAE7EB"
    surface-container-highest: "#E4E1E6"
    on-surface: "#1B1B1E"
    surface-variant: "#E9DEF4"
    on-surface-variant: "#4A4455"
    outline: "#7B7487"
    outline-variant: "#CCC3D8"
    inverse-surface: "#303033"
    inverse-on-surface: "#F3F0F4"
    inverse-primary: "#D2BBFF"
    shadow: "#000000"
    scrim: "#000000"
    success: "#006C49"
    on-success: "#FFFFFF"
    success-container: "#6FFBBE"
    on-success-container: "#002113"
    warning: "#855300"
    on-warning: "#FFFFFF"
    warning-container: "#FFDDB8"
    on-warning-container: "#2A1700"
  dark:
    primary: "#D2BBFF"
    on-primary: "#3F008E"
    primary-container: "#7C3AED"
    on-primary-container: "#EDE0FF"
    secondary: "#ADC6FF"
    on-secondary: "#002E6A"
    secondary-container: "#0566D9"
    on-secondary-container: "#E6ECFF"
    tertiary: "#FFB784"
    on-tertiary: "#4F2500"
    tertiary-container: "#A15100"
    on-tertiary-container: "#FFE0CD"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131316"
    on-background: "#E4E1E6"
    surface: "#131316"
    surface-dim: "#131316"
    surface-bright: "#39393C"
    surface-container-lowest: "#0E0E11"
    surface-container-low: "#1B1B1E"
    surface-container: "#1F1F22"
    surface-container-high: "#2A2A2D"
    surface-container-highest: "#353438"
    on-surface: "#E4E1E6"
    surface-variant: "#4A4455"
    on-surface-variant: "#CCC3D8"
    outline: "#958DA1"
    outline-variant: "#4A4455"
    inverse-surface: "#E4E1E6"
    inverse-on-surface: "#303033"
    inverse-primary: "#732EE4"
    shadow: "#000000"
    scrim: "#000000"
    success: "#4EDEA3"
    on-success: "#003824"
    success-container: "#005236"
    on-success-container: "#6FFBBE"
    warning: "#FFB95F"
    on-warning: "#472A00"
    warning-container: "#653E00"
    on-warning-container: "#FFDDB8"
```

## Typography

A three-role typographic hierarchy built for technical readability: **Schibsted Grotesk** delivers tight, authoritative display and section headings; **Recursive** provides crisp, legible body copy and UI labels; **Spline Sans Mono** handles architecture node IDs, telemetry metrics, timestamps, and code-level stack tags. All numeric metrics and dates use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Schibsted Grotesk"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 62px
    letterSpacing: -1.4px
  display-lg-mobile:
    fontFamily: "Schibsted Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.6px
  display-md:
    fontFamily: "Schibsted Grotesk"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.8px
  display-md-mobile:
    fontFamily: "Schibsted Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Schibsted Grotesk"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Schibsted Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-sm:
    fontFamily: "Schibsted Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Schibsted Grotesk"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Recursive"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Recursive"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Recursive"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Recursive"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Recursive"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Recursive"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Recursive"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

The portfolio uses a **Fixed-Max-Width 12-Column Grid** (`max-w-[1200px]`) on desktop viewports (`1280px+`) and collapses cleanly to a **Fluid Single-Column Grid** on mobile (`390px`). A strict 8px base rhythm (with 4px micro-steps) governs all internal card padding and inter-section spacing. Component padding (`gutter-md`, `gutter-lg`) remains distinct from macro section spacing (`section`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established through **tonal surface layering** paired with **1px low-contrast ghost borders** (`outline-variant` at subtle opacity) rather than heavy drop shadows. Base canvas (`surface`) steps down to recessed architecture diagrams (`surface-container-lowest`) and steps up to interactive project cards (`surface-container`) and active panels (`surface-container-high`). Frosted glass (`backdrop-blur`) is restricted exclusively to the sticky top navigation bar.

## Shapes

Crisp, technical corner radii maintain an engineering-tool feel: `8px` (`DEFAULT`) for interactive buttons and architecture nodes, `12px` (`md`) for nested UI previews and panels, `16px` (`lg`) for flagship case-study cards, and `9999px` (`full`) for status pills and technology chips.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, purposeful, and restrained. Interactive controls respond within `120ms` to feel immediate, while architecture detail panels and modals enter with a decelerating curve (`220ms`). All animations respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color—never layout geometry.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, architectural, and verifiable. Write like a systems engineer explaining design trade-offs to a principal engineer. Never use marketing fluff ("revolutionary", "seamless", "elevate") or fabricated metrics.
- **Capitalisation:** Sentence case for body copy, descriptions, and navigation; Title Case for project names, section headings, and primary CTA buttons.
- **Label grammar:** Action-oriented verb phrases (`Explore My Work`, `Inspect Architecture`, `View Source`, `Send Inquiry`).
- **Sample data labeling:** Any simulated telemetry or evaluation dashboard preview must be explicitly badged as `Sample Telemetry Data`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
