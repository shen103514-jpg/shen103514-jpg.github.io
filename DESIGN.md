---
name: Neo-Eggy Digital
colors:
  surface: '#0d1515'
  surface-dim: '#0d1515'
  surface-bright: '#323b3b'
  surface-container-lowest: '#071010'
  surface-container-low: '#151d1d'
  surface-container: '#192121'
  surface-container-high: '#232c2b'
  surface-container-highest: '#2e3636'
  on-surface: '#dbe4e3'
  on-surface-variant: '#b9cac9'
  inverse-surface: '#dbe4e3'
  inverse-on-surface: '#293232'
  outline: '#839493'
  outline-variant: '#3a4a49'
  surface-tint: '#00dddd'
  primary: '#ffffff'
  on-primary: '#003737'
  primary-container: '#00fbfb'
  on-primary-container: '#007070'
  inverse-primary: '#006a6a'
  secondary: '#ecb2ff'
  on-secondary: '#520071'
  secondary-container: '#cf5cff'
  on-secondary-container: '#480063'
  tertiary: '#ffffff'
  on-tertiary: '#383100'
  tertiary-container: '#fce442'
  on-tertiary-container: '#716500'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#00fbfb'
  primary-fixed-dim: '#00dddd'
  on-primary-fixed: '#002020'
  on-primary-fixed-variant: '#004f4f'
  secondary-fixed: '#f8d8ff'
  secondary-fixed-dim: '#ecb2ff'
  on-secondary-fixed: '#320047'
  on-secondary-fixed-variant: '#74009f'
  tertiary-fixed: '#fce442'
  tertiary-fixed-dim: '#dec723'
  on-tertiary-fixed: '#201c00'
  on-tertiary-fixed-variant: '#504700'
  background: '#0d1515'
  on-background: '#dbe4e3'
  surface-variant: '#2e3636'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style

The design system is a fusion of **Tech-Minimalism** and **Vibrant Playfulness**, specifically tailored for a high-energy gaming introduction. It balances the chaotic, creative energy of the "Eggy" universe with a structured, futuristic interface.

The brand personality is:
- **Creative & Friendly:** Accessible shapes and inviting colors.
- **Futuristic:** Leveraging advanced CSS effects like backdrop-filters and layered shadows to feel like a high-end gaming console interface.
- **Precision:** Despite the playfulness, the layout is disciplined, using high-quality whitespace to prevent information overload.

The aesthetic utilizes **Glassmorphism** to maintain depth without clutter, allowing the vibrant background gradients to bleed through the interface, creating a sense of immersion.

## Colors

This design system utilizes a deep, immersive dark mode as its foundation.

- **Background:** A structural linear gradient moving from deep indigo to dark teal. This provides a "night-time festival" vibe that makes neon accents pop.
- **Primary & Secondary:** A high-contrast pairing of Neon Cyan and Electric Purple. These are used for primary actions, branding, and active states.
- **Accent Yellow:** Reserved strictly for "Call to Action" highlights or critical gameplay features, representing the core "Eggy" character energy.
- **Glass Surfaces:** Semi-transparent layers with a 15% opacity white tint and a 16px backdrop blur, ensuring text remains legible over the dynamic background.

## Typography

The typography strategy focuses on a hierarchy between **Organic Roundness** and **Technical Precision**.

- **Headlines:** Uses a soft, geometric sans-serif with tight tracking to create impact and a friendly, bold presence.
- **Body:** A utilitarian sans-serif ensures long-form readability and clarity on low-contrast glass surfaces.
- **Data & Labels:** A monospaced font is used for metadata, version numbers, or technical game stats to reinforce the "tech-minimalist" narrative.

## Layout & Spacing

This design system uses a **Fluid Card-Based Grid**.

- **Grid Logic:** A 12-column system for desktop, 6-column for tablet, and 2-column for mobile.
- **Card Rhythm:** Information is encapsulated in glass containers. Margin between cards is strictly `24px` to allow the background glow effects to breathe.
- **Inner Padding:** Cards utilize a generous `32px` (4x base) internal padding to maintain a premium, airy feel.
- **Tech Accents:** Subtle `1px` grid lines or "crosshair" markers at the corners of major sections are used to anchor the minimalist tech theme.

## Elevation & Depth

Depth is achieved through **Optical Layering** rather than heavy shadows.

- **Surface 0:** The primary background gradient with a subtle noise texture overlay.
- **Surface 1 (Base Cards):** Glassmorphic panels with a `1px` white border at 10% opacity.
- **Surface 2 (Hover/Active):** Higher transparency and a subtle outer glow using the primary cyan color (0.3 opacity).
- **Shadows:** Use a multi-layered approach:
    1. A sharp 2px "rim" shadow for definition.
    2. A soft, wide 40px "ambient" shadow with a slight cyan/purple tint to simulate neon illumination.

## Shapes

The shape language is dominated by **Extreme Roundness**, mimicking the spherical nature of the "Eggy" characters.

- **Main Containers:** All primary cards and modals use a `1.5rem` (24px) radius.
- **Interactive Elements:** Buttons and tags use a fully "Pill" shape (`100px` radius) to create a soft, touch-friendly appearance.
- **Visual Contrast:** Small technical accents (like status indicators) may use sharp corners to maintain the "tech" aspect of the tech-minimalist blend.

## Components

### Buttons
- **Primary:** Gradient fill (Cyan to Purple), pill-shaped, with a white text label. On hover, the button scales up by 5% and the outer glow intensifies.
- **Secondary:** Ghost button with a `2px` cyan border and a backdrop-blur effect.

### Glass Cards
- Feature a `1px` inner highlight on the top edge to simulate glass thickness.
- When grouped, cards should stagger their entry animation (fade-in + slide-up).

### Interactive Chips
- Small, pill-shaped tags used for game categories (e.g., "Parkour", "Social"). Uses the Monospace font for labels.

### Input Fields
- Dark, recessed wells with a `rgba(0,0,0,0.2)` background. The focus state is a neon cyan "neon-pulse" border.

### Progress Bars
- Thick, rounded tracks with a glowing neon fill. Used for "Game Complexity" or "Level Progress" displays.