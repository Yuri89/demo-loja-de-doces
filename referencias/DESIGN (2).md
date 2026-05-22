---
name: Dulcet Essence
colors:
  surface: '#f7fce3'
  surface-dim: '#d8dcc4'
  surface-bright: '#f7fce3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f6dd'
  surface-container: '#ecf0d8'
  surface-container-high: '#e6ebd2'
  surface-container-highest: '#e0e5cc'
  on-surface: '#191d0e'
  on-surface-variant: '#50453b'
  inverse-surface: '#2e3222'
  inverse-on-surface: '#eff3da'
  outline: '#82756a'
  outline-variant: '#d4c4b7'
  surface-tint: '#7d562d'
  primary: '#7d562d'
  on-primary: '#ffffff'
  primary-container: '#d4a373'
  on-primary-container: '#5b3912'
  inverse-primary: '#f0bd8b'
  secondary: '#8b4c50'
  on-secondary: '#ffffff'
  secondary-container: '#ffafb1'
  on-secondary-container: '#7b3f42'
  tertiary: '#665e45'
  on-tertiary: '#ffffff'
  tertiary-container: '#b7ac8f'
  on-tertiary-container: '#484029'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcbd'
  primary-fixed-dim: '#f0bd8b'
  on-primary-fixed: '#2c1600'
  on-primary-fixed-variant: '#623f18'
  secondary-fixed: '#ffdada'
  secondary-fixed-dim: '#ffb3b5'
  on-secondary-fixed: '#380b10'
  on-secondary-fixed-variant: '#6f3539'
  tertiary-fixed: '#eee2c2'
  tertiary-fixed-dim: '#d2c6a7'
  on-tertiary-fixed: '#211b08'
  on-tertiary-fixed-variant: '#4e462f'
  background: '#f7fce3'
  on-background: '#191d0e'
  surface-variant: '#e0e5cc'
typography:
  display-lg:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  xxl: 80px
  gutter: 24px
  margin: 32px
---

## Brand & Style

The design system is centered on "Sophisticated Indulgence." It targets a discerning audience that views confectionery as an experience rather than just a treat. The visual identity bridges the gap between a high-end boutique and a warm, inviting neighborhood shop.

The style is a hybrid of **Minimalism** and **Tactile Softness**. By utilizing expansive whitespace (cream) and generous padding, the product photography is elevated to an editorial level. The interface feels "edible" through the use of organic shapes and soft, diffused shadows that suggest depth without harshness. The goal is to evoke an immediate sensory response—the "desire" mentioned in the brief—by making every UI element feel as polished and smooth as a glazed truffle.

## Colors

The palette is inspired by the raw ingredients of a premium candy shop:
- **Primary (Soft Caramel):** Used for primary actions, active states, and artisanal highlights. It provides warmth and a sense of "richness."
- **Secondary (Dusty Pink):** Used for promotional accents, heart-felt interactions (likes/favorites), and delicate UI flourishes. It adds the "sweetness."
- **Tertiary (Warm Cream):** The foundational surface color. It replaces pure white to avoid a clinical feel, ensuring the atmosphere remains "welcoming."
- **Neutral (Cocoa Grey):** A muted, dark earth tone used for body text and subtle borders to ensure high legibility while maintaining the organic theme.

## Typography

The typography strategy pairs the expressive, geometric personality of **Epilogue** for headings with the soft, friendly approachability of **Plus Jakarta Sans** for functional text. 

Headings should be treated with editorial care—using tighter letter-spacing for large display titles to create a high-fashion, boutique look. Body text maintains generous line heights to ensure a breezy, effortless reading experience. Script-like qualities are injected through specific decorative "flourish" components (like pull-quotes or hand-written signatures) that sit outside the core typographic scale to maintain professional readability.

## Layout & Spacing

This design system employs a **Fixed Grid** for desktop (12-column, 1140px max-width) and a **Fluid Grid** for mobile. The spacing rhythm is based on a 4px baseline, but defaults to larger increments (24px+) to reinforce the sense of luxury and "breathing room."

Layouts should favor asymmetry in image placement to mimic high-end food magazines. Use "xxl" spacing between major sections to ensure the user never feels rushed, encouraging a slow, "tasting" pace of navigation.

## Elevation & Depth

Elevation is communicated through **Ambient Shadows** that are ultra-diffused and tinted with the Primary (Caramel) color. Shadows should never be pure black; they use a low-opacity hex like `#D4A37320` to maintain the warmth of the cream background.

Surface tiers are minimal:
- **Level 0 (Floor):** Warm Cream background.
- **Level 1 (Cards/Inputs):** White or slightly lighter cream with a "Soft" shadow (12px blur, 4px Y-offset).
- **Level 2 (Modals/Dropdowns):** Pronounced "Deep" shadow (30px blur, 10px Y-offset) to create a floating, ethereal effect.
- **Level 3 (Interactive):** Hover states should "lift" slightly with an increased shadow spread, suggesting a tactile, pressable quality.

## Shapes

The shape language is consistently **Rounded**, avoiding all sharp angles to maintain the "soft" and "friendly" brand promise. 

Standard components (buttons, inputs) utilize the base `0.5rem` radius. Large containers and featured product cards should lean into `rounded-xl` (1.5rem) to mimic the smooth, rounded edges of candies, chocolates, and pastries. Decorative elements, such as image masks, can occasionally use asymmetric rounded corners (e.g., top-left and bottom-right only) to add a playful, artisanal touch.

## Components

### Buttons
Primary buttons use the Caramel color with white text, featuring a subtle inner-glow to look slightly convex (like a candy). Secondary buttons use a Dusty Pink outline with a Cream fill.

### Cards
Product cards are the hero of this system. They should feature a "floating" image of the candy that slightly overlaps the card boundary. Use high-quality photography with a blurred background (bokeh) to emphasize the product's texture.

### Input Fields
Inputs use a soft, low-contrast border in a darker cream. On focus, the border transitions to Caramel and the shadow deepens to provide a clear tactile feedback.

### Chips & Tags
Used for flavor profiles (e.g., "Salty," "Sweet," "Vegan"). These are pill-shaped with light pastel fills derived from the Secondary color palette, using high-transparency to look like "glass" or "glaze."

### Lists
Lists for ingredients or menu items should use custom "sugar pearl" bullet points—small, circular icons in Dusty Pink.

### Additional Components: "The Flavor Tray"
A unique carousel component for this design system that mimics a box of chocolates, where users can "peek" at different categories by hovering over stylized icons before clicking into a collection.