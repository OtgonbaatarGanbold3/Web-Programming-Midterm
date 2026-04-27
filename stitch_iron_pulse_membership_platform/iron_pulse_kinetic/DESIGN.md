# Design System Strategy: Kinetic Industrialism

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"Kinetic Industrialism."** 

This is not just a dark-mode gym app; it is a high-performance engine. We move away from the "standard" SaaS layout by embracing a sophisticated, editorial approach that mirrors the grit and precision of a premium strength-training facility. We achieve this through **Intentional Asymmetry** (disrupting the grid to create a sense of movement), **Layered Depth**, and **Aggressive Contrast**. 

The goal is to make the user feel the energy of the "Iron Pulse" before they even step into the gym. We break the "template" look by using oversized typography that bleeds off-canvas and overlapping containers that create a tactile, multi-dimensional environment.

---

## 2. Colors: High-Voltage Neutrals
Our palette is anchored in deep, "obsidian" tones, allowing the primary electric lime to function as a source of light and energy rather than just a color.

### Core Tokens
- **Background:** `#0e0e0e` (The base "void" for all layouts)
- **Primary:** `#f3ffca` / **Primary Container:** `#cafd00` (The "Electric Lime" pulse)
- **Surface Hierarchy:**
  - `surface-container-lowest`: `#000000` (Recessed areas, deep inputs)
  - `surface-container-low`: `#131313` (Standard sectioning)
  - `surface-container-highest`: `#262626` (Elevated interactive cards)

### The "No-Line" Rule
Prohibit 1px solid borders for sectioning. Structural boundaries must be defined through background color shifts. A section using `surface-container-low` should sit directly against the `background` to create a natural edge. 

### Signature Textures & Glass
- **The "Pulse" Gradient:** Use a linear gradient (135°) from `primary` to `primary-container` for main CTAs to add a "liquid-neon" feel.
- **Glassmorphism:** For floating navigation or modal overlays, use `surface` at 60% opacity with a `24px` backdrop-blur. This ensures the high-energy background content remains visible but diffused, maintaining the "Iron Pulse" atmosphere.

---

## 3. Typography: Industrial Authority
We pair the aggressive, geometric structure of **Space Grotesk** with the ergonomic clarity of **Manrope**.

- **Display (Space Grotesk):** Large-scale headers (`display-lg`: 3.5rem) should use tight letter-spacing (-0.02em) to mimic industrial signage. Don’t be afraid to let Display text overlap with image containers.
- **Headlines (Space Grotesk):** Used for section titles. These are the "voice" of the brand—authoritative and unyielding.
- **Body & Labels (Manrope):** All functional text uses Manrope. Its slightly wider apertures ensure readability against dark backgrounds, preventing "light bleed" (halation) from the white text.

---

## 4. Elevation & Depth: Tonal Stacking
In a dark-mode system, traditional shadows are often invisible. We use **Tonal Layering** to create hierarchy.

- **The Layering Principle:** Depth is achieved by stacking surface-container tiers. Place a `surface-container-highest` card on a `surface-container-low` background to create a crisp, "machined" lift.
- **Ambient Shadows:** When a floating effect is required (e.g., a membership QR code), use a diffused shadow: `box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6)`. The shadow color must never be grey; it must be a deep black to maintain the obsidian aesthetic.
- **The "Neon Glow" Fallback:** In place of borders, use a 1px "Ghost Border" using `outline-variant` at 15% opacity. For active states, this border "ignites" into a `primary` glow (using `box-shadow: 0 0 8px #cafd00`).

---

## 5. Components: Precision Engineered

### Buttons
- **Primary (The Pulse):** `primary-container` background with `on-primary-container` text. Apply a subtle inner glow (top-down) to give it a 3D, tactile "button" feel.
- **Secondary (The Industrial):** Transparent background with a `primary` "Ghost Border" (20% opacity). On hover, the border becomes 100% opaque.

### Form Inputs
- **State Architecture:** Inputs use `surface-container-lowest` as a base.
- **Focus State:** The input border transitions to `primary` (#CCFF00) with a 4px soft outer glow. This is the "Neon Focus" state requested, signaling high energy and attention.

### Membership Cards
- **Design:** Forbid the use of divider lines. Separate the "Membership Tier" from the "Price" using vertical white space and a `title-lg` vs `display-sm` typographic contrast.
- **Treatment:** Use a diagonal background split between `surface-variant` and `surface-container-highest` to create a sense of motion.

### The "Performance" List
- Standard list items must avoid dividers. Use a `surface-container-low` background on hover to highlight the selection. Leading elements (icons) should always use the `primary` color to draw the eye.

---

## 6. Do’s and Don’ts

### Do:
- **Embrace Asymmetry:** Offset images and text blocks. If a header is left-aligned, try right-aligning the subtext to create "Visual Tension."
- **Use "Electric" Accents:** Reserve `#CCFF00` for interactive elements and data-viz highlights only.
- **Maintain High Contrast:** Ensure all body text on the charcoal background meets WCAG AA standards. Use `on-surface-variant` for secondary info to keep the hierarchy clear.

### Don’t:
- **Don’t use 100% White:** For large blocks of body text, use `on-surface-variant` (#adaaaa) to reduce eye strain in dark mode.
- **Don’t use Standard Grids:** Avoid perfectly symmetrical 3-column layouts. Try a 2/3 or 1/3 split to maintain the high-end editorial feel.
- **Don’t use Rounded Corners for Everything:** While the scale allows for `lg` (0.5rem), use `none` or `sm` for primary hero elements to keep the "Industrial" edge sharp and aggressive.