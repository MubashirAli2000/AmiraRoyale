---
name: Amira Royale
colors:
  surface: '#fff8f6'
  surface-dim: '#e4d7d4'
  surface-bright: '#fff8f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fef1ee'
  surface-container: '#f8ebe8'
  surface-container-high: '#f2e5e2'
  surface-container-highest: '#ece0dd'
  on-surface: '#201a19'
  on-surface-variant: '#504445'
  inverse-surface: '#362f2d'
  inverse-on-surface: '#fbeeeb'
  outline: '#837375'
  outline-variant: '#d5c2c4'
  surface-tint: '#80515b'
  primary: '#80515b'
  on-primary: '#ffffff'
  primary-container: '#f8bbc6'
  on-primary-container: '#764852'
  inverse-primary: '#f3b7c2'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e5e2e1'
  on-secondary-container: '#656464'
  tertiary: '#5d5e63'
  on-tertiary: '#ffffff'
  tertiary-container: '#cacad0'
  on-tertiary-container: '#54555a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9df'
  primary-fixed-dim: '#f3b7c2'
  on-primary-fixed: '#331019'
  on-primary-fixed-variant: '#663a43'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c9c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474646'
  tertiary-fixed: '#e2e2e8'
  tertiary-fixed-dim: '#c6c6cc'
  on-tertiary-fixed: '#1a1c20'
  on-tertiary-fixed-variant: '#45474c'
  background: '#fff8f6'
  on-background: '#201a19'
  surface-variant: '#ece0dd'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 56px
    fontWeight: '500'
    lineHeight: 64px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '500'
    lineHeight: 42px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '500'
    lineHeight: 48px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '500'
    lineHeight: 34px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  title-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '500'
    lineHeight: 28px
  title-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
  label-eyebrow:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.14em
  label-pill:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.08em
  label-md:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: 0.02em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  gutter: 1.5rem
  margin: 2rem
  space-xs: 0.5rem
  space-sm: 0.75rem
  space-md: 1.25rem
  space-lg: 2rem
  space-xl: 3.5rem
---

## Brand & Style

Amira Royale is a luxury feminine ecommerce brand specializing in hair extensions, wigs, and lash extensions. The target audience is style-conscious women seeking effortless glamour, salon-grade quality, and an elevated, indulgent shopping experience. The UI should evoke poise, confidence, and modern femininity—balancing editorial sophistication with approachable warmth.

This design system blends **Minimalism** with **High-Contrast Editorial Luxury**:
- **Airy Minimalism:** Generous whitespace, unhurried vertical rhythm, and restrained surface treatments allow product photography and hair textures to take center stage.
- **Editorial Contrast:** High-contrast serif headlines paired with crisp, utilitarian sans-serif body copy and uppercase eyebrow labels create a magazine-like hierarchy.
- **Tactile Restraint:** Pill-shaped interactive elements soften the sharp editorial grid, while thin silver hairlines provide structure without visual heaviness.

## Colors

The palette is strictly restrained to four core tones—soft blush, brand pink, deep black, and cool silver—alongside pure white (`#FFFFFF`) for high-clarity product surfaces. **Green, tan, brown, and gold must never be used anywhere in the interface.**

- **Neutral / Page Background (`#FCEFEC`):** The default canvas for all pages, establishing a warm, feminine, and airy foundation.
- **Primary (`#F8BBC6`):** Reserved for primary brand accents, pill-shaped secondary buttons, active states, and subtle editorial highlights.
- **Secondary (`#0E0E0E`):** Used for primary typography, high-impact dark editorial sections, and primary pill-shaped CTAs (paired with `#FFFFFF` text).
- **Tertiary (`#C9C9CF`):** Applied exclusively to 1px hairline dividers, subtle input borders, and understated structural details.
- **Surface (`#FFFFFF`):** Used for elevated product cards, modals, and drawers to ensure hair and lash photography remains color-accurate.

## Typography

The typographic hierarchy pairs **Playfair Display** for editorial headlines with **Inter** for clean, legible body copy and structured UI labels.

