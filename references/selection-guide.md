# Selection guide

## Effect budget method

1. Write the page's single **feeling** and **message**.
2. Choose **1 signature** effect that expresses it (from A4, A7, A10, C4, F1–F5, G4–G5, E6…).
3. Choose **2–4 supporting** effects (reveals, transitions, hover states).
4. Apply **consistent micro-interactions** everywhere (D1, D2, D9, J1, J5).
5. Cost check: at most **one High-cost** effect per page; lazy-start it after LCP.
6. Write the reduced-motion version of each.

## Goal / industry decision table

| Site type | Good fits | Avoid |
|---|---|---|
| Small local business (restaurant, salon, contractor) | A1 reveals, H2 before/after, I6 gallery, D micro-interactions, E1 | Heavy WebGL, preloaders, scroll hijack |
| SaaS / startup | A4 pinned feature story, K6 pricing toggle, E2, D-series, G3 grid spotlight | Default purple gradients, fake count-ups |
| Luxury / fashion / real estate | A3 parallax, H1, A9 clip reveals, E3 curtains, F4/F7 for property | Busy cursors, confetti |
| Creative agency / portfolio | C1–C4, B1–B2, E3, H6, I8 | Too many signature effects at once |
| E-commerce | F1 3D viewer, H3 swap, K7 hotspots, J2 optimistic cart | Effects that delay add-to-cart or LCP |
| Construction / engineering | F3 exploded view, H2 progress before/after, K4 timeline, K3 project map | Cartoonish particles |
| Games / entertainment | Video backgrounds G6, F2 3D hero, B2 kinetic type, J7 celebrations | Long blocking preloaders |
| Docs / content | A6 progress bar, I1 header, E1 | Scroll-jacking, parallax on text |
| Arabic/bilingual brands | Mirror directional motion in RTL; B1 by words (not chars) for Arabic | Char-split Arabic (breaks letter joining) |

## Anti-patterns

Scroll-jacking (changing scroll speed/direction) · animations longer than ~600 ms on UI elements ·
animating layout properties · effects that hide content until JS runs (SEO and no-JS users) ·
autoplaying carousels/video without pause · custom cursor that hides the real cursor · more than
one simultaneous attention-grabbing motion · decorative motion on every element.
