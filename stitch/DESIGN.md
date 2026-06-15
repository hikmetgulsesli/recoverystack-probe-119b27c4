---
name: RecoveryStack Probe
colors:
  surface: '#111318'
  surface-dim: '#111318'
  surface-bright: '#37393e'
  surface-container-lowest: '#0c0e12'
  surface-container-low: '#1a1c20'
  surface-container: '#1e2024'
  surface-container-high: '#282a2e'
  surface-container-highest: '#333539'
  on-surface: '#e2e2e8'
  on-surface-variant: '#c1c6d7'
  inverse-surface: '#e2e2e8'
  inverse-on-surface: '#2f3035'
  outline: '#8b90a0'
  outline-variant: '#414755'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e69'
  primary-container: '#4b8eff'
  on-primary-container: '#00285c'
  inverse-primary: '#005bc1'
  secondary: '#a6e6ff'
  on-secondary: '#003543'
  secondary-container: '#14d1ff'
  on-secondary-container: '#00566b'
  tertiary: '#ffb595'
  on-tertiary: '#571e00'
  tertiary-container: '#ef6719'
  on-tertiary-container: '#4c1a00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#b7eaff'
  secondary-fixed-dim: '#4cd6ff'
  on-secondary-fixed: '#001f28'
  on-secondary-fixed-variant: '#004e60'
  tertiary-fixed: '#ffdbcc'
  tertiary-fixed-dim: '#ffb595'
  on-tertiary-fixed: '#351000'
  on-tertiary-fixed-variant: '#7c2e00'
  background: '#111318'
  on-background: '#e2e2e8'
  surface-variant: '#333539'
typography:
  display-sm:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  code-md:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.02em
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 10px
    fontWeight: '700'
    lineHeight: 12px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-padding: 16px
  gutter: 8px
  component-gap: 4px
  table-row-height: 32px
---

## Brand & Style

The design system is engineered for high-stakes technical operations and rapid incident response. It prioritizes a **Technical & Precise** aesthetic, moving away from decorative elements to focus on "data-at-a-glance" efficiency. The emotional response is one of calm authority and deterministic control.

The style draws from **Minimalism** and **Geist-inspired Technicality**, utilizing high-density layouts, subtle borders instead of shadows, and specific typographic shifts to distinguish between UI controls and system data. Every pixel must serve a functional purpose, ensuring that engineers can navigate complex recovery paths without visual friction.

## Colors

The palette is strictly dark-mode, rooted in deep charcoal and navy tones to reduce eye strain during extended monitoring sessions. 

- **Primary (Azure):** Reserved for primary actions, active states, and focus indicators.
- **Surface & Backgrounds:** Use a tiered "Obsidian" scale. The base layer is the darkest, with secondary containers using slightly lighter navy-charcoal to create depth without relying on shadows.
- **Semantic Accents:** These are the most vibrant elements in the UI. **Emerald** for healthy nodes, **Amber** for degraded performance, and **Crimson** for critical failures. 
- **Borders:** Use a consistent low-opacity silver-grey for structural definition.

## Typography

This design system utilizes a dual-font strategy to separate UI intent from system output. 

- **UI Interface:** Use **Hanken Grotesk** for all navigation, labels, and headers. It is sharp and professional, maintaining legibility even at small scales.
- **System Data:** Use **JetBrains Mono** for all technical IDs, stack traces, IP addresses, and log outputs. The monospaced nature ensures that columns of data align perfectly for visual scanning.
- **Density:** Favor smaller font sizes (12px-14px) for body text to maximize information density. Use uppercase labels with increased letter spacing for section headers within sidebars.

## Layout & Spacing

The layout follows a **Fluid Grid** model with high-density spacing. 

- **Grid:** A 12-column grid system is used for the main content area, while the primary navigation is a fixed 64px sidebar (collapsed) or 240px (expanded).
- **Rhythm:** All spacing is based on a **4px scale**. Standard gaps between related elements should be 4px or 8px. 
- **Tables:** Data tables are the core of the experience. They should use a 32px row height with minimal padding to allow as many rows as possible to be visible above the fold.
- **Responsive:** On smaller screens, the sidebar moves to a bottom tray or hidden drawer, and the 12-column grid collapses to a single-column stack, prioritizing the most critical "Health Status" widgets.

## Elevation & Depth

This design system avoids traditional drop shadows in favor of **Tonal Layers** and **Subtle Outlines**.

- **Level 0 (Base):** The darkest navy (#0A0C10) used for the application background.
- **Level 1 (Cards/Panels):** A slightly lighter charcoal (#161B22) with a 1px solid border (#30363D).
- **Level 2 (Modals/Popovers):** Surface color remains Level 1, but adds a subtle Azure-tinted outer glow (2px blur, 10% opacity) to signify interaction priority.
- **Active States:** Elements being hovered or selected should utilize a 1px Azure border rather than an elevation change.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a clean, modern edge that feels engineered rather than organic.

- **Standard Elements:** Buttons, inputs, and small cards use a 4px (0.25rem) radius.
- **Outer Containers:** Larger dashboard widgets and main panels use 8px (0.5rem) to provide a structural frame.
- **Status Badges:** Use a "squircle" or slightly more rounded edge (0.5rem) to distinguish them from interactive buttons.
- **Monospace Blocks:** Terminal or code blocks should maintain the standard 4px radius for consistency.

## Components

- **Buttons:** Use a solid Azure background for primary actions. Secondary actions use a ghost style (transparent background, 1px border). Sizing should be "Compact" (28px height).
- **Status Badges:** Small, high-contrast pills. They must include both the semantic color (e.g., Crimson) and a text label (e.g., CRITICAL) for accessibility.
- **Data Tables:** Headers must be sticky. Rows should have a subtle hover state (#1C2128). Use monospaced font for all cell data except for human-readable descriptions.
- **Inputs:** Dark background (#0D1117) with a 1px border. The border turns Azure on focus. Use JetBrains Mono for the input text.
- **Sidebars:** Persistent left-hand navigation. Icons should be simple line-art (20px) with Azure active states.
- **Recovery Path Cards:** Specialized cards that highlight a sequence of actions. They should use a "Success" or "Error" left-border accent (4px width) to denote the current state of that recovery flow.