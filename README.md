# CFA Institute design system plugins

Two skills for Claude Code:

- **cfa-brainstorm** — product brainstorm: from an idea to a feature brief (`features/<feature>/brief.md`) and a FigJam screen flow.
- **cfa-figma** — building Figma layouts on the CFA Institute design system (desktop and mobile), including flow sections laid out from the brief and the FigJam diagram.

Screen codes (lane letter + step, e.g. A2) are the shared key between the brief, the diagram and the Figma frames.

## Install

    /plugin marketplace add merrrlia/cfa-design-system
    /plugin install cfa@cfa-design-system

Restart Claude Code after installing. The skills trigger by themselves: cfa-brainstorm on an idea or a new feature, cfa-figma when you ask to build a screen or a flow, pick a component or a token. It also needs the Figma MCP connection (Figma plugin for Claude Code).

## Update

    /plugin marketplace update cfa-design-system
    /plugin update cfa@cfa-design-system
