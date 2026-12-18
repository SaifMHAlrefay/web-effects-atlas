# Platform status — VOLATILE (last verified December 2026; check caniuse.com / MDN)

| Feature | Status | Notes |
|---|---|---|
| CSS scroll-driven animations (`animation-timeline: scroll()/view()`) | Chromium since 115; Safari 26; Firefox behind a flag in some versions — verify | Progressive enhancement: wrap in `@supports (animation-timeline: view())` |
| View Transitions (same-document) | Baseline newly available (Chromium, Safari 18, Firefox 144) | `document.startViewTransition()` |
| Cross-document View Transitions | Chromium 126+, Safari 18.2+; Firefox — check | `@view-transition { navigation: auto; }` |
| CSS anchor positioning | Chromium 125+; Safari 26; Firefox — check | Tooltips, tab indicators |
| `interpolate-size` / `calc-size()` | Chromium; others — check | Animate to `height: auto` |
| `@starting-style` | Baseline 2024 | Entry animations from `display: none` |
| Popover API, `<dialog>` | Baseline | Native overlays with focus handling |
| Scroll-snap | Baseline | Carousels |
| WebGPU | Chrome/Edge; Safari 26; Firefox (Windows) — check | three.js `WebGPURenderer` falls back to WebGL2 |

## Libraries

- **GSAP**: all plugins (ScrollTrigger, SplitText, MorphSVG, ScrollSmoother, etc.) free including
  commercial use since **30 Apr 2025** (GSAP 3.13, after Webflow acquisition) — check licence
  terms (it is not an open-source licence; some restrictions vs competing builders).
- **Motion** (formerly Framer Motion): MIT; React, vanilla JS, Vue.
- **Lenis**: MIT smooth scroll.
- **three.js / React Three Fiber / drei**: MIT.
- **Spline, Rive, Lottie**: runtimes with their own licences/bundle sizes.
