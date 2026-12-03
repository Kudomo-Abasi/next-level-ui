# UI design rules

The rules the gallery is built against, and the checklist it is reviewed with.
Section numbers match the § references in `SKILL.md`.

Each rule names a failure that ships silently. Apply them while you build, not
after — most of them change the arrangement, and arrangement is decided before
styling.

---

## 4. Say it once; minimal and modern

Never repeat text, labels or buttons that already say the same thing — not in
header and card, not in title and tab. Pick the one place the user looks and
delete the rest. Sparse by default: whitespace carries hierarchy, grey before
colour, no decorative chrome. When in doubt, remove.

🔴 **Count the words, not just the components.** A page is finished when every
section is **needed**, not when every section is well written. Wordiness is a UI
defect in the same class as clutter, and the one a model writes most easily.

- **A page whose tool does the work gets almost no prose.** If a calculator or a
  form answers the question, the copy's job is one line of context — delete every
  section the tool already answers.
- **Test each section: if it were deleted, would the user be unable to finish the
  task?** No → delete it or move it to a page that exists for that question.
- **No section repeats a sentence from another section.** Say it once, where it is
  needed.
- **Cut adjectives and self-explanation.** Lead with the point.
- **Target lengths:** tool-page supporting copy under ~150 words; guide section
  body 1–2 sentences; lede one sentence; empty state one line; toast under 10
  words. If a paragraph needs a second paragraph to be understood, the first is
  badly written.

---

## 4a. Minimalism is organisation, not less

🔴 Minimal does **not** mean fewer features or a thinner product. It means
nothing useful is competing for the same glance. A screen that shows everything
at once is not generous, it is unusable: the reader has to read all of it to find
any of it. Keep every capability; move it to where it is asked for.

🔴 **Never cluster cumbersome components together.** A row of heavy controls
(filters + pickers + date range + export + a form) sitting side by side is the
defect, even when each control is individually fine. Group them behind **one**
affordance and spend the freed space on the content the screen exists for.

**Put the surface where its weight belongs.** Before building any control, pick
its home from this ladder — the lightest rung that is honest:

| Weight | Home |
| --- | --- |
| One or two fields, a toggle, a confirmation | inline, in place |
| Secondary controls, settings for one thing, a short list | **popover / menu / dropdown** |
| The record you are working beside a list you are keeping, a multi-field edit | **right-side drawer** |
| A short self-contained task, a create form of 1–3 fields, a destructive confirm | **modal** |
| Long content or multi-step work (a page, a lesson, a multi-section profile) | **its own page** |

Everything inline is the failure mode: what belongs in a drawer sits on the page
and holds the top of the screen for the one visitor in ten who came to change it.

🔴 **Prefer an icon button to icon + text** where the icon is unambiguous in
context (close, edit, delete, refresh, expand, back, filter, duplicate, open in a
new tab). Keep words where the icon would be a guess (unfamiliar glyph, two
similar actions, a primary action) — and every icon-only control carries an
`aria-label` and a tooltip.

🔴 **Many options means a searchable picker, never a chip strip.** Past roughly
eight choices, render **one trigger showing the current value** opening a search
field over the full list (popover on desktop, sheet on phone). Chips silently
hide options off-screen and wrap into a wall when narrow. Keep chips only for a
short, fixed, mutually exclusive set compared at a glance (Old/New, This
week/All).

🔴 **The same threshold applies to a list.** Any list in a drawer, panel, tab or
card that can exceed ~eight rows gets a **search field above it filtering in
place**, and past that **peeks**: a first page plus one link carrying the count
("See all 144 people"), never eight names above a bare "144 people". Narrowed, the
count is about matches ("11 of 144 match") and the peek's limit lifts. Filtering
is client-side. Reuse the project's shared list control.

🔴 **Verify at the narrowest width** (§5). A drawer that covers a 390px viewport
is a page — check which one it becomes.

---

## 4b. Mobile wants generous empty space

