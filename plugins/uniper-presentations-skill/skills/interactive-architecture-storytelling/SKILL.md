---
name: interactive-architecture-storytelling
description: Create source-grounded interactive HTML presentations or GitHub Pages using professional comic-style storytelling, layered architecture diagrams, clickable technical deep dives, presenter guidance, and print-ready output. Use for customer workshops, architecture explainers, modernization stories, technical demonstrations, operating-model pages, and before/after comparisons.
---

# Interactive Architecture Storytelling

## Goal
Turn technical source material into a polished, reusable HTML experience that helps both technical and business audiences understand:

- the original problem;


- what changes and why;
- how the architecture works;
- who or what performs each step;
- security and governance boundaries;
- evidence, limitations, and next actions.

The result may be a single HTML file or a GitHub Pages site.

## Required inputs

Ask for or discover:

1. Audience and presentation objective.
2. Source repositories, documents, diagrams, IaC, APIs, workflows, or screenshots.
3. Current-state and target-state architecture.
4. Preferred branding and colour palette.
5. Delivery mode:
   - scrolling website;
   - one-slide-at-a-time presentation;
   - or both.
6. Whether GitHub Pages publishing is required.

Treat source files as evidence. Never invent architecture, deployment status, approvals, security controls, or business outcomes.

## Story structure

Create a clear narrative using 6–15 professional comic-style scenes:

1. **The challenge** — show the user, team, or system experiencing the problem.
2. **Why it matters** — explain operational, governance, cost, security, or delivery impact.
3. **Current state** — show the existing architecture and process.
4. **Trigger or change** — show what causes the architecture or workflow to change.
5. **How the solution works** — explain the end-to-end flow.
6. **Target state** — show the improved architecture and operating model.
7. **Controls and boundaries** — identify verification, approvals, identities, permissions, and human decisions.
8. **Evidence** — link to source code, workflow definitions, files, PRs, tests, and documentation.
9. **Next actions** — explain what is implemented, proposed, or still required.

Comic panels must remain professional and customer-appropriate. Use speech bubbles, callouts, actors, and sequential scenes to simplify the story—not to make it childish.

## Layered architecture views

Use progressive disclosure so the audience does not face one overloaded diagram.

Create separate views for:

1. **Executive view** — problem, outcome, and major actors.
2. **Business process view** — people, systems, decisions, and hand-offs.
3. **Logical architecture** — applications, services, data, and relationships.
4. **Platform architecture** — cloud services, networking, identity, integration, and runtime.
5. **Security and governance** — trust boundaries, identities, permissions, validation, review, and merge/deployment authority.
6. **Delivery and operations** — source control, CI/CD, agents, observability, support, rollback, and ownership.
7. **Evidence view** — exact source files, workflow YAML, prompts, agent definitions, tests, PRs, and documentation links.

Do not use management containers such as subscriptions or resource groups as network boundaries.

## Diagram standard

- Use inline SVG for all important diagrams so zooming never pixelates them.
- Use official product or Azure icons when permitted.
- Keep every label inside its box.
- Route connectors around boxes, labels, and icons.
- Use orthogonal lines, meaningful arrow direction, and a small legend.
- Distinguish application flow, control flow, data flow, deployment flow, and optional paths.
- Make diagram blocks clickable to open a deep-dive panel.
- Provide zoom, reset, and enlarge controls.
- On mobile, stack content without losing relationships.
- Never use a raster screenshot as the only editable architecture diagram.

## HTML experience

Build semantic, accessible HTML with embedded or locally versioned CSS and JavaScript.

Include:

- clear Previous/Next navigation for presentation mode;
- keyboard navigation using arrow keys;
- a progress indicator;
- clickable architecture blocks;
- tabs or step controls for layered views;
- expandable evidence and technical details;
- copy buttons for commands and prompts;
- a glossary defining technical terms;
- presenter notes or “Say this” guidance;
- “If asked” talking points;
- visible Print / Save PDF control;
- print styling that hides interactive controls;
- accessible headings, focus states, contrast, and ARIA relationships;
- responsive layouts with no horizontal overflow.

For slide mode, each slide must fit within one desktop viewport without vertical or horizontal scrolling.

## Evidence and honesty rules

Clearly label every statement as one of:

- **Implemented and verified**;
- **Demonstrated in the current example**;
- **Proposed production design**;
- **Optional capability**;
- **Not implemented or not verified**.

Link important claims to exact files, workflow definitions, tests, pull requests, or authoritative documentation.

Never imply that:

- source configuration proves a deployment exists;
- a passing validation approves an architecture;
- an AI-generated proposal is an accepted decision;
- an agent can merge or deploy without explicit permission.

## GitHub Pages packaging

When GitHub Pages is requested:

1. Keep source HTML and assets in a clearly named documentation directory.
2. Use relative links for local assets.
3. Add a deterministic packaging script.
4. Copy only allowlisted assets to the published site.
5. Add a GitHub Actions workflow for build and deployment.
6. Validate all internal links and asset paths.
7. Publish through a protected branch or approved Pages workflow.
8. Return the final live URL with a cache-busting build identifier.

Do not expose private presenter notes, local paths, credentials, or internal-only evidence on the public site.

## Validation requirements

Before declaring the result ready:

- load every page in a real browser;
- click every tab, button, navigation item, deep-dive block, and link;
- verify all ARIA targets exist;
- confirm there are no duplicate IDs;
- test desktop and mobile widths;
- confirm no horizontal overflow;
- visually inspect every architecture diagram;
- confirm text stays inside boxes;
- check connector and label collisions;
- test Print / Save PDF;
- verify the GitHub Pages workflow succeeds;
- open the deployed URL and repeat critical checks.

Do not call the deliverable complete based only on source-code inspection.

## Deliverables

Return:

1. Source HTML, CSS, and JavaScript.
2. Inline or standalone SVG architecture diagrams.
3. Optional PNG preview and editable diagram source.
4. GitHub Pages workflow and packaging script when requested.
5. Presenter guide with exact clicks, files, commands, and wording.
6. Glossary and Q&A preparation.
7. Validation evidence and final live URL.

## Example invocation

> Use the interactive-architecture-storytelling skill to turn this repository and architecture material into a customer-ready GitHub Pages experience. 
Use professional comic-style scenes, layered architecture views, clickable SVG diagrams, presenter not6es, technical definitions, print support, and source-linked evidence. 
Clearly separate what is implemented from the proposed production design, then validate the rendered and deployed site end to end.