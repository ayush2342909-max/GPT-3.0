---
name: "Gpt 30 Atelier"
description: "Warm, tactile editorial AI workspace pairing deep crimson primary actions with crisp off-white surfaces and geometric-grotesque typography."
---

## Overview

Gpt 30 Atelier is a calm, high-craft AI workspace designed for thinkers, builders, and strategists who spend hours in conversation, code, and live voice collaboration. Rather than cold monochrome utility, it uses warm paper-toned surfaces, deep crimson focal actions, and generous breathing room so long-form answers, citations, and creative artifacts remain effortless to scan on both desktop and mobile.

## Colors

The palette pairs a deep Crimson primary (`#95002A`) with warm off-white surfaces (`#FFF8F7`) and a burnt-ochre secondary (`#9B4500`) for tool highlights, backed by a deep teal tertiary (`#00524B`) for verified citations and active system states.

- **Primary:** Deep Crimson (`#95002A`) drives primary send actions, active navigation states, and live voice controls.
- **Secondary:** Warm Ochre (`#9B4500`) marks web-search citations, custom assistant badges, and memory highlights.
- **Tertiary:** Deep Teal (`#00524B`) indicates verified sources, active tool execution, and connected integrations.
- **Surfaces:** Warm paper-white (`#FFF8F7`) and pure white (`#FFFFFF`) cards separate the conversation stream from subtle rose-tinted sidebars (`#FFF0F0`).

```yaml
colors:
  accent: "#BE123C"
  success: "#006A61"
  warning: "#9B4500"
  light:
    primary: "#95002A"
    on-primary: "#FFFFFF"
    primary-container: "#BE123C"
    on-primary-container: "#FFD0D2"
    secondary: "#9B4500"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFDBCA"
    on-secondary-container: "#532200"
    tertiary: "#00524B"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#9EF2E6"
    on-tertiary-container: "#003732"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F7"
    on-background: "#271718"
    surface: "#FFF8F7"
    surface-dim: "#F0D3D4"
    surface-bright: "#FFF8F7"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF0F0"
    surface-container: "#FFE9E9"
    surface-container-high: "#FFE1E2"
    surface-container-highest: "#F9DCDC"
    on-surface: "#271718"
    surface-variant: "#FFDADB"
    on-surface-variant: "#5B4041"
    outline: "#8F6F70"
    outline-variant: "#E3BDBF"
    inverse-surface: "#3E2C2D"
    inverse-on-surface: "#FFEDEC"
    inverse-primary: "#FFB2B7"
  dark:
    primary: "#FFB2B7"
    on-primary: "#67001B"
    primary-container: "#BE123C"
    on-primary-container: "#FFD0D2"
    secondary: "#FFB68E"
    on-secondary: "#532200"
    secondary-container: "#763300"
    on-secondary-container: "#FFDBCA"
    tertiary: "#82D5CA"
    on-tertiary: "#003732"
    tertiary-container: "#005049"
    on-tertiary-container: "#9EF2E6"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1E0F10"
    on-background: "#F9DCDC"
    surface: "#1E0F10"
    surface-dim: "#180A0B"
    surface-bright: "#473435"
    surface-container-lowest: "#180A0B"
    surface-container-low: "#271718"
    surface-container: "#2B1B1C"
    surface-container-high: "#372626"
    surface-container-highest: "#423031"
    on-surface: "#F9DCDC"
    surface-variant: "#5B4041"
    on-surface-variant: "#E3BDBF"
    outline: "#AA888A"
    outline-variant: "#5B4041"
    inverse-surface: "#F9DCDC"
    inverse-on-surface: "#3E2C2D"
    inverse-primary: "#BB0F3A"
```

## Typography

**Outfit** brings crisp geometric clarity to display titles and screen headers. **Instrument Sans** handles all conversational prose, UI controls, and settings copy with high legibility at small sizes. **Red Hat Mono** renders code blocks, model identifiers, and keyboard shortcuts.

```yaml
typography:
  display-lg:
    fontFamily: "Outfit"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 46px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Outfit"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Outfit"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Outfit"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Outfit"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.25px
  code-md:
    fontFamily: "Red Hat Mono"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop screens use a persistent 260px left navigation rail paired with a fluid workspace column (`max-w-3xl` for reading streams, `max-w-5xl` for Explore grids). Mobile screens (`390px`) collapse navigation into a slide-over drawer trigger in the top bar and anchor primary actions within thumb reach. All spacing follows a strict 4px/8px rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on tonal surface stepping (`surface` → `surface-container-low` → `surface-container-lowest`) paired with subtle `1px` `outline-variant` hairlines. Floating elements such as the message composer dock and model selector popovers use a soft, diffused ambient shadow (`0 8px 24px -4px rgba(39, 23, 24, 0.08)`) so they lift cleanly above scrolling conversation history without heavy borders.

## Shapes

Tactile Rounded geometry softens the workspace: cards use `20px` (`lg`), the floating message composer uses `24px` (`xl`), inner inputs and code blocks step down to `12px` (`md`), and interactive chips, pills, and send buttons use `9999px` (`full`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel immediate and tactile. Button hovers and toggle switches resolve in `120ms`, while drawers, model menus, and voice waveform transitions decelerate smoothly over `240ms`. Decorative looping animations are avoided outside the active Live Voice visualizer.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Copy is direct, helpful, and unhurried—never robotic or overly cute. Headings use sentence case (`Explore custom assistants`, `Saved memories`). Action buttons name the concrete outcome (`New chat`, `Start voice`, `Clear memory`, `Create assistant`). Timestamps use relative labels (`Today`, `Yesterday`, `7 days ago`) and numbers use `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Toggle** → `@components/toggle.html` — `toggle-standard`, `toggle-label`, `toggle-description`
