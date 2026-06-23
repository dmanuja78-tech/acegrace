---
name: Industrial Integrity
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#564334'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#897362'
  outline-variant: '#dcc2ae'
  surface-tint: '#8e4e00'
  primary: '#8e4e00'
  on-primary: '#ffffff'
  primary-container: '#ff9100'
  on-primary-container: '#633500'
  inverse-primary: '#ffb778'
  secondary: '#55606a'
  on-secondary: '#ffffff'
  secondary-container: '#d9e4f0'
  on-secondary-container: '#5b6670'
  tertiary: '#52606d'
  on-tertiary: '#ffffff'
  tertiary-container: '#a0aebd'
  on-tertiary-container: '#34424e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcc1'
  primary-fixed-dim: '#ffb778'
  on-primary-fixed: '#2e1500'
  on-primary-fixed-variant: '#6c3a00'
  secondary-fixed: '#d9e4f0'
  secondary-fixed-dim: '#bdc8d3'
  on-secondary-fixed: '#131d25'
  on-secondary-fixed-variant: '#3e4851'
  tertiary-fixed: '#d5e4f4'
  tertiary-fixed-dim: '#bac8d7'
  on-tertiary-fixed: '#0f1d28'
  on-tertiary-fixed-variant: '#3a4855'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 60px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 32px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 28px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  xxl: 80px
  section: 120px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
---

## Brand & Style
The brand personality is authoritative, precise, and uncompromisingly professional. It is designed for industrial sectors where clarity and safety are paramount. The visual language balances heavy-duty reliability with modern efficiency, targeting stakeholders who value structural integrity and operational excellence.

The design style is **Corporate Modern with a Minimalist edge**. It utilizes an expansive use of whitespace to signify high-end engineering and meticulous organization. By stripping away decorative clutter, the interface mirrors the precision of industrial blueprints while maintaining the approachability of a contemporary SaaS platform.

## Colors
The palette is built on a foundation of structural neutrals accented by a singular high-visibility action color.

- **Primary (Safety Orange):** Reserved strictly for primary calls-to-action, status indicators, and critical navigational highlights.
- **Secondary (Deep Slate):** Used for primary headings and heavy structural elements to provide a sense of weight and permanence.
- **Tertiary (Charcoal):** Applied to body text and secondary icons to ensure excellent legibility without the harshness of pure black.
- **Neutral (Snow & Steel):** A base of pure `#FFFFFF` for maximum clarity, supported by `#F8F9FA` for subtle surface differentiation and `#E5E7EB` for precise borders.

## Typography
This design system utilizes **Inter** exclusively to maintain a systematic, utilitarian aesthetic. The type scale is characterized by aggressive contrast between headlines and body copy.

Generous leading (line height) is applied to body text to facilitate easy scanning of technical documentation. Headlines use tight letter spacing and heavy weights to convey strength. Labels are often set in uppercase with slight tracking to distinguish functional metadata from narrative content.

## Layout & Spacing
The layout philosophy is centered on **"Ample Whitespace."** It uses a 12-column fixed grid for desktop (max-width: 1440px) and a fluid 4-column grid for mobile.

- **Vertical Rhythm:** Sections must be separated by the `section` (120px) or `xxl` (80px) tokens to create a gallery-like focus on content. 
- **Internal Padding:** Components use a strict 8px base unit.
- **Desktop:** 64px outside margins ensure content feels centered and significant.
- **Mobile:** Margins reduce to 20px, and large headlines scale down to the `mobile` variants defined in typography.

## Elevation & Depth
Depth is achieved through **Low-Contrast Outlines** and purposeful layering rather than heavy shadows.

- **Borders:** Use 1px solid `#E5E7EB` for most structural containers. This provides a "blueprint" feel—precise and thin.
- **Shadows:** When elevation is required (e.g., a floating action or a high-priority card), use a single, highly diffused "Ambient Shadow": `0 4px 20px rgba(0, 0, 0, 0.05)`.
- **Surfaces:** Use subtle tonal shifts between `#FFFFFF` (base) and `#F8F9FA` (inset components or sidebars) to indicate hierarchy without adding visual weight.

## Shapes
The shape language is **Soft (0.25rem)**, leaning toward the "Sharp" end of the spectrum. This reinforces the industrial, engineered feel of the system. 

- **Standard Elements:** 4px (0.25rem) radius for buttons and inputs.
- **Large Elements:** 8px (0.5rem) for cards and modals.
- **Strictness:** Avoid pill-shapes or high-radius circles except for status pips or specific iconography.

## Components
- **Buttons:** Primary buttons use a solid Safety Orange (`#FF9100`) with white text, 4px border radius, and no shadow. Secondary buttons use a Deep Slate border with no fill.
- **Inputs:** Fields feature 1px Steel borders. On focus, the border shifts to Safety Orange. Labels are always positioned above the field using the `label-md` style.
- **Cards:** White background, 1px `#E5E7EB` border, and 8px radius. Do not use shadows for standard cards; use them only for "active" or "hovered" states.
- **Chips:** Small, rectangular tags with a light gray background (`#F3F4F6`) and `label-sm` typography for categorizing industrial assets or status.
- **Lists:** High-density data lists should use 1px horizontal dividers and `body-md` text.
- **Data Tables:** Clean, no vertical borders. Header rows use `label-md` with a subtle gray background.