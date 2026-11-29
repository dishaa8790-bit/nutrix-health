---
name: "NUTRIX Botanical Precision"
description: "An editorial health-tech design system pairing deep forest greens, soft sage accents, and warm ivory surfaces for modern Indian nutrition science."
---

## Overview

NUTRIX ("Smart Nutrition. Healthier Living.") embodies the calm authority of an international clinical health-tech startup rooted in Indian culinary science. The aesthetic blends **Minimalism** with **Editorial Craft**: generous warm-ivory breathing room, crisp white elevated cards, subtle tonal surface layering, and refined serif-plus-humanist typography.

The target audience spans health-conscious Indian professionals, families managing metabolic conditions (diabetes, PCOS, hypertension), and wellness enthusiasts seeking evidence-based guidance without clinical coldness. Every interface feels calm, trustworthy, and appetizing.

## Colors

The palette anchors on deep forest green (`primary`) for high-trust actions and headers, balanced by sage green (`secondary`) for botanical vitality and warm ivory (`surface`) for restful reading. Crisp white (`surface-container-lowest`) cards float above warm beige-ivory grounds (`surface-container-low` and `surface-container`).

- **Primary:** Deep forest green (`#012D1D` / `#1B4332`) for primary CTAs, active navigation states, and brand authority.
- **Secondary:** Botanical sage green (`#3E674D` / `#BDEACA`) for progress indicators, nutrition tags, and secondary highlights.
- **Surfaces:** Warm ivory (`#FBF9F3`) and soft beige (`#F5F3ED`, `#F0EEE8`) for page grounds, paired with pure white (`#FFFFFF`) for interactive cards.
- **Status:** Semantic colors are reserved strictly for metabolic status, nutritional thresholds, and validation feedback.

```yaml
colors:
  sage-accent: "#749F82"
  warm-beige: "#EDE8DC"
  success: "#1E6F43"
  warning: "#A66300"
  info: "#2A6275"
  light:
    primary: "#012D1D"
    on-primary: "#FFFFFF"
    primary-container: "#1B4332"
    on-primary-container: "#CFE8D8"
    secondary: "#3E674D"
    on-secondary: "#FFFFFF"
    secondary-container: "#D6EFE0"
    on-secondary-container: "#1B4332"
    tertiary: "#5A302F"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#F5DCD9"
    on-tertiary-container: "#401B1B"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF9F3"
    on-background: "#1B1C18"
    surface: "#FBF9F3"
    surface-dim: "#DCDAD4"
    surface-bright: "#FBF9F3"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3ED"
    surface-container: "#F0EEE8"
    surface-container-high: "#EAE8E2"
    surface-container-highest: "#E4E2DD"
    on-surface: "#1B1C18"
    surface-variant: "#DDE4DE"
    on-surface-variant: "#414844"
    outline: "#717973"
    outline-variant: "#C1C8C2"
    inverse-surface: "#30312D"
    inverse-on-surface: "#F3F1EB"
    inverse-primary: "#A5D0B9"
    shadow: "#1B4332"
    scrim: "#000000"
  dark:
    primary: "#A5D0B9"
    on-primary: "#0E3727"
    primary-container: "#1B4332"
    on-primary-container: "#CFE8D8"
    secondary: "#A4D1B1"
    on-secondary: "#0D3822"
    secondary-container: "#264F37"
    on-secondary-container: "#C0EDCD"
    tertiary: "#F5B7B4"
    on-tertiary: "#4C2524"
    tertiary-container: "#5A302F"
    on-tertiary-container: "#FFDAD8"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131410"
    on-background: "#E4E2DD"
    surface: "#131410"
    surface-dim: "#131410"
    surface-bright: "#393936"
    surface-container-lowest: "#0E0F0B"
    surface-container-low: "#1B1C18"
    surface-container: "#1F201C"
    surface-container-high: "#2A2A27"
    surface-container-highest: "#353531"
    on-surface: "#E4E2DD"
    surface-variant: "#414844"
    on-surface-variant: "#C1C8C2"
    outline: "#8B938D"
    outline-variant: "#414844"
    inverse-surface: "#E4E2DD"
    inverse-on-surface: "#30312D"
    inverse-primary: "#3F6653"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

NUTRIX pairs **Crimson Pro** for editorial headlines with **Commissioner** for crisp, highly legible UI and body text, and **Source Code Pro** for precise nutritional metrics and lab calculations.

```yaml
typography:
  display-lg:
    fontFamily: "Crimson Pro"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Crimson Pro"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.4px
  display-md:
    fontFamily: "Crimson Pro"
    fontSize: 44px
    fontWeight: 600
    lineHeight: 50px
    letterSpacing: -0.5px
  display-md-mobile:
    fontFamily: "Crimson Pro"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Crimson Pro"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Commissioner"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Commissioner"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.1px
  title-lg:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Public pages use a **Fixed-Max-Width Grid** (1280px max container) with generous section rhythm and 12-column responsive tracks (`grid-cols-1 md:grid-cols-12`). Dashboard-style pages use a persistent left sidebar (`260px` on desktop, collapsible drawer on mobile) paired with a fluid main workspace. An 8px base spacing scale (with 4px micro-steps) governs all padding and gaps.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** (`surface` -> `surface-container-low` -> `surface-container-lowest`) paired with **extra-diffused ambient shadows** tinted with deep forest green at 4–6% opacity and crisp 1px `outline-variant` hairline borders. Heavy drop shadows and glassmorphism blurs are avoided to preserve clarity.

## Shapes

Generous, organic corner radii soften data-rich interfaces without feeling playful. Cards use `rounded-lg` (16px) or `rounded-xl` (24px) for hero containers, buttons use `rounded-full` for primary pills or `rounded-md` (12px) for utility actions, and inputs use `rounded-md` (12px).

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is calm, organic, and purposeful. State transitions on buttons and filter chips complete in 150ms, while drawer and modal entrances decelerate smoothly over 250ms. Only `transform`, `opacity`, and color properties are animated.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, evidence-based, and encouraging. Sounds like a knowledgeable nutritionist who respects Indian home cooking rather than a rigid dietitian.
- **Capitalisation:** Sentence case for headings, buttons, and navigation labels; Title Case for proper brand and dish names (e.g., *Moong Dal Chilla*, *Palak Paneer*).
- **Units & Numbers:** Always use `tabular-nums` for nutritional figures (`kcal`, `g` for macros, `ml` / `L` for water, `BMI`).
- **Action Labels:** Verb-first outcomes (`Calculate Daily Needs`, `Compare Foods`, `Ask NUTRIX AI`, `Generate Meal Plan`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
