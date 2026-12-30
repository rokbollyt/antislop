# Anti-Slop Ban-List

These patterns are **strictly forbidden** unless the user explicitly requests them.

## 1. Invented / Fake UI Chrome
- **No `LIVE` / `ONLINE` / `ACTIVE` pills** with pulsing green/red dots.
- **No invented version numbers** (`v1.0.0`, `v2.4-beta`, `Build 420`) that the user did not provide.
- **No fake product branding** or invented subtitles/slogans for a tool the user is building.
- **No placeholder hype copy** ("Supercharge your workflow", "Next-gen AI powered...", "Unlock the power of..."). Use direct, real labels.

## 2. Generic AI-Slop Visuals
- **No purple/violet/indigo-to-cyan gradients** on backgrounds, text, or buttons.
- **No heavy glowing `box-shadow` auras** around every card or button.
- **No muddy glassmorphism** (low-contrast grey text over blurry rainbow blobs). If using glass, use crisp Apple Liquid Glass physics: high contrast, clean specular rim, clear readability.
- **No raw emoji (`🚀`, `🔥`, `⚡`, `⚙️`) as UI icons.** Always use clean, consistent vector icons (SF Symbols, Lucide, Phosphor, Tabler, or custom SVG with uniform stroke width).
- **No lazy unstyled Inter/Roboto defaults** with flat hierarchy and identical font weights everywhere.

## 3. Layout & Density Anti-Patterns
- **No empty desert voids.** Whitespace must frame content intentionally, not leave huge dead zones (bad: sparse feed floating in 80% empty black screen; good: balanced framing with purposeful density).
- **No copy-paste 3-column feature grids** with identical icon-title-paragraph cards when a bento grid, asymmetric widget layout, or compact list fits better.
- **No nested boxes inside boxes inside boxes** with heavy borders. Use surface tone elevation (`#000` -> `#0E0E10` -> `#18181B`) and subtle `1px` hairlines (`rgba(255,255,255,0.06)`).

## 4. Dead Interaction Anti-Patterns
- **No static buttons** that only change background color linearly on hover.
- **No `ease` / `linear` robotic transitions** on UI widgets.
- **No silent, lifeless interfaces** when building interactive apps — pair key UI actions with subtle, pleasant sound feedback.
