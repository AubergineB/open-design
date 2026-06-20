---
name: mobilitytransitionlab-design-system
description: Design system for Mobility Transition Lab (MTLAB) — midnight navy + transition green + paper cream, Space Grotesk / Inter / Fraunces. Use when generating marketing site pages, the Scorecard simulator UI, or any MTLAB-branded artifact. Reference is the live site mobilitytransitionlab.com.
user-invocable: false
---

# Mobility Transition Lab — Design System Skill

## What's inside

- `DESIGN.md` — canonical rules: color, type, spacing, layout, components, motion, voice, anti-patterns.
- `colors_and_type.css` — token stylesheet. Bind into `:root` (or `<link>`) before generating any artifact.
- `assets/` — logos / icons (`logo-icon.png`, `logo-icon-light.png`, `logo-mtlab-icon.png`).
- `build/` — runtime icon assets, byte-for-byte from source (`icon.png`, `icon-light.png`, `logo-mtlab-icon.png`).
- `preview/` — focused review cards (colors, typography, spacing, buttons, brand-assets).
- `source_examples/` — real source lifted from the repo: `site-styles.css` (the live v148 stylesheet), `Scorecard/` Next.js components (`scoring.ts`, `questions.ts`, `RadarChart.tsx`, `ExposureCard.tsx`, `QuestionScreen.tsx`, `ProgressBar.tsx`, `LeadForm.tsx`).
- `ui_kits/app/` — applied interface kit composed from the real component vocabulary.
- `context/` — intake evidence only (not for direct reuse).

## Source context

- **Primary reference: the live marketing site** `https://mobilitytransitionlab.com` (HTML + `styles.css?v=148` + `shared.js`). The stylesheet is snapshotted at `source_examples/site-styles.css` and `context/github/AubergineB-Mobilitytransitionlab.com/files/site/styles.css`.
- **Scorecard simulator** source: `context/github/AubergineB-Mobilitytransitionlab.com/files/Scorecard/` (Next.js, live at `diagnostic.mobilitytransitionlab.com`).
- GitHub repo `AubergineB/Mobilitytransitionlab.com` captured via `git-clone` (primary evidence).

## When to use this skill

Use when generating any MTLAB artifact: marketing site pages (`index.html`, `offres.html`, `a-propos.html`), the Scorecard simulator UI, exposure cards, radar charts, lead forms, PDF report templates, or any branded deck/one-pager. Do **not** invent a new palette or component vocabulary — bind the tokens and reuse the live classes.

## How to use

1. Read `README.md`, then `DESIGN.md`, then `colors_and_type.css` in full.
2. Read `source_examples/site-styles.css` for the real component vocabulary before writing custom CSS — grep for the class you need (`.paper-card`, `.why-pillar`, `.anchor-id`, `.rdv-fact`, `.l-block`, `.acc-item`, `.mega`, `.mtl-button-primary`).
3. `<link rel="stylesheet" href="colors_and_type.css">` in every artifact.
4. Load the brand fonts via the `@import` already in `colors_and_type.css` (Space Grotesk + Inter + Fraunces).
5. Reuse real logos from `assets/` or `build/` — do not redraw them.
6. Run the relevant `preview/*.html` card as a visual reference for the facet you're building.
7. Compose app surfaces from `ui_kits/app/components/` when building the simulator.

## Design system highlights

- **Color:** midnight `#0A1628` (ink/dark canvas), transition green `#0F6E56` (single brand accent / primary action), paper cream `#FAF9F5` (light surface — never pure white pages), signal `#1D9E75`, amber `#BA7517`, red `#BA002D`. One accent used at most twice per screen.
- **Type:** Space Grotesk (display/titles/labels/buttons), Inter (body), Fraunces italic (one `<em>` accent word per mega-title). Body and display never the same family.
- **Signature flourish:** hero = `hero-halftone` + aurora `::before` (`auroraDrift 9s`); mega-titles use Fraunces italic `<em>` ("Présent à chaque *étape.*", "Un avis *franc.* En trente minutes."). Hero H1 is the wordmark "Mobility" (green) / Transition / Lab.
- **Components:** `.mtl-button` + `.mtl-button-primary` (label + arrow spans), `.paper-card` (head + step number), `.why-pillar`, `.anchor-id`, `.rdv-fact`, `.l-block`/`.l-cut`, `.acc-item`, `.mega`/`.mega em`, `.mtl-option` (simulator), `.mtl-progress-*`, radar (4 axes), ExposureCard.
- **Voice:** French, practitioner not communicator. Short sentences, no hollow superlatives, honest numerics (`—` placeholder beats a fake stat).
- **Anti-patterns:** no violet/pink gradients, no warm beige/peach AI washes, no emoji feature icons, no Inter as display, no invented metrics, no designer controls inside product UI, never ignore `prefers-reduced-motion`.
