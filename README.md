# Web Effects Atlas

**About 75 named web design effects — scroll, type, cursor, hover, transitions, 3D, shaders, media, navigation, loading and data storytelling — with build method, cost, reduced-motion fallback, and when and where to use each.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Web design). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Browser support is dated (December 2026) in `references/platform-status-volatile.md`.

## What's inside

```
web-effects-atlas/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/effects-a-d.md` | Effects A–D |
| `references/effects-e-h.md` | Effects E–H |
| `references/effects-i-k.md` | Effects I–K |
| `references/perf-a11y-rtl.md` | Performance, accessibility and RTL |
| `references/platform-status-volatile.md` | Platform status — VOLATILE (last verified December 2026; check caniuse.com / MDN) |
| `references/selection-guide.md` | Selection guide |
| `references/sources.md` | Sources |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/web-effects-atlas ~/.claude/skills/web-effects-atlas
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/web-effects-atlas .claude/skills/web-effects-atlas
```

**Claude.ai / Claude desktop app**: download [`dist/web-effects-atlas.skill`](dist/web-effects-atlas.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> What's the effect called where the image follows the cursor over a list?

> Which effects suit a restaurant site vs a SaaS launch?

> Build a pinned horizontal scroll section with GSAP.

> Do a view transition from product card to product page.

> Make this hero feel alive without hurting LCP.

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
