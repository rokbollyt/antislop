# Typography

Typography carries 60% of the "not-slop" feel. Every interface must have clear visual hierarchy, clean Cyrillic & Latin rendering, and intentional letter-spacing.

## 1. Recommended Font Stacks

Choose one primary family per project (all have strong Cyrillic + Latin support):

- **Apple / Clean Neo-Grotesque (Default):**
  - `-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "Onest", sans-serif`
- **Modern Friendly Geometric (Dotify / Zipply vibe):**
  - `"Onest"`, `"Golos Text"`, `"Plus Jakarta Sans"`, `"Manrope"`
- **Android / Material Expressive vibe:**
  - `"Google Sans"`, `"Rubik"`, `"Nunito Sans"`, `"Onest"`
- **Monospace (only for code, hashes, hotkeys, raw metrics):**
  - `"JetBrains Mono"`, `"Geist Mono"`, `"SF Mono", monospace`

> Always load weights `400`, `500`, `600`, `700` when using web fonts so headings don't get fake browser bolding.

## 2. Hierarchy & Tracking

- **Display / Hero Headings (`32px–56px`):**
  - Weight: `600` or `700`
  - Letter-spacing: tight (`-0.03em` to `-0.04em`)
  - Line-height: `1.05` – `1.15`
- **Section Headings (`20px–28px`):**
  - Weight: `600`
  - Letter-spacing: `-0.02em`
  - Line-height: `1.2`
- **Body / UI Labels (`14px–16px`):**
  - Weight: `400` (body) / `500` (interactive labels, buttons, nav)
  - Letter-spacing: `-0.01em` or `0`
  - Line-height: `1.45` – `1.5`
- **Captions / Meta (`12px–13px`):**
  - Weight: `400` – `500`
  - Color: secondary/muted (`rgba(255,255,255,0.5)`)

## 3. Numeric & Data Rules

- Always apply `font-variant-numeric: tabular-nums` on prices, timers, counters, and tables so numbers don't jitter when updating.
- Align numeric columns right; align text columns left.
- Never use ALL CAPS for long sentences. Use uppercase sparingly for tiny micro-labels (`11px`, `letter-spacing: 0.06em`, `font-weight: 600`).
