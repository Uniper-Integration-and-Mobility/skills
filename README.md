# API CoE GitHub Copilot Plugins

The official [API CoE](https://www.uniper.energy) plugin marketplace for GitHub Copilot — a catalog of AI-powered plugins that bring API CoE presentation capabilities directly into your GitHub Copilot workflow.

API CoE plugins give Copilot the ability to create, brand and present Uniper presentations efficiently: interactive HTML decks, architecture storytelling pages, styled Mermaid diagrams, and Uniper-branded PDF, PowerPoint and HTML output.

## Structure

```
.github/plugin/
  marketplace.json              # Plugin registry manifest (GitHub Copilot)
.claude-plugin/
  marketplace.json              # Plugin registry manifest (Claude Code)
docs/                           # Repository-level documentation assets
  images/                       # Screenshots and diagrams used in READMEs
plugins/                        # Plugins developed by the API CoE
  uniper-presentations-skill/
    .github/plugin/
      plugin.json               # Plugin metadata (GitHub Copilot)
    .claude-plugin/
      plugin.json               # Plugin metadata (Claude Code)
    plugin.json
    skills/                     # Skill definitions
      interactive-story-deck/
      interactive-architecture-storytelling/
      uniper-branding/
        assets/logo/            # Official Uniper logo files
      mermaid-styling/
    references/                 # Reference definitions
    README.md                   # Documentation
    RECIPES.md                  # Example prompts
    LICENSE                     # License
```

## Prerequisites

### GitHub Copilot

The [GitHub Copilot CLI](https://docs.github.com/en/copilot/github-copilot-in-the-cli/about-github-copilot-in-the-cli) is required to add marketplaces and install plugins using the `copilot` CLI commands below. Alternatively, use GitHub Copilot Chat in VS Code with its plugin manager.

### Claude

[Claude Code](https://docs.claude.com/en/docs/claude-code) is required to add marketplaces and install plugins using the `claude` CLI or `/plugin` commands below.
## Adding this Marketplace

Register the Uniper APIM marketplace with GitHub Copilot:

#### Using GitHub Copilot CLI

```
copilot plugin marketplace add <marketplace-repository-url>
```

#### Or Using an interactive GitHub Copilot session

```
/plugin marketplace add <marketplace-repository-url>
```

#### Or Using GitHub Copilot Chat (for VSCode) plugin manager

1. Open the VSCode settings (Preferences > Settings):

![Copilot Settings](docs/images/copilot-settings.png) <!-- placeholder: screenshot not yet added -->

2. Type 'Marketplaces' in the search
  - Click **Add Item** and paste the Uniper APIM marketplace URL
  - `<marketplace-repository-url>`
  - Click **OK**

![Add Marketplace](docs/images/copilot-marketplace-add.png) <!-- placeholder: screenshot not yet added -->

#### Using Claude Code

```
/plugin marketplace add <marketplace-repository-url>
```

## Available Plugins

### [uniper-presentations-skill](./plugins/uniper-presentations-skill/)

Presentation plugin for Uniper. Build interactive HTML decks and architecture stories, style Mermaid diagrams, and apply the Uniper Brand and Corporate Design Manual to PDF, PowerPoint and HTML output — all through natural language.

| Skill | Description |
|---|---|
| `interactive-story-deck` | Single-file HTML presentation with comic-style scenes, clickable layered SVG architecture, navigation and a pop-out presenter-notes window |
| `interactive-architecture-storytelling` | Source-grounded interactive HTML pages or GitHub Pages with layered architecture diagrams and print-ready output |
| `uniper-branding` | Applies Uniper logo, colours, typography, tagline and layout rules (Nov 2025 manual) |
| `mermaid-styling` | Visio-like pastel Mermaid themes for professional diagrams |

**Install:**
After registering the marketplace (see above), install the plugin:

#### Using GitHub Copilot CLI

```
copilot plugin install uniper-presentations-skill@uniper-apim-marketplace
```

#### Or Using an interactive GitHub Copilot session

```
/plugin install uniper-presentations-skill@uniper-apim-marketplace
```

#### Or Using GitHub Copilot Chat (for VSCode) plugin manager

1. In GitHub Copilot Chat, type `/plugins` and press **Enter** to open the plugin manager:

![Manage Plugins](docs/images/copilot-manage-plugins.png) <!-- placeholder: screenshot not yet added -->

2. Your VSCode extensions will appear in the Activity Bar, filtered on `@agentPlugins`

3. Search for the Uniper agent plugin:
  - Filter on 'uniper' in the search bar after the `@agentPlugins` prefix
  - Click **Install** on the `uniper-presentations-skill` plugin

![Plugin Search and Install](docs/images/copilot-plugin-search-install.png) <!-- placeholder: screenshot not yet added -->

#### Or Using Claude Code

```
/plugin install uniper-presentations-skill@uniper-apim-marketplace
```

See the [plugin README](./plugins/uniper-presentations-skill/README.md) for full documentation.


## Links

- [Uniper](https://www.uniper.energy)
- Support: apim@uniper.energy (API CoE)
- Brand team: brand@uniper.energy
