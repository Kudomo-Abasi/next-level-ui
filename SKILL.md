---
name: next-level-ui
description: Design or redesign a product's UI as one self-contained HTML gallery of screens, iterate there until it is right, then port it to Flutter, React or native. Use when asked to redesign an app, explore a visual direction, or raise the quality of an interface before touching framework code.
---

# Next Level UI — design in HTML, ship in any framework

Design the product in **plain HTML**, not in the framework. HTML/CSS is the
material current models are strongest in: layout, hierarchy, spacing and type
change in seconds and are seen immediately — no build, no device, no framework
ceremony. The framework is where the design is *carried to*, not where it is
*discovered*.

Works for **any** target: Flutter, React/React Native, SwiftUI, Android, or a
static site. Only the port step changes.

Precedents: a 55-screen budgeting app, a church-circle console, a four-app
analytics workspace — each one HTML gallery first, framework second.

## Why HTML first

- **It is the language models know best.** Training data is overwhelmingly HTML
  and CSS; there is far less Flutter, SwiftUI or React Native code. Designing
  directly in a framework means working on the model's weakest ground — design in
  HTML and the same model writes a better screen.
- **You can see it now.** A design decision costs one keystroke, not a Gradle or
  Metro cycle. Ten variants before lunch instead of after.
- **The gallery is the review surface.** Clients, teammates and your future self
  review the actual look, not a description of it. Iterate until approved, then
  port once.
- **It is framework-agnostic by construction.** The same gallery ports to Flutter,
  React or native with a token table.

## When this is the right tool

- "Redesign this app", "make it high-end", "make it easier to understand".
- A new product or area whose screens do not exist yet.
- A direction needs exploring before committing to widget code.
- The UI is stuck: the framework is fighting the layout, or every change costs a
  build cycle.

**Not** for a one-line fix, a token tweak, or anything already specified. If the
change is local, edit the framework directly.

## The artifact

One file, one page, no JavaScript, no build step:

- A **gallery**: numbered, grouped sections, one `<figure>` per screen, each with
  a `<figcaption>` naming the screen and its one job.
- Every screen is a **390 × 844 phone** in a CSS phone frame. Desktop screens may
  use a browser frame — but a device mockup that ships on a marketing page is a
  real image asset (`design-rules.md` §20); the gallery frame is only a frame.
- One shared `:root` token block and one component library of classes used by
  every screen. Never per-screen one-off CSS — inconsistency enters that way.
- Inline SVG icons (lucide geometry), `role="tablist"` / `aria-selected` on tabs,
  `aria-label` on every icon button. Static, but semantically honest — it makes
  the markup a spec the framework port can follow.
- Sheets and modals rendered over a **dimmed** screen of the list they open from,
  so the layering is visible as a layer, not described.
- **Before/after pairs** are a powerful gallery type when the point is teaching or
  defending a change: the same screen twice, side by side.

## Steps

1. **Read the real product first.** Take colour tokens from the **live app**
   (`getComputedStyle(document.documentElement).getPropertyValue('--primary')`),
   not only the stylesheet: a runtime theme or branding provider can override
   them. Then routes, tabs, feature modules, marketing copy, analytics. Screens
   must map to features that exist. Never invent a feature to make a screen
   prettier — record the gap (a `deferred.csv`, an issue) instead.
2. **Lock a direction in one paragraph.** Name it ("the quiet network"), then a
   token table: ground, surface, ink, one interactive colour, and at most two
   accent colours with a *single reserved meaning each*. Choose the type pairing
   and one signature motif. If the direction could describe the last product you
   designed, it is not a direction.
3. **Build tokens and gallery chrome first**, then the first screen. Get one
   screen right at both ends — a list and a detail — before the second.
4. **Build in the order the user meets it**: auth → home → each tab's list →
   each record's detail → the key flow (create / publish / approve) → settings.
   A gallery reads left to right; a missing flow in the middle is visible.
5. **Vary the screen type deliberately**: list, detail with tabs (§16), focus
   screen without nav (§8), sheet over list, empty state, auth page (§14). That
   is how the design system gets tested.
6. **Self-review against the rules before showing anyone** —
   `design-rules.md` §4 (say it once / word counts), §4a (control weight
   ladder), §4b (mobile air), §4c (one toolbar band), §5 (390px rows), §14 (page
   arrangement), §15 (cards on muted ground), §16 (tabs for contexts). Apply the
   delete test to every section: would the user be unable to finish the task
   without it?
7. **Verify live.** Open it in a browser; check each phone at 390px for
   clipping, overflow and `scrollWidth === clientWidth`. A gallery that only
   looks right on a 1440px monitor is the same failure as a broken app.
8. **Port with a table, not from memory.** Map every CSS token to the framework
   token (Flutter `ThemeData` / `ColorScheme`, Tailwind theme, SwiftUI
   `Color`/`Font`) before writing widget code, so the port is a translation
   rather than a second design. Port the whole approved change — layout, tokens,
   interaction — and re-verify at 390px in the real framework.

## Failure modes

- **Gallery without a system** — each screen looks good alone; together they
  share nothing. Fix by building from the shared classes only.
- **Invented features.** A screen for something the app cannot do is a lie that
  ships as a promise.
- **Fake data-viz.** Do not draw a map, chart or device in divs if a real asset
  or a real number would be honest. Use real-shaped data (counts, meters, rings),
  never decorative shapes.
- **Decorative gradients as image placeholders.** A cover, thumbnail or document
  with no real asset is a muted tile with one centred icon (image, newspaper,
  file-text) — what the product itself shows when the image is missing. Never a
  colour gradient standing in for a photo.
- **Redundant copy.** The gallery is where the "say it once" discipline is
  cheapest to enforce — it becomes expensive after the port.
- **Porting before approval.** The HTML is the review surface; iterate there.
  Do not touch framework code until the direction is agreed.
