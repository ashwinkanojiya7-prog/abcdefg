---
name: Velocità
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#37393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c9c6c5'
  primary: '#c9c6c5'
  on-primary: '#313030'
  primary-container: '#0a0a0a'
  on-primary-container: '#7b7979'
  inverse-primary: '#5f5e5e'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#c8c6c6'
  on-tertiary: '#303030'
  tertiary-container: '#0a0a0a'
  on-tertiary-container: '#7a7979'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c9c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#e4e2e1'
  tertiary-fixed-dim: '#c8c6c6'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#474747'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-lg:
    fontFamily: Outfit
    fontSize: 72px
    fontWeight: '700'
    lineHeight: 80px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Outfit
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Outfit
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Outfit
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  title-lg:
    fontFamily: Outfit
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Geist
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
  container-max: 1440px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 80px
---

## Brand & Style
The design system embodies the precision and prestige of high-end automotive engineering. It is crafted for an audience that values technical excellence and aesthetic luxury, positioning the product as an authoritative, premium encyclopedia. 

The visual language balances the "Google-designed precision" of structured information with the emotive power of luxury branding. This is achieved through a high-contrast foundation, utilizing deep blacks and pure whites to create a cinematic backdrop for automotive photography. Subtle glassmorphism adds a layer of modern sophistication, while metallic accents provide a sense of rarity and value. The overall emotional response should be one of "Technical Elegance"—efficient, high-performance, and undeniably premium.

## Colors
The palette is rooted in a "Deep Obsidian" dark mode to emphasize the curves and reflections of high-performance vehicles. 

- **Deep Obsidian (#0A0A0A):** The primary canvas. It provides the infinite depth required for a premium feel.
- **Pure White (#FFFFFF):** Used for primary typography and critical iconography to ensure maximum legibility and "lab-grade" precision.
- **Metallic Gold (#D4AF37):** A surgical accent color. It is reserved for high-value actions, interactive states, and prestige markers.
- **Slate Grays:** Used for secondary structural elements (#2D2D2D) and subtle off-white technical data displays (#F5F5F5).

Apply "Carbon Fiber" textures sparingly as subtle background overlays (opacity < 5%) on surface-level containers to add tactile depth.

## Typography
The typography strategy pairings high-precision utility with bold, geometric luxury. 

- **Headlines (Outfit):** Chosen for its geometric purity and modern weight. High-contrast headlines should feel like architectural statements. Use negative letter-spacing on larger sizes to create a "locked-in" professional look.
- **Body (Inter):** The industry standard for digital precision. It ensures that technical specifications and long-form history remain perfectly legible.
- **Labels (Geist):** A technical, developer-friendly font used for data points, specs, and small UI labels. The monospaced influence in Geist conveys the feeling of an engineering blueprint.

Always prioritize generous leading (line-height) to maintain the airy, premium feel of an editorial magazine.

## Layout & Spacing
This design system utilizes a **Fixed Grid** model for desktop to maintain editorial control, transitioning to a **Fluid Grid** for mobile devices.

- **Desktop:** 12-column grid with a 1440px max-width. Use 64px outer margins to create a "gallery" feel where content is centered and prestigious.
- **Spacing Rhythm:** Based on an 8px base unit. Section gaps are intentionally large (80px+) to allow photography to "breathe" and prevent the interface from feeling cluttered or "cheap."
- **Reflow:** On mobile, margins shrink to 20px, and complex data tables should transform into vertical "Spec Cards" to maintain legibility.

## Elevation & Depth
Depth is conveyed through a mix of **Tonal Layering** and **Glassmorphism**, moving away from traditional heavy shadows in favor of light-based physics.

1.  **The Base:** Obsidian Black (#0A0A0A).
2.  **The Surface:** Slate Gray (#1A1A1A) with a subtle 1px border (#2D2D2D) to define edges without shadows.
3.  **The Overlays (Glass):** For navigation bars and floating modals, use a backdrop blur (20px) with a semi-transparent Slate fill (rgba(45, 45, 45, 0.7)). Add a top-down "shine" using a 1px white border at 10% opacity.
4.  **The Accent:** Interactive elements use a "Golden Glow"—a soft, diffused shadow utilizing the Metallic Gold hex at low opacity (15%) to suggest the element is illuminated from within.

## Shapes
The shape language is "Precision Soft." We avoid aggressive rounding to maintain a serious, engineered look, preferring subtle radii that suggest machined edges rather than organic forms.

- **Standard Elements:** (Buttons, Inputs) use `rounded-sm` (4px / 0.25rem).
- **Cards & Containers:** Use `rounded-lg` (8px / 0.5rem).
- **Interactive Highlights:** Use 0px (sharp) for high-fashion editorial layouts when featuring hero images, but maintain the 4px standard for functional UI components.

## Components
Consistent component styling reinforces the high-end automotive narrative:

- **Buttons:** 
  - *Primary:* Metallic Gold background, Black text, 0.25rem radius. High-contrast hover state (slight brightness increase).
  - *Secondary:* Ghost style with a 1px White or Gold border.
- **Technical Chips:** Used for car specs (e.g., "V12", "AWD"). Use Slate Gray (#2D2D2D) backgrounds with Geist (Label) typography.
- **Input Fields:** Dark background (#050505), 1px Slate border. On focus, the border transitions to Metallic Gold with a subtle outer glow.
- **Spec Cards:** Use the glassmorphism effect. Title in White, data values in Metallic Gold.
- **Progress Indicators:** Use thin, 2px lines. Active states in Gold, inactive in Slate.
- **Photography Containers:** Always use a subtle inner vignette or a bottom-up gradient fade (Black to Transparent) to ensure text overlaying images remains readable.