# Stitch-Skills — `DESIGN.md` Source of Truth & MCP Bridge

Adapted from `google-labs-code/stitch-skills` to keep multi-page UIs visually consistent and bridge design tools to clean code.

## Rules
1. **`DESIGN.md` for multi-page UIs:** Before generating components across multiple screens, lock the project's color tokens, typography scale, spacing rhythm, corner radii, and layout rules in a `DESIGN.md` file as the single source of truth.
2. **Stitch MCP (when available):** If a Stitch MCP server is configured in the host harness, use it to inspect or generate visual layouts before translating them into native HTML/CSS/React; otherwise apply `ai-design-skills.md` + `SlopMonster` UI Anti-Slop directly.
3. **Component discipline:** Translate visual layouts into minimal, accessible components (`ponytail` + `>=4.5:1` contrast) without bloated wrapper libraries.
