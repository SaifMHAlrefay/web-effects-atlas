# Effects I–K

## I. Layout and navigation

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| I1 | **Hide-on-scroll header** | Track scroll direction; translateY | Low | Always visible | Content sites |
| I2 | **Mega-menu with animated panels** | Height/opacity with grid-template-rows trick | Low | Instant | Large catalogues |
| I3 | **Full-screen menu overlay** | Clip-path/scale reveal + staggered links | Low–Med | Fade | Portfolio, brand |
| I4 | **Tabs with sliding indicator** | Animate indicator transform (or anchor positioning) | Low | Instant | Pricing, features |
| I5 | **Accordion with smooth height** | `interpolate-size: allow-keywords` / grid rows / `<details>` | Low | Instant | FAQs |
| I6 | **Carousel / slider** | CSS scroll-snap + buttons; Embla | Low | Same, no autoplay | Testimonials, products; never autoplay without pause |
| I7 | **Infinite logo strip** | Marquee (B6) | Low | Static grid | Social proof |
| I8 | **Drag-to-explore canvas** | Pointer drag + inertia | Med | Grid view | Creative archives |
| I9 | **Bento grid layout** | CSS grid spans | Low | Same | Feature overviews |

## J. Loading and feedback

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| J1 | **Skeleton screens** | Placeholder shapes matching layout | Low | No shimmer | Data-loaded views |
| J2 | **Optimistic UI** | Update UI before server confirm, rollback on error | Low | Same | Likes, todos, carts |
| J3 | **Progress indicator for multi-step** | Stepper with animated fill | Low | Static fill | Checkout, onboarding |
| J4 | **Branded preloader** | Logo animation while critical assets load | Med | Skip | Only when assets truly must load first |
| J5 | **Form success animation** | Checkmark draw (SVG stroke-dashoffset) | Low | Static check | Submissions |
| J6 | **Pull-to-refresh / swipe actions** | Gesture libraries | Med | Buttons | Mobile web apps |
| J7 | **Confetti / celebration** | canvas-confetti | Low | None | Milestones; rarely |

## K. Data and storytelling

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| K1 | **Animated chart draw-in** | D3/Recharts transitions, SVG stroke | Low | Static chart | Reports, dashboards |
| K2 | **Scroll-driven data story** | Pinned chart updated per step (Scrollama/ScrollTrigger) | Med | Stacked static charts | Explainers, journalism |
| K3 | **Interactive map story** | MapLibre/Mapbox fly-to per step | Med–High | Static maps | Logistics, travel, real estate |
| K4 | **Timeline with progress** | Vertical line filling on scroll | Low | Static | Company history, process |
| K5 | **Live counters / tickers** | Polling/WebSocket + count-up | Low | Static updates | Dashboards (real data only) |
| K6 | **Comparison slider/toggle** | Toggle animating values | Low | Instant | Pricing monthly/yearly |
| K7 | **Annotated product hotspots** | Positioned buttons with popovers | Low | Same | Product pages, 3D viewers |
