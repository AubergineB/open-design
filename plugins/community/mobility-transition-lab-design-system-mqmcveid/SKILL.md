# Mobility Transition Lab — Design System

A reusable Open Design design-system package for **Mobility Transition Lab (MTLAB)**, the independent climate & transport consultancy of Henri Ducasse. Use the files in this project as the design system source for future Open Design projects.

> **Primary reference: the live marketing site at `mobilitytransitionlab.com`.**
> The canonical stylesheet is `site/styles.css` (v148), snapshotted here at `source_examples/site-styles.css` and `context/github/AubergineB-Mobilitytransitionlab.com/files/site/styles.css`. Every token, component class, and layout pattern in this package is traceable to that live CSS or to the Scorecard Next.js source.

---

## Product Overview

**What it is.** MTLAB is the independent climate & transport consultancy tool of Henri Ducasse. It reads freight & logistics exposure as **financial risk** — EU-ETS Maritime, ReFuelEU, CBAM, chokepoint fragility, modal dependence — and turns a client's own transport data into a Comex-arbitrable analysis, not a compliance report. The product provides two core surfaces: a marketing site that explains the offer, and a diagnostic platform (the Scorecard) that includes a 14-question simulator producing a 4-axis exposure radar and a PDF report. Voice: *« Le climat vu depuis l'entrepôt et le port — pas depuis le PowerPoint. »*

**Primary UI surfaces (evidenced by source):**

1. **Marketing site** — `mobilitytransitionlab.com`. Plain HTML + a single `styles.css` (v148) + `shared.js` (injects header/footer via `MTL.inject`). Multi-page: `index.html`, `offres.html`, `a-propos.html`. Homepage arc: hero (halftone + aurora, H1 wordmark "Mobility / Transition / Lab") → `l-block` lead + `l-cut` → `why-mtl` (3 `why-pillar`) → `process` (sticky mega-title "Présent à chaque *étape.*" + 4 `paper-card`: Cadrage/Mesure/Restitution/Livrable) → `process-cta` → `rdv` (mega "Un avis *franc.* En trente minutes." + `rdv-fact-list` + Google Calendar iframe + diagnostic CTA).
2. **Scorecard simulator** — `diagnostic.mobilitytransitionlab.com`, Next.js (`Scorecard/`). 14 questions → 4-axis radar (Lisibilité / Dépendance / Valeur exposée / Pilotage) → exposure cards → lead form → PDF report. Three scoring levels: **Exposé mais organisé** `#0F6E56`, **Vulnérable** `#D4994A`, **Critique** `#BA7517`.

**Source repositories / folders:**

- GitHub: `AubergineB/Mobilitytransitionlab.com` — captured under `context/github/AubergineB-Mobilitytransitionlab.com/` (read method: `git-clone`, primary evidence).
- Live site: `https://mobilitytransitionlab.com` (HTML + `styles.css?v=148` + `shared.js`).
- Local evidence note: `context/source-context.md`.

---

## Package contents

```
DESIGN.md                     Canonical rules (color, type, spacing, layout, components, motion, voice, anti-patterns)
README.md                     This guide
SKILL.md                      Agent-usable skill entry (YAML frontmatter + reuse sections)
colors_and_type.css           Token stylesheet — bind into :root before any artifact
assets/                       Logos / icons (logo-icon.png, logo-icon-light.png, logo-mtlab-icon.png)
build/                        Runtime icon assets, byte-for-byte from source (icon.png, icon-light.png, logo-mtlab-icon.png)
preview/                      Focused review cards (see Preview Manifest)
source_examples/              Real source component examples lifted from the repo (outside context/)
  site-styles.css             The live site stylesheet (v148), 4342 lines — the source of truth
  Scorecard/                  Next.js simulator source (scoring.ts, questions.ts, RadarChart.tsx, ExposureCard.tsx, …)
ui_kits/app/                  Applied interface kit (index.html + modular components)
context/                      Intake evidence (github snapshots, source-context.md) — not for direct reuse
```

