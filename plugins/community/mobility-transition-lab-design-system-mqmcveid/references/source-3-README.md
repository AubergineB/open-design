# ui_kits/app — MTLAB diagnostic workspace kit

Applied interface kit composing the **MTLAB Scorecard** diagnostic workspace from modular, role-based components. The kit is grounded in the real Scorecard source (`source_examples/Scorecard/`) and the live site vocabulary (`source_examples/site-styles.css`): real 14-question dataset, real 4-axis scoring (Lisibilité / Dépendance / Valeur exposée / Pilotage), real level colors, and the `.mtl-button` / `.mtl-option` / `.paper-card` classes.

## Structure

```
ui_kits/app/
  index.html              Browser entry — loads React/ReactDOM/Babel + ../../colors_and_type.css,
                          loads each component script, then mounts <App/> into #root
  README.md               This file
  components/
    App.jsx               App shell + state machine (question → result → lead). Composes
                          Sidebar, DiagnosticList, ProgressBar, ChatArea. Exposes window.App
    Sidebar.jsx           navigation/sidebar — brand wordmark + section nav + "Retour au site"
    DiagnosticList.jsx    list rail — the 4 axes with live status pills (organisé/vulnérable/critique)
    ChatArea.jsx          chat area / main workspace — renders the current question or the result
    MessageBubble.jsx     message bubble — a question card / exposure-finding card
    InputBar.jsx          input bar / composer — the .mtl-option answer choices
    ProgressBar.jsx       top progress bar + "Question N / 14 · NN%" (source-backed primitive)
    RadarChart.jsx        4-axis SVG radar (source-backed primitive)
    ExposureCard.jsx      result exposure card with level color + left-border (source-backed primitive)
    LeadForm.jsx          lead capture form (source-backed primitive)
```

## Usage

1. Open `index.html` in a browser or the Open Design preview. It loads `../../colors_and_type.css`, then each `components/*.jsx` in dependency order, then renders the composed `App`.
2. To reuse in another project: copy `ui_kits/app/` and `colors_and_type.css`, bind the tokens, and compose `App` (or fork `Sidebar`, `ChatArea`, `MessageBubble`, `InputBar` individually).
3. Fork `ChatArea.jsx` to change the question→result branching; fork `InputBar.jsx` to change the answer control; fork `DiagnosticList.jsx` to change the axis rail.
4. The 14 questions live in `App.jsx` (copied from `source_examples/Scorecard/lib/questions.ts`); scoring axes & levels mirror `source_examples/Scorecard/lib/scoring.ts`.

## Design notes

- Layout: left `Sidebar` (navigation) + main column = `ProgressBar` on top, then a row with `DiagnosticList` (axis rail) + `ChatArea` (workspace). This is the role-based workspace shell the kit demonstrates.
- `ChatArea` switches between question mode (`MessageBubble` + `InputBar`) and result mode (`RadarChart` + `ExposureCard` grid + `LeadForm`).
- Single accent (`--transition`) used at most twice per screen; level colors (`#0F6E56` / `#D4994A` / `#BA7517`) only on result cards and the `DiagnosticList` status pills.
- Real copy only — no invented metrics. `.mtl-option` selected state flips to transition green; `MessageBubble` carries the axis tag.

## Source basis

- Questions: `source_examples/Scorecard/lib/questions.ts` (14 questions, 4 axes).
- Scoring levels: `source_examples/Scorecard/lib/scoring.ts` — organisé `#0F6E56`, vulnérable `#D4994A`, critique `#BA7517`.
- Component shapes: `source_examples/Scorecard/components/` (`RadarChart.tsx`, `ExposureCard.tsx`, `QuestionScreen.tsx`, `ProgressBar.tsx`, `LeadForm.tsx`, `ConfirmationScreen.tsx`, `ResultScreen.tsx`).
- Tokens & classes: `colors_and_type.css` + `source_examples/site-styles.css` (live v148 stylesheet — `.mtl-button-primary`, `.mtl-option`, `.paper-card`, `.anchor-id`, `.mega em`).
