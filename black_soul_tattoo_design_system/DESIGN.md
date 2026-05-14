---
name: Black Soul Tattoo Design System
colors:
  surface: '#16130d'
  surface-dim: '#16130d'
  surface-bright: '#3d3931'
  surface-container-lowest: '#100e08'
  surface-container-low: '#1e1b15'
  surface-container: '#221f19'
  surface-container-high: '#2d2a23'
  surface-container-highest: '#38342d'
  on-surface: '#e9e1d7'
  on-surface-variant: '#d0c5b2'
  inverse-surface: '#e9e1d7'
  inverse-on-surface: '#343029'
  outline: '#99907e'
  outline-variant: '#4d4637'
  surface-tint: '#e6c364'
  primary: '#e6c364'
  on-primary: '#3d2e00'
  primary-container: '#c9a84c'
  on-primary-container: '#503d00'
  inverse-primary: '#755b00'
  secondary: '#cfc6b3'
  on-secondary: '#353023'
  secondary-container: '#4c4638'
  on-secondary-container: '#bdb4a3'
  tertiary: '#b9c4ff'
  on-tertiary: '#1e2b66'
  tertiary-container: '#9ba8eb'
  on-tertiary-container: '#2e3b77'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe08f'
  primary-fixed-dim: '#e6c364'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#584400'
  secondary-fixed: '#ebe1cf'
  secondary-fixed-dim: '#cfc6b3'
  on-secondary-fixed: '#1f1b10'
  on-secondary-fixed-variant: '#4c4638'
  tertiary-fixed: '#dde1ff'
  tertiary-fixed-dim: '#b9c3ff'
  on-tertiary-fixed: '#041451'
  on-tertiary-fixed-variant: '#35437e'
  background: '#16130d'
  on-background: '#e9e1d7'
  surface-variant: '#38342d'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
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
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  section-padding-desktop: 120px
  section-padding-mobile: 64px
---

## Brand & Style

The design system is rooted in a **Dark Noir / Tactile Minimalism** aesthetic. It targets a high-end clientele seeking mastery, precision, and an elevated studio experience. The emotional response is one of reverence—similar to entering a luxury watch boutique or a high-fashion atelier—where the art is the focus and the interface provides a silent, sophisticated gallery.

The style utilizes high-contrast typography, generous negative space, and physical metaphors such as ink-on-stone textures and fine-line metallic borders. It balances the "edginess" of tattoo culture with the "refinement" of luxury branding to build immediate trust and perceived value.

## Colors

The palette is intentionally restricted to maintain an atmosphere of exclusivity and focus.

- **Primary (Aged Gold):** Used sparingly for calls to action, active states, and hair-line borders. It represents the "needle" and the premium nature of the craft.
- **Backgrounds:** The primary deep black creates an infinite canvas, while the secondary dark grey provides structural depth for section transitions without breaking the moody immersion.
- **Typography (Bone White):** A softened white that reduces eye strain in dark mode and evokes the organic feel of aged parchment or bone.
- **Accents:** Use `accent_muted` for hover states or secondary iconography to ensure the primary gold remains impactful.

## Typography

Typography is the cornerstone of this design system. It utilizes a high-contrast serif for headlines to evoke history and artistry, paired with a functional sans-serif for legibility.

- **Headlines:** Use `playfairDisplay` with generous leading. For major section headers, use "Italic" styles occasionally to emphasize artistic flair.
- **Body:** `inter` is utilized for its exceptional clarity against dark backgrounds. Keep line lengths between 60-75 characters to maintain a high-end editorial feel.
- **Labels:** Small caps and increased letter spacing for labels (e.g., "ARTIST BIO", "AVAILABLE SLOTS") create a disciplined, architectural look.

## Layout & Spacing

This design system employs a **Fixed Grid** philosophy for desktop to maintain a gallery-like structure, transitioning to a fluid model for mobile.

- **Rhythm:** An 8px base unit drives all padding and margins. 
- **Whitespace:** Use aggressive vertical padding (`section-padding-desktop`) to isolate content blocks. This "luxury of space" communicates that the studio is not rushed and values every detail.
- **Grid:** A 12-column grid is used for desktop. Imagery should frequently break the grid or span 6-8 columns to emphasize the portfolio-centric nature of the business.

## Elevation & Depth

In a deep black environment, traditional shadows are ineffective. Instead, this design system uses **Tonal Layering** and **Illumination**:

- **Surface Levels:** The base level is `#0a0a0a`. Elevated elements (like cards or modals) use `#111111`.
- **Borders:** Depth is defined by 1px "Aged Gold" borders at 20-30% opacity. This creates a "wireframe" elegance.
- **Backdrop Blurs:** When modals are present, use a heavy 20px blur with a 60% black tint to maintain focus while showing the "dark stone" textures behind.
- **Textures:** Subtle, low-opacity (5%) noise or ink-wash overlays should be applied to `#111111` surfaces to add a tactile, organic quality.

## Shapes

The design system utilizes **Sharp (0px)** edges to communicate precision, discipline, and a modern architectural aesthetic. 

- **Exceptions:** Circular shapes are reserved strictly for artist avatars or secondary action icons to provide a soft contrast to the otherwise rigid, professional structure. 
- **Framing:** Use "double-border" frames (a 1px gold line set 8px inside a container) for hero images to evoke a museum-frame feeling.

## Components

### Buttons
- **Primary:** No fill. 1px solid `primary_color_hex`. Text in `label-sm`. Hover state: Solid `primary_color_hex` fill with black text.
- **Secondary:** No border. Bone White text with a subtle underline that expands on hover.

### Cards (Artist/Work)
- **Styling:** Background `#111111`, sharp corners, no shadow. 
- **Image handling:** Desaturated or high-contrast black and white photography that returns to full color on hover.

### Inputs
- **Styling:** Bottom-border only (1px Bone White). Background is transparent. Placeholder text is muted gold. Focus state animates the border color to full Aged Gold.

### Navigation
- **Header:** Sticky, semi-transparent black with a backdrop blur. Links use `label-sm`.
- **CTA:** The "Book Now" button in the navigation is always the primary gold-bordered style.

### Unique Component: "The Signature"
- A signature-style brush script or elegant serif element used as a decorative watermark behind section titles to reinforce the "Black Soul" identity.