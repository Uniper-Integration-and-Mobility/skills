---
name: "interactive-story-deck"
description: "Build an interactive, single-file HTML presentation with comic-style story scenes, layered clickable SVG architecture views, bottom slide navigation, smooth transitions, theme presets and a pop-out presenter-notes window."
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
 
## 12. Build steps
 
1. Settle section 1, then outline the story (section 2) as a list of slide titles and one-line ideas, and share it if the user is present.
2. Copy the **template** below verbatim and keep the whole shell (CSS sections 1–6 and the script). Replace the four sample slides with real ones, built from the components.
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
 
## 14. Template
 
Start every deck from this file.
 
```html
<!DOCTYPE html>
<html lang="en" data-preset="slate">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Deck Title</title>
<style>
/* ===== 1. THEME PRESETS — switch with <html data-preset="slate|ocean|graphite"> ===== */
:root,[data-preset="slate"]{
  --page:#E9EDF3; --surface:#FFFFFF; --panel:#F4F6F9; --ink:#1B2430; --muted:#5B6676; --line:#D9DFE7;
  --accent:#2F6FEB; --accent-soft:#E4ECFD; --accent-2:#7A4FD6; --accent-2-soft:#EEE8FA;
  --bar:#121A26; --bar-ink:#C9D3E0; --ok:#1F7A4D; --warn:#B4400C; --cap:#FFF3C4;
  --font:"Segoe UI","Helvetica Neue",Arial,sans-serif; --mono:"Cascadia Code",Consolas,Menlo,monospace;
}
[data-preset="ocean"]{
  --page:#E6EFF1; --panel:#F1F7F8; --ink:#0F2A33; --muted:#4D6670; --line:#CFE0E4;
  --accent:#0E7C86; --accent-soft:#DDF1F2; --accent-2:#3A5BA9; --accent-2-soft:#E3E9F6; --bar:#0B2530; --bar-ink:#BFD6DC;
}
[data-preset="graphite"]{
  --page:#ECECEE; --panel:#F5F5F6; --ink:#1C1C1E; --muted:#5C5C63; --line:#DCDCE0;
  --accent:#C2410C; --accent-soft:#FBE9DF; --accent-2:#334155; --accent-2-soft:#E6E9EE; --bar:#1C1C1E; --bar-ink:#D4D4D8;
}
 
/* ===== 2. SHELL: fixed 1600x900 stage scaled to the window ===== */
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--surface);color:var(--ink);font-family:var(--font);overflow:hidden;line-height:1.4}
.viewport{position:fixed;inset:0 0 56px 0}
.stage{position:absolute;width:1600px;height:900px;transform-origin:0 0;background:var(--surface);overflow:hidden}
/* Full screen (F or the ⛶ button): the bar hides after 2.5s without mouse movement */
body.fs .viewport{bottom:0}
body.fs .nav{transition:transform .3s}
body.fs.idle .nav{transform:translateY(100%)}
body.fs.idle{cursor:none}
 
/* ===== 3. BOTTOM NAVIGATION ===== */
.nav{position:fixed;left:0;right:0;bottom:0;height:56px;z-index:50;background:var(--bar);color:var(--bar-ink);display:flex;align-items:center;gap:8px;padding:0 12px;font-size:13px}
.nav .prog{position:absolute;left:0;top:0;height:3px;width:0;background:var(--accent);transition:width .4s}
.nav .chips{flex:1;min-width:0;display:flex;gap:3px;overflow-x:auto;scrollbar-width:none}
.nav .chips::-webkit-scrollbar{display:none}
.nav .chips button{flex:none;display:inline-flex;gap:6px;align-items:center;padding:7px 9px;border-radius:8px;border:1px solid transparent;background:none;color:inherit;font:inherit;white-space:nowrap;cursor:pointer}
.nav .chips button b{font:700 11px var(--mono);opacity:.75}
.nav .chips button:hover{background:rgba(255,255,255,.08);color:#fff}
.nav .chips button[aria-current="true"]{background:var(--accent);color:#fff}
.nav .chips button[aria-current="true"] b{opacity:1}
.nav .round{flex:none;width:36px;height:36px;border-radius:50%;border:1.5px solid rgba(255,255,255,.3);background:none;color:#fff;font-size:17px;cursor:pointer}
.nav .pill{flex:none;height:34px;padding:0 12px;border-radius:17px;border:1.5px solid rgba(255,255,255,.3);background:none;color:#fff;font:600 13px var(--font);cursor:pointer}
.nav button:hover{border-color:#fff}
.nav button:focus-visible{outline:2px solid #fff;outline-offset:1px}
.nav .num{flex:none;min-width:54px;text-align:center;font-variant-numeric:tabular-nums}
@media (max-width:1100px){.nav .chips button .t{display:none}.nav .chips button[aria-current="true"] .t{display:inline}}
 
/* ===== 4. TRANSITIONS ===== */
.slide{position:absolute;inset:0;padding:56px 72px;opacity:0;visibility:hidden;transition:opacity .45s,visibility 0s .45s}
.slide.active{opacity:1;visibility:visible;transition:opacity .45s;z-index:2}
.a{opacity:0}                                   /* rises in; stagger with style="--d:N" */
.slide.active .a{animation:up .6s cubic-bezier(.2,.7,.2,1) both;animation-delay:calc(var(--d,0)*110ms + 120ms)}
.slide.active .a.l{animation-name:left}
.slide.active .a.f{animation-name:fade}
@keyframes up{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:none}}
@keyframes left{from{opacity:0;transform:translateX(-24px)}to{opacity:1;transform:none}}
@keyframes fade{from{opacity:0}to{opacity:1}}
.draw{stroke-dasharray:1;stroke-dashoffset:1}    /* SVG line draws in; needs pathLength="1" */
.slide.active .draw{animation:draw 1s ease forwards;animation-delay:calc(var(--d,0)*110ms + 120ms)}
@keyframes draw{to{stroke-dashoffset:0}}
@media (prefers-reduced-motion:reduce){
  .slide,.slide.active{transition:none}
  .a,.slide.active .a{opacity:1;animation:none}
  .draw,.slide.active .draw{stroke-dashoffset:0;animation:none}
}
 
/* ===== 5. TYPE + COMPONENTS ===== */
.eyebrow{font-size:14px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--accent)}
h1{font-size:72px;line-height:1.05;margin:14px 0 0;letter-spacing:-.5px}
h2{font-size:44px;line-height:1.1;margin:10px 0 0;letter-spacing:-.3px}
.lead{font-size:22px;color:var(--muted);max-width:1100px;margin:14px 0 0}
.row{display:flex;gap:28px}
.card{background:var(--panel);border-radius:16px;padding:22px 24px}
.tag{display:inline-block;font:700 12px var(--font);letter-spacing:.5px;padding:4px 10px;border-radius:999px}
.tag.ok{background:#E2F2EA;color:var(--ok)} .tag.prop{background:var(--accent-soft);color:var(--accent)} .tag.opt{background:var(--accent-2-soft);color:var(--accent-2)}
pre.code{margin:0;background:var(--bar);color:#E6EDF7;border-radius:12px;padding:16px 20px;font:15px/1.55 var(--mono);white-space:pre}
.foot{position:absolute;left:72px;right:72px;bottom:28px;display:flex;justify-content:space-between;font-size:13px;color:var(--muted)}
 
/* Comic scene: inked panels, halftone shading, speech/thought bubbles, caption boxes */
.comic{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;margin-top:30px}
.panel{position:relative;height:560px;background:var(--panel);border:4px solid #1B2430;border-radius:6px;overflow:hidden;box-shadow:6px 6px 0 #1B2430}
.panel svg.scene{position:absolute;inset:0;width:100%;height:100%}
.cap{position:absolute;left:12px;bottom:12px;background:var(--cap);color:#1B2430;border:2.5px solid #1B2430;border-radius:3px;padding:6px 12px;font-size:14px;font-weight:800;letter-spacing:.6px;text-transform:uppercase}
.bubble{position:absolute;max-width:270px;background:#fff;color:#1B2430;border:3px solid #1B2430;border-radius:22px;padding:12px 16px;font-size:18px;line-height:1.25;font-weight:700;box-shadow:3px 3px 0 rgba(27,36,48,.25)}
.bubble::after{content:"";position:absolute;bottom:-16px;left:40px;width:0;height:0;border-style:solid;border-width:16px 6px 0 14px;border-color:#1B2430 transparent transparent transparent}
.bubble.r::after{left:auto;right:40px;border-width:16px 14px 0 6px}
.bubble.think{font-weight:600;font-style:italic;border-radius:40px}
.bubble.think::after{left:auto;right:-14px;bottom:-12px;width:18px;height:18px;border:3px solid #1B2430;border-radius:50%;background:#fff}
.bubble.think::before{content:"";position:absolute;right:-32px;bottom:-30px;width:10px;height:10px;border:2.5px solid #1B2430;border-radius:50%;background:#fff}
 
/* Layered architecture: tabs, clickable nodes, deep-dive */
.tabs{display:flex;gap:6px;margin-top:22px}
.tabs button{border:1.5px solid var(--line);background:var(--surface);color:var(--ink);border-radius:999px;padding:8px 16px;font:600 15px var(--font);cursor:pointer}
.tabs button[aria-selected="true"]{background:var(--accent);border-color:var(--accent);color:#fff}
.arch{display:grid;grid-template-columns:1fr 420px;gap:28px;margin-top:18px}
.arch svg{width:100%;height:auto;font-family:var(--font)}
.arch .node{cursor:pointer;transition:opacity .3s}
.arch .node rect{transition:stroke-width .2s}
.arch .node:hover rect,.arch .node:focus rect{stroke-width:3}
.arch .node.sel rect{stroke:var(--accent-2);stroke-width:3.5}
.arch .node:focus{outline:none}
.arch [data-views]{transition:opacity .35s}
.arch .dim{opacity:.12;pointer-events:none}
.deep{background:var(--panel);border-radius:16px;padding:24px;display:flex;flex-direction:column;gap:12px;min-height:520px}
.deep .tag{align-self:flex-start}
.deep h3{margin:0;font-size:26px;color:var(--accent)}
.deep p{margin:0;font-size:17px}
.legend{display:flex;gap:18px;font-size:13px;color:var(--muted);margin-top:8px}
.legend i{display:inline-block;width:26px;height:0;border-top:2.5px solid var(--accent);vertical-align:middle;margin-right:6px}
.legend i.ctl{border-top-style:dashed;border-color:var(--accent-2)}
 
/* In-page notes drawer (fallback when the pop-out is blocked) */
.drawer{position:fixed;right:12px;bottom:68px;width:min(460px,calc(100vw - 24px));max-height:60vh;overflow:auto;z-index:60;background:var(--surface);color:var(--ink);border-radius:14px;box-shadow:0 12px 40px rgba(0,0,0,.3);padding:18px 20px;font-size:15px}
.drawer h4{margin:0 0 6px;color:var(--accent)}
.notes{display:none}
 
/* ===== 6. PRINT: one slide per landscape page, controls hidden ===== */
@media print{
  @page{size:16in 9in;margin:0}
  body{background:#fff;overflow:visible}
  .nav,.drawer{display:none!important}
  .viewport{position:static}
  .stage{position:static;transform:none!important;box-shadow:none;width:auto;height:auto;overflow:visible}
  .slide{position:relative;width:1600px;height:900px;opacity:1!important;visibility:visible!important;page-break-after:always;break-after:page;zoom:.96}
  .a,.slide .a{opacity:1!important;animation:none!important}
  .draw{stroke-dashoffset:0!important;animation:none!important}
}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <!-- Halftone dots for comic shading: fill="url(#ht)" -->
    <pattern id="ht" width="8" height="8" patternUnits="userSpaceOnUse"><circle cx="4" cy="4" r="1.6" fill="#1B2430" opacity=".28"/></pattern>
    <pattern id="ht-lite" width="10" height="10" patternUnits="userSpaceOnUse"><circle cx="5" cy="5" r="1.4" fill="#1B2430" opacity=".1"/></pattern>
 
    <!-- ACTORS (viewBox 160x300, jacket = currentColor: set style="color:…" on <use>) -->
    <!-- Presenter: long hair, blazer, arm raised pointing -->
    <symbol id="actor-presenter" viewBox="0 0 160 300">
      <path d="M44 66C40 18 120 18 116 66L122 120C104 114 98 100 98 90H62C62 100 56 114 38 120Z" fill="#6B4226" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <rect x="70" y="86" width="20" height="24" fill="#F2D2B6" stroke="#1B2430" stroke-width="3"/>
      <path d="M128 128Q150 104 150 70" fill="none" stroke="#1B2430" stroke-width="26" stroke-linecap="round"/>
      <path d="M128 128Q150 104 150 70" fill="none" stroke="currentColor" stroke-width="20" stroke-linecap="round"/>
      <circle cx="150" cy="62" r="10" fill="#F2D2B6" stroke="#1B2430" stroke-width="3"/>
      <path d="M150 54V40" stroke="#1B2430" stroke-width="7" stroke-linecap="round"/><path d="M150 54V41" stroke="#F2D2B6" stroke-width="3" stroke-linecap="round"/>
      <path d="M30 124Q34 106 60 102L80 118L100 102Q126 106 130 124L136 300H24Z" fill="currentColor" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <path d="M108 110Q126 110 130 124L136 300H112Z" fill="url(#ht)"/>
      <path d="M60 102L80 142L100 102Z" fill="#fff" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <path d="M60 102L70 150L80 142M100 102L90 150L80 142" fill="none" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <path d="M32 130Q22 190 30 236" fill="none" stroke="#1B2430" stroke-width="26" stroke-linecap="round"/>
      <path d="M32 130Q22 190 30 236" fill="none" stroke="currentColor" stroke-width="20" stroke-linecap="round"/>
      <circle cx="31" cy="244" r="10" fill="#F2D2B6" stroke="#1B2430" stroke-width="3"/>
      <ellipse cx="80" cy="58" rx="30" ry="34" fill="#F2D2B6" stroke="#1B2430" stroke-width="3"/>
      <path d="M76 90Q92 88 104 74" fill="none" stroke="#E2B796" stroke-width="5" stroke-linecap="round"/>
      <path d="M50 54C50 24 110 20 112 52C100 38 72 36 50 54Z" fill="#6B4226" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <path d="M62 50Q69 45 76 49M84 49Q91 45 98 50" fill="none" stroke="#1B2430" stroke-width="3" stroke-linecap="round"/>
      <ellipse cx="69" cy="60" rx="3" ry="4" fill="#1B2430"/><ellipse cx="91" cy="60" rx="3" ry="4" fill="#1B2430"/>
      <path d="M80 62Q76 70 81 72" fill="none" stroke="#1B2430" stroke-width="2.5" stroke-linecap="round"/>
      <path d="M69 78Q80 88 91 78" fill="#fff" stroke="#1B2430" stroke-width="2.5" stroke-linejoin="round"/>
      <circle cx="62" cy="72" r="5" fill="#E88B7A" opacity=".35"/><circle cx="98" cy="72" r="5" fill="#E88B7A" opacity=".35"/>
    </symbol>
 
    <!-- Engineer: short hair, glasses, worried, hand on head, holding a tablet -->
    <symbol id="actor-engineer" viewBox="0 0 160 300">
      <rect x="70" y="86" width="20" height="24" fill="#E8BE9C" stroke="#1B2430" stroke-width="3"/>
      <path d="M30 124Q34 106 60 102Q80 116 100 102Q126 106 130 124L136 300H24Z" fill="currentColor" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <path d="M108 110Q126 110 130 124L136 300H112Z" fill="url(#ht)"/>
      <path d="M60 102Q80 122 100 102" fill="#E6EDF7" stroke="#1B2430" stroke-width="3"/>
      <path d="M66 140V300M94 140V300" stroke="#1B2430" stroke-width="2" opacity=".35"/>
      <path d="M128 128Q150 86 118 46" fill="none" stroke="#1B2430" stroke-width="26" stroke-linecap="round"/>
      <path d="M128 128Q150 86 118 46" fill="none" stroke="currentColor" stroke-width="20" stroke-linecap="round"/>
      <path d="M32 130Q24 180 54 204" fill="none" stroke="#1B2430" stroke-width="26" stroke-linecap="round"/>
      <path d="M32 130Q24 180 54 204" fill="none" stroke="currentColor" stroke-width="20" stroke-linecap="round"/>
      <rect x="44" y="172" width="58" height="76" rx="6" transform="rotate(-14 73 210)" fill="#1B2430"/>
      <rect x="50" y="178" width="46" height="62" rx="3" transform="rotate(-14 73 210)" fill="#BFE0F7"/>
      <path d="M58 226l10-14 10 8 12-20" transform="rotate(-14 73 210)" fill="none" stroke="#B4400C" stroke-width="3"/>
      <circle cx="62" cy="208" r="10" fill="#E8BE9C" stroke="#1B2430" stroke-width="3"/>
      <ellipse cx="80" cy="58" rx="30" ry="34" fill="#E8BE9C" stroke="#1B2430" stroke-width="3"/>
      <path d="M48 58C40 16 122 12 112 58C108 42 98 34 80 34C62 34 54 44 48 58Z" fill="#2B2B33" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <circle cx="116" cy="44" r="10" fill="#E8BE9C" stroke="#1B2430" stroke-width="3"/>
      <rect x="60" y="52" width="18" height="14" rx="5" fill="#fff" fill-opacity=".35" stroke="#1B2430" stroke-width="3"/>
      <rect x="82" y="52" width="18" height="14" rx="5" fill="#fff" fill-opacity=".35" stroke="#1B2430" stroke-width="3"/>
      <path d="M78 58H82" stroke="#1B2430" stroke-width="3"/>
      <circle cx="69" cy="60" r="2.6" fill="#1B2430"/><circle cx="91" cy="60" r="2.6" fill="#1B2430"/>
      <path d="M60 47L76 42M84 42L100 47" fill="none" stroke="#1B2430" stroke-width="3" stroke-linecap="round"/>
      <path d="M69 82Q74 77 80 82Q86 87 91 82" fill="none" stroke="#1B2430" stroke-width="2.5" stroke-linecap="round"/>
      <path d="M44 34Q38 46 44 50Q50 46 44 34Z" fill="#9FD3F5" stroke="#1B2430" stroke-width="2"/>
    </symbol>
 
    <!-- Manager: grey hair, tie, hand on chin, looking up thinking -->
    <symbol id="actor-manager" viewBox="0 0 160 300">
      <rect x="70" y="86" width="20" height="24" fill="#F0CDB0" stroke="#1B2430" stroke-width="3"/>
      <path d="M30 124Q34 106 60 102L80 118L100 102Q126 106 130 124L136 300H24Z" fill="currentColor" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <path d="M108 110Q126 110 130 124L136 300H112Z" fill="url(#ht)"/>
      <path d="M60 102L80 142L100 102Z" fill="#fff" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <path d="M80 112L73 124L80 176L87 124Z" fill="#B4400C" stroke="#1B2430" stroke-width="2.5" stroke-linejoin="round"/>
      <path d="M60 102L70 150L80 142M100 102L90 150L80 142" fill="none" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <path d="M34 132Q34 196 98 200" fill="none" stroke="#1B2430" stroke-width="26" stroke-linecap="round"/>
      <path d="M34 132Q34 196 98 200" fill="none" stroke="currentColor" stroke-width="20" stroke-linecap="round"/>
      <path d="M126 130Q134 186 112 190L96 104" fill="none" stroke="#1B2430" stroke-width="26" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M126 130Q134 186 112 190L96 104" fill="none" stroke="currentColor" stroke-width="20" stroke-linecap="round" stroke-linejoin="round"/>
      <ellipse cx="80" cy="58" rx="30" ry="34" fill="#F0CDB0" stroke="#1B2430" stroke-width="3"/>
      <path d="M50 66C42 46 48 34 56 40C54 50 54 58 54 70ZM110 66C118 46 112 34 104 40C106 50 106 58 106 70Z" fill="#B9BCC4" stroke="#1B2430" stroke-width="2.5" stroke-linejoin="round"/>
      <path d="M62 32Q80 22 98 32" fill="none" stroke="#fff" stroke-width="4" stroke-linecap="round" opacity=".7"/>
      <path d="M61 47Q69 42 77 46M83 46Q91 42 99 47" fill="none" stroke="#1B2430" stroke-width="3.5" stroke-linecap="round"/>
      <circle cx="70" cy="55" r="3" fill="#1B2430"/><circle cx="92" cy="55" r="3" fill="#1B2430"/>
      <path d="M80 62Q76 70 81 72" fill="none" stroke="#1B2430" stroke-width="2.5" stroke-linecap="round"/>
      <path d="M72 82H88" stroke="#1B2430" stroke-width="2.5" stroke-linecap="round"/>
      <circle cx="96" cy="98" r="11" fill="#F0CDB0" stroke="#1B2430" stroke-width="3"/>
    </symbol>
 
    <!-- PROPS -->
    <symbol id="monitor" viewBox="0 0 160 130">
      <rect x="4" y="4" width="152" height="96" rx="8" fill="#1B2430"/>
      <rect x="12" y="12" width="136" height="80" rx="3" fill="#EAF2FB"/>
      <rect x="22" y="56" width="16" height="28" fill="var(--accent)"/><rect x="44" y="42" width="16" height="42" fill="var(--accent)"/>
      <rect x="66" y="64" width="16" height="20" fill="var(--accent-2)"/><rect x="88" y="30" width="16" height="54" fill="var(--accent)"/>
      <path d="M112 76L122 60L132 66L142 40" fill="none" stroke="#B4400C" stroke-width="3" stroke-linejoin="round"/>
      <path d="M66 100H94L100 122H60Z" fill="#5B6676" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
      <rect x="44" y="120" width="72" height="8" rx="4" fill="#1B2430"/>
    </symbol>
    <symbol id="mug" viewBox="0 0 40 44">
      <path d="M6 10H30V38Q30 42 26 42H10Q6 42 6 38Z" fill="#fff" stroke="#1B2430" stroke-width="3"/>
      <path d="M30 16Q38 16 38 24Q38 32 30 32" fill="none" stroke="#1B2430" stroke-width="3"/>
      <path d="M14 6Q12 2 16 0M22 6Q20 2 24 0" fill="none" stroke="#5B6676" stroke-width="2" stroke-linecap="round"/>
    </symbol>
    <symbol id="rack" viewBox="0 0 120 260">
      <rect x="4" y="4" width="112" height="252" rx="6" fill="#2B3442" stroke="#1B2430" stroke-width="3"/>
      <g fill="#3E4A5C" stroke="#1B2430" stroke-width="2"><rect x="14" y="18" width="92" height="30" rx="3"/><rect x="14" y="58" width="92" height="30" rx="3"/><rect x="14" y="98" width="92" height="30" rx="3"/><rect x="14" y="138" width="92" height="30" rx="3"/><rect x="14" y="178" width="92" height="30" rx="3"/></g>
      <g><circle cx="26" cy="33" r="4" fill="#3BD07A"/><circle cx="38" cy="33" r="4" fill="#3BD07A"/><circle cx="26" cy="73" r="4" fill="#F2B233"/><circle cx="26" cy="113" r="4" fill="#E5484D"/><circle cx="38" cy="113" r="4" fill="#E5484D"/><circle cx="26" cy="153" r="4" fill="#3BD07A"/><circle cx="26" cy="193" r="4" fill="#F2B233"/></g>
      <path d="M60 33H96M60 73H96M60 113H96M60 153H96M60 193H96" stroke="#1B2430" stroke-width="2" opacity=".6"/>
    </symbol>
    <symbol id="window" viewBox="0 0 160 120">
      <rect x="4" y="4" width="152" height="112" rx="4" fill="#CFE6FA" stroke="#1B2430" stroke-width="3"/>
      <path d="M20 96Q34 78 52 92Q64 70 84 88Q96 76 110 90L156 92V116H4V96Z" fill="#A8CBE8"/>
      <circle cx="122" cy="34" r="14" fill="#FFF2B3"/>
      <path d="M80 4V116M4 60H156" stroke="#1B2430" stroke-width="3"/>
    </symbol>
    <marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="context-stroke"/></marker>
  </defs>
</svg>
 
<div class="viewport" id="vp"><div class="stage" id="stage">
 
<!-- ===================== SLIDE: TITLE ===================== -->
<section class="slide" data-title="Title">
  <div class="eyebrow a" style="--d:0">Workshop · Architecture story</div>
  <h1 class="a" style="--d:1">How a request finds<br>its way safely</h1>
  <p class="lead a" style="--d:2">One line that states the promise of the talk in plain words.</p>
  <svg class="a f" style="--d:3;position:absolute;right:90px;bottom:120px" width="560" height="300" viewBox="0 0 560 300" aria-hidden="true">
    <path class="draw" style="--d:3" pathLength="1" d="M20 250 C160 250 160 60 300 60 S440 250 540 250" fill="none" stroke="var(--accent)" stroke-width="4"/>
    <circle cx="20" cy="250" r="10" fill="var(--accent)"/><circle cx="300" cy="60" r="14" fill="var(--accent-2)"/><circle cx="540" cy="250" r="10" fill="var(--accent)"/>
  </svg>
  <div class="foot"><span>Presenter name · Date</span><span>Press N for presenter notes</span></div>
  <aside class="notes">
    <div class="say">Welcome everyone. In the next 20 minutes we follow one request from a user to the backend and see every control it passes.</div>
    <ul class="ifasked"><li><b>Is this live?</b> The flow shown is the proposed design; slide 4 marks what is implemented.</li></ul>
  </aside>
</section>
 
<!-- ===================== SLIDE: COMIC SCENE ===================== -->
<section class="slide" data-title="The challenge">
  <div class="eyebrow a" style="--d:0">Scene 1 · The challenge</div>
  <h2 class="a" style="--d:1">Every team builds its own front door</h2>
  <div class="comic">
 
    <!-- Panel 1: office, presenter at her desk -->
    <div class="panel a" style="--d:2">
      <svg class="scene" viewBox="0 0 460 540" preserveAspectRatio="xMidYMax slice" aria-hidden="true">
        <rect width="460" height="540" fill="var(--panel)"/><rect width="460" height="430" fill="url(#ht-lite)"/>
        <use href="#window" x="262" y="36" width="170" height="128"/>
        <rect y="430" width="460" height="110" fill="#D9DFE7"/><path d="M0 430H460" stroke="#1B2430" stroke-width="3"/>
        <use href="#actor-presenter" x="30" y="150" width="180" height="338" style="color:var(--accent)"/>
        <rect x="150" y="398" width="320" height="22" fill="#9C7A5B" stroke="#1B2430" stroke-width="3"/>
        <path d="M170 420V540M440 420V540" stroke="#1B2430" stroke-width="10"/>
        <use href="#monitor" x="262" y="262" width="168" height="137"/>
        <use href="#mug" x="200" y="356" width="38" height="42"/>
      </svg>
      <div class="bubble" style="left:22px;top:22px">We need plant data by Friday!</div>
      <div class="cap">1 · A new app needs data</div>
    </div>
 
    <!-- Panel 2: server room, tangled point-to-point links -->
    <div class="panel a" style="--d:3">
      <svg class="scene" viewBox="0 0 460 540" preserveAspectRatio="xMidYMax slice" aria-hidden="true">
        <rect width="460" height="540" fill="var(--panel)"/><rect width="460" height="440" fill="url(#ht)" opacity=".5"/>
        <g stroke="#fff" stroke-width="3" opacity=".8">
          <path d="M330 230L460 120M330 230L460 230M330 230L460 330M330 230L300 0M330 230L400 0M330 230L200 0"/>
        </g>
        <rect y="440" width="460" height="100" fill="#C9D1DC"/><path d="M0 440H460" stroke="#1B2430" stroke-width="3"/>
        <use href="#rack" x="18" y="160" width="104" height="226"/>
        <use href="#rack" x="104" y="186" width="96" height="208"/>
        <g fill="none" stroke-width="6" stroke-linecap="round">
          <path d="M70 250C160 330 60 400 200 420S330 380 270 470" stroke="var(--warn)"/>
          <path d="M150 300C240 260 180 420 120 460S300 520 360 450" stroke="var(--accent)"/>
          <path d="M60 330C10 420 220 360 240 430S120 520 40 500" stroke="var(--accent-2)"/>
          <path d="M160 240C260 230 220 340 300 360S420 470 330 520" stroke="#E0A419"/>
        </g>
        <path d="M100 36L114 70L150 62L124 88L146 118L110 108L96 142L84 108L48 116L72 88L48 60L84 70Z" fill="#FFE27A" stroke="#1B2430" stroke-width="3" stroke-linejoin="round"/>
        <text x="97" y="104" text-anchor="middle" font-size="34" font-weight="900" fill="#1B2430" font-family="Arial Black,Arial,sans-serif">!!</text>
        <use href="#actor-engineer" x="250" y="174" width="190" height="356" style="color:var(--accent-2)"/>
      </svg>
      <div class="bubble r" style="right:18px;top:22px;max-width:230px">That's the fourth custom link this month.</div>
      <div class="cap">2 · Links multiply</div>
    </div>
 
    <!-- Panel 3: manager in front of a board of unknowns -->
    <div class="panel a" style="--d:4">
      <svg class="scene" viewBox="0 0 460 540" preserveAspectRatio="xMidYMax slice" aria-hidden="true">
        <rect width="460" height="540" fill="var(--panel)"/><rect width="460" height="440" fill="url(#ht-lite)"/>
        <rect y="440" width="460" height="100" fill="#D9DFE7"/><path d="M0 440H460" stroke="#1B2430" stroke-width="3"/>
        <rect x="26" y="36" width="300" height="196" rx="6" fill="#fff" stroke="#1B2430" stroke-width="4"/>
        <path d="M26 232H326" stroke="#9AA4B2" stroke-width="8"/>
        <g fill="none" stroke="#9AA4B2" stroke-width="2.5" stroke-dasharray="6 5"><path d="M96 92L176 132L262 84M176 132L120 186L254 180"/></g>
        <g font-family="Arial,sans-serif" font-weight="900" text-anchor="middle" fill="#1B2430" stroke="#1B2430" stroke-width="2.5">
          <rect x="62" y="62" width="64" height="58" transform="rotate(-6 94 91)" fill="#FFE27A"/>
          <rect x="146" y="104" width="64" height="58" transform="rotate(4 178 133)" fill="#BFE0F7"/>
          <rect x="230" y="56" width="64" height="58" transform="rotate(7 262 85)" fill="#F7C6D9"/>
          <rect x="88" y="160" width="64" height="58" transform="rotate(-3 120 189)" fill="#C9F0D6"/>
          <rect x="222" y="152" width="64" height="58" transform="rotate(5 254 181)" fill="#FFE27A"/>
        </g>
        <g font-family="Arial,sans-serif" font-weight="900" text-anchor="middle" font-size="34" fill="#1B2430">
          <text x="94" y="104">?</text><text x="178" y="146">?</text><text x="262" y="98">?</text><text x="120" y="202">?</text><text x="254" y="194">?</text>
        </g>
        <use href="#actor-manager" x="236" y="160" width="200" height="375" style="color:var(--muted)"/>
      </svg>
      <div class="bubble think" style="left:20px;top:262px;max-width:210px">Who has access to what? Nobody can say.</div>
      <div class="cap">3 · Nobody sees the whole picture</div>
    </div>
 
  </div>
  <aside class="notes">
    <div class="say">Let the panels land one by one. Ask the room: who recognises panel two?</div>
    <ul class="ifasked"><li><b>Are these real teams?</b> No, it is a composite of patterns we see.</li></ul>
  </aside>
</section>
 
<!-- ===================== SLIDE: LAYERED ARCHITECTURE ===================== -->
<section class="slide" data-title="Architecture" id="s-arch">
  <div class="eyebrow a" style="--d:0">Layered view</div>
  <h2 class="a" style="--d:1">The same system, four ways of looking at it</h2>
  <div class="tabs a" style="--d:2" role="tablist" aria-label="Architecture views">
    <button role="tab" data-view="exec" aria-selected="true">Executive</button>
    <button role="tab" data-view="logical" aria-selected="false">Logical</button>
    <button role="tab" data-view="platform" aria-selected="false">Platform</button>
    <button role="tab" data-view="security" aria-selected="false">Security</button>
  </div>
  <div class="arch a" style="--d:3">
    <div>
      <svg viewBox="0 0 1000 560" role="img" aria-label="Layered architecture diagram" data-view="exec">
        <!-- layer bands -->
        <g font-size="14" font-weight="700" fill="var(--muted)">
          <rect x="0" y="0" width="1000" height="130" rx="12" fill="var(--panel)"/><text x="16" y="24">CONSUMERS</text>
          <rect x="0" y="150" width="1000" height="130" rx="12" fill="var(--panel)"/><text x="16" y="174">GATEWAY</text>
          <rect x="0" y="300" width="1000" height="130" rx="12" fill="var(--panel)"/><text x="16" y="324">SERVICES</text>
          <rect x="0" y="450" width="1000" height="110" rx="12" fill="var(--panel)"/><text x="16" y="474">DATA</text>
        </g>
        <!-- security-only: trust boundary -->
        <rect data-views="security" x="150" y="140" width="840" height="410" rx="16" fill="none" stroke="var(--warn)" stroke-width="2.5" stroke-dasharray="10 7"/>
        <text data-views="security" x="830" y="545" font-size="14" font-weight="700" fill="var(--warn)">Private network</text>
        <!-- flows -->
        <g fill="none" stroke-width="2.5" marker-end="url(#arr)">
          <path class="draw" style="--d:4" pathLength="1" data-views="exec logical platform security" d="M370 105 V178" stroke="var(--accent)"/>
          <path class="draw" style="--d:5" pathLength="1" data-views="exec logical platform security" d="M500 255 V328" stroke="var(--accent)"/>
          <path class="draw" style="--d:6" pathLength="1" data-views="logical platform security" d="M500 395 V478" stroke="var(--accent)"/>
          <path data-views="security platform" d="M640 255 C700 270 760 290 780 328" stroke="var(--accent-2)" stroke-dasharray="7 6"/>
        </g>
        <!-- nodes: data-k links to DEEP below; data-views lists the views it appears in -->
        <g class="node" data-k="app" data-views="exec logical platform security" tabindex="0" role="button" aria-label="Business app">
          <rect x="200" y="40" width="200" height="64" rx="12" fill="var(--accent-soft)" stroke="var(--accent)" stroke-width="2"/>
          <text x="300" y="78" text-anchor="middle" font-size="18" font-weight="700" fill="var(--ink)">Business app</text></g>
        <g class="node" data-k="agent" data-views="exec logical security" tabindex="0" role="button" aria-label="AI agent">
          <rect x="440" y="40" width="200" height="64" rx="12" fill="var(--accent-2-soft)" stroke="var(--accent-2)" stroke-width="2"/>
          <text x="540" y="78" text-anchor="middle" font-size="18" font-weight="700" fill="var(--ink)">AI agent</text></g>
        <g class="node" data-k="gw" data-views="exec logical platform security" tabindex="0" role="button" aria-label="API gateway">
          <rect x="340" y="180" width="320" height="76" rx="12" fill="var(--accent)" stroke="var(--accent)" stroke-width="2"/>
          <text x="500" y="225" text-anchor="middle" font-size="20" font-weight="700" fill="#fff">API gateway</text></g>
        <g class="node" data-k="idp" data-views="platform security" tabindex="0" role="button" aria-label="Identity provider">
          <rect x="740" y="330" width="200" height="64" rx="12" fill="var(--surface)" stroke="var(--accent-2)" stroke-width="2"/>
          <text x="840" y="368" text-anchor="middle" font-size="18" font-weight="700" fill="var(--ink)">Identity</text></g>
        <g class="node" data-k="svc" data-views="exec logical platform security" tabindex="0" role="button" aria-label="Order service">
          <rect x="400" y="330" width="200" height="64" rx="12" fill="var(--surface)" stroke="var(--ink)" stroke-width="2"/>
          <text x="500" y="368" text-anchor="middle" font-size="18" font-weight="700" fill="var(--ink)">Order service</text></g>
        <g class="node" data-k="db" data-views="logical platform security" tabindex="0" role="button" aria-label="Database">
          <rect x="400" y="480" width="200" height="60" rx="12" fill="var(--surface)" stroke="var(--ink)" stroke-width="2"/>
          <text x="500" y="516" text-anchor="middle" font-size="18" font-weight="700" fill="var(--ink)">Database</text></g>
      </svg>
      <div class="legend"><span><i></i>Request flow</span><span><i class="ctl"></i>Control flow</span></div>
    </div>
    <div class="deep" id="deep" aria-live="polite"></div>
  </div>
  <aside class="notes">
    <div class="say">Start on Executive. Click the gateway, then switch to Security to show the trust boundary appear.</div>
    <ul class="ifasked"><li><b>Why is the database not on Executive?</b> Executives care about the outcome; the data store appears from the Logical view down.</li></ul>
  </aside>
</section>
 
<!-- ===================== SLIDE: STATUS / EVIDENCE ===================== -->
<section class="slide" data-title="What is real">
  <div class="eyebrow a" style="--d:0">Evidence</div>
  <h2 class="a" style="--d:1">What is built, and what is proposed</h2>
  <div class="row" style="margin-top:34px">
    <div class="card a" style="--d:2;flex:1"><span class="tag ok">Implemented</span><p style="font-size:20px">Gateway with sign-in and rate limits.</p></div>
    <div class="card a" style="--d:3;flex:1"><span class="tag prop">Proposed</span><p style="font-size:20px">Private network for all backends.</p></div>
    <div class="card a" style="--d:4;flex:1"><span class="tag opt">Optional</span><p style="font-size:20px">AI agent access through MCP.</p></div>
  </div>
  <pre class="code a" style="--d:5;margin-top:28px">&lt;rate-limit-by-key calls="100" renewal-period="60" counter-key="@(context.Subscription.Id)" /&gt;</pre>
  <aside class="notes">
    <div class="say">Be explicit: only the first card is live today.</div>
    <ul class="ifasked"><li><b>When will the proposed part land?</b> Give the roadmap date, or say it is not yet scheduled.</li></ul>
  </aside>
</section>
 
</div></div>
 
<nav class="nav" aria-label="Slides">
  <div class="prog" id="prog"></div>
  <button class="round" id="prev" aria-label="Previous slide">‹</button>
  <div class="chips" id="chips"></div>
  <span class="num" id="num">1 / 1</span>
  <button class="round" id="next" aria-label="Next slide">›</button>
  <button class="pill" id="notesBtn" aria-label="Open presenter notes (N)">Notes</button>
  <button class="round" id="fsBtn" aria-label="Full screen (F)" title="Full screen (F)">⛶</button>
  <button class="pill" id="printBtn" aria-label="Print or save as PDF">PDF</button>
</nav>
<div class="drawer" id="drawer" hidden></div>
 
<script>
(function(){
  /* ---------- Deep-dive content for clickable nodes ---------- */
  var DEEP={
    app:{t:'Business app',s:'ok',d:'Calls the API with a signed-in user token. It never talks to the backend directly.'},
    agent:{t:'AI agent',s:'opt',d:'Uses the same gateway through MCP tools, with its own identity and tighter limits.'},
    gw:{t:'API gateway',s:'ok',d:'Checks identity, applies limits, validates the request and routes it. Every call is logged.'},
    idp:{t:'Identity',s:'ok',d:'Issues tokens to people, apps and agents. The gateway validates them on every call.'},
    svc:{t:'Order service',s:'prop',d:'Business logic. Reached only through the gateway, on the private network.'},
    db:{t:'Database',s:'prop',d:'Accessed only by the order service, using a managed identity rather than a password.'}
  };
  var STATUS={ok:['ok','Implemented'],prop:['prop','Proposed'],opt:['opt','Optional']};
 
  var slides=[].slice.call(document.querySelectorAll('.slide'));
  var stage=document.getElementById('stage'),vp=document.getElementById('vp');
  var cur=-1,pop=null;
 
  /* ---------- scale the 1600x900 stage ---------- */
  function fit(){var w=vp.clientWidth,h=vp.clientHeight,p=0,s=Math.min((w-2*p)/1600,(h-2*p)/900);
    stage.style.transform='translate('+((w-1600*s)/2)+'px,'+((h-900*s)/2)+'px) scale('+s+')';}
  addEventListener('resize',fit);fit();
 
  /* ---------- chips ---------- */
  var box=document.getElementById('chips');
  var chips=slides.map(function(s,i){var b=document.createElement('button');
    b.innerHTML='<b>'+String(i+1).padStart(2,'0')+'</b><span class="t">'+s.dataset.title+'</span>';
    b.setAttribute('aria-label','Slide '+(i+1)+': '+s.dataset.title);b.onclick=function(){go(i)};box.appendChild(b);return b;});
 
  /* ---------- presenter notes (pop-out window, drawer fallback) ---------- */
  function notesHTML(i){var n=slides[i].querySelector('.notes');if(!n)return{say:'<i>No notes for this slide.</i>',ask:''};
    var say=n.querySelector('.say'),ask=n.querySelector('.ifasked');return{say:say?say.innerHTML:'',ask:ask?ask.outerHTML:''};}
  function renderNotes(){
    if(cur<0)return;var n=notesHTML(cur),nx=slides[cur+1];
    if(pop&&!pop.closed){var d=pop.document;
      d.getElementById('pos').textContent='Slide '+(cur+1)+' of '+slides.length;
      d.getElementById('ttl').textContent=slides[cur].dataset.title;
      d.getElementById('say').innerHTML=n.say;
      d.getElementById('ask').innerHTML=n.ask||'<p class="m">No prepared questions.</p>';
      d.getElementById('nxt').textContent=nx?'Next: '+nx.dataset.title:'Last slide';}
    var dr=document.getElementById('drawer');
    if(!dr.hidden)dr.innerHTML='<h4>'+(cur+1)+' · '+slides[cur].dataset.title+'</h4><div>'+n.say+'</div>'+(n.ask?'<h4 style="margin-top:12px">If asked</h4>'+n.ask:'');
  }
  function openNotes(){
    if(pop&&!pop.closed){pop.focus();return}
    var css=getComputedStyle(document.documentElement);
    pop=window.open('','deck-presenter','width=720,height=820');
    if(!pop){var dr=document.getElementById('drawer');dr.hidden=!dr.hidden;renderNotes();return}
    var acc=css.getPropertyValue('--accent'),ink=css.getPropertyValue('--ink');
    pop.document.write('<!DOCTYPE html><html><head><meta charset="utf-8"><title>Presenter notes</title><style>'+
      'body{margin:0;font-family:"Segoe UI",Arial,sans-serif;color:'+ink+';background:#fff}'+
      'header{display:flex;align-items:center;gap:10px;padding:12px 18px;background:#121A26;color:#fff;position:sticky;top:0}'+
      'header button{width:38px;height:38px;border-radius:50%;border:1.5px solid rgba(255,255,255,.35);background:none;color:#fff;font-size:18px;cursor:pointer}'+
      '#pos{flex:1;font-size:14px;opacity:.85}main{padding:18px 22px}h1{margin:0 0 10px;font-size:26px;color:'+acc+'}'+
      '#say{font-size:22px;line-height:1.5}h2{font-size:15px;letter-spacing:1.5px;text-transform:uppercase;color:'+acc+';margin:24px 0 6px}'+
      '#ask{font-size:18px;line-height:1.45}#ask ul{padding-left:20px}#nxt{margin-top:26px;font-size:15px;color:#5B6676;border-top:1px solid #ddd;padding-top:12px}.m{color:#5B6676}'+
      '</style></head><body><header><button id="pv" aria-label="Previous">‹</button><span id="pos"></span><button id="nx" aria-label="Next">›</button></header>'+
      '<main><h1 id="ttl"></h1><div id="say"></div><h2>If asked</h2><div id="ask"></div><div id="nxt"></div></main></body></html>');
    pop.document.close();
    pop.document.getElementById('pv').onclick=function(){go(cur-1)};
    pop.document.getElementById('nx').onclick=function(){go(cur+1)};
    pop.document.addEventListener('keydown',keys);
    renderNotes();
  }
  addEventListener('beforeunload',function(){if(pop&&!pop.closed)pop.close()});
 
  /* ---------- go to slide ---------- */
  function go(i){i=Math.max(0,Math.min(slides.length-1,i));if(i===cur)return;
    if(cur>=0)slides[cur].classList.remove('active');
    var s=slides[i];void s.offsetWidth;s.classList.add('active');cur=i;
    chips.forEach(function(c,j){c.setAttribute('aria-current',j===i?'true':'false')});
    chips[i].scrollIntoView({block:'nearest',inline:'nearest'});
    document.getElementById('num').textContent=(i+1)+' / '+slides.length;
    document.getElementById('prog').style.width=((i+1)/slides.length*100)+'%';
    try{history.replaceState(null,'','#'+(i+1))}catch(e){}
    renderNotes();
  }
  window.deck={go:go};
 
  /* ---------- controls ---------- */
  document.getElementById('prev').onclick=function(){go(cur-1)};
  document.getElementById('next').onclick=function(){go(cur+1)};
  document.getElementById('notesBtn').onclick=openNotes;
  document.getElementById('printBtn').onclick=function(){window.print()};
  /* ---------- full screen ---------- */
  function toggleFs(){var d=document;try{if(d.fullscreenElement){d.exitFullscreen()}else{d.documentElement.requestFullscreen().catch(function(){})}}catch(e){}}
  document.getElementById('fsBtn').onclick=toggleFs;
  var idleT=null;
  function wake(){document.body.classList.remove('idle');clearTimeout(idleT);idleT=setTimeout(function(){if(document.body.classList.contains('fs'))document.body.classList.add('idle')},2500)}
  document.addEventListener('fullscreenchange',function(){document.body.classList.toggle('fs',!!document.fullscreenElement);wake();setTimeout(fit,60)});
  document.addEventListener('mousemove',wake);
  function keys(e){
    if(e.target.matches&&e.target.matches('input,textarea,select'))return;
    var k=e.key;
    if(k==='ArrowRight'||k==='PageDown'||k===' '){e.preventDefault();go(cur+1)}
    else if(k==='ArrowLeft'||k==='PageUp'){e.preventDefault();go(cur-1)}
    else if(k==='Home')go(0);else if(k==='End')go(slides.length-1);
    else if(k==='n'||k==='N')openNotes();
    else if(k==='f'||k==='F')toggleFs();
  }
  document.addEventListener('keydown',keys);
  var tx=null;
  vp.addEventListener('touchstart',function(e){tx=e.touches[0].clientX},{passive:true});
  vp.addEventListener('touchend',function(e){if(tx===null)return;var dx=e.changedTouches[0].clientX-tx;if(Math.abs(dx)>50)go(cur+(dx<0?1:-1));tx=null});
 
  /* ---------- layered architecture: tabs + clickable nodes ---------- */
  document.querySelectorAll('.arch').forEach(function(arch){
    var sec=arch.closest('.slide'),svg=arch.querySelector('svg'),deep=arch.querySelector('.deep');
    function setView(v){
      sec.querySelectorAll('[role=tab]').forEach(function(t){t.setAttribute('aria-selected',t.dataset.view===v)});
      svg.querySelectorAll('[data-views]').forEach(function(el){el.classList.toggle('dim',el.dataset.views.split(' ').indexOf(v)<0)});
    }
    function pick(k){var d=DEEP[k];if(!d)return;var st=STATUS[d.s];
      svg.querySelectorAll('.node').forEach(function(n){n.classList.toggle('sel',n.dataset.k===k)});
      deep.innerHTML='<span class="tag '+st[0]+'">'+st[1]+'</span><h3>'+d.t+'</h3><p>'+d.d+'</p>';}
    sec.querySelectorAll('[role=tab]').forEach(function(t){t.onclick=function(){setView(t.dataset.view)}});
    svg.querySelectorAll('.node').forEach(function(n){
      n.onclick=function(){pick(n.dataset.k)};
      n.onkeydown=function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();e.stopPropagation();pick(n.dataset.k)}};
    });
    setView('exec');pick('gw');
  });
 
  var h=parseInt(location.hash.slice(1),10);go(isNaN(h)?0:h-1);
})();
</script>
</body>
</html>
```