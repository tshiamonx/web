---
name: Akolu Mana Luxury Narrative
colors:
  surface: '#fbf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae8e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#4e453c'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#7f756a'
  outline-variant: '#d1c4b8'
  surface-tint: '#725a39'
  primary: '#725a39'
  on-primary: '#ffffff'
  primary-container: '#d2b38b'
  on-primary-container: '#5b4525'
  inverse-primary: '#e1c199'
  secondary: '#3e627f'
  on-secondary: '#ffffff'
  secondary-container: '#b7dbfd'
  on-secondary-container: '#3d617d'
  tertiary: '#615e57'
  on-tertiary: '#ffffff'
  tertiary-container: '#bcb7af'
  on-tertiary-container: '#4b4842'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffddb3'
  primary-fixed-dim: '#e1c199'
  on-primary-fixed: '#291801'
  on-primary-fixed-variant: '#594323'
  secondary-fixed: '#cce6ff'
  secondary-fixed-dim: '#a7cbeb'
  on-secondary-fixed: '#001e31'
  on-secondary-fixed-variant: '#254a66'
  tertiary-fixed: '#e7e2d9'
  tertiary-fixed-dim: '#cbc6bd'
  on-tertiary-fixed: '#1d1b16'
  on-tertiary-fixed-variant: '#494640'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Libre Franklin
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Libre Franklin
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style

The design system embodies an "Elevated Coastal Luxury" aesthetic, specifically tailored for a high-end, sophisticated audience. It balances the warmth of a sun-drenched shore with the structured refinement of a luxury boutique. The emotional response is one of calm, exclusivity, and timelessness.

The design style is **Minimalist with Tactile Sophistication**. It prioritizes expansive whitespace (using the cream surface), high-contrast serif typography, and subtle gold accents. It avoids digital "heaviness," opting instead for an airy, breathable layout that mimics high-end editorial magazines. The interface should feel like a physical invitation: premium, curated, and intentionally paced.

## Colors

The palette is anchored by a warm, luminous canvas of **Cream (#f4eee5)**, ensuring the UI feels organic and inviting rather than sterile white. 

- **Primary Canvas:** #f4eee5 is the foundation for all major surfaces. 
- **Accent Gold:** #d2b38b is used sparingly for interactive elements, highlights, and decorative flourishes to signal premium value.
- **Deep Contrast:** #173e59 (Navy) is reserved for high-priority navigation elements, primary buttons, or specific call-outs to provide a structural anchor against the warm background.
- **Typography:** #373737 is the primary ink, offering soft but legible contrast that feels more sophisticated than pure black.

## Typography

Typography is the primary vehicle for the "luxury" feel. **Playfair Display** provides an authoritative, editorial voice for all headings. To ensure modern readability and a balanced hierarchy, it is paired with **Libre Franklin** for body text, which offers a clean, functional contrast.

- **Headlines:** Use generous line heights and slight negative letter-spacing on larger sizes to create a "locked-in" professional look.
- **Captions & Labels:** **Montserrat** is used in all-caps with increased letter-spacing for functional labels (e.g., categories, overlines) to provide a modern, architectural touch.
- **Hierarchy:** Ensure a clear distinction between the serif storytelling headers and the sans-serif functional data.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid with Wide Margins**. Luxury is often defined by "wasted" space; therefore, the design system utilizes aggressive padding and margins to prevent the UI from feeling cluttered.

- **Grid:** A 12-column grid on desktop with a 1280px max-width.
- **Rhythm:** An 8px base unit drives all spacing. 
- **Desktop:** Utilize 64px or 80px side margins to "frame" the content like a piece of art. 
- **Mobile:** Transition to a 4-column grid with 20px margins, maintaining the vertical rhythm while ensuring the serif typography remains the focal point.

## Elevation & Depth

To maintain an airy and sophisticated feel, the design system moves away from heavy shadows in favor of **Tonal Layering and Low-Contrast Outlines**.

- **Surfaces:** Depth is created by placing elements on a slightly lighter or darker version of the cream base. 
- **Outlines:** Use 1px borders in #d2b38b at 30% opacity to define cards and containers.
- **Shadows:** If a shadow is required for a floating element (like a modal), use a very large blur (32px+) with extremely low opacity (5-8%) tinted with the primary navy color (#173e59) to keep it looking natural and ambient.

## Shapes

The shape language is **Soft and Precise**. Sharp corners feel too aggressive for a coastal vibe, while fully rounded "pill" shapes feel too casual or tech-focused. 

- **Corners:** A subtle 0.25rem (4px) radius is the standard for cards and buttons. This provides just enough softness to feel approachable while maintaining a crisp, high-end architectural edge.
- **Decorative Elements:** Occasional use of large-scale circular imagery or organic mask shapes can be used to break the grid and reinforce the coastal narrative.

## Components

### Buttons
- **Primary:** Deep Navy (#173e59) background with Cream (#f4eee5) text. No border. Rectangular with 4px radius.
- **Secondary:** Transparent background with a 1px Gold (#d2b38b) border and Gold text. 
- **Tertiary/Text:** Gold (#d2b38b) text with a subtle underline that expands on hover.

### Input Fields
- **Style:** Minimalist. Underline-only or very light cream-tinted backgrounds with a 1px border at the bottom. Labels use the Montserrat uppercase style.

### Cards
- **Construction:** No heavy shadows. Use a subtle 1px border (#d2b38b at 20% opacity) or a slight tonal shift in the background color. Images within cards should always feature a slight fade or warm color correction to match the brand palette.

### Navigation
- **Top Bar:** Fixed, translucent #f4eee5 with a backdrop blur. Links use Montserrat 12px uppercase for a clean, modern look.

### Lists & Dividers
- **Dividers:** Horizontal lines should be thin (0.5px to 1px) and colored in Gold (#d2b38b) at low opacity, used to separate editorial sections without breaking the visual flow.