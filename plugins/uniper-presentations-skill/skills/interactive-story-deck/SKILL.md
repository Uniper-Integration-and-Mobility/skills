---
name: interactive-story-deck
description: Build an interactive, single-file HTML presentation with comic-style story scenes, layered clickable SVG architecture views, bottom slide navigation, smooth transitions, theme presets and a pop-out presenter-notes window.
---

# Interactive story deck

Builds a **single self-contained HTML presentation** for technical and semi-technical audiences. The deck tells a story through professional comic-style scenes, explains systems with layered, clickable SVG architecture views, and gives the presenter a pop-out notes window.

The deck is **brand-neutral**. Style comes from built-in theme presets. If the user asks for a corporate brand, apply that brand's own skill on top. This skill never adds logos, taglines or brand colours of its own.

## When to use

- "Make an interactive presentation / deck / walkthrough about X" when the output should be HTML.
- Architecture explainers, workshop decks, modernisation stories, before/after comparisons, onboarding talks.
- Do **not** use it when the user names PowerPoint/.pptx, or when a slide-deck artifact type is the better fit and the user has not asked for HTML.

## 1. Before building: settle these

Ask only what the request and source material do not already answer:

1. **Audience and objective**: who is in the room, and what should they understand or decide afterwards?
2. **Story**: the challenge, why it matters, how it works, what changes, next steps.
3. **Source material**: documents, diagrams, IaC, repos or screenshots. Treat them as evidence. Never invent architecture, deployment status, approvals or outcomes.
4. **Length**: number of slides, or the talk duration (roughly 1–2 minutes per slide).
5. **Theme preset**: `slate` (default), `ocean` or `graphite`.
6. **Images**: any photos, screenshots or diagrams to include. These are always embedded (see section 8).

If nobody can answer, take the most reasonable reading, state it at the top of your reply, and build.

## 2. Deck structure (story arc)

Use 6–15 slides. A typical arc:

| # | Slide | Typical component |
|---|-------|-------------------|
| 1 | Title | Big headline, one-line promise, a small drawn-in SVG motif |
| 2 | Agenda (optional, for 10+ slides) | Clickable list that jumps to slides |
| 3 | The challenge | **Comic scene**, 3 panels |
| 4 | Why it matters | Cards with impact (cost, risk, time) |
| 5 | Current state | **Layered architecture**, "before" |
| 6 | How it works | Step-through flow or clickable SVG |
| 7 | Target state | **Layered architecture**, "after" |
| 8 | Controls and boundaries | Security view of the architecture, trust boundaries |
| 9 | Evidence: what is real | Status cards (Implemented / Proposed / Optional) |
| 10 | Next steps / summary | 3–6 takeaways |

Each slide has **one idea**, stated in its headline as a full sentence ("Every team builds its own front door", not "Problem").

## 3. Shell: fixed 16:9 stage (keep as-is)

- Every slide is authored on a **1600 × 900 px** stage that `fit()` scales to fill the window edge to edge, with no border, shadow or margin. The page background matches the slide surface, so any letterbox space is invisible. Slides never scroll. If content does not fit, split the slide; never shrink text below 15px.
- Slide padding is 56px top/bottom and 72px left/right. Keep content inside it.
- Each slide is `<section class="slide" data-title="Short name">`. `data-title` feeds the navigation chips, so keep it to 1–3 words.
- Deep links use `#N` (1-based).
- **Full screen**: **F** or the **⛶** button toggles browser full screen. In full screen the stage takes the whole screen and the navigation bar slides away after 2.5 seconds without mouse movement, then returns when the mouse moves.

## 4. Navigation (bottom bar)

The bottom bar is dark (`--bar`) and holds, left to right:

- a **‹** button;
- **numbered chips** (`01 Title`, `02 The challenge` …), with the current slide filled in `--accent`. Below 1100px wide the chips show numbers only, except the current one;
- the **count** (`3 / 10`);
- a **›** button;
- a **Notes** button, a **⛶** full-screen button and a **PDF** button;
- a thin **progress line** along the bar's top edge.

