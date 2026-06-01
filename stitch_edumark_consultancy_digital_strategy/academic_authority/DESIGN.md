---
name: Academic Authority
colors:
  surface: '#f7fafd'
  surface-dim: '#d7dadd'
  surface-bright: '#f7fafd'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f4f7'
  surface-container: '#ebeef1'
  surface-container-high: '#e5e8eb'
  surface-container-highest: '#e0e3e6'
  on-surface: '#181c1e'
  on-surface-variant: '#45464d'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eef1f4'
  outline: '#75777e'
  outline-variant: '#c5c6ce'
  surface-tint: '#525e7d'
  primary: '#000a24'
  on-primary: '#ffffff'
  primary-container: '#14213d'
  on-primary-container: '#7c89aa'
  inverse-primary: '#b9c6ea'
  secondary: '#0058bc'
  on-secondary: '#ffffff'
  secondary-container: '#0070eb'
  on-secondary-container: '#fefcff'
  tertiary: '#000a22'
  on-tertiary: '#ffffff'
  tertiary-container: '#082047'
  on-tertiary-container: '#7589b6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d9e2ff'
  primary-fixed-dim: '#b9c6ea'
  on-primary-fixed: '#0d1b36'
  on-primary-fixed-variant: '#3a4664'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a41'
  on-secondary-fixed-variant: '#004493'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#b2c6f7'
  on-tertiary-fixed: '#011a41'
  on-tertiary-fixed-variant: '#32466f'
  background: '#f7fafd'
  on-background: '#181c1e'
  surface-variant: '#e0e3e6'
  white: '#FFFFFF'
  surface-alt: '#F5F8FB'
  accent-vibrant: '#1877F2'
  navy-deep: '#14213D'
  navy-muted: '#344871'
typography:
  display:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 20px
  max-width: 1280px
---

## Brand & Style

This design system establishes a visual language of reliability, global perspective, and academic excellence. It is designed for students and professionals seeking higher education pathways, where clarity and institutional trust are paramount.

The aesthetic follows a **Corporate / Modern** direction with a focus on:
- **Clarity and Precision:** High-density information presented with surgical organization.
- **Trust-Based Palette:** Deep navy foundations paired with energetic action colors to signify both stability and progress.
- **Functional Sophistication:** A balance between the warmth of educational support and the rigorous structure of a consultancy firm.

## Colors

The color strategy uses high-contrast navy tones to anchor the brand in authority. 

- **Primary (#14213D):** The foundation. Used for headers, primary text, and structural elements to convey seriousness.
- **Secondary (#1877F2):** The action color. Reserved for high-intent interactions, buttons, and critical links.
- **Tertiary (#344871):** Used for subtle accents, secondary buttons, or background sections that require more presence than a neutral.
- **Neutral (#F5F8FB):** The primary canvas. This cool-toned grey-white provides a clean, modern backdrop that reduces eye strain during long periods of information gathering.

## Typography

The choice of **Hanken Grotesk** across all levels ensures a cohesive, sharp, and modern appearance. It replaces the variable poppins/roboto mix with a more unified, high-end grotesque feel.

- **Scale:** High contrast between display titles and body text to facilitate quick scanning of service offerings.
- **Weights:** Use "Extrabold" or "Bold" for major headings to establish a clear hierarchy. Use "Regular" for body text to ensure maximum legibility at smaller sizes.
- **Readability:** Generous line heights are maintained to handle dense academic content, ensuring the interface never feels cluttered despite high information density.

## Layout & Spacing

The system utilizes a **Fixed Grid** model for desktop to maintain a prestigious, editorial feel, transitioning to a fluid layout for mobile.

- **Desktop (1280px+):** A 12-column grid with 24px gutters. Content is centered with wide 80px margins to provide "breathing room" for the eyes.
- **Tablet (768px - 1279px):** An 8-column grid with 20px margins.
- **Mobile (< 767px):** A 4-column grid with 20px margins.
- **Spacing Rhythm:** All spacing (padding, margins) must be increments of 4px. Use larger gaps (48px - 64px) between distinct content sections to reinforce a structured hierarchy.

## Elevation & Depth

To maintain a professional and clean look, depth is achieved primarily through **Tonal Layers** rather than heavy shadows.

- **Surface Layers:** Use white (#FFFFFF) for the primary content cards and containers sitting atop the neutral background (#F5F8FB).
- **Subtle Definition:** Instead of traditional shadows, use 1px solid borders in a very light grey or a low-opacity version of the tertiary color for card definitions.
- **Elevated States:** Only use soft, ambient shadows (Blur: 15px, Opacity: 5%, Color: Navy) for interactive elements like hover states on cards or navigation menus to suggest clickability without breaking the flat, professional aesthetic.

## Shapes

The shape language is **Soft** and restrained.

- **Components:** Standard buttons, input fields, and small cards use a 0.25rem (4px) corner radius. This provides a modern touch while maintaining a serious, institutional character.
- **Container Elements:** Larger sections or images can use `rounded-lg` (0.5rem) to slightly soften the layout.
- **Strictness:** Avoid pill-shaped buttons or overly rounded elements, as these lean too "consumer-tech" and detract from the consultancy’s authoritative tone.

## Components

### Buttons
- **Primary:** Solid `#1877F2` background with white text. High contrast, 4px radius, bold label.
- **Secondary:** Outline `#14213D` with 1.5px border. Used for less critical actions like "Learn More."

### Input Fields
- Understated styling: 1px border using a lightened version of the tertiary color. On focus, the border transitions to Primary Blue (#1877F2) with a very subtle inner glow.

### Cards
- White background, 1px light border, 4px corner radius. Used for service listings (e.g., "Study in Australia," "Visa Guidance"). Headers within cards should use `headline-md`.

### Chips / Badges
- Used for categories (e.g., "Full Scholarship," "High Success Rate"). Use a light tint of the primary color with dark navy text to maintain readability without overwhelming the visual field.

### List Items
- Structured with clear icons. Use the primary blue (#1877F2) for bullets or checkmarks to draw the eye to benefits and features.