# Performance, accessibility and RTL

## Performance rules

- Compositor-only properties: `transform`, `opacity` (and `filter`/`clip-path` with care).
- Use `will-change` only just before and during an animation; remove after.
- One rAF loop; read layout then write (avoid thrashing); throttle pointer handlers via rAF.
- Pause offscreen work (IntersectionObserver), stop WebGL render loops when idle/hidden
  (`document.visibilityState`).
- Cap device pixel ratio for WebGL (`renderer.setPixelRatio(Math.min(devicePixelRatio, 2))`).
- Lazy-load heavy libraries and 3D assets after LCP; poster images as LCP candidates.
- Test on a mid-range Android phone with CPU throttling; target 60 fps and INP < 200 ms.

## Accessibility (WCAG 2.2)

- **2.3.3 Animation from Interactions (AAA, but good practice)** and `prefers-reduced-motion`:
  disable parallax, scroll scrubbing, large movement; keep fades.
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important;
    transition-duration: .01ms !important; scroll-behavior: auto !important; }
}
```
  (Prefer opting into motion with `@media (prefers-reduced-motion: no-preference)` for new code.)
- **2.2.2 Pause, Stop, Hide**: anything moving > 5 s (marquees, carousels, video) needs a pause control.
- **2.3.1 Three Flashes**: no flashing > 3 times per second.
- Content must exist without animation (split text keeps an accessible label; reveals don't leave
  content invisible if JS fails).
- Pointer effects need keyboard/touch equivalents; focus states remain visible during transitions.

## Arabic / RTL

- Set `dir="rtl"` and use logical properties (`margin-inline-start`, `inset-inline-end`).
- Mirror directional motion (slide-in from the right in RTL; progress bars fill right-to-left;
  carousels advance leftwards). Don't mirror logos, media controls' play icon, or numbers.
- Never split Arabic text into characters (breaks contextual letter shapes); split by words or lines.
- Arabic text needs larger line-height; avoid letter-spacing on Arabic.
- Test variable fonts and text effects with real Arabic copy.