Keyboard: ← → / PageUp PageDown / Space, Home/End, **N** opens the notes, **F** toggles full screen. Touch: swipe left or right.

## 5. Transitions

- **Slide change**: the old slide fades out and the new one fades in (0.45s opacity crossfade).
- **Entrance**: tag each block `class="a"` with `style="--d:N"` (N = 0, 1, 2 …) and it rises in, staggered by 110ms per step. `a l` slides in from the left, and `a f` just fades.
- **Line drawing**: give an SVG `path` `class="draw" pathLength="1" style="--d:N"` and it draws itself in like a pen stroke. Use it for connectors and motifs.
- Keep it to one orchestrated moment per slide. No bouncing, spinning or parallax.
- `prefers-reduced-motion` turns all motion off. Keep that block.

## 6. Comic-style scenes

Comics simplify a story. They must look **illustrated and professional**, like a modern explainer comic, never like stick figures and never childish.

**Panel look (built into the CSS):** thick ink borders (4px, `#1B2430`), a hard offset shadow (`6px 6px 0`), pale yellow uppercase **caption boxes** (`.cap`) bottom-left, and bold lettered **speech bubbles** with a pointed tail (`.bubble`, `.bubble r` for a tail on the right). **Thought bubbles** (`.bubble think`) trail off in circles.

**Every panel is a full scene, never a figure on a blank background.** Build it in layers inside `<svg class="scene" viewBox="0 0 460 540" preserveAspectRatio="xMidYMax slice">`:

1. **Background**: wall fill `var(--panel)` plus a halftone overlay (`fill="url(#ht-lite)"`, or `url(#ht)` at 0.5 opacity for tension). Add speed lines (white radial strokes) behind a character for drama.
2. **Setting**: a floor band with an ink line, plus at least one location prop (`#window`, a desk, `#rack`, a whiteboard with sticky notes).
3. **Character**: one of the actor symbols, about 180–200 wide × 340–375 tall, standing on the floor line or behind a desk.
4. **Foreground props** that tell the story: `#monitor` with a chart, `#mug`, tangled cables, a tablet, a "!!" burst star.

**Actor symbols** (viewBox 160 × 300; the jacket takes `style="color:var(--accent)"` on the `<use>`). Each has inked outlines, skin shading, halftone shading on one side of the jacket, hair, eyebrows and a facial expression:

| Symbol | Pose and expression | Typical role |
|---|---|---|
| `#actor-presenter` | Arm raised pointing, smiling | Business user, product owner, narrator |
| `#actor-engineer` | Glasses, hand on head, holding a tablet, worried, sweat drop | Developer, operator, platform engineer |
| `#actor-manager` | Grey hair, tie, hand on chin, looking up thinking | Manager, decision maker, auditor |

**Prop symbols:** `#monitor` (dashboard in theme colours), `#mug`, `#rack` (server rack with status LEDs), `#window`, and the halftone patterns `#ht` and `#ht-lite`.

To add a new actor or pose, copy an actor symbol and change only the arm paths (each arm is two strokes of the same path: ink at 26px, then `currentColor` at 20px with round caps), the hand circle position, and the eyebrow and mouth paths. Keep the 3px ink outline, so every character matches.

**Story rules:**

- Use 3 panels per slide (sometimes 2 or 4), reading left to right as cause → consequence → tension. The next slide resolves the tension.
- Keep each role's jacket colour the same across the deck (for example accent = business user, accent-2 = engineer or AI agent, muted = management).
- Keep bubbles to at most 12 words of real dialogue, not marketing lines. Place them in the top third, clear of faces, with the tail pointing at the speaker's head.
- No caricatures of real people, no brand mascots or copyrighted characters, no emoji.

## 7. Layered architecture views and clickable SVG

Use progressive disclosure: **one diagram, several views**, rather than one overloaded picture.

