# Cutaway — Three.js 3D Self-Disassembling Objects

Adapted from `Nyxera0x/cutaway`. **Trigger:** Turning a reference image into an interactive 3D Three.js object/machine/creature that takes itself apart.

## Method
1. **Measure the picture first:** Extract proportions (height, limb/head ratios) and dark-pixel share; write a 10–12 line visual checklist *before* coding. Never build from imagination alone.
2. **Modular scene split:** Separate `body` (named part groups with anchors), `parts` (materials/helpers), `stage` (lights/backdrop), and `tour` (timeline/cameras).
3. **Pure `render(t)` contract:** Deterministic seeded RNG at setup; no `Math.random()`, `Date`, or mutable frame-to-frame state inside `render(t)`.
4. **Visual density:** Break outer shells into curved plates with gaps over dense internal gears/servos/coils. One accent color marks what is moving right now; give every beat its own camera angle.
5. **Review before filming:** Inspect still frames at round 2 with the user before rendering full video/animation; verify parts reassemble cleanly without clipping.

## Three.js Traps to Avoid
- Read/write HDR `MeshBasicMaterial` glow colors at unit peak (values >1 break `getHSL`).
- Retint vertex `color` attributes and any color rewritten per frame.
- Avoid `smoothstep(a, b, x)` with `a > b` (returns `0` on Windows ANGLE/D3D); write `1.0 - smoothstep(b, a, x)`.
- Clamp every `pow()` base in custom shaders to prevent a single `NaN` pixel from blacking out bloom.
