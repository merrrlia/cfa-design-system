---
name: cfa-figma
description: "v1.2.2 — Building Figma layouts on the CFA Institute design system (CFA exam-prep app: Nunito, pink→lavender brand gradient, violet accent): component catalog, tokens, sizes, desktop and mobile rules. Use when building any CFA screen, form, sign up / sign in, onboarding step, dashboard, study plan, practice question, pricing, profile, settings, card, list, modal or mobile layout in the CFA institute Figma file or a file that uses its library; when choosing a component, color, spacing, text style, icon or size; when adapting a desktop screen to mobile; when reviewing a CFA mockup for consistency; when defending a design decision with a UX law or a WCAG 2.2 rule; when turning a flow into design: mobile and web sections built by brief and chart (brief.md from idea-to-flow + FigJam diagram: lanes, screen labels, notes, arrows). Triggers: flow to design, UX law, WCAG, защита, mobile and web, by brief and chart, по брифу и схеме, CFA, CFA Institute, дизайн-система CFA, собери экран, макет, мобильная версия, компонент, токен, Figma layout, flow, секция, сценарий по брифу, стрелки."
---

# CFA Institute design system — how to build layouts

Source file: **CFA institute**, fileKey `cmDofY8niC0zkvy6a5c7c5`. Components, variables, styles and icons all live in this one file: foundations on Colors / Typography / Spacing, Radius & Effects / Icons, one page per component, templates on **Key screens**. Product screens are on the **design** page: desktop 1440 × 900 frames on top, mobile 390 × 844 in sections **Mobile · Auth / Mobile · Onboarding / Mobile · App** below; Mobile / Mock exams and Mobile / Mentor are in the section **Skill test · cfa-figma 1.0.0**. Page **_service** holds the `Flow / Heading` labels and the FigJam arrow sample for flow sections. **New screens are 375 × 812 (mobile) and 1440 × 1024 (web)**; the older 390 × 844 and 1440 × 900 frames on **design** are references, don't resize them.

## How the skill is organized

| Reference | What's inside | When to open |
|---|---|---|
| references/keys.md | every component: node id, set key, variant keys, properties, local Card slot components | writing a build script, picking a variant |
| references/tokens.md | collections, modes, all variables with ids, values and keys; text, effect and paint styles | binding colors, spacing, radius, sizes, text |
| references/icons.md | icon names, ids, keys, typical use | you need an icon |
| references/arrows.md | cloning the FigJam arrow sample: magnets, line type, label, traps | laying out a flow section |
| references/ux-laws.md | which UX law or WCAG 2.2 rule stands behind each rule of this skill, and how to defend a decision | writing a note on a screen, defending a layout |
| references/changelog.md | version history | releasing a new version |

## Hard rules

1. **System components first.** Anything the system has is taken only from it (keys.md). Why: screens must stay consistent and update when the library changes.
2. **Don't detach instances, don't draw look-alikes.** If a needed state or property is missing, say so and stop; don't build it from rectangles.
3. **No raw values.** Color → Theme variables only (never Primitives, never HEX). Padding, gap → `space/*`. Radius → `radius/*`. Strokes → `stroke/*`. Text → text styles only, color → `text/*`. Why: Dark mode and future palette changes only work through tokens.
4. **One font: Nunito**, through the 9 text styles. Never Inter or another family.
5. **The brand gradient is for brand moments only:** Primary button, checked controls, avatar and the logo text (paint style `brand/gradient`). Screen backgrounds are `surface/page`, cards `surface/card`. Don't invent gradients.
6. **One Primary per screen / footer.** Everything else is Secondary or Ghost.
7. **Theme is a mode on the root frame** (Light default, Dark `115:0`), not a separate layout.
8. **Icons only from the CFA pack** (icons.md), outline 1.5. Recolor only with `icon/*`, `status/*/fg` or `text/*` tokens.
9. **Auto layout everywhere.** Every container is auto layout; children Fill or Hug; no absolute positioning inside screens.
10. **Private building blocks are never inserted directly:** `_Tab item`, `Segmented item`, `Tab`, `_Card slot`, and anything prefixed `_legacy`. Pages under "Archive" (`sandbox (legacy DS)`) and the hand-drawn desktop screens on **design** are not component sources — copy their content, not their layers.