- Tabs (`role="tab" data-view="…"`) switch views. Default views are `exec`, `logical`, `platform` and `security`, and you can add `delivery` or `evidence` when the source supports them.
- Every SVG element that belongs to only some views carries `data-views="exec logical …"`. Elements outside the current view dim to 12% opacity, so the audience still sees the shape.
- Draw horizontal **layer bands** (Consumers / Gateway / Services / Data, or whatever fits), each with its name top-left in small caps.
- Each **clickable node** is a `<g class="node" data-k="key" tabindex="0" role="button" aria-label="…">` holding a `rect` and `text`. Clicking it, or pressing Enter/Space, highlights the node and fills the **deep-dive panel** from the `DEEP` object in the script: title, plain-language description, and a **status tag**.
- Diagram rules:
  - Inline SVG only (sharp at any zoom). Never use a raster screenshot as the only architecture diagram.
  - Keep labels inside their boxes. Size boxes for the longest label (about 10px per character at 18px).
  - Use orthogonal connectors that leave and enter the middle of box edges, never cross a box, and point in the meaningful direction.
  - Solid `--accent` lines are request/data flow, dashed `--accent-2` lines are control flow, and dashed `--warn` rectangles are trust boundaries. Always include the small **legend**.
  - Never draw subscriptions or resource groups as network boundaries.

### Honesty labels

Every architecture node, card or claim that might be mistaken for fact carries one status: **Implemented** (`tag ok`), **Proposed** (`tag prop`) or **Optional** (`tag opt`). Add **Not verified** as a further tag if needed. Never imply that config proves a deployment, or that an AI-generated proposal is an accepted decision.

## 8. Images: always embedded (single file)

The deliverable is **one .html file with no external references**.

- Embed every image as a `data:` URI (`<img src="data:image/jpeg;base64,…">`, or a CSS `url(data:…)`).
- Resize first. Keep photos at most 1600px wide at JPEG quality around 82, and logos or icons as PNG at 2× their displayed size. Keep the whole file under about 5 MB.
- Use system font stacks (as the template does). No web-font links, no CDN scripts.
- After building, run the embedding and check script:

```python
# embed.py: python3 embed.py deck.html  → inlines local images, then fails if anything external remains
import base64, mimetypes, re, sys, pathlib
p = pathlib.Path(sys.argv[1]); s = p.read_text(encoding="utf-8"); base = p.parent
def inline(m):
    ref = m.group(2)
    if ref.startswith(("data:", "#")): return m.group(0)
    f = (base / ref).resolve()
    if not f.exists(): return m.group(0)
    mime = mimetypes.guess_type(f.name)[0] or "application/octet-stream"
    return m.group(1) + "data:%s;base64,%s" % (mime, base64.b64encode(f.read_bytes()).decode()) + m.group(3)
s = re.sub(r'(src=")([^"]+)(")', inline, s)
s = re.sub(r"(url\(['\"]?)([^)'\"]+)(['\"]?\))", inline, s)
p.write_text(s, encoding="utf-8")
ext = re.findall(r'(?:src|href)="(https?:|//)[^"]*"|url\((?:https?:|//)', s)
print("external references left:", len(ext)); sys.exit(1 if ext else 0)
```

## 9. Presenter notes (pop-out window)

- Each slide ends with notes, which the audience never sees:

```html
<aside class="notes">
  <div class="say">What to say on this slide, in the presenter's voice. 2–4 sentences, including any click cues ("Click the gateway, then switch to Security").</div>
  <ul class="ifasked"><li><b>Likely question?</b> Short, honest answer.</li></ul>
</aside>
```

- **N** or the **Notes** button opens a separate **pop-out window** (`window.open`). It shows the slide position, slide title, the "say this" text in large type, the **If asked** answers, and the next slide's title. Its ‹ › buttons and arrow keys drive the main deck, and it updates on every slide change. Drag it to the presenter's screen while the deck is on the projector.
- If the browser blocks pop-ups, the same notes open in an in-page drawer instead.
- Tell the user: **present from the downloaded .html file** opened in a browser. Pop-out windows and printing are blocked inside hosted previews such as claude.ai artifacts, where the drawer fallback appears instead.

