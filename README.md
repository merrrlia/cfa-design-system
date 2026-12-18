# CFA Institute design system plugins

Four skills for Claude Code, from an idea to Figma layouts:

1. **product-brainstorming** (Anthropic, Apache 2.0) — explores the problem and picks one direction.
2. **grilling** (Matt Pocock, MIT) — stress-tests that direction in rounds of questions until the decisions are agreed.
3. **idea-to-flow** — turns the decisions into a feature brief (`features/<feature>/brief.md`) and a FigJam screen flow.
4. **cfa-figma** — builds Figma layouts on the CFA Institute design system: screens, and per feature two flow sections, mobile and web, from the brief and the FigJam diagram.

The first two are copied unchanged from their repositories, with their LICENSE next to them; update them by re-copying. Screen codes (lane letter + step, e.g. A2) are the shared key between the brief, the diagram and the Figma frames.

## Install

    /plugin marketplace add merrrlia/cfa-design-system
    /plugin install cfa@cfa-design-system

Restart Claude Code after installing. The skills trigger by themselves: product-brainstorming on an idea, grilling when you ask to grill a direction, idea-to-flow when you ask for a brief or a flow, cfa-figma when you ask to build a screen or turn a flow into design, pick a component or a token. cfa-figma and idea-to-flow need the Figma MCP connection (Figma plugin for Claude Code).

## Update

    /plugin marketplace update cfa-design-system
    /plugin update cfa@cfa-design-system
