# The Design System: Editorial Indulgence

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Curated Confection."** 

This is not a standard utility-first interface; it is a digital editorial experience that treats dessert as fine art. We are moving away from the "app-like" rigid grid and toward a layout that feels like a high-end lifestyle magazine. The system thrives on **intentional asymmetry**, where large-scale Noto Serif typography overlaps high-resolution photography, and white space is used as a luxury commodity rather than a gap to be filled. 

The aesthetic avoids the "cheapness" often associated with pastel palettes by anchoring light pinks (`primary_fixed`) and blues (`secondary_fixed`) against a sophisticated, warm cream base (`surface`) and deep, desaturated tones (`on_surface`).

---

## 2. Colors & Surface Philosophy
The palette uses a sophisticated interplay of tonal warmth and cool accents.

### The "No-Line" Rule
To maintain a premium, editorial feel, **1px solid borders for sectioning are strictly prohibited.** Boundaries between content blocks must be defined through:
- **Tonal Shifts:** Transitioning from `surface` to `surface_container_low`.
- **Negative Space:** Using generous margins to define the end of one thought and the beginning of another.
- **Imagery:** Using full-bleed photography to break up textual sections.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers, like heavy-stock paper or frosted glass.
- **Base Layer:** Use `surface` (#fcf9f4) for the main page background.
- **Content Blocks:** Use `surface_container_low` (#f6f3ee) for large section backgrounds to create soft separation.
- **Nesting:** Place `surface_container_lowest` (#ffffff) cards inside a `surface_container` (#f0ede9) section to provide a "lifted" feel without using a single shadow.

### The "Glass & Gradient" Rule
Flat color can feel clinical. To inject "soul" into the UI:
- **Glassmorphism:** For floating navigation or modal overlays, use `surface` at 70% opacity with a `backdrop-blur` of 20px. 
- **Signature Gradients:** For Hero backgrounds or Primary CTAs, use a subtle radial gradient from `primary_container` (#f2c1d1) to `primary` (#7a5461) at a very low opacity to create a velvet-like texture.

---

## 3. Typography
Typography is the voice of this system. We use a high-contrast scale to emphasize the "Editorial" nature of the cafe.

- **Display & Headlines (Noto Serif):** These are the "hero" elements. Use `display-lg` for product names and `headline-lg` for section introductions. The serif adds a sense of heritage and indulgence.
- **Body & Titles (Manrope):** Use Manrope for all functional text. It is modern, clean, and provides a neutral counterpoint to the decorative serif. 
- **Hierarchy through Scale:** Do not be afraid of the gap between `display-lg` (3.5rem) and `body-md` (0.875rem). This high contrast is what creates the "high-end" look.
- **Letter Spacing:** For `label-md` and `label-sm`, increase letter-spacing to 0.05rem to give a "luxury brand" feel to smaller metadata.

---

## 4. Elevation & Depth
Depth is achieved through "Tonal Layering" rather than structural shadows.

- **Layering Principle:** Instead of a drop shadow, place a `surface_container_highest` element behind a `surface_container_lowest` element. The contrast in the hex codes provides all the "elevation" needed for a sophisticated UI.
- **Ambient Shadows:** If a floating element (like a "Book a Table" FAB) requires a shadow, use a blur of 32px with 6% opacity, using the `on_surface` (#1c1c19) color. It should look like a soft glow, not a dark smudge.
- **The "Ghost Border" Fallback:** If accessibility requires a container boundary, use `outline_variant` (#d3c2c6) at 20% opacity. This creates a "suggestion" of a line that disappears into the background.
- **Depth through Motion:** When items are hovered, do not move them; instead, transition the background from `surface_container_low` to `surface_container_high`.

---

## 5. Components

### Buttons
- **Primary:** Full-pill shape (`rounded-full`). Background: `primary` (#7a5461); Text: `on_primary` (#ffffff). No shadow.
- **Secondary:** Full-pill shape. Background: `secondary_container` (#c7e7fa); Text: `on_secondary_container` (#4a6878).
- **Tertiary:** Text-only in `title-sm` (Manrope). Use an underline of 1px in `primary_container` that expands on hover.

### Cards & Lists
- **The No-Divider Rule:** Never use a horizontal line to separate list items. Use 24px of vertical padding and a change in the `surface_container` tier to group related items.
- **Hero Cards:** Use `rounded-lg` (0.5rem) for a modern, slightly softened look. Images should always be the focal point, with text overlaying the image using the Glassmorphism rule.

### Input Fields
- **Styling:** Use a "Minimalist Editorial" style. No containing box. Only a bottom border of 1px using `outline_variant`. 
- **Focus State:** The bottom border transitions to `primary` (#7a5461) and becomes 2px. Helper text should use `label-sm` in `secondary`.

### Signature Component: The "Menu Platter"
A custom grid component where items are not aligned to a center axis. Item A is left-aligned, Item B is center-aligned but offset 40px higher, and Item C is right-aligned. This intentional breakage of the grid mimics a high-end physical menu layout.

---

## 6. Do's and Don'ts

### Do:
- **Do** use `primary_fixed` (#ffd9e4) for soft background highlights behind dessert photography.
- **Do** lean into asymmetry. If a headline is left-aligned, let the body text be indented significantly to create visual tension.
- **Do** use `notoSerif` for numbers (prices, dates) to make them feel like part of the brand's premium storytelling.

### Don't:
- **Don't** use 100% black. Always use `on_surface` (#1c1c19) to maintain the "soft indulgence" feel.
- **Don't** use `rounded-none`. Even the sharpest editorial look needs the `sm` (0.125rem) or `md` (0.375rem) corner radius to feel tactile and approachable.
- **Don't** crowd the interface. If you feel like a section needs a divider, it actually needs more white space.