## Catalog: what to use when

| Task | Component | Default |
|---|---|---|
| The one main action of a screen, form or footer | Button, Variant=Primary | Size=L, Fill in forms/footers |
| Alternative next to Primary (Skip, Resend email, Current plan, Continue with Google) | Button, Variant=Secondary | Size=L |
| Header / in-card action (Edit profile, Flag, Adjust the plan, Upgrade in a card, Start mock exam) | Button Secondary or Primary | Size=M |
| Pricing plan CTA (the plan card body `_Mobile / Plan`) | Button Primary / Secondary | Size=L — the only L button inside a card |
| Text action / link (Back, Sign in, Forgot password?, Not now, Log out, Change the goal) | Button, Variant=Ghost | Size=M, Hug |
| Form not complete yet | Primary, State=Disabled | — |
| Request in progress ("Signing in…") | Primary, State=Loading | — |
| Text entry | Input, Size=L | State Default (placeholder) / Filled |
| Password | Input + Show action, Action = "Show" | — |
| Field error | Input State=Error + Show helper with the specific fix | — |
| Form-level error / info | Alert (Tone Error / Info / Success / Warning) | above the fields |
| Search | Input Size=M, Show label off, leading icon Search | — |
| Consent, done task | Checkbox | — |
| Instant setting | Switch, right side of a row | — |
| Pick one option with a description (onboarding) | Choice card, Indicator=Radio | Fill, gap space/12 |
| Test answers A–D | Choice card, Indicator=Letter | Selected → Correct / Incorrect after check |
| Monthly / Annual | Segmented (nested Option 1/2 Selected) | Hug, centered |
| Page sections (Profile tabs) | Tabs | mobile: inside a horizontal scroll frame |
| Status label (Done, Today, Planned, Most popular, Save 20%) | Badge, Tone by meaning | — |
| Confirmation hero (Check your email, You're all set) | Icon badge Size=L | Accent+Mail / Success+Check |
| Email code | OTP digit ×4 | gap space/12 |
| Onboarding position | Step | desktop: 4 stacked; mobile: current + "Step N of 4" |
| Practice navigator | Question pill | desktop grid 5/row; mobile horizontal scroll |
| Task / summary rows | List item (Show checkbox on for tasks, off for summaries) | Fill |
| Key metric | Stat (L hero, M tiles) | — |
| Progress / readiness | Progress (Tone Accent / Success ≥70% / Warning <50%) | see limitation below |
| User initials | Avatar S (mobile top bar), M (desktop header), L (profile) | — |
| Block of related content | Card (Raised; Outlined for secondary items) + Content slot | Fill |
| **Desktop** navigation | Sidebar (current Nav item Active) | 240, left |
| **Mobile** navigation | Tab bar (Active = section) | Fill screen width, bottom |
| **Mobile** header | Top bar: Brand / Title / Back | Fill screen width × 56, top |

Section mapping for Sidebar and Tab bar: Home → Home; Study plan → Study plan; Practice, Mock exams, practice results → Practice; Mentor → Mentor; Profile, settings, Plans & pricing → Profile (mobile) / Plans & pricing (desktop sidebar).

Root screen of each mobile tab (what the Tab bar item opens): Home → Mobile / Home; Study plan → Mobile / Study plan; Practice → **Mobile / Mock exams** (the practice session screens open only from Start / Continue buttons, never from the tab); Mentor → Mobile / Mentor; Profile → Mobile / Profile.

## Cards

Cards are the **Card** component: Title (Heading/H3), optional Overline (CONTINUE STUDYING, MOST POPULAR) and Meta ("3 tasks · 55 min"). Content goes through the `Content` instance swap to a **local slot component** (`_Home / …`, `_Practice / …`, `_Mobile / …` on Key screens, list in keys.md). Reuse an existing slot when it fits; otherwise create a new local component (auto layout vertical, width = card content width, children Fill, only tokens and text styles) next to the others on Key screens. Never append children into a Card instance. Edit slot content via `setProperties` on the nested slot instance (e.g. `_Mobile / Plan`: Price, Period, Description, Feature 1–4, exposed `CTA` Button).

Small metric tiles (Profile stats) and grouped lists outside a Card: auto layout frame `surface/card` + `radius/lg` + padding `space/16` + effect style `Shadow/Card`.

## Color roles (Theme)

- Text: `text/primary` titles and values, `text/secondary` descriptions, `text/muted` meta, captions, inactive tabs, `text/link` inline accent text, `text/disabled`.
- Surfaces: `surface/page` screen background, `surface/card` cards, top/tab bars, footers and auth screens, `surface/subtle` and `surface/track` tracks/empty cells, `surface/accent-subtle` highlighted info blocks (first session, answer explanation).
- Lines: `border/default` dividers and bar edges (`stroke/default`), `border/selected` selected cards.
- Status: `status/{error|success|warning|info}/{fg|bg|border}` — success/check marks use `status/success/fg`.

## Typography

9 styles, Nunito: Display/XL (hero numbers: 112 days, 16 / 20), Heading/H1 (desktop page title, prices), Heading/H2 (form / screen title on mobile, onboarding questions), Heading/H3 (card titles, logo, Top bar title), Body/L, Body/M (descriptions), Label/L (question text, large button labels), Label/M (field labels, list titles, small buttons), Caption (meta, helper, overline, copyright).

## Sizes

| Size | Height | Token | Where |
|---|---|---|---|
| L | 56 | `size/control-l` | buttons and inputs in forms, onboarding, footers, pricing plan CTA |
| M | 40 | `size/control-m` | search, header buttons, every other in-card button, Ghost links, Back |
| Icons | 16 / 20 / 24 | `size/icon-*` | inline lists / inputs / navigation |

One control size per row. Radii: `radius/md` 12 controls and info blocks, `radius/lg` 16 cards and tiles, `radius/full` pills, `radius/xs` 6 small cells. Spacing scale 0/2/4/8/12/16/20/24/32/40/48/64.

## Desktop vs mobile

| | Desktop | Mobile |
|---|---|---|
| Frame | 1440 × 1024 | 375 × 812, fixed height, clip content; Top bar, Content, Footer and Tab bar Fill the width (tested: both bars fit 375 without overflow) |
| App navigation | Sidebar left | Top bar top + Tab bar bottom |
| Auth (sign up, sign in, reset) | white form panel left + illustration / feature cards right | single column on `surface/card`: Top bar (Brand without avatar on entry screens, Back on steps) → titles → fields → actions; copyright Caption on Welcome |
| Onboarding | stepper panel left, question right | Top bar (Brand on step 1, Back + "Setting up your plan" on 2–4) → Step row → H2 question → Choice cards; **Footer** pinned with Primary Continue |
| Page padding | `space/40` | `space/20` |
| Gap between blocks | `space/24` | `space/16` (`space/20`–`24` for onboarding / confirmation) |
| Rows of cards | 2 columns (756 + 340) | one column, Cards Fill |
| Stats | row of 4 in a card | 2 × 2 tiles |
| Buttons | Hug in headers and cards | Fill in forms and footers; Ghost links Hug |
| Practice session | top bar with Exit / title / Flag + question grid card on the right | session header (Ghost Exit, title, Secondary Flag, progress), pills in a horizontal scroll row, answers stacked, Footer with Skip + Check answer; no Tab bar |
| Pricing | 3 plan cards in a row | Segmented + plan Cards stacked (recommended = Raised + MOST POPULAR, others Outlined) |

Mobile screen structure: `[Top bar or session header] [Content: auto layout vertical, Fill height, clip content, vertical scrolling, padding 20, gap 16] [Footer with pinned actions, optional] [Tab bar, in-app only]`. Footer: `surface/card`, top border `border/default`, padding `space/16` / `space/20` / `space/24`, gap `space/8`–`12`. Only Content scrolls.

## Prototype

Mobile screens are wired in the flow **"Mobile flow"** (start: Mobile / Welcome). When you add a screen: Top bar Back → action BACK; Tab bar items (`Tab / Home` …) → that section's root screen (skip the current one — Figma rejects navigating to the same frame); buttons → the next screen with Dissolve 200 ms. Don't create new flows by accident: after adding reactions, check `page.flowStartingPoints` and remove duplicates.

## Working with instances in scripts

- Pick variants by `variantProperties` from the set's children, not by guessing keys.
- Text/boolean/swap property keys carry a `#id` suffix: map by prefix — `Object.keys(inst.componentProperties).find(k => k.split('#')[0] === 'Label')`.
- Nested instances (Segmented `Option 1/2`, Tabs `Tab 1…5`, Top bar `Back` / `Avatar`, Tab bar `Tab / …`, slot `CTA`) are edited with their own `setProperties`.
- Set `layoutSizingHorizontal = 'FILL'` only after appending to an auto layout parent. Wrapping text: Fill + `textAutoResize = 'HEIGHT'`.
- Logo: a TEXT "CFA Institute" with Heading/H3 and fill style `brand/gradient` (Top bar Brand already contains it).
- Bind padding / gap with `setBoundVariable`, colors with `setBoundVariableForPaint` (reassign the returned paint).

## What the system doesn't have

Don't build a missing component out of frames. Say what's missing and suggest the closest existing one. Known gaps:
- **Progress fill is fixed at 64%** — the instance's Fill layer can't be resized, so every bar looks 64% (Value text is correct). Mention it when exact progress matters.
- **No Google icon** — "Continue with Google" is a Secondary button without an icon.
- **No Divider** — "or" between buttons is a centered Caption `text/muted`.
- No Modal / Bottom sheet, Dropdown / Select, Toast, Empty state, Date picker, desktop Mock exams and Mentor screens. Build only from tokens and text styles if asked, and flag them as candidates for the system.

## Workflow

1. Read the rules and catalog here; open keys.md for the components you need, tokens.md for ids.
2. Inspect the target file: existing screens on **design**, the right section (desktop row or the mobile section), slot components on Key screens.
3. Build top-down: root frame (fill `surface/page` or `surface/card`) → Top bar / header → Content → Footer / Tab bar → component instances → text with styles.
4. Screenshot and check before handing off: no detached instances, no raw colors or numbers, all text styled in Nunito, one Primary, one control size per row, nothing clipped, mobile nav pinned, new screens wired into the prototype.

## Flow to design: sections, lanes, arrows

Before building a feature's screens, read `features/<feature>/brief.md` and the FigJam diagram linked in it (`get_figjam`). Take screens, codes, labels and transitions from there. No brief or no diagram → ask to run **idea-to-flow** first; never build a flow from a feature name alone.

1. One feature = **two** Figma sections on **design**: "<Feature> — mobile" and "<Feature> — web", one under the other. Same codes, lanes, labels, notes and arrows in both. A screen the brief marks for one platform only (column "Platforms") goes only into that section; keep its column empty in the other so codes stay aligned. Brief says one platform only → one section.
2. Section header: `Flow / Heading` Size=Section (Title + one-line Description), at x 100, y 40 inside the section.
3. Lanes top to bottom in the order the user walks them. One FigJam frame (subgraph) = one lane. Inside a lane, screens left to right by step, one row, no wrapping.
4. A branch gets its own row under the screen where it starts; the first branch screen goes in the next column, not at the end of the main row.
5. The next lane starts under the last screen of the previous lane; its row is shifted right, the transition is a straight vertical arrow. The target pair stands exactly under the source pair (same x), and the arrow goes Light → Light (BOTTOM → TOP; TOP → BOTTOM when the target is in a row above). Never a diagonal across rows.
6. Lane title: `Flow / Heading` Size=Lane, Title "<letter> · <name>", Show description off, 190 px above the lane's screens, width = screen width.
7. Screen label: `Flow / Heading` Size=Screen, Title "<code> · <name>", Description "When: <user action in their words>" (not "When: state = paid"). Bottom edge 18 px above the screen, width 480.
8. Note: **Alert Tone=Info** (the system's notice component), under the screen, gap 32, width 320; several notes stacked with step 12. **Every screen has at least one note** (with a theme pair: under the Dark screen). A note says what matters on the screen and why (rule, limit, behaviour); when it explains a layout decision, it names the UX law or WCAG 2.2 rule from references/ux-laws.md, e.g. "One Primary per screen — Hick's law". Open questions stay in the brief, never on screens.
9. Two themes: Dark on the left (`115:0`), Light on the right at the same y — a clone of the dark screen with Theme mode Light (`106:1`), never rebuilt by hand. One theme: notes go to the right of the screen instead.
10. Grid: mobile **375 × 812**, Light copy at x + 415, column step 1100. Web **1440 × 1024** (desktop layout: Sidebar, not Tab bar — see Desktop vs mobile), Light copy at x + 1520, column step 3400. These sizes are fixed for flow sections: never 390 × 844 or 1440 × 900 there. Row step: tallest screen in the row + 600. Layout first, arrows after.
11. Frame name: "<Area> / <code> · <name> · <theme>", e.g. `Mobile / B2 · Checkout · Dark`, `Web / B2 · Checkout · Dark`.
12. Arrows are only clones of the FigJam connector on page **_service** (section "Arrow sample"); recipe in references/arrows.md. One arrow per forward transition, labelled with the same action as in FigJam (rules 14–15 and 19–20 say when a note replaces it).
13. Language: every label on the canvas (lane titles, screen labels, "When:", notes, arrow labels) is in the interface language — English for CFA. If the FigJam diagram is in another language, ask to redraw it with idea-to-flow; don't mix languages in one section.
14. Returns and loops (Back, Try again, Next question back to the same screen, Done → Home, retry) are **notes on the source screen**, not arrows: a straight arrow backwards always crosses screens. Name the target by code ("Not the last question → B3").
15. Alternative states that replace one screen (empty, error, nothing due) stand in one column, one under another. Only the first gets an arrow; every other one gets a note "Shown instead of <code> when …, from <codes>".
16. Data is continuous: the same course, question, price and user on every screen of the flow. Placeholder text ("Title", "Lorem") is a mistake.
17. Added or removed a screen → renumber codes along the path with no gaps, fix labels, "When:" lines and arrows.
18. Before handing off, screenshot both sections: every frame is 375 × 812 or 1440 × 1024, every screen has a label, a "When:" line and at least one note, no arrow crosses a screen or goes diagonal across more than one row, no labels overlap, one language, every diagram node is in each section (except screens the brief marks for the other platform), every diagram transition is an arrow or a note, mobile and web use the same codes and the same data.
19. A second way into a screen that is already reached by an arrow (A1 → A3 when A2 → A3 exists): if its straight arrow would cross a screen, don't move screens for it — put a note on the source screen: "“Add time” in the card also opens A3 (the arrow goes from A2)". One screen gets one incoming arrow from its main path.
20. Entries from outside the section — push, email, SMS, a tab or a screen that is not in the flow (Profile, Onboarding) — are not arrows: there is no source frame. The target's "When:" line names the entry ("When: opened “Your week in review” on Monday"), and a note on the screen that leads out names the existing screen ("“Set exam date” → Onboarding · Exam date"). Diagram ovals and parallelograms never become frames.
