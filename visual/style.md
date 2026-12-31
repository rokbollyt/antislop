# Visual Design & Layout System

## 1. Color Philosophy (Monochrome-First)

Default to a **deep monochrome dark theme** unless the user specifies light mode.

- **Canvas / Base:** Pure black `#000000` or deep obsidian `#09090B` / `#0B0B0D`.
- **Surface 1 (Cards / Containers):** `#111113` – `#141416`
- **Surface 2 (Elevated / Inputs / Hover):** `#1A1A1E` – `#1F1F24`
- **Borders / Hairlines:** `rgba(255, 255, 255, 0.06)` to `rgba(255, 255, 255, 0.10)` (never harsh grey lines).
- **Text Primary:** `#FFFFFF` or `#F5F5F7`
- **Text Secondary:** `rgba(255, 255, 255, 0.55)` – `#8E8E93`
- **Text Muted:** `rgba(255, 255, 255, 0.35)`
- **Primary Action:**
  - High-contrast **pure white pill** (`#FFFFFF` bg, `#000000` text) — *Dotify style*, OR
  - **Single clean Apple blue** (`#0A84FF` / `#007AFF`) — *Zipply / Apple style*.
- **Ambient / Dynamic Accent (Optional):**
  - Subtle, dark environmental tint derived from media/content (e.g., muted album-art glow behind lyrics, never neon).
  - Semantic red (`#FF453A`) only for destructive actions.

## 2. Geometry, Rounding & Surfaces

- **Generous, continuous rounding:**
  - Large cards / modals / widgets: `18px–24px` (prefer squircle feel where supported).
  - Nested cards / inputs: `12px–14px` (follow concentric radius rule: `inner_radius = outer_radius - padding`).
  - Buttons, toggles, segmented controls, floating navbars: **full pill** (`9999px`).
- **Apple Liquid Glass (for floating bars, pills, overlays):**
  - Translucent dark or light glass (`backdrop-filter: blur(20px) saturate(180%)`).
  - Crisp `1px` specular top/inner highlight (`inset 0 1px 0 rgba(255,255,255,0.18)`).
  - Floating pill tab bars and compact floating controls over content.
- **Material You / M3 Expressive Accents:**
  - Use organic/wavy dividers, expressive squiggly progress lines, or playful pill switches where they add personality without clutter.
  - Monochrome halftone / dot-matrix textures (Dotify style) are great for subtle background atmosphere instead of generic blurred blobs.

## 3. Layout & Widget Placement

- **Unusual, intentional widget layouts:**
  - Prefer **bento grids**, asymmetric splits (e.g., split-screen auth with full-bleed photography on one side, clean dark form on the other), and floating pill navigation over generic top-bar + 3-card templates.
  - Group related settings/items into clean rounded containers with subtle internal dividers (Apple Settings / Dotify Account style).
- **Left Sidebar & Vertical Sectioned Navigation:**
  - **Icons are mandatory** on every nav item (`16px–18px` crisp vector icon, `gap: 10px–12px` to label). Never render a plain text-only wall of links.
  - **Clear section separation:** Separate vertical groups with generous spacing (`20px–28px` between sections) plus a subtle muted section label (`11px–12px`, `rgba(255,255,255,0.38)`, `margin-bottom: 6px–8px`) or a soft hairline divider. Never cram sections together into one uniform list.
  - **Visual hierarchy:** Active item gets a distinct rounded pill/squircle fill (`#1C1C20` or `rgba(255,255,255,0.09)`) with pure white text & icon. Inactive items stay muted (`rgba(255,255,255,0.55)`).
  - **Breathing room:** Comfortable item height (`36px–40px`), `12px–14px` horizontal padding, and `12px–16px` outer padding inside the sidebar (or floating rounded sidebar container).
- **Whitespace balance:**
  - Give hero elements and main focus areas clean breathing room (Antigravity / Zipply).
  - Keep lists, tables, pricing, and settings **compact and scannable** — never leave giant empty voids around narrow content.

## 4. Icons

- Crisp vector icons only (`1.5px–2px` stroke, rounded caps/joins).
- Libraries: **SF Symbols** (Apple), **Lucide**, **Phosphor** (regular/duotone), **Tabler**.
- Match icon optical weight to adjacent text weight. Never mix filled and thin-outline icons randomly in the same bar.
