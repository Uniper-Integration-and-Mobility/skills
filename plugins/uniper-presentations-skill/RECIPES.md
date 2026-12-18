# Uniper Presentations — Recipes

Quick-reference for common scenarios. Each recipe shows what to say to Copilot
and what will happen.

---

## Recipe 1 — Interactive Deck from Source Material

**When to use**: You have documents, diagrams or a repo and want a story-driven HTML presentation.

**What to say**:
> "Make an interactive presentation about our API platform from the docs in ./docs"

**What happens**:
1. Copilot uses `interactive-story-deck` and asks only what the source material doesn't answer (audience, length, theme preset).
2. It shares a slide outline (6–15 slides), then builds one self-contained `.html` file.
3. It validates navigation, clickable nodes, presenter notes and print-to-PDF before delivering.

**Result**: a single `.html` file with all images embedded. Open it in a browser; press `n` for the presenter-notes window.

---

## Recipe 2 — Uniper-Branded Deck

**When to use**: The deck is for Uniper audiences and must follow the brand manual.

**What to say**:
> "Make an interactive deck about our API gateway migration and apply Uniper branding"

**What happens**:
1. `interactive-story-deck` builds the neutral deck (it never adds logos or brand colours itself).
2. `uniper-branding` is applied on top: official logo from `skills/uniper-branding/assets/logo/`, Uniper Blue palette, typography, tagline placed diagonally opposite the logo.

**Tip**: if the logo can't be found, Copilot leaves a labelled placeholder instead of inventing one.

---

## Recipe 3 — Architecture Explainer or Workshop Page

**When to use**: You need to explain a solution, a modernization or a before/after change to mixed technical and business audiences.

**What to say**:
> "Create an architecture story for the new event platform from this repo, as a GitHub Pages site"

**What happens**:
1. Copilot uses `interactive-architecture-storytelling` and grounds every claim in your source material.
2. It produces layered architecture views, clickable technical deep dives, presenter guidance and print-ready output.
3. With a GitHub Pages request it also packages the site for publishing.

---

## Recipe 4 — Restyle Mermaid Diagrams

**When to use**: Existing Mermaid diagrams look plain and you want a consistent, professional theme.

**What to say**:
> "Apply the Corporate Clean Mermaid theme to the diagrams in docs/architecture.md"

**What happens**: Copilot uses `mermaid-styling` to add the theme configuration and style conventions to each diagram without changing its content.

---

## Recipe 5 — Brand an Existing PDF, PowerPoint or HTML

**When to use**: You already have a deliverable and need it aligned with the Uniper brand.

**What to say**:
> "Review this HTML page against the Uniper brand rules and fix any deviations"

**What happens**:
1. `uniper-branding` checks logo use, colours, type, tagline, callouts and layout.
2. Copilot lists deviations, then applies fixes. Anything the manual doesn't cover is flagged for the brand team (brand@uniper.energy).

---

## Recipe 6 — Branded Deck with Styled Diagrams (Combined)

**When to use**: You want the full result in one request.

**What to say**:
> "Build a 10-minute interactive deck on our API lifecycle from ./docs, use the ocean theme, style the diagrams with Mermaid Corporate Clean, then apply Uniper branding"

**What happens**: Copilot chains the skills — story deck → Mermaid styling → Uniper branding — and delivers one self-contained HTML file.

---

## Recipe 7 — Save as PDF

**When to use**: You need a handout or a PDF copy of an HTML deck.

**What to do**:
1. Open the deck in a browser and click **PDF** (or press Ctrl+P).
2. Choose **Save as PDF** and turn on **Background graphics**.

**Result**: one slide per 16 × 9 in page, with every animated element in its final state.

---

## Troubleshooting

| Symptom | What to do |
|---|---|
| Presenter notes window doesn't open | Allow popups for the HTML file |
| Images missing when the file is shared | Ask Copilot to re-embed all images; the deck must be a single file |
| Logo is a placeholder box | Check `skills/uniper-branding/assets/logo/` exists, or supply the official file |
| Deck is too long for the slot | Ask for fewer slides (about 1–2 minutes per slide) |
| Diagram text is clipped | Ask Copilot to shorten labels and re-run its visual validation |
