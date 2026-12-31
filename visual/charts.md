# Visual Charts & Data Visualization

Charts and graphs must match the monochrome, minimal, high-craft aesthetic (Zipply wave/curve style) — never default Chart.js/Excel/Matplotlib clutter.

## 1. Visual Rules

- **Smooth, organic curves:** Use monotone / cubic spline interpolation (`tension` / `monotoneX`), never jagged sharp zigzags unless showing raw discrete step data.
- **Zero chart clutter:**
  - **No heavy gridlines.** Remove vertical gridlines completely; horizontal gridlines either removed or ultra-faint (`rgba(255,255,255,0.04)`, dashed).
  - **No box borders** around the plot area.
  - **Minimal axis labels:** Muted text (`11px–12px`, `rgba(255,255,255,0.38)`, `tabular-nums`), only key ticks (start, mid, end — never cramped overlapping labels).
- **Color & Fill:**
  - Crisp `1.5px–2px` stroke in pure white (`#FFFFFF`) or a single restrained accent (Apple blue `#0A84FF`, emerald `#30D158`, warm amber `#FF9F0A`).
  - Subtle vertical area gradient under the curve: `20–25%` opacity at the line fading smoothly to `0%` transparent at the baseline (Zipply card wave feel).
- **Interactive Hover & Tooltips:**
  - Vertical hairline crosshair (`1px`, `rgba(255,255,255,0.12)`) + glowing/crisp active dot on the curve.
  - Floating dark glass tooltip (`border-radius: 12px`, `backdrop-filter: blur(16px)`, `1px solid rgba(255,255,255,0.08)`) with `tabular-nums` values.
- **Motion:**
  - Smooth spring transition when switching timeframes or filtering data; subtle draw-in on mount.

## 2. Recommended Libraries (Configured Cleanly)
- **Web / React:** `Recharts`, `ECharts`, `Lightweight Charts` (for financial/time-series), or custom SVG paths with Framer Motion.
- **Desktop / Native:** Custom antialiasing spline path + shader/gradient fill; never raw unstyled default plots.
