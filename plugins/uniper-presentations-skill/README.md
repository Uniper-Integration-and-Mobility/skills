# Uniper Presentations Plugin

Create Uniper-branded presentations directly in GitHub Copilot — interactive HTML story decks, architecture storytelling pages, styled Mermaid diagrams, and PDF/PowerPoint/HTML output that follows the Uniper Brand and Corporate Design Manual.

## Overview

The `uniper-presentations-skill` plugin bundles four skills that Copilot loads automatically based on what you ask for. Combine them: build a deck with a content skill, then apply `uniper-branding` for corporate styling.

## Skills

| Skill | Description |
|---|---|
| `interactive-story-deck` | Single-file HTML presentation with comic-style story scenes, layered clickable SVG architecture views, bottom slide navigation, theme presets and a pop-out presenter-notes window. Brand-neutral by design |
| `interactive-architecture-storytelling` | Source-grounded interactive HTML pages (or GitHub Pages) with comic-style storytelling, layered architecture diagrams, clickable technical deep dives, presenter guidance and print-ready output |
| `uniper-branding` | Applies the Uniper Brand and Corporate Design Manual (Nov 2025) — logo, colours, typography, tagline, callouts and layout — to PDF, PowerPoint or HTML deliverables |
| `mermaid-styling` | Visio-like pastel Mermaid themes (e.g. Pastel Sunset, Cool Breeze, Corporate Clean) for professional diagrams |

## Prerequisites

- [GitHub Copilot](https://github.com/features/copilot) (CLI or IDE extension)
- Source material for your presentation (docs, code, architecture notes)
- A modern browser to view and present the generated HTML

## Installation

> **Requirement:** The [GitHub Copilot CLI](https://docs.github.com/en/copilot/github-copilot-in-the-cli/about-github-copilot-in-the-cli) is required to add marketplaces and install plugins.

Add the marketplace that hosts this plugin, then install it:

```
copilot plugin marketplace add <marketplace-url>
copilot plugin install uniper-presentations-skill@<marketplace-name>
```

To install from a local checkout instead:

```
copilot plugin install ./uniper/plugins/uniper-presentations-skill
```

Verify with `copilot plugin list`, or run `/skills` inside Copilot to confirm the skills are available.

## Quick Start

1. **Install the plugin** (see above).
2. **Ask for a deck** — e.g. *"Make an interactive presentation about our API platform architecture from the docs in this folder"*
3. **Brand it** — *"Apply Uniper branding to this deck"*
4. **Style diagrams** — *"Use the Corporate Clean Mermaid theme for these diagrams"*
5. **Present** — open the generated HTML in a browser and use the pop-out presenter-notes window.

## Skill Details

### `interactive-story-deck`

Builds one self-contained HTML file for technical and semi-technical audiences: story scenes, clickable layered SVG architecture, smooth transitions, theme presets and presenter notes. It never adds logos or brand colours itself — ask for `uniper-branding` on top.

> **Trigger:** "make an interactive presentation", "build a deck", "walkthrough about X as HTML"

### `interactive-architecture-storytelling`

Turns technical source material into a reusable HTML experience that explains the original problem, what changes and why, how the architecture works, and who or what performs each step. Suited to customer workshops, modernization stories, operating-model pages and before/after comparisons.

> **Trigger:** "architecture explainer", "modernization story", "customer workshop page", "before/after comparison"

### `uniper-branding`

Applies the Uniper brand rules (logo, colours, type, tagline, callouts, layout) to PDF, PowerPoint or HTML output. Logo assets are included under `skills/uniper-branding/assets/logo/`. Deviations from the rules need approval from the brand team (brand@uniper.energy).

> **Trigger:** "apply Uniper branding", "Uniper-styled PowerPoint/PDF/HTML"

### `mermaid-styling`

Provides themed `%%{init}%%` configurations and style conventions so Mermaid diagrams look polished and consistent.

> **Trigger:** "style my Mermaid diagram", "use a Mermaid theme"

## Plugin Structure

```
uniper-presentations-skill/
├── plugin.json
├── .github/plugin/plugin.json
├── references/template.md
└── skills/
    ├── interactive-story-deck/
    ├── interactive-architecture-storytelling/
    ├── uniper-branding/
    └── mermaid-styling/
```

## Links

- Support: apim@uniper.energy (API CoE)
- Brand team: brand@uniper.energy

## License

MIT — see [LICENSE](./LICENSE) for details.
