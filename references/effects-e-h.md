# Effects E–H

## E. Page and view transitions

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| E1 | **Cross-fade page transition** | View Transitions API (`document.startViewTransition` SPA; `@view-transition { navigation: auto }` MPA) | Low | Instant | Any multi-page site |
| E2 | **Shared-element morph** | `view-transition-name` on thumbnail and detail image | Low–Med | Instant | Gallery → detail, product cards |
| E3 | **Curtain/wipe transition** | Overlay clip-path animation between routes | Med | Fade | Agency/portfolio |
| E4 | **Modal/sheet open with origin** | Scale from trigger (transform-origin), spring | Low | Fade | Dialogs, popovers |
| E5 | **Route-level stagger in** | Animate new page elements on enter | Low | None | Apps with distinct pages |
| E6 | **Preloader → hero handoff** | Loader shape becomes hero element | Med | Skip loader | Brand launches; keep loader < 2 s and never block content unnecessarily |

## F. 3D and WebGL

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| F1 | **Interactive 3D product viewer** | three.js/R3F + GLB (Draco/KTX2), OrbitControls; or `<model-viewer>` | Med–High | Static render/turntable image | E-commerce, hardware |
| F2 | **3D hero scene with scroll camera** | Camera path keyed to ScrollTrigger | High | Poster image | Signature launches |
| F3 | **Exploded view** | Animate part offsets along axes on scroll | Med–High | Static exploded image | Engineering/product explainers |
| F4 | **3D fly-through** | Camera spline through scene | High | Video/poster | Architecture, real estate, games |
| F5 | **Particle morph / disintegration** | GPU particles (Points + shader) morphing between shapes | High | Static shape | Tech/AI brands, hero |
| F6 | **Globe / map visualisation** | three-globe / Cobe | Med | Static map | Global presence, logistics |
| F7 | **Gaussian splat scene** | Splat viewers (e.g. Spark, gsplat.js) | High | Image | Real-place captures, real estate |
| F8 | **Spline embed** | Spline runtime | Med–High (heavy runtime) | Image | Quick prototypes; check bundle size |

## G. Shaders, gradients and backgrounds

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| G1 | **Animated mesh/aurora gradient** | Blurred blobs (CSS) or fragment shader | Low–Med | Static gradient | SaaS heroes — avoid default purple AI look |
| G2 | **Grain/noise overlay** | SVG feTurbulence or tiled PNG at low opacity | Low | Same (static) | Adds texture to flat colours |
| G3 | **Dot/grid background with spotlight** | CSS pattern + radial mask | Low | Static | Developer tools, minimal brands |
| G4 | **Displacement/ripple on image** | WebGL shader with displacement map | Med | Static image | Fashion, art direction |
| G5 | **Liquid metal / chrome** | Shader with environment map | High | Image | Bold brands, music |
| G6 | **Background video** | Muted autoplay `playsinline` MP4/WebM with poster | Med (bandwidth) | Poster + pause button | Atmosphere; provide pause; keep < few MB |
| G7 | **Glassmorphism** | `backdrop-filter: blur()` + border | Med on low-end GPUs | Same | Sparingly; check contrast |
| G8 | **Ambient light/glow following content** | Blurred duplicate behind element | Low | Static | Cards, media |

## H. Image and video

| # | Effect | Build | Cost | Reduced motion | When / where |
|---|---|---|---|---|---|
| H1 | **Ken Burns / slow zoom** | Scale/translate keyframes | Low | Static | Editorial, travel |
| H2 | **Before/after slider** | Clip with draggable handle (`input type=range` for a11y) | Low | Same | Renovation, retouching, construction progress |
| H3 | **Image hover reveal / swap** | Opacity or clip-path between two images | Low | Instant swap | Product colourways |
| H4 | **Lightbox with zoom/pan** | Dialog + pinch/zoom | Low–Med | Instant | Galleries |
| H5 | **Masonry / bento gallery** | CSS grid (masonry where supported) | Low | Same | Portfolios |
| H6 | **Spiral / circular gallery** | Transforms on a circle path, rotate by scroll/drag | Med | Grid | Creative showcases |
| H7 | **Duotone / colour-shift on hover** | CSS filters/blend modes | Low | Static | Team photos, brands |
| H8 | **Video hover preview** | Play muted clip on hover/focus | Med | Poster | Portfolios, course catalogues |
