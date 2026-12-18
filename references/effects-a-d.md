# Effects A–D

## A. Scroll-driven

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| A1 | **Fade/slide-up reveal** | CSS `animation-timeline: view()` or IntersectionObserver + class; Motion `whileInView` | Low | Show instantly | Section content; keep distance ≤24 px, 300–600 ms |
| A2 | **Staggered reveal** | GSAP `stagger` / Motion `staggerChildren` | Low | No stagger | Lists, cards; ≤8 items, 40–80 ms steps |
| A3 | **Parallax layers** | CSS scroll timeline on `transform: translateY`; GSAP ScrollTrigger `scrub` | Low–Med | Disable | Hero depth, editorial; subtle (≤20% speed difference) |
| A4 | **Pinned section / scrollytelling** | ScrollTrigger `pin: true` + timeline `scrub` | Med | Unpin, stack content | Product stories, step explanations |
| A5 | **Horizontal scroll section** | Pin + translateX of track by scroll | Med | Vertical stack | Galleries, timelines; give visual cue; avoid on long text |
| A6 | **Scroll progress bar** | CSS `animation-timeline: scroll()` scaleX | Low | Keep (not motion-heavy) | Articles, docs |
| A7 | **Image sequence scrub** (frame-by-frame product spin) | Canvas drawing preloaded frames by scroll progress | High (bandwidth) | Single image/video poster | Premium product launches; compress frames (WebP/AVIF), ≤150 frames |
| A8 | **Video scrub on scroll** | `video.currentTime` from scroll (all-keyframe encode) | Med–High | Poster image | Product/hardware storytelling |
| A9 | **Clip-path reveal / mask wipe** | Animate `clip-path: inset()/circle()` by scroll | Low–Med | Fully revealed | Section transitions, image reveals |
| A10 | **Zoom-through / scale-to-fullscreen** | Scale element from card to viewport while pinned | Med | Static full image | Hero to content transition |
| A11 | **Smooth scrolling** | Lenis (keeps native scroll) | Low | Disable smoothing | Animation-heavy sites only; never hijack scroll speed |
| A12 | **Sticky stacking cards** | `position: sticky` with incremental `top` | Low | Same (static) | Features, process steps |

## B. Typography

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| B1 | **Split-text reveal** (lines/words/chars rise) | GSAP SplitText (free) masks + stagger | Low–Med | Plain text | Headlines; keep text in DOM for SEO/a11y (`aria-label` on parent) |
| B2 | **Kinetic typography** | Timeline animating scale/position/weight | Med | Static | Hero statements, brand sites |
| B3 | **Variable-font axis animation** | Animate `font-variation-settings` (wght/wdth) | Low–Med | Static weight | Hover emphasis, playful brands |
| B4 | **Text scramble / decode** | JS swapping random glyphs to final text | Low | Final text | Tech/cyber brands; short strings only |
| B5 | **Typewriter** | CSS `steps()` width or JS | Low | Full text | Taglines; avoid for long copy |
| B6 | **Marquee / ticker** | CSS translateX loop with duplicated content | Low | Pause, static row | Logos, announcements; provide pause control (WCAG 2.2.2) |
| B7 | **Text on path / circular text** | SVG `textPath`, rotate | Low | No rotation | Badges, stamps |
| B8 | **Gradient/shine text** | `background-clip: text` + animated position | Low | Static gradient | Accents only; check contrast |
| B9 | **Scroll-scrubbed word highlight** | Words fade from dim to full by scroll | Low–Med | Full opacity | Manifesto/about sections |
| B10 | **Giant wordmark footer** | Oversized type, optional parallax | Low | Static | Brand sign-off |

## C. Cursor and pointer

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| C1 | **Custom cursor / follower** | Fixed element lerped to pointer via rAF | Low | Native cursor | Creative portfolios; never hide the native cursor on forms; disable on touch |
| C2 | **Magnetic button** | Translate button toward pointer within radius | Low | No pull | Primary CTAs, nav |
| C3 | **Cursor spotlight / reveal mask** | CSS radial-gradient mask at pointer vars | Low–Med | Full reveal | Dark hero, image reveals |
| C4 | **Liquid/fluid cursor distortion** | WebGL fluid sim or displacement shader | High | Static image | Signature hero only; pause offscreen |
| C5 | **Tilt / 3D card on pointer** | `perspective` + rotateX/Y from pointer | Low | No tilt | Product cards; ≤10° |
| C6 | **Pointer trail / particles** | Canvas particles | Med | None | Playful sites; cap particle count |
| C7 | **Hover image preview following cursor** | Floating image on list hover | Low–Med | Static thumbnail | Project lists, menus |

## D. Hover and micro-interactions

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| D1 | **Button press/scale feedback** | `:active { transform: scale(.97) }` | Low | Colour change only | All buttons |
| D2 | **Underline draw on hover** | `background-size` or scaleX pseudo-element | Low | Instant | Text links, nav |
| D3 | **Icon morph** (menu ↔ close) | SVG path/transform transitions | Low | Instant swap | Nav toggles |
| D4 | **Animated toggle/checkbox** | CSS transitions on thumb | Low | Instant | Settings, forms |
| D5 | **Like/heart burst** | Keyframes + small particles | Low | Colour fill | Social actions |
| D6 | **Skeleton shimmer** | Gradient sweep | Low | Static grey | Loading content |
| D7 | **Toast/notification** | Slide/fade in, auto-dismiss with pause on hover | Low | Fade only | Confirmations (Sonner etc.) |
| D8 | **Number count-up** | rAF tween on view | Low | Final number | Stats; use real numbers only |
| D9 | **Card hover lift** | translateY + shadow | Low | Shadow only | Clickable cards |
| D10 | **Copy-to-clipboard confirmation** | Icon swap + tooltip | Low | Same | Code snippets, referral links |
