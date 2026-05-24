---
name: The Hundred Palm
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#d0c5af'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#99907c'
  outline-variant: '#4d4635'
  surface-tint: '#e9c349'
  primary: '#f2ca50'
  on-primary: '#3c2f00'
  primary-container: '#d4af37'
  on-primary-container: '#554300'
  inverse-primary: '#735c00'
  secondary: '#d3c5ad'
  on-secondary: '#382f1e'
  secondary-container: '#524835'
  on-secondary-container: '#c5b79f'
  tertiary: '#d0cdcd'
  on-tertiary: '#313030'
  tertiary-container: '#b4b2b2'
  on-tertiary-container: '#454544'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe088'
  primary-fixed-dim: '#e9c349'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#574500'
  secondary-fixed: '#f0e0c8'
  secondary-fixed-dim: '#d3c5ad'
  on-secondary-fixed: '#221b0b'
  on-secondary-fixed-variant: '#4f4533'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 72px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-xl:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '300'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.2em
spacing:
  margin-desktop: 80px
  margin-mobile: 24px
  gutter: 32px
  unit: 8px
  section-gap: 160px
---

## Brand & Style

The visual identity of the design system is anchored in "Quiet Luxury." It targets an ultra-high-net-worth audience, evoking an emotional response of serenity, exclusivity, and timelessness. The style is a fusion of **Minimalism** and **Editorial Elegance**, prioritizing vast whitespace (or "dark space") to let imagery and typography breathe. 

The aesthetic mimics high-end print journalism—structured, intentional, and expensive. It avoids trendy animations in favor of deliberate, cinematic transitions. The use of hairline borders and precise alignment creates a sense of architectural rigor, reflecting the physical environment of a premier resort.

## Colors

The palette is strictly dark and atmospheric, designed to mimic the transition from dusk to night at the resort.

*   **Obsidian (#0A0A0A):** The primary background color, used for the deep foundation of the UI.
*   **Deep Charcoal (#121212):** Used for elevated surfaces, cards, and section containers to create subtle depth.
*   **Brushed Gold (#D4AF37):** The signature accent color. Used sparingly for critical calls to action, active states, and hairline decorative elements.
*   **Champagne (#F7E7CE):** The primary text color. It provides high contrast against the dark backgrounds while feeling softer and more "expensive" than pure white.
*   **Muted Slate (#4A4A4A):** Used for secondary text and disabled states to maintain the low-light hierarchy.

## Typography

Typography is used as a primary design element rather than just a medium for information. 

*   **Headlines:** Utilize *Playfair Display* in its regular weight. Large-scale headings should use tighter letter-spacing to appear more cohesive, while smaller headings benefit from natural spacing.
*   **Body:** *Manrope* provides a clean, modern contrast. Use the Light (300) weight for long-form reading to enhance the "airy" feel of the interface.
*   **Navigation & Labels:** Always use *Manrope* in uppercase with generous letter-spacing (0.2em) to denote status, categories, or secondary navigation items. This mimics the signage found within luxury boutiques.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy to maintain an editorial composition. On desktop, a 12-column grid is used with a maximum container width of 1440px.

*   **Generous Margins:** Side margins are intentionally wide (80px) to frame the content like a luxury magazine.
*   **Vertical Rhythm:** Sections are separated by significant "breathing gaps" (160px) to prevent the UI from feeling cluttered or hurried.
*   **Asymmetry:** Use intentional offset placements (e.g., text spanning columns 2-6 while images span 7-12) to create visual interest.
*   **Mobile Reflow:** On mobile, the 12-column grid collapses to 4 columns. Section gaps are reduced to 80px, and horizontal margins are set to 24px.

## Elevation & Depth

This design system avoids traditional drop shadows to maintain its minimalist purity. Instead, depth is communicated through:

*   **Tonal Layering:** The base layer is Obsidian (#0A0A0A). Secondary elements like cards or modals sit on a Deep Charcoal (#121212) surface.
*   **Gold Hairline Borders:** A 1px solid border in #D4AF37 (at 30% opacity) is used to define containers and interactive zones. This provides a "jewelry-like" finish to the components.
*   **Image Overlays:** Images are often treated with a subtle 20% black gradient overlay to ensure Champagne-colored text remains legible when placed directly over photography.

## Shapes

To maintain an architectural and "High Fashion" feel, the design system utilizes **Sharp (0)** corners for all primary UI elements. 

Rectilinear shapes convey stability and precision. This applies to buttons, input fields, images, and card containers. The only exception is the use of circular icons or specific ornamental "Palm" motifs which provide a organic counterpoint to the rigid grid.

## Components

### Buttons
*   **Primary:** Sharp corners, Champagne (#F7E7CE) background with Obsidian (#0A0A0A) text. Inset 1px Gold border on hover.
*   **Ghost:** Transparent background, 1px Gold border, Champagne text.
*   **Text Link:** Manrope Bold, Uppercase, with a 1px Gold underline that expands from center on hover.

### Input Fields
*   **Styling:** Bottom-border only (1px Champagne). Labels use the `label-caps` typography style and sit above the line. 
*   **Focus State:** The bottom border transitions to Brushed Gold.

### Cards
*   **Structure:** No shadows. Defined by a change in surface color (#121212) or a 1px hairline border. 
*   **Imagery:** Aspect ratios should be consistent (e.g., 4:5 or 16:9). 

### Navigation
*   **Header:** Transparent background that blurs on scroll. Navigation items are centered and use `label-caps`.
*   **Booking Widget:** A persistent, narrow bar at the bottom of the screen or tucked into the header, using Brushed Gold for the "Reserve" call-to-action.

### Lists
*   Separated by 1px Deep Charcoal horizontal lines. Icons should be minimal, high-stroke-weight line art in Gold.