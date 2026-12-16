---
name: frontend-design
description: >
  Intentional UI/web design, isometric technical illustration, and 3D cutaway
  discipline combining ai-design-skills, stitch-skills (DESIGN.md), SlopMonster
  UI anti-slop, anatomy (isometric machines), and cutaway (Three.js 3D disassembly).
  Auto-activates when building UI, illustrations, or 3D scenes.
---

# Frontend & Design Discipline

**Trigger:** Activate only when building UI, web pages, dashboards, isometric illustrations, or 3D cutaways. Costs 0 tokens on backend/CLI/ops tasks.

## Execution Order
1. **Design Brief (`ai-design-skills.md`):** Clarify audience, primary user action, visual tone, and constraints before writing markup/CSS.
2. **Design Tokens (`stitch-skills.md`):** For multi-page UIs, lock tokens/typography/spacing in `DESIGN.md` (and use Stitch MCP if configured).
3. **Visual System (`ai-design-skills.md`):** Lock typography, spacing rhythm, constrained color palette, contrast (`>=4.5:1`), and purposeful motion.
4. **UI Anti-Slop (`../response-optimiser/slopmonster.md`):** Reject generic AI SaaS templates, fake metrics, and placeholder copy.
5. **Native-First (`../token-optimisation/ponytail.md`):** Use native HTML (`<dialog>`, `<details>`, `<input>`) and modern CSS (`grid`, `flex`, `:has()`, variables) before adding UI libraries.

## Specialized Visual Sub-Skills (Load Only When Requested)
- **Isometric interactive machines / explainers (`anatomy.md`):** Real physical objects with 4-tone shading, painter's order, and pure-model motion.
- **3D Three.js self-disassembling objects (`cutaway.md`):** Image-measured 3D cutaways with pure `render(t)`, beat cameras, and shader/Three.js safety rules.
