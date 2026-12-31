# ANTISLOP — Design, Motion & Audio System (v0.1-alpha)

> Entry point for AI sessions. Read this file first, then load the relevant module(s) for the current task.

## Core Mandate

Build interfaces that feel **tactile, intentional, and alive** — never generic AI templates.
Every interactive surface combines:
1. **Clean monochrome-first visual craft** (`visual/style.md`)
2. **Sharp, readable typography with proper Cyrillic & Latin support** (`typography/fonts.md`)
3. **Jelly / spring-physics motion** (`motion/jelly-springs.md`)
4. **Subtle, tactile UI sound feedback** (`audio/ui-sounds.md`)

## Non-Negotiable Rules (Always Active)

1. **Zero invented UI junk.** Never add `LIVE` badges with pulsing dots, invented version numbers (`v2.4.0`), fake `"System Online"` indicators, fake metrics, or made-up product names/taglines the user didn't ask for.
2. **Zero AI-slop aesthetics.** No purple-to-cyan gradients, no neon glow on every card, no generic SaaS hero templates, no raw emoji as UI icons.
3. **No dead controls.** Buttons, toggles, tabs, and widgets must have tactile press/hover states, jelly spring motion, and subtle UI sound feedback (unless the platform/user explicitly disables audio).
4. **Intentional whitespace.** Generous breathing room where it frames focus (like Antigravity / Zipply / Dotify), never empty desert voids that waste screen space.
5. **Stack-agnostic.** Apply these principles whether building Web (HTML/CSS/React/Vue), Desktop (Electron/Tauri/WPF/SwiftUI), Mobile, or Game/Overlay UI (ImGui/Canvas).

## Module Index

Read the modules relevant to the task:

| Module | Path | When to read |
| :--- | :--- | :--- |
| Hard Ban-List | `core/anti-slop.md` | Always |
| Visual & Layout | `visual/style.md` | Any UI, layout, sidebars, theming, widgets, icons |
| Charts & Graphs | `visual/charts.md` | Any graphs, sparklines, metrics, data visualization |
| Typography | `typography/fonts.md` | Any text, headings, data tables, Cyrillic/Latin UI |
| Motion & Springs | `motion/jelly-springs.md` | Any animation, transition, hover/press, widget movement |
| UI Audio & SFX | `audio/ui-sounds.md` | Any interactive app, web UI, desktop tool, game UI |
| Taste References | `references/README.md` | When calibrating visual direction or widget layout |

## Pre-Ship Checklist

Before finishing any UI task, verify:
- [ ] No fake `LIVE` dots, invented version numbers, or unrequested status badges.
- [ ] Monochrome dark base with clean surface elevation (or requested theme) + at most 1 deliberate accent.
- [ ] Consistent rounded geometry (squircles/pills), crisp vector icons (zero emoji icons).
- [ ] Expressive typography with tight heading tracking and `tabular-nums` for numbers.
- [ ] Jelly/spring animations on interactive elements (press squish + soft overshoot).
- [ ] Subtle tactile UI sounds wired to key interactions (clicks, toggles, tabs, open/close).