- **Headlines (`Playfair Display`):** Used for hero statements, section titles, and product collection headers. Italicized accents may be used sparingly within headlines to emphasize luxury or collection names.
- **Body (`Inter`):** Used for product descriptions, editorial storytelling, and cart/checkout details. Maintain generous line-height for an airy reading experience.
- **Eyebrow & Pill Labels (`Inter`):** `label-eyebrow` is always rendered in uppercase with wide tracking (`0.14em`) above major headings. `label-pill` is rendered in uppercase inside small, rounded pill badges placed directly above section headings or product cards to denote categories, new arrivals, or bestsellers.

## Layout & Spacing

The layout uses a **12-column fluid grid** on desktop, collapsing to **8 columns** on tablet (`768px–1023px`) and **4 columns** on mobile (`<768px`).

- **Airy Luxury Rhythm:** Generous vertical padding (`space-xl` and multiples thereof) separates major editorial bands, ensuring content never feels crowded.
- **Desktop (`>=1024px`):** Content is centered with a maximum container width of `1360px`, `1.5rem` gutters, and `2rem` outer margins. Product grids typically display 3 or 4 columns.
- **Tablet (`768px–1023px`):** Outer margins remain `2rem` with `1.25rem` gutters. Product grids reflow to 2 or 3 columns.
- **Mobile (`<768px`):** Outer margins tighten to `1.25rem` with `1rem` gutters. Product grids display 2 columns for browsing efficiency, while editorial sections stack into a single column.

## Elevation & Depth

Visual hierarchy is achieved through **tonal layering** and **low-contrast silver outlines** rather than heavy drop shadows.

- **Tonal Layers:** Alternating between the soft blush canvas (`#FCEFEC`), pure white product cards (`#FFFFFF`), and deep black editorial bands (`#0E0E0E`) naturally establishes depth and section boundaries.
- **Hairline Dividers:** Thin `1px` borders in silver (`#C9C9CF`) separate list items, footer columns, and form fields without adding visual weight.
- **Minimal Shadows:** Drop shadows are avoided on static cards. Only floating overlays (such as quick-view modals, cart drawers, and sticky navigation) may use a subtle, diffused ambient shadow (`0 12px 32px rgba(14, 14, 14, 0.08)`) to separate from the underlying page.

## Shapes

This design system uses a **pill-shaped** (`roundedness: 3`) language for interactive actions and badges, contrasted against clean, softly rounded or crisp rectangular frames for editorial imagery.

- **Pill Elements:** All primary and secondary buttons, category chips, and section pill labels use full pill rounding (`9999px`).
- **Cards & Containers:** Product cards and editorial image frames use subtle `0.5rem` to `1rem` corner radii to feel modern and refined without competing with the pill-shaped CTAs.

## Components

- **Buttons:** Always pill-shaped (`9999px` radius) with `label-md` typography and generous horizontal padding (`space-lg`).
  - *Primary CTA:* Deep black (`#0E0E0E`) fill with pure white (`#FFFFFF`) text.
  - *Secondary CTA:* Brand pink (`#F8BBC6`) fill with deep black (`#0E0E0E`) text.
  - *Ghost / Outline:* Transparent fill with a `1px` `#0E0E0E` or `#C9C9CF` border.
- **Pill Labels & Chips:** Small, uppercase `label-pill` badges placed above section headings or on product cards. Styled with `#F8BBC6` fill and `#0E0E0E` text, or `#FFFFFF` fill with a `1px` `#C9C9CF` border.
- **Product Cards:** Pure white (`#FFFFFF`) or transparent on `#FCEFEC` with a 3:4 portrait image ratio, `label-eyebrow` category tag, `Playfair Display` or `title-md` product name, and price. Include a subtle quick-add pill button on hover.
- **Input Fields:** Clean rectangular or softly rounded (`0.5rem`) inputs with `#FFFFFF` background, `1px` `#C9C9CF` border, and `#0E0E0E` focus border.
- **Checkboxes & Radio Buttons:** Minimal `1px` `#C9C9CF` borders; active states fill with `#0E0E0E` or `#F8BBC6`.
- **Lists:** Separated by `1px` `#C9C9CF` horizontal dividers with `space-md` vertical padding.
- **Ecommerce-Specific:**
  - *Shade & Length Selectors:* Circular swatches for hair/lash shades and pill-shaped chips for inch lengths, highlighting the active selection with a `1.5px` `#0E0E0E` ring.
  - *Cart Drawer:* Slide-over panel on `#FFFFFF` with `#FCEFEC` summary footer and a full-width black pill checkout button.