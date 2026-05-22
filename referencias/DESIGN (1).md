---
name: L'Art du Chocolat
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
  on-surface-variant: '#4f4441'
  inverse-surface: '#323214'
  inverse-on-surface: '#f5f3c7'
  outline: '#817470'
  outline-variant: '#d3c3be'
  surface-tint: '#725950'
  primary: '#110402'
  on-primary: '#ffffff'
  primary-container: '#2d1b14'
  on-primary-container: '#9d8177'
  inverse-primary: '#e0c0b4'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#180000'
  on-tertiary: '#ffffff'
  tertiary-container: '#480000'
  on-tertiary-container: '#ee4f3c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#fddbd0'
  primary-fixed-dim: '#e0c0b4'
  on-primary-fixed: '#291710'
  on-primary-fixed-variant: '#584239'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#ffdad4'
  tertiary-fixed-dim: '#ffb4a8'
  on-tertiary-fixed: '#410000'
  on-tertiary-fixed-variant: '#920703'
  background: '#fefccf'
  on-background: '#1d1d03'
  surface-variant: '#e6e5b9'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '300'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.15em
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 32px
  margin-mobile: 24px
  margin-desktop: 64px
  section-gap: 128px
---

## Brand & Style
The brand personality is rooted in the "Ultra-Luxury/Elegant" category, positioned as a high-fashion atelier for confectionery. The design system prioritizes sensory appeal and exclusivity, evoking the feeling of a private tasting in a Parisian boutique. 

The visual style is a blend of **Minimalism** and **High-Contrast Editorial**. It utilizes generous whitespace to let high-end food photography breathe, treating each pastry as a piece of art. The interface is characterized by a sophisticated, "quiet luxury" aesthetic—relying on precise typography and thin metallic accents rather than heavy decorative elements.

## Colors
The palette is inspired by the raw ingredients and opulent presentation of gourmet sweets:
- **Deep Cocoa (#2D1B14):** Used for primary typography and structural elements to provide a grounded, rich foundation.
- **Champagne Gold (#D4AF37):** Reserved for thin borders, iconography, and subtle accents to convey prestige.
- **Cream (#FFFDD0):** The primary background color, offering a softer, more organic warmth than pure white.
- **Velvet Red (#8B0000):** An emotive accent color used sparingly for interactive highlights or to echo the fruit-based ingredients shown in the imagery.

## Typography
This design system employs a high-contrast typographic pairing to balance tradition with modernity. **Playfair Display** provides a romantic, editorial authority for headings, suggesting handcrafted quality. **Montserrat** is used for body text and functional labels, set with light weights and increased letter spacing to maintain a clean, breathable, and contemporary feel. Large-scale display type should be used as a design element itself, often overlapping with whitespace or photography.

## Layout & Spacing
The layout follows a **Fixed Grid** model for desktop, centered to create a focused, gallery-like experience. Spacing is intentionally "extravagant," using large gaps (128px+) between sections to ensure the user is never overwhelmed. 

Photography should utilize asymmetric placements, with some images breaking the grid or extending to the edge of the viewport to create a dynamic, high-fashion editorial flow. Gutters are wide to prevent any sense of clutter.

## Elevation & Depth
Depth is achieved through **Tonal Layering** and **Low-Contrast Outlines** rather than heavy shadows. 
- Surfaces use subtle shifts between the primary Cream and a slightly darker "Almond" shade to define hierarchy.
- Interactive elements and cards utilize 1px hairline borders in Champagne Gold (#D4AF37) or a semi-transparent Deep Cocoa.
- If shadows are necessary for floating elements (like modals), they must be extremely diffused and low-opacity, mimicking soft ambient light in a bright room.

## Shapes
The shape language is strictly **Sharp (0px)**. This choice reinforces the precision of high-end pastry work and aligns with architectural luxury. Sharp corners convey a sense of formal elegance and modern sophistication. Circles are only permitted for specific functional elements like radio buttons or profile avatars to provide a controlled contrast to the rectangular grid.

## Components
- **Buttons:** Primary buttons are solid Deep Cocoa with Cream text, using wide horizontal padding and uppercase Montserrat labels. Secondary buttons are outlined with 1px Champagne Gold hairlines.
- **Inputs:** Minimalist bottom-border only fields in Deep Cocoa. Labels use the small, uppercase Montserrat style and float above the line on focus.
- **Cards:** Borderless or using the 1px Gold hairline. Cards for pastries prioritize the image, with typography centered or subtly overlaying the bottom in a semi-transparent cream block.
- **Chips:** Small, sharp-edged rectangles with light gold backgrounds and cocoa text, used for flavor profiles (e.g., "70% Dark", "Limited Edition").
- **Transitions:** All page transitions and hover states must be "slow and silky," utilizing ease-in-out timing (approx 400-600ms) to mirror the luxury experience.
- **Additional Elements:** Thin horizontal gold dividers and high-resolution "product hero" sections that use parallax scrolling.