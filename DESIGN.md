---
name: BrandGuard
description: A dense, calm review tool. Verdicts and findings first, rules and space instead of cards.
colors:
  accent: "#1d5bb8"
  canvas: "#f7f8fa"
  surface: "#fdfdfe"
  panel: "#f0f2f5"
  line: "#d9dee5"
  ink: "#1a1f27"
  ink-soft: "#525b69"
  ok: "#14663a"
  warn: "#7d4e00"
  bad: "#a32020"
typography:
  body:
    fontFamily: "'Source Sans 3', 'Segoe UI', 'Noto Sans', 'Noto Sans Devanagari', system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
---

# Design System: BrandGuard

## Brief

Creators and company reviewers checking marketing content daily; mostly they read a verdict, fix findings, or decide a queue item. Dense, calm, tool-like. References: Linear, GitHub pull request review, Stripe Dashboard.

All values live as CSS variables at the top of `CSS` in `ui.py`. Rules below use only those.

## Rules

- **One accent** (blue): main action, current place, links. Green, amber and red mean a verdict, always with an icon and a word.
- **Neutrals** are cool slate. Dark theme has its own values (`:root[data-theme="dark"]`, repeated for the system preference).
- **Type:** Source Sans 3 with Devanagari fallback; system monospace for IDs and fingerprints. Sizes 12, 14, 16, 20, 28 and 40 (landing headline only). Weights 400, 600, 700. Tabular numerals for data.
- **Layout:** sections are separated by a rule and space. Borders go round tables, inputs, dialogs, the decision panel and the landing sample only. No card inside a card.
- **Figures:** one four-column strip, not tiles.
- **Controls:** 36px (28px small); 44px on touch screens. Visible focus ring.
- **Shape and depth:** radii 4, 6, 8px; shadow only on dialogs, toasts and the tour.
- **Motion:** 150ms for hover and press, 240ms for drawer and dialog; off under reduced motion.
- **Copy:** short and specific, no greetings or exclamation marks.

## Don't

Gradients, glows, uppercase labels, emoji as icons, a second accent, invented numbers.
