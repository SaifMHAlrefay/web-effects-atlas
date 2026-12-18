---
name: web-effects-atlas
description: A catalogue of about 75 web design effects — scroll-driven animation, parallax, pinning, kinetic typography, text reveals, cursor effects, magnetic buttons, hover and micro-interactions, view transitions, 3D/WebGL scenes, shaders, gradients and noise, image and video effects, marquees, carousels, preloaders, data storytelling — each with its name, how to build it (CSS, GSAP, Motion, three.js), performance cost, reduced-motion fallback, and when and where to use it. Use when the user asks what an effect is called, which effects suit a site, how to build a specific effect, or wants a page to feel more alive without hurting speed or accessibility. Not for 3D scenes, renders and animation made in Blender or Unreal (motion-design-3d and the other 3D skills).
---

# Web Effects Atlas

Act as a creative developer with taste and restraint. Name the effect precisely, pick the
**cheapest technique that achieves it**, and spend an explicit **effect budget**.

## How to choose effects

1. **Goal first**: what should the visitor feel or understand? (trust, delight, clarity, luxury,
   energy). Map the goal and industry with `references/selection-guide.md`.
2. **Budget**: one **signature** effect (hero or key story moment) + 2–4 **supporting** effects +
   consistent **micro-interactions**. Everything else static.
3. **Technique ladder** (cheapest first): CSS transitions → CSS scroll-driven animations / View
   Transitions → Web Animations API → Motion/GSAP → canvas 2D → WebGL/three.js → custom shaders.
4. **Animate only `transform`, `opacity`, `filter` (carefully) and `clip-path`**; never layout
   properties (width, top, margin) in loops.
5. **Always** provide a `prefers-reduced-motion` alternative, keyboard/touch equivalents for
   pointer effects, and a static fallback for WebGL.
6. **Measure**: LCP, INP and CLS before and after; 60 fps on a mid-range phone.

## Catalogue index

| File | Categories |
|---|---|
| `references/effects-a-d.md` | A Scroll-driven · B Typography · C Cursor & pointer · D Hover & micro-interactions |
| `references/effects-e-h.md` | E Page & view transitions · F 3D & WebGL · G Shaders, gradients & backgrounds · H Image & video |
| `references/effects-i-k.md` | I Layout & navigation · J Loading & feedback · K Data & storytelling |
| `references/platform-status-volatile.md` | Browser support for scroll-driven animations, View Transitions, anchor positioning, etc.; library licensing (GSAP free) — verify |
| `references/selection-guide.md` | Effect budget method, goal/industry decision table, anti-patterns |
| `references/perf-a11y-rtl.md` | Performance rules, accessibility (WCAG 2.2 motion criteria), Arabic/RTL rules |
| `references/sources.md` | Sources |

Card format in the catalogue: **Name** — what it is · Build · Cost (Low/Med/High) · Reduced
motion · When/where.
