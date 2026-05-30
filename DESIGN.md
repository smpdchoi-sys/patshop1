---
name: Pastel Marshmallow
colors:
  surface: '#fefccf'
  surface-dim: '#dedcb1'
  surface-bright: '#fefccf'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f8f6c9'
  surface-container: '#f2f0c4'
  surface-container-high: '#eceabe'
  surface-container-highest: '#e6e5b9'
  on-surface: '#1d1d03'
  on-surface-variant: '#4f4446'
  inverse-surface: '#323214'
  inverse-on-surface: '#f5f3c7'
  outline: '#817476'
  outline-variant: '#d3c3c5'
  surface-tint: '#78555e'
  primary: '#78555e'
  on-primary: '#ffffff'
  primary-container: '#ffd1dc'
  on-primary-container: '#7a5761'
  inverse-primary: '#e7bbc6'
  secondary: '#4b626a'
  on-secondary: '#ffffff'
  secondary-container: '#cee7f0'
  on-secondary-container: '#516870'
  tertiary: '#386666'
  on-tertiary: '#ffffff'
  tertiary-container: '#b6e6e6'
  on-tertiary-container: '#3a6869'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e2'
  primary-fixed-dim: '#e7bbc6'
  on-primary-fixed: '#2d141c'
  on-primary-fixed-variant: '#5e3e47'
  secondary-fixed: '#cee7f0'
  secondary-fixed-dim: '#b2cad3'
  on-secondary-fixed: '#061e25'
  on-secondary-fixed-variant: '#344a52'
  tertiary-fixed: '#bbebeb'
  tertiary-fixed-dim: '#a0cfcf'
  on-tertiary-fixed: '#002020'
  on-tertiary-fixed-variant: '#1e4e4e'
  background: '#fefccf'
  on-background: '#1d1d03'
  surface-variant: '#e6e5b9'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Quicksand
    fontSize: 18px
    fontWeight: '500'
    lineHeight: '1.6'
  body-md:
    fontFamily: Quicksand
    fontSize: 16px
    fontWeight: '500'
    lineHeight: '1.6'
  label-lg:
    fontFamily: Quicksand
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
  label-sm:
    fontFamily: Quicksand
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  unit: 8px
  container-padding: 24px
  gutter: 16px
  section-gap: 48px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system is built for a pet-centric YouTube channel ecosystem, focusing on "Kawaii" aesthetics that evoke feelings of warmth, safety, and joy. The brand personality is whimsical, gentle, and unashamedly cute, targeting an audience that seeks comfort and "healing" content.

The design style combines **Soft Minimalism** with **Organic Shapes**. It avoids harsh lines or aggressive prompts, instead opting for a dreamy, cloud-like interface where every element feels soft to the touch. The goal is to create a digital "hug" for the viewer, ensuring the UI never distracts from the adorable pet content but rather frames it in a cozy, marshmallow-inspired environment.

## Colors

The palette is a curated selection of low-saturation pastels designed to minimize eye strain and maximize the "dreamy" atmosphere. 

- **Primary (Pastel Pink):** Used for main actions, high-energy interactions, and highlighting "love" or "favorite" features.
- **Secondary (Baby Blue):** Applied to secondary navigation and informational badges.
- **Tertiary (Mint Green):** Reserved for success states, new video indicators, or toggles.
- **Base (Creamy White):** This is the foundation of the UI, replacing standard stark whites to create a warmer, more "paper-like" or "marshmallow" feel.
- **Text (Dusty Purple/Grey):** Avoid pure black. Use a soft, desaturated dark tone to maintain legibility without breaking the pastel harmony.

## Typography

The typography selection prioritizes roundness and approachability. 

**Plus Jakarta Sans** is utilized for headlines to provide a modern, clean, yet soft geometric structure. For body text and interactive labels, **Quicksand** is employed for its distinctively rounded terminal points, mimicking a friendly hand-written or "bubble" feel. 

Maintain generous line heights to ensure the text feels "airy." Avoid heavy weights (above 800) to prevent the design from feeling aggressive.

## Layout & Spacing

The layout follows a **Fluid Grid** model with significantly exaggerated margins to create a sense of "floating" content. 

- **Mobile:** Single column with 20px side margins. Use "Cloud Cards" that span the full width minus padding.
- **Desktop:** 12-column grid with a max-width of 1200px. Content should be centered with wide "gutters" of whitespace to prevent a cluttered appearance.
- **Rhythm:** Use an 8px base unit. Vertical rhythm should be loose; don't be afraid of "dead space" as it contributes to the calm, marshmallow-like vibe.

## Elevation & Depth

Depth in this design system is achieved through **Soft Ambient Shadows** and **Tonal Layering**. 

1.  **Level 0 (Background):** Creamy White (#FFFDD0).
2.  **Level 1 (Cards/Containers):** Pure White (#FFFFFF) with a very soft, high-spread shadow. Shadow color should be tinted with the Primary Pink or Secondary Blue (e.g., `rgba(255, 209, 220, 0.3)`) rather than grey.
3.  **Level 2 (Interactive):** Elements like buttons should have a slightly deeper shadow or a "squishy" look, achieved by a 2px offset that disappears (compresses) on click.

Avoid borders and outlines entirely unless they are thick (4px+) and colored in a slightly darker pastel shade to create a "sticker" effect.

## Shapes

The shape language is the core of the "Marshmallow" aesthetic. Every corner is significantly rounded. 

- **Pill Shapes:** Used for all buttons, tags, and input fields.
- **Cloud Containers:** Large content areas (like video descriptions or comment sections) should use irregular "blob" or "cloud" border radii (e.g., `60% 40% 70% 30% / 40% 50% 60% 40%`) to feel more organic.
- **Icons:** Must be thick-stroked with rounded ends.

## Components

### Buttons
Primary buttons are pill-shaped, filled with Pastel Pink, and use white text. They should have a subtle "bounce" animation on hover. Secondary buttons use a thick 3px Baby Blue border with no fill.

### Chips/Tags
Used for video categories (e.g., "Kittens," "ASMR"). These should be small pills in Mint Green or Baby Blue with dark desaturated text.

### Cards
Video thumbnails are contained in "Cloud Cards." The card has a 32px corner radius. The title sits below the thumbnail in Plus Jakarta Sans Bold.

### Input Fields
Search bars and comment inputs are oversized with a 40px height and 20px padding. Backgrounds are a slightly darker cream than the page background to indicate "depth" into the marshmallow.

### Progress Bars
Video play-heads and loading bars should be thick (8px) with rounded caps, using a gradient from Pastel Pink to Baby Blue.

### Interaction States
- **Hover:** Element grows by 2% in scale.
- **Active:** Element shrinks by 4% ("squish" effect).
- **Focus:** A soft, glowing halo in Pastel Pink.