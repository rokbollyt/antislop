# Motion & Jelly Spring Physics

The signature feel is **jelly / squishy spring physics** — tactile, elastic, responsive, and never sluggish (inspired by Apple iOS 26 / Liquid Glass & Material 3 Expressive).

## 1. Core Motion Principles

1. **Interruptible & immediate:** Animations start on the very first frame of input and can reverse mid-flight. Never block user clicks waiting for an animation to finish.
2. **Squish on press, bounce on release:** Interactive controls compress slightly under pointer/key press and spring back with a soft overshoot.
3. **Organic morphing:** Active tab pills, toggles, and expanding widgets glide and stretch slightly as they move, then settle with jelly damping.
4. **No linear/robotic fades:** Avoid plain `transition: all 0.2s ease` for physical elements. Use spring physics or overshoot curves.

## 2. Concrete Physics Presets

### Framer Motion / Spring Engines (React, SwiftUI, Native)
- **Jelly Tap / Button Press:**
  - Press: `scale: 0.93`
  - Spring: `type: "spring", stiffness: 450, damping: 18, mass: 0.8`
- **Widget / Card / Modal Pop-in:**
  - From: `opacity: 0, scale: 0.92, y: 12` -> To: `opacity: 1, scale: 1, y: 0`
  - Spring: `type: "spring", stiffness: 360, damping: 22, mass: 0.9`
- **Pill Tab / Toggle Thumb Slide:**
  - Spring: `type: "spring", stiffness: 500, damping: 24, mass: 0.7`
- **Hover Lift (subtle):**
  - `scale: 1.02` or `y: -2px`
  - Spring: `stiffness: 400, damping: 20`

### Pure CSS Equivalents
When no JS spring library is used, use overshoot cubic-bezier curves:
```css
:root {
  --ease-jelly: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-jelly-soft: cubic-bezier(0.22, 1.35, 0.36, 1);
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
}

.jelly-btn {
  transition: transform 0.38s var(--ease-jelly), background-color 0.2s ease;
}
.jelly-btn:hover {
  transform: scale(1.03);
}
.jelly-btn:active {
  transform: scale(0.93);
  transition-duration: 0.1s;
}
```

### Desktop / ImGui / Custom Render Loops
Use a critically-underdamped spring integrator (`x`, `v`) per animated property:
- `stiffness = 380.0f`, `damping = 19.0f`
- Integrate with clamped `dt` (`min(dt, 0.033f)`) so frame drops never explode the spring.

## 3. What NOT to Animate
- Don't add slow 800ms+ intro animations that delay usability.
- Don't bounce text readability or scrollbars.
- Respect `prefers-reduced-motion: reduce` by falling back to crisp `120ms` opacity fades.
