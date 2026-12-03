# Next Level UI

**Design your interface in HTML first. Port it to Flutter, React, SwiftUI or native once it is right.**

An agent skill — and a set of design rules — for building UIs the way models are actually good at building them: one self-contained HTML gallery of screens, iterated in seconds, reviewed as real pixels, then translated into framework code with a token table.

Most AI-generated UIs fail for the same reasons. This repo names those reasons and fixes them before framework code exists.

![Five UI fixes, before and after](screenshots/hero.png)

---

## Why HTML first

- **It is the language models know best.** Training data is overwhelmingly HTML and CSS; there is far less Flutter, SwiftUI or React Native code. Ask for a screen directly in a framework and you get weaker output — design in HTML and the model is on its strongest ground.
- **You see it immediately.** A layout change is one CSS edit, not a Gradle or Metro cycle. Ten variants before lunch.
- **It is the review surface.** Stakeholders approve the actual look, not a description of it. No porting before approval.
- **It is framework-agnostic.** The same gallery ports to Flutter, React, React Native, SwiftUI or a static site. Only the port step changes.

The framework is where the design is *carried to*, not where it is *discovered*.

---

## Install

### Claude Code

```bash
git clone https://github.com/Kudomo-Abasi/next-level-ui.git ~/.claude/skills/next-level-ui
```

Then ask for it, or run `/next-level-ui`:

```
Use next-level-ui to redesign the settings area of this app.
```

### Other agents

Any agent that reads a `SKILL.md` (Cursor, Codex, OpenCode, Copilot) can use this repo directly — point it at `SKILL.md` or copy the folder into its skills directory.

---

## What it produces

One HTML file. No JavaScript, no build step.

- A **gallery**: grouped sections, one `<figure>` per screen, each captioned with its name and one job.
- Every screen is a **390 × 844 phone** in a shared frame.
- One `:root` token block and one component library used by every screen — never per-screen CSS.
- Sheets and modals shown over the **dimmed** list they open from, so layering is visible, not described.
- Inline SVG icons, `aria-label` on icon buttons, `role="tablist"` on tabs — static but semantically honest, so the markup doubles as the port spec.

---

## The five rules you can see at a glance

These are the fixes that change a screen the most. Each pair below is the same screen twice: the default version, and the version after the rules.

### 1. A phone toolbar is one band

Five stacked rows of furniture push the first record ~380px down. Two bands — search plus one filter trigger — put it in view.

![Toolbar: five bands vs two bands](screenshots/01-toolbar.png)

### 2. A form never sits inline on the list it feeds

The create form holds the top of the screen for the one visitor in ten who came to add something. A `+` opens a sheet instead; the list stays the page.

![Form inline vs form in a sheet](screenshots/02-form.png)

### 3. Cards on a muted surface, hairlines inside

White-on-white bordered boxes all read as one list of unrelated objects. The card is the concern; the hairline separates rows within it.

![Bordered boxes vs cards on muted ground](screenshots/03-cards.png)

### 4. Different contexts get tabs, not one long scroll

People, coverage and history answer three different questions. Stacked, the reader scrolls past two answers they did not ask for.

![Four sections stacked vs tabs](screenshots/04-tabs.png)

### 5. Many options means one searchable picker

A chip strip hides options off-screen and wraps into a wall when narrow. One trigger shows the current value and searches the full list.

![Twelve chips vs one searchable picker](screenshots/05-pickers.png)

The full gallery — all five, in the file the screenshots come from — is [`examples/teaching-gallery.html`](examples/teaching-gallery.html). Open it in a browser; it is the design document.

---

## How to use it

1. **Read the real product first.** Pull colour tokens from the live app, not only the stylesheet — a runtime theme can override them. Screens map to features that exist; never invent one to make a screen prettier.
2. **Lock a direction in one paragraph.** Name it. Then a token table: ground, surface, ink, one interactive colour, at most two accents with one reserved meaning each, a type pairing, one motif.
3. **Build tokens and gallery chrome first**, then one list screen and one detail screen. Get those right before the second screen.
4. **Build in the order the user meets it**: auth → home → each tab's list → each record's detail → the key flow → settings.
5. **Self-review against [`design-rules.md`](design-rules.md)** — delete test on every section, 390px check on every row.
6. **Verify in a browser.** Each phone at 390px: no clipping, `scrollWidth === clientWidth`.
7. **Port with a table, not from memory.** Map every CSS token to the framework token (`ThemeData`/`ColorScheme`, Tailwind theme, SwiftUI `Color`/`Font`), then translate.

### The port table

```css
/* gallery */                    /* Flutter */                    /* Tailwind */
--ground: #f2f5f2;           →   surfaceMuted                   →   bg-muted
--card:   #ffffff;           →   surface                        →   bg-card
--ink:    #14201a;           →   onSurface                      →   text-foreground
--accent: #17563B;           →   primary                        →   bg-primary
--line:   #e4e9e5;           →   outlineVariant                 →   border-border
```

Every value moves once. The port becomes a translation, not a second design.

---

## Repository layout

```
SKILL.md                      the skill — method, steps, failure modes
design-rules.md               the review checklist the gallery is built against
examples/teaching-gallery.html  the five before/after pairs (no JS, no build)
screenshots/                  rendered from that file
```

---

## The rest of the rules

`design-rules.md` covers, with the failure each one prevents:

| § | Rule |
| --- | --- |
| 4 | Say it once — redundant text is a defect; count words, not components |
| 4a | Minimalism is organisation — the control-weight ladder (inline → popover → drawer → modal → page) |
| 4b | Mobile wants generous empty space |
| 4c | A phone toolbar is one band |
| 5 | Rows must wrap or stack at 320/360/390px |
| 6 | A field's control matches the shape of its values |
| 7 | Create and list never share a screen |
| 8 | Focus surfaces hide the global nav |
| 14 | Page arrangement is decided before styling |
| 15 | Cards on a muted surface |
| 16 | Different contexts inside one surface get tabs |
| 20 | Device mockups are images, never CSS shapes |

---

## Licence

MIT.
