---
name: Heritage Hospitality
colors:
  surface: '#f7f9ff'
  surface-dim: '#c9dcf3'
  surface-bright: '#f7f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#edf4ff'
  surface-container: '#e3efff'
  surface-container-high: '#d9eaff'
  surface-container-highest: '#d1e4fb'
  on-surface: '#091d2e'
  on-surface-variant: '#44474d'
  inverse-surface: '#203243'
  inverse-on-surface: '#e8f2ff'
  outline: '#74777e'
  outline-variant: '#c4c6ce'
  surface-tint: '#4b607c'
  primary: '#000e20'
  on-primary: '#ffffff'
  primary-container: '#0d243d'
  on-primary-container: '#778caa'
  inverse-primary: '#b3c8e8'
  secondary: '#755a26'
  on-secondary: '#ffffff'
  secondary-container: '#fdd798'
  on-secondary-container: '#785c29'
  tertiary: '#0e0d09'
  on-tertiary: '#ffffff'
  tertiary-container: '#24231e'
  on-tertiary-container: '#8c8a83'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d3e4ff'
  primary-fixed-dim: '#b3c8e8'
  on-primary-fixed: '#041c35'
  on-primary-fixed-variant: '#334863'
  secondary-fixed: '#ffdea8'
  secondary-fixed-dim: '#e6c183'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5b4311'
  tertiary-fixed: '#e6e2da'
  tertiary-fixed-dim: '#c9c6bf'
  on-tertiary-fixed: '#1c1c17'
  on-tertiary-fixed-variant: '#484741'
  background: '#f7f9ff'
  on-background: '#091d2e'
  surface-variant: '#d1e4fb'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: 0.05em
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-edge: 32px
  section-padding: 80px
---

## Brand & Style

This design system translates the refined atmosphere of an upscale coastal restaurant into a digital interface. The brand personality is rooted in **tradition, elegance, and maritime sophistication**. It targets a discerning audience that values heritage, craftsmanship, and a high-touch service experience.

The visual style is **Contemporary-Classic**. It leverages high-contrast color pairings, editorial-grade typography, and subtle geometric patterns inspired by Polynesian weaving and architectural brass details. The digital experience should feel like a well-appointed physical space—quietly luxurious, balanced, and intentional. Every interaction must evoke a sense of "slow luxury" rather than frantic utility.

## Colors

The palette is anchored by a deep, authoritative navy and a warm, cream-based neutral that provides a softer, more premium feel than pure white. 

- **Primary (Midnight Navy):** Used for primary backgrounds in dark mode or high-impact hero sections, as well as critical typography.
- **Secondary (Burnished Gold):** Inspired by brass hardware and the "Akolu Mana" logo. Used sparingly for accents, active states, and decorative borders.
- **Tertiary (Cream Parchment):** The foundation for all light-mode surfaces, mimicking the texture of a physical menu.
- **Surface Accents:** The geometric diamond pattern should be rendered in a low-contrast tint (e.g., 5-10% opacity) of the gold or navy, depending on the background.

## Typography

The typography strategy relies on the tension between a high-contrast Serif and a clean, technical Sans-Serif.

- **Headlines:** All-caps styling is preferred for secondary headers (Section titles) to mirror the menu's "STARTERS" and "SIGNATURE MAINS" style, using generous letter spacing.
- **Body Text:** Manrope provides a modern, legible contrast to the decorative Serif, ensuring that menu descriptions and operational text remain functional.
- **Logo Integration:** The 'Akolu Mana' wordmark should be treated as a lead graphic element, often centered to reinforce the traditional symmetrical layout.

## Layout & Spacing

The design system utilizes a **Fixed Grid** on desktop to maintain the centered, editorial feel of a printed menu, transitioning to a fluid layout on mobile.

- **Symmetry:** Whenever possible, content should be center-aligned to evoke formality.
- **Rhythm:** A vertical 8px rhythm ensures consistency. Use large `section-padding` to create "breathing room" between content blocks, emphasizing exclusivity.
- **Patterns:** The geometric diamond lattice is used as a vertical sidebar or a subtle background overlay on primary surfaces.

## Elevation & Depth

This system avoids heavy drop shadows in favor of **Tonal Layering** and **Structural Borders**.

- **Depth through Borders:** Use thin (1px) gold or navy borders to define cards and menu sections. 
- **Lattice Overlays:** Depth is suggested by layering the diamond pattern behind primary content containers.
- **Flat Elevation:** High-priority elements (like the "Reserve" button) do not use shadows; instead, they use high-contrast color fills (Navy on Gold) to pop from the surface.
- **Decorative Corners:** Use the "triangular brass corner" motif seen in the reference images for high-level container definitions.

## Shapes

The shape language is **Sharp and Architectural**. 

- **Corners:** Rounded corners are strictly avoided (0px radius) to maintain the "traditional paper/menu" aesthetic and align with the sharp geometry of the diamond pattern.
- **Decorative Elements:** 45-degree angles (triangles) are used for corner accents and flourishes, mirroring the "A" in the brand logo.

## Components

- **Buttons:** Rectangular with 0px radius. Primary buttons are Gold with Navy text. Secondary buttons are Ghost-style with 1px Navy borders.
- **Menu Items:** Listed with the Serif font for the dish name (Semi-bold) and the Sans-Serif for descriptions. Price points should be right-aligned with a subtle dotted leader or clear whitespace.
- **Cards:** Defined by 1px Gold borders. The background should be a slightly lighter or darker tint of the main surface to create subtle separation.
- **Input Fields:** Bottom-border only or full 1px border. Focus states are indicated by a color shift to Gold.
- **Dividers:** Use the lattice pattern as a thin horizontal strip or a simple 1px gold line with the logo mark centered.