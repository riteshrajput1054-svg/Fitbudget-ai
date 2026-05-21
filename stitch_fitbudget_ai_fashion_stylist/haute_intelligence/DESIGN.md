---
name: Haute Intelligence
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#20201f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e5e2e1'
  on-surface-variant: '#cfc4c5'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#988e90'
  outline-variant: '#4c4546'
  surface-tint: '#c6c6c6'
  primary: '#c6c6c6'
  on-primary: '#303030'
  primary-container: '#000000'
  on-primary-container: '#757575'
  inverse-primary: '#5e5e5e'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#d0bcff'
  on-tertiary: '#3c0091'
  tertiary-container: '#000000'
  on-tertiary-container: '#8556f0'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#e9ddff'
  tertiary-fixed-dim: '#d0bcff'
  on-tertiary-fixed: '#23005c'
  on-tertiary-fixed-variant: '#5516be'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353535'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Sora
    fontSize: 36px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-md:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-margin: 2rem
  gutter: 1.5rem
  stack-lg: 4rem
  stack-md: 2rem
  stack-sm: 1rem
---

## Brand & Style
The design system embodies a fusion of ultra-luxury fashion editorial and cutting-edge artificial intelligence. It is designed to evoke a sense of "digital couture"—precise, exclusive, and visionary. The aesthetic targets high-net-worth individuals and fashion-forward tech enthusiasts who value curation over abundance.

The design movement is a hybrid of **Minimalism** and **Glassmorphism**. It utilizes a "Void and Light" philosophy, where the depth is created through varying levels of transparency and luminous accents rather than traditional shadows. The interface should feel like a premium physical device—cool to the touch, seamless, and reactive.

## Colors
The palette is rooted in an absolute "Deep Pitch Black" to provide an infinite canvas that makes imagery and text pop with cinematic intensity.

- **Primary & Neutral:** The interface relies heavily on #000000 and dark grays (#1A1A1A) to establish the dark mode foundation.
- **Accents:** "Metallic Silver" is used for subtle borders and secondary text. A "Futuristic Violet" (#8B5CF6) is reserved exclusively for AI-active states, processing indicators, and premium call-outs.
- **Gradients:** Use monochromatic linear gradients (Black to Dark Gray) for surface depth and a radial "Violet Glow" with a 40% blur for AI interactions. 
- **Glassmorphism:** Use white overlays at 5-10% opacity with a 20px-40px backdrop blur to create "frosted" layers.

## Typography
The typography strategy contrasts the technical precision of a geometric grotesque with the functional clarity of a humanist sans-serif.

- **Display & Headings:** Sora is used to provide a wide, futuristic, and "structured" look. For display sizes, tight letter-spacing is essential to mimic high-fashion mastheads.
- **Body & UI:** Inter is used for all functional text to ensure maximum readability against dark backgrounds. 
- **Hierarchy:** Use extreme weight contrast (e.g., SemiBold headlines next to Light body text) to create an editorial rhythm. Labels should always be uppercase with increased tracking for a premium feel.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop (12 columns) and a fluid 4-column grid on mobile. 

- **Whitespace:** Use generous "breathing room." Avoid crowding elements; the product should feel expensive, and in luxury, space is the ultimate indicator of value.
- **Margins:** Standardize 32px (2rem) side margins for mobile to create a "framed" editorial look.
- **Rhythm:** Use an 8px base unit, but prioritize large jumps in vertical spacing (32px, 64px, 128px) to separate distinct content sections.

## Elevation & Depth
In this design system, depth is communicated through **transparency and luminosity** rather than shadows.

1.  **Base Layer:** Solid #000000.
2.  **Surface Layer:** Semi-transparent dark grays or frosted glass (5% white with blur).
3.  **Borders:** Instead of shadows, use 1px "Hairline" borders. For elevated elements, use a linear gradient border (Top-Left: White 20%, Bottom-Right: White 0%).
4.  **AI Glow:** For the highest level of hierarchy (AI Stylist suggestions), use a soft, violet outer glow (drop shadow with 0px offset, large blur, and 0.3 opacity).

## Shapes
The shape language is defined by oversized, friendly radii that contrast with the "sharp" monochromatic color palette. 

All primary containers and cards must use a **24px (1.5rem)** corner radius. This "squircle" influence softens the technical nature of the AI. Smaller components like buttons or input fields should follow a slightly tighter 12px or 16px radius to maintain a sophisticated balance.

## Components
- **Buttons:** Primary buttons are Solid White with Black text. No icons unless necessary. Secondary buttons use the "Hairline" border style. Use a slight scale-up transform (1.02x) on hover.
- **Cards:** Use the Glassmorphism style. Background blur (30px) is mandatory. Content inside cards should have a 24px internal padding.
- **AI Stylist Bubbles:** Use a gradient border (Violet to Cyan) and a subtle pulse animation to indicate "Thinking" or "Active" states.
- **Inputs:** Minimalist bottom-border only or a subtle dark-gray container. Focus state should trigger a subtle violet glow.
- **Imagery:** All fashion photography should use a slight desaturation or high-contrast filter to align with the pitch-black UI.
- **Chips/Tags:** Small, pill-shaped, with 1px silver borders and uppercase label typography.