🔴 **On mobile, empty space is a design material, not wasted pixels.**

- Air is what **eases** a phone screen. Content pressed edge-to-edge and stacked
  at minimum spacing forces the eye to parse everything to find one thing, and
  puts tap targets closer together than a thumb can reliably separate.
- Let sections breathe: real margins, generous vertical rhythm, **fewer things per
  screen** rather than the same things denser. One decision per screen; move the
  rest to a drawer, a sheet, or its own page (§4a's ladder).
- **Never stretch a short thing to fill leftover space.** A three-item list, a
  short card, a small map ends where it ends. Padding a block out to use the
  viewport is the opposite of this rule.
- Empty space is what **groups** without drawing boxes — so it doubles as §15's
  card separation: the gap between concerns must be visibly larger than the gap
  inside one concern.
- Judge it by looking at 390px (§5): if two unrelated groups sit closer together
  than two parts of one group, the grouping has failed and the screen needs air,
  not more borders.

---

## 4c. A phone toolbar is one band

🔴 **A phone page stacks at most two short bands above its content.** Everything
past that — a picker, a view switch, an import menu, an export, a second filter —
goes behind **one** icon button that opens a sheet/modal, or becomes an icon-only
button in a row that already exists.

- **Count the bands, not the widgets.** Title + actions + search + month + import
  + account filter is five rows of furniture eating ~380px before the first
  record; two is the target on a phone.
- **A secondary action with an unambiguous glyph becomes an icon button** — Export
  is a download arrow, with `aria-label` + `title`, never a labelled button that
  costs 90px of a 390px row. The one primary action keeps its words.
- **A group of settings or filters becomes one trigger** (sliders icon) opening a
  bottom sheet. The controls inside it are the page's real filters, so the sheet
  is titled with them.
- **Mount each control exactly once.** Pick the home with the platform's responsive
  check and render the element in the sheet *or* the toolbar — never a CSS-hidden
  second copy, which lets the two drift out of sync and breaks focus and
  duplicate test ids.
- **This applies to every surface with a toolbar** — lists, reports, calendars,
  settings. A page whose mobile header pushes the first record past the fold is
  the defect this rule names.
- **Verify at 390px**: measure from the header's bottom edge to the first record.
  Two bands is fine; a third band means something belongs in the sheet.

---

## 5. Responsive component rows must wrap or stack

🔴 Applies to **every** row, not just tables. Any row placing content beside
actions, selectors, badges or metadata must stay usable narrow: stack on mobile,
restore horizontal at `sm`/`md`; else `flex-wrap` + `min-w-0`; never rely on
`whitespace-nowrap`, `shrink-0` or fixed widths without checking the narrowest
viewport. Verify at 320/360/390px — a row that clips, overflows or overlaps is a
defect. Covers cards, list items, settings rows, alerts, toolbars, headers and
inline editors.

---

## 6. A field's control must match the shape of its values

🔴 Free text in a dropdown and a dropdown for free text are both defects.

- Short free-form (name, bio, description) → **inline edit** (click swaps in an
  input; Enter/blur saves, Esc cancels). Never a separate edit screen for one
  field.
- Bounded shared set (country, language, category) → **dropdown fed by one
  canonical list**, never free text (users type "Nigeria", "nigeria", "Naija").
- Long or structural content (a page, a lesson, a multi-field profile) → **its own
  edit surface**, not a cramped modal.

---

## 7. Create and list never share a screen

🔴 A creation form and the list it feeds must not live on the same screen. The
"+" opens a modal, drawer or dedicated page; reset the form when it closes.
One-line feed/chat composers stay inline — they are the list's primary action, not
a competing form.

🔴 **Forms are not inlined** — an edit form as much as a create form, one field as
much as ten; "short" is no exemption. Inline on a list page it outranks the thing
the page is for: it holds the top of the screen permanently, pushes the records
below the fold, and has nowhere honest to put its errors because the page body is
shared with the list. It also makes Cancel meaningless because there is nothing
to close.

---

## 8. Focus surfaces hide the global nav

🔴 A screen with one job — reading a book, choosing a plan, settings, the player,
the notifications inbox — must not carry the bottom navigation bar. The nav moves
between app areas; on a focus screen it is pure distraction, and the screen's own
back button already returns the user. Chrome follows focus: browse screens keep
the nav, work screens lose it. Trim the nav-reserved bottom padding where the nav
is hidden — an empty band is dead space.

---

## 14. Page arrangement is a design decision, made before styling

🔴 **Every screen gets an arrangement plan before any pixels**: draw the page as a
stack — what it is *for*, what operates it, what is reference, what is a task,
what belongs elsewhere — then assign each control a home from §4a. A pile of
controls above content is the absence of a layout.

| Arrangement | Use it for |
| --- | --- |
| **Top-level nav** (bottom tabs / sidebar) | two to five *areas* the user moves between |
| **Header + content** | the primary object; identity, one action, the way to change context |
| **Tabs** | contexts inside one page — never to hide unrelated areas |
| **Master–detail** (list + drawer/page) | keeping the list while working a record |
| **Popover / menu / sheet** | secondary controls, pickers, per-item actions |
| **Modal** | a short self-contained task, a destructive confirm |
| **Own page** | auth, settings, long content, anything with steps |

- **Context switching lives in the header, not the body** — the object's name in
  the header opens its picker. Two permanent dropdowns above the content are the
  clumped version.
- **One primary action per screen**; the rest are icon buttons, overflow, or
  another screen.
- **Never render a control for an unbuilt feature.** Placeholder chips, disabled
  tabs, "coming soon" — remove them and record the gap.
- **Forms**: inline only when the field *is* part of the record being read
  (click-to-edit). Create/edit gets a modal, drawer or page (§7, §4a).
- **Auth is its own page with the form centred**, reached from an entry point
  (Account tab, avatar menu, header "Sign in") — not a banner. Signed-in state is
  a profile page with sign out and sync status. Never gate reading behind auth;
  gate only what needs a server. Do not build an auth surface that cannot submit.
- **Desktop**: sidebar for areas, header for context, content at a readable
  measure; do not stretch a phone app across 1440px.

**Check a proposed page against this list**: can the user name the page's job in
one sentence? Is any control heavier than the value it adds? Would a popover, a
sheet, or another page hold it better? If a control could be removed and the page
still works, remove it.

---

## 15. Cards on a muted surface

🔴 **The card is the grouping unit, and the surface under the cards is muted.**
White-on-white is not a grouping: if a card sits on the same colour as the thing
behind it, the border is the only separation left, and a page of bordered boxes
all the same colour reads as one list of unrelated objects. The panel or page
surface is a quiet grey-green; every discrete concern on it is a **white card**
with a hairline border and a 12px radius.

- **One card = one concern.** A record and everything that acts on it (its header,
  its actions, its roster, its history) is ONE card, and the parts are separated
  **inside** it by hairlines. They must not be floated as a run of separate
  bordered blocks on the page — that is the arrangement failure this rule exists
  to stop.
- **Cards separate concerns; hairlines separate rows within a concern.** Never the
  other way round: a section that needs a box inside a card is a second concern
  and belongs beside the card, not in it.
- **Never nest a card in a card.** If content inside a card needs grouping, it is a
  list with hairlines, not another bordered box.
- **A card is the height of what it says.** Do not stretch a short card to fill the
  container: an empty white block under the last line is the same defect as dead
  space anywhere else. The container scrolls; the card does not stretch.
- **A control row is not a card.** Toolbars, filter chips and the page's action row
  stay on the muted surface — they are the surface's own furniture, and carding
  them makes the page look like it is made of forms.
- **The muted ground is a token, not a one-off.** Define it once and use it
  everywhere; a panel that invents its own grey turns "muted" into decoration.
- **Check it at 390px as well as desktop** (§5, §4). Card margins must not eat the
  readable width on a phone, and a drawer or sheet whose cards get their own
  padding must still look like content rather than a stack of frames.

---

## 16. Different contexts inside one surface get tabs

🔴 **When an in-app surface — a detail page, a drawer, a side panel, a record card
— holds two or more independent concerns about one subject, split them into
tabs.** Do not stack them down one scroll.

- **"Different context" is the test.** If it asks a different question it is a
  different context: *who works this* / *what state is it in* / *what work is aimed
  at it* / *who changed it*. Each usually carries its own verb as well. A screen
  that answers four questions in four sections below one header makes the reader
  scroll past three answers they did not ask for — worst on a phone, where the
  card is the whole screen.
- **The subject stays above the strip, and the strip does not repeat it.** The
  header (name, the one primary action, the context switcher) is shared; the tabs
  split only the body. A heading inside a panel that repeats the tab's own label
  is the redundant-text defect (§4) — the tab is the heading.
- **One concern per tab, and only tabs that exist.** Render a tab only when the
  reader may use it (no disabled, empty or "coming soon" tabs — §14); a permission
  gate hides the tab, not greys it. Never a one-tab strip: with a single section
  the section is just the body.
- **Open on the concern the surface exists for** — the roster on a territory card,
  the profile on a person page — not on whichever section happens to be first.
- **Tabs split reading; they do not wrap a form.** The panel's own create/edit form
  still lives in a dialog or drawer (§4a, §7). A control that writes for the whole
  subject (record coverage, add a member) sits in its panel's header, not inside
  the list it writes to.
- **Mount dialogs outside the strip.** An inactive tab's panel is unmounted, so a
  dialog opened from the shared header while another tab is up must not be built
  inside a tab panel — it would never appear and the press would look like a
  no-op.
- **Not for steps, and not for comparison.** A wizard's steps, and content the
  reader must see side by side, are not tabs. Two or three short lines that read
  as one thought stay one body.
- **Verify at 390px** (§5): the strip scrolls or wraps at the narrowest width, the
  active tab is visible without horizontal hunting, and every panel opens without
  the card jumping.

---

## 20. Device mockups are images, never CSS shapes

🔴 **A phone, laptop, tablet or browser chrome in a UI is a real image asset, not
divs and gradients.** A CSS-drawn bezel looks like a diagram of a phone; an image
looks like a phone.

- **Mobile → iPhone, desktop → MacBook.** The bezel, notch, camera bump and hinge
  make it read as a device; free in an image, expensive and worse in CSS.
- **Three layers:** an `img` frame on top whose display is transparent, an
  absolutely-positioned screen div behind it at the hole's exact percentage
  offsets, and live app markup inside it — a pasted screenshot goes stale and
  cannot animate.
- **Make the screen a container** (`container-type: inline-size`,
  `--u: calc(100cqw / <reference width>)`), every inner metric in `--u`, so the
  mock scales as one picture. Verify `scrollHeight === clientHeight` at
  320/360/390 and 900–1440.
- **Clip with the device's own curve**, never `border-radius` (it is a squircle):
  `mask-image: url(/devices/<device>-display.svg); mask-size: 100% 100%`.
- **Clean licensed frames:**
  - *Modern iPhone* — Monkr (`github.com/blaineam/Monkr`, MIT):
    `static/devices/iphone-15-pro/<colour>.png`, display already transparent, plus
    `display.svg` to mask with.
  - *Older Apple kit* — PommePlate (`github.com/ephread/PommePlate`, `1.5.0`,
    CC0) stops at iPhone 11 Pro: fetch the SVG, mask the display with a black
    rect, rasterise with `rsvg-convert`; re-draw anything the mask removes.
  - Crop to the alpha bounding box, resize so the display is 2× its CSS width —
    tens of KB, not hundreds.
- **The gallery frame is not a device mockup.** A plain rounded div is fine while
  you are designing; the moment the frame ships in a marketing page, it is an
  image asset.