## 10. Theme presets (style, no branding)

- Set with `<html data-preset="slate|ocean|graphite">`. Each preset defines the same tokens: `--page --surface --panel --ink --muted --line --accent --accent-soft --accent-2 --accent-2-soft --bar --bar-ink --ok --warn`.
- Use tokens everywhere, including inside SVG (`fill="var(--accent)"`), so switching the preset re-themes the whole deck.
- To add a preset, copy a preset block and change its values. Keep text contrast at least 4.5:1, and `--accent` must read on both white and `--bar`.
- Typography: one sans stack, with headlines 44–72px bold, a lead of 22px, body text 17–20px, and labels at least 13px. Eyebrows are small uppercase, letter-spaced, in `--accent`.

## 11. Print / Save as PDF

The **PDF** button calls `window.print()`. The print stylesheet puts one slide per 16 × 9 in page, shows every animated element in its final state, and hides the navigation, notes and drawer. Tell the user to choose "Save as PDF" and turn on "Background graphics".

## 12. Instructions (build steps)

1. Settle section 1, then outline the story (section 2) as a list of slide titles and one-line ideas, and share it if the user is present.
2. Copy the **template** (`references/deck-template.html`, section 16) verbatim and keep the whole shell (CSS sections 1–6 and the script). Replace the four sample slides with real ones, built from the components.
3. Fill the `DEEP` object with one entry per clickable node, each with a status.
4. Write presenter notes for **every** slide.
5. Embed images and run `embed.py` (section 8).
6. **Validate** with Playwright (section 13), then deliver the .html file, and publish it as an artifact if the user wants a link.

## 13. Validation (before calling it done)

Run a short Playwright script, navigating with `deck.go(i)` (a hash-only `goto` does not reload the page):

- For every slide, call `deck.go(i)`, wait about 1.8s, screenshot it at 1440×860, and look at each screenshot. Check that text stays inside boxes, connectors don't cross boxes or labels, bubbles don't cover faces, and nothing is clipped at the stage edge.
- Click every tab and every `.node`, and check that the deep panel fills.
- Press `n`, catch the popup (`page.expect_popup()`), press → in the main page and check that the popup's `#pos` updates, then click the popup's ‹ and check that the main deck moves.
- Check for no console errors, no duplicate `id`s, and `embed.py` reporting 0 external references.
- Run `page.emulate_media(media="print")` and `page.pdf(width="16in", height="9in", print_background=True)`. The page count must equal the slide count.

## 14. Examples

- "Make an interactive deck explaining our API gateway migration from the docs in `./docs`": settle section 1 from the docs, build 8–10 slides with the default `slate` preset.
- "Turn this architecture diagram into a clickable walkthrough, `ocean` theme, 10 minutes": about 6 slides, `data-preset="ocean"`, one `DEEP` entry per node.
- "Make it a Uniper deck": build the neutral deck first, then apply the `uniper-branding` skill on top.

## 15. Error handling and edge cases

- **Missing or thin source material**: state your assumptions at the top of the reply, mark unverified items with an honesty label, and never invent architecture, status or outcomes.
- **User asks for .pptx or PDF only**: don't use this skill; recommend a slide-deck or PowerPoint skill.
- **`embed.py` reports external references**: inline or remove each remaining URL, then re-run until it reports 0.
- **Popup blocked for presenter notes**: tell the user to allow popups for the file, and keep the notes available in the main deck.
- **Text overflows or a connector crosses a box**: shorten the copy or move the node, then re-run the screenshot check in section 13.
- **Playwright unavailable**: say validation was skipped and list the checks the user should do by hand (navigation, clicks, print to PDF).
- **Too many slides for the time**: cut to roughly 1–2 minutes per slide.

## 16. Template

Start every deck from [`references/deck-template.html`](references/deck-template.html). It holds the full shell (CSS, navigation, notes window, print stylesheet and script) plus four sample slides. Copy it verbatim, then replace the sample slides.
