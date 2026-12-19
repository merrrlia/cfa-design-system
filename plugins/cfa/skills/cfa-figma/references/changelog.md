# Changelog

Each release: edit SKILL.md or references → bump the version in `plugins/cfa/.claude-plugin/plugin.json` and at the start of the SKILL.md description → add an entry here → commit → push.

## 1.2.2 — 2026-12-19

From the rehearsal run (feature study-reminders, mobile + web).
- cfa-figma rule 19: a second way into a screen whose straight arrow would cross another screen becomes a note on the source screen; one incoming arrow per screen from its main path. (A1 → A3 “Add time” would have crossed A2.)
- cfa-figma rule 20: entries from outside the section (push, email, a tab, Profile, Onboarding) are not arrows: the "When:" line names the entry, a note names the existing screen it leads to; diagram ovals and parallelograms never become frames.
- cfa-figma rule 12 points to rules 19–20.

## 1.2.1 — 2026-12-18

From the exam card CSE5134 UX/UI Design.
- cfa-figma: new screens are 375 × 812 (mobile) and 1440 × 1024 (web); flow sections never use 390 × 844 or 1440 × 900. Light copy offset for mobile x + 415. Top bar and Tab bar Fill the screen width (tested at 375: no overflow); keys.md updated.
- cfa-figma: every screen in a flow section has at least one note (rule 8); a note that explains a layout decision names its UX law or WCAG 2.2 rule; final check (rule 18) covers frame sizes, labels, "When:" and notes.
- New references/ux-laws.md: each rule of the skill mapped to a UX law or a WCAG 2.2 criterion, plus how to defend one decision. Description triggers: UX law, WCAG, защита.
- idea-to-flow 1.0.1: empty, loading and error decided for every screen (asked if grilling left them open); "Состояния" column never empty; final cross-check shown as a table "Code in brief | Node on chart".

## 1.2.0 — 2026-12-18

From idea to layout: four skills in the plugin.
- New skills, copied unchanged with their LICENSE: **product-brainstorming** (anthropics/knowledge-work-plugins, Apache 2.0) and **grilling** (mattpocock/skills, MIT). Update them only by re-copying; own rules go into idea-to-flow and cfa-figma.
- cfa-brainstorm renamed to **idea-to-flow** 1.0.0: no own brainstorm any more — takes decisions after product-brainstorming and grilling, asks only what is missing, writes the brief and the FigJam flow. New rule: mobile and web share codes and one diagram.
- idea-to-flow brief-template.md: section "Решения", column "Платформы" in the screen table. flow-rules.md: one diagram per feature for both platforms.
- cfa-figma SKILL.md: section renamed "Flow to design"; one feature = two sections, "<Feature> — mobile" and "<Feature> — web", same codes and arrows; platform-only screens; frame name `Web / …`; final check covers both sections. Description: flow to design, mobile and web, by brief and chart.

## 1.1.1 — 2026-12-08

From the first full run (feature mistakes-review).
- cfa-figma SKILL.md: one language on the canvas (rule 13); returns and loops are notes, not arrows (14); alternative states in one column, arrow to the first only (15); vertical arrows Light → Light between pairs at the same x (5); final check covers diagonals, language and transitions (18). Mixed Russian/English labels, missing back-arrows and diagonals across 3 rows in the first run.
- references/arrows.md: forward transitions only, label through a diamond, Light → Light verticals.
- cfa-brainstorm 1.0.1: canvas labels and the diagram in the interface language; the brief's author is the person.
- cfa-brainstorm flow-rules.md: rule 10, diagram language.

## 1.1.0 — 2026-12-08

From idea to layout.
- New skill **cfa-brainstorm**: questions one at a time → brief (`references/brief-template.md`) → FigJam screen flow (`references/flow-rules.md`). Screen codes use Latin lane letters (A1, B2).
- cfa-figma SKILL.md: section "Flow layout: section, lanes, arrows" (15 rules), description mentions flow sections.
- references/arrows.md: cloning the FigJam arrow sample (201:1866) from page _service; tested — line type before magnets, Nunito label, straight vertical arrows need aligned x.
- Figma: new page _service with component set `Flow / Heading` (203:12, Size = Section / Lane / Screen) and section "Arrow sample".
- references/keys.md: Flow / Heading.

## 1.0.1 — 2026-11-28

From the first skill test (Mock exams and Mentor mobile screens).
- SKILL.md: root screen of each mobile tab; Practice tab → Mobile / Mock exams, session screens only from Start / Continue (the tab target was undefined).
- SKILL.md: button size inside cards — every in-card button is M, the pricing plan CTA is the only L (rules contradicted each other).
- SKILL.md: known gaps updated — mobile Mentor screen now exists; location of the new screens.
- references/keys.md: new local slots `_Mobile / Next exam` (165:466) and `_Mobile / Exam list` (165:484).

## 1.0.0 — 2026-11-28

First version.
- SKILL.md: hard rules, catalog, cards and slot components, color roles, typography, sizes, desktop vs mobile, prototype, known gaps.
- references/keys.md: 23 components + private parts, all variant keys, properties, 14 local slot components.
- references/tokens.md: Primitives (42), Theme Light/Dark (40), Layout (26), 9 text styles, 3 effect styles, 1 paint style.
- references/icons.md: 25 icons.
- All 325 keys verified against the Figma file `cmDofY8niC0zkvy6a5c7c5`.