---

## Preview Manifest

Each preview card loads `../colors_and_type.css` and isolates one facet. Open them in the Design System tab.

| File | What to inspect | Demonstrates |
|------|-----------------|--------------|
| `preview/colors-primary.html` | Brand primaries swatches | `--midnight`, `--transition`, `--signal`, `--amber`, `--red`, tints |
| `preview/colors-theme-light.html` | Light surface system | `--surface` paper `#FAF9F5`, `--paper-card`, `--ice`, line tokens |
| `preview/colors-theme-dark.html` | Dark surface system | `--midnight` canvas, `--midnight-80/70`, `--line-light`, aurora glow |
| `preview/typography-specimens.html` | Type scale + families | Space Grotesk (display), Inter (body), Fraunces italic `<em>` accent, mega-title pattern |
| `preview/spacing-tokens.html` | Space scale + content pad | `--space-1..24`, `--content-pad`, `--max` 1480px |
| `preview/spacing-radius.html` | Radius scale | `--radius-xs/md/lg/pill/top/circle` |
| `preview/spacing-shadows.html` | Shadow tokens | `--shadow-card`, `--shadow-card-emph`, `--shadow-signal`, `--shadow-focus` |
| `preview/components-buttons.html` | Button system | `.mtl-button` + `.mtl-button-primary` / `--onDark` / `.mtl-button-editorial`, label+arrow spans |
| `preview/brand-assets.html` | Real preserved logos | Loads `build/icon.png`, `build/icon-light.png`, `assets/logo-*.png` via `<img>`; wordmark lockup |

---

## Reuse workflow

1. **Read first:** `DESIGN.md` (rules) → `colors_and_type.css` (tokens) → `source_examples/site-styles.css` (live component vocabulary).
2. **Bind tokens:** `<link rel="stylesheet" href="colors_and_type.css">` then reuse `--midnight`, `--transition`, `--ft-title`, etc. Never invent hex outside the palette.
3. **Use real classes:** prefer the live site's vocabulary — `.mtl-button-primary`, `.paper-card` (+ `.paper-card-head`), `.why-pillar`, `.anchor-id`, `.rdv-fact`, `.l-block`/`.l-cut`, `.acc-item`, `.mega` + `.mega em` — over inventing new components.
4. **Respect the flourish rule:** one Fraunces italic `<em>` accent word per mega-title; aurora/halftone only on hero & feature cards; one accent (`--transition`) used at most twice per screen.
5. **Verify against the live site** when a value is uncertain — the site is the source of truth, this package is the extraction.

---

## Source basis & provenance

- **Tokens (`:root`):** copied verbatim from `site/styles.css` lines 10–45 (midnight `#0a1628`, transition `#0f6e56`, signal `#1d9e75`, amber `#ba7517`, red `#ba002d`, surface `#faf9f5`, paper-card `#f8f5ec`, ice `#ecf1f6`, line/muted tokens, `--ft-title/body/editorial`, `--content-pad`, `--max`).
- **Semantic level colors:** from `Scorecard/lib/scoring.ts` (organisé / vulnérable / critique).
- **Component classes:** from `site/styles.css` (`.mtl-button`, `.mtl-button-primary`, `.mtl-button-editorial`, `.paper-card`, `.why-pillar`, `.anchor-id`, `.rdv-fact`, `.l-block`, `.l-cut`, `.acc-item`, `.mega`, `.hero-halftone`, aurora `::before` + `auroraDrift`).
- **Logos/icons:** byte-for-byte from `Scorecard/public/` and `site/` — preserved under `assets/` and `build/`.
- **Fonts:** Space Grotesk + Inter + Fraunces loaded via Google Fonts `@import` in `colors_and_type.css` (same URL as the live site).

## Provenance

Formalized by Open Design from candidate 74365c7b-4036-4f6a-a7d5-7c147458439e.
