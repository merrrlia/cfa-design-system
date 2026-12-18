# UX laws and WCAG 2.2 behind the rules

Every layout rule of this skill has a reason a reviewer accepts: a UX law (lawsofux.com) or a WCAG 2.2 success criterion (level in brackets). Use this file for two things:

1. **Notes on screens** (SKILL.md flow rule 8): when a note explains why an element is where it is, end it with the law, e.g. "Continue is pinned in the Footer — Fitts's law".
2. **Defence**: explain a design decision and show the rule that placed the element.

## How to defend one decision

1. Point at the element on the screen (frame `Mobile / A2 · … · Light`).
2. Show the rule in SKILL.md that put it there (section + number, or catalog row).
3. Name the law or WCAG criterion from the table below and say it in one sentence, in the user's terms.
4. Show the note on the screen that already says it.

Example: "Check answer is a full-width L button in the pinned Footer (Desktop vs mobile table, Footer; Sizes: L = 56). Fitts's law: a large target near the thumb is faster to hit; WCAG 2.5.8 asks for at least 24 × 24, ours is 335 × 56. The note under B3 says it."

## Layout and controls

| Element / rule in SKILL.md | Law or WCAG 2.2 | Why, in one sentence |
|---|---|---|
| Size L = 56 for buttons and inputs in forms and footers; M = 40 elsewhere (Sizes) | Fitts's law; WCAG 2.5.8 Target Size (Minimum) (AA) | Bigger, closer targets are faster to hit; every control is well above 24 × 24 CSS px. |
| Primary button Fill width in mobile forms and footers (Desktop vs mobile) | Fitts's law | The main action is the widest target, reachable with either thumb. |
| Footer pinned at the bottom, only Content scrolls (Mobile screen structure) | Fitts's law; WCAG 2.4.11 Focus Not Obscured (Minimum) (AA) | The action is always in the thumb zone; Content scrolls under the footer, so a focused field is never hidden behind it. |
| One Primary per screen / footer (Hard rule 6) | Hick's law; Von Restorff effect | One clearly different action is decided on faster than several equal ones. |
| Brand gradient only for brand moments (Hard rule 5) | Von Restorff effect | What is rare stands out: the gradient marks the Primary action and the brand, nothing else. |
| Choice cards, one option per card, gap `space/12` (Catalog) | Hick's law; Law of common region | Few, clearly bounded options are compared faster than a long list. |
| Onboarding: one question per step, "Step N of 4" (Desktop vs mobile) | Miller's law; Goal-gradient effect | Small chunks fit working memory; visible progress makes people finish. |
| Progress, Stat, "CONTINUE STUDYING" card on Home (Catalog, Cards) | Goal-gradient effect; Zeigarnik effect | An unfinished, visible goal pulls the user back to it. |
| Confirmation hero (Icon badge L), session results screen (Catalog) | Peak-end rule | The end of a flow is what users remember: finish on a clear, positive state. |
| Card groups title, meta and content; gap `space/16`–`24` between blocks (Cards; Desktop vs mobile) | Law of proximity; Law of common region | Things close together and inside one border read as one group. |
| One control size per row (Sizes) | Law of similarity; Aesthetic-usability effect | Same-looking things are read as same-level; a tidy row is trusted more. |
| Only system components, no look-alikes (Hard rules 1–2) | Jakob's law; WCAG 3.2.4 Consistent Identification (AA) | The same function looks and is named the same everywhere. |

## Navigation

| Element / rule in SKILL.md | Law or WCAG 2.2 | Why, in one sentence |
|---|---|---|
| Mobile: Top bar on top, Tab bar at the bottom; desktop: Sidebar on the left (Catalog) | Jakob's law | Users expect the navigation of the other apps they use. |
| Tab bar: same 5 sections in the same order on every app screen (Catalog, section mapping) | WCAG 3.2.3 Consistent Navigation (AA); Serial position effect | Navigation never moves; Home first and Profile last are the easiest to remember. |
| Mentor always in the same tab (Catalog, section mapping) | WCAG 3.2.6 Consistent Help (A) | Help is found in the same place on every screen. |
| Back as a Ghost button on the left of the Top bar (Catalog) | Jakob's law | Back is where the platform puts it. |
| No Tab bar in a practice session; Ghost Exit instead (Desktop vs mobile) | Hick's law | Fewer exits keep the user focused on the task. |

## Text, color, states

| Element / rule in SKILL.md | Law or WCAG 2.2 | Why, in one sentence |
|---|---|---|
| Colors only from Theme tokens `text/*`, `surface/*` (Hard rule 3; Color roles) | WCAG 1.4.3 Contrast (Minimum) (AA); 1.4.11 Non-text Contrast (AA) | Contrast is controlled in one place, the token pairs for Light and Dark, instead of on every screen; aim for 4.5:1 text and 3:1 controls. |
| Status as Badge / Alert with text and icon, not color alone (Catalog) | WCAG 1.4.1 Use of Color (A) | Correct / incorrect, done / planned are readable without seeing color. |
| Field labels above inputs (Label/M), placeholder is not the label (Catalog) | WCAG 3.3.2 Labels or Instructions (A); 1.3.1 Info and Relationships (A) | The user always sees what to type, even after typing. |
| Field error: Input State=Error + helper with the specific fix (Catalog) | WCAG 3.3.1 Error Identification (A); 3.3.3 Error Suggestion (AA); Postel's law | Say what is wrong and how to fix it; accept the input as kindly as possible. |
| Form-level Alert above the fields; Loading state "Signing in…" (Catalog) | WCAG 4.1.3 Status Messages (AA); Doherty threshold | The result of an action is announced; feedback within 400 ms keeps the user in flow. |
| Password with Show action; email code in OTP digits (Catalog) | WCAG 3.3.8 Accessible Authentication (Minimum) (AA) | Sign-in doesn't test memory: the password can be shown and checked, the code comes by email. |
| Same course, question, price and user on every screen (Flow rule 16) | WCAG 3.3.7 Redundant Entry (A) | What the user entered once is shown back, never asked again. |
| Empty, loading and error as separate screens with a code (Flow rule 15; idea-to-flow) | Tesler's law; Doherty threshold | The system carries the complexity: every wait and failure has a designed state. |
| Wrapping text Fill + auto height, nothing clipped (Working with instances) | WCAG 1.4.4 Resize Text (AA); 1.4.10 Reflow (AA) | Longer or larger text grows the block instead of being cut. |
| Horizontal scroll rows (Question pills, Tabs) are also tappable one by one (Catalog) | WCAG 2.5.7 Dragging Movements (AA) | Nothing requires dragging: every pill is a tap target. |

## Facts to quote

- WCAG 2.2 became a W3C Recommendation in October 2023. New criteria in 2.2: 2.4.11, 2.4.12, 2.4.13, 2.5.7, 2.5.8, 3.2.6, 3.3.7, 3.3.8, 3.3.9; 4.1.1 Parsing was removed.
- 2.5.8 Target Size (Minimum): at least 24 × 24 CSS px (or enough spacing). 2.5.5 (AAA): 44 × 44.
- 1.4.3: 4.5:1 for normal text, 3:1 for large text (18.66 px bold / 24 px regular). 1.4.11: 3:1 for UI components and graphics.
- Doherty threshold: response within 400 ms. Miller's law: 7 ± 2 items in working memory.
