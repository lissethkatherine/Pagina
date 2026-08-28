---
name: Dev Emergency Kit
colors:
  surface: '#131315'
  surface-dim: '#131315'
  surface-bright: '#39393b'
  surface-container-lowest: '#0e0e10'
  surface-container-low: '#1b1b1d'
  surface-container: '#1f1f21'
  surface-container-high: '#2a2a2c'
  surface-container-highest: '#353437'
  on-surface: '#e5e1e4'
  on-surface-variant: '#e4beba'
  inverse-surface: '#e5e1e4'
  inverse-on-surface: '#303032'
  outline: '#ab8986'
  outline-variant: '#5b403e'
  surface-tint: '#ffb3ae'
  primary: '#ffb3ae'
  on-primary: '#68000b'
  primary-container: '#ff5352'
  on-primary-container: '#5c0008'
  inverse-primary: '#ba1724'
  secondary: '#a6e6ff'
  on-secondary: '#003543'
  secondary-container: '#14d1ff'
  on-secondary-container: '#00566b'
  tertiary: '#ffba20'
  on-tertiary: '#412d00'
  tertiary-container: '#bc8700'
  on-tertiary-container: '#392600'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad7'
  primary-fixed-dim: '#ffb3ae'
  on-primary-fixed: '#410004'
  on-primary-fixed-variant: '#930014'
  secondary-fixed: '#b7eaff'
  secondary-fixed-dim: '#4cd6ff'
  on-secondary-fixed: '#001f28'
  on-secondary-fixed-variant: '#004e60'
  tertiary-fixed: '#ffdea8'
  tertiary-fixed-dim: '#ffba20'
  on-tertiary-fixed: '#271900'
  on-tertiary-fixed-variant: '#5e4200'
  background: '#131315'
  on-background: '#e5e1e4'
  surface-variant: '#353437'
typography:
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-code:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 14px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 0.5rem
  sm: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  gutter: 1rem
  margin-mobile: 1rem
  margin-desktop: 2rem
---

## Brand & Style

The design system is engineered for high-pressure developer environments where speed of information retrieval and clarity of action are paramount. The visual style is a fusion of **Modern Corporate** and **Technical Minimalism**, leaning into a "command center" aesthetic that balances urgency with professional organization.

The UI utilizes a "Focus-First" philosophy, where heavy whitespace (or "dark space") directs the eye toward high-visibility emergency triggers and critical status indicators. It adopts a refined technical edge using subtle monospaced accents to appeal to developer sensibilities without sacrificing the legibility of a high-fidelity productivity suite.

## Colors

This design system employs a deep, layered dark mode palette to minimize eye strain during late-night incidents.

- **Primary (Emergency):** A high-visibility red used exclusively for critical alerts, "Stop the world" actions, and active incident states.
- **Secondary (Tech):** An electric cyan used for primary navigation, active focus states, and interactive code-related elements.
- **Warning & Success:** Amber and Green are used for non-critical status updates and health checks.
- **Surface Strategy:** The background is near-black (#0A0A0B). UI containers use slightly lighter charcoal (#141416) to create depth without the need for heavy shadows.

## Typography

The typography strategy prioritizes hierarchy and technical clarity. 

- **Headlines:** Use **Geist** for a sharp, modern, and slightly condensed feel that maximizes horizontal space.
- **Body:** Use **Inter** for its exceptional readability in dense information displays.
- **Labels & Data:** Use **JetBrains Mono** for all metadata, timestamps, terminal outputs, and status tags to reinforce the developer-centric nature of the tool.

Use the `label-caps` style for section headers within sidebars or small metadata groupings to create clear visual separation.

## Layout & Spacing

The layout utilizes a **Fixed Grid** model for the main content area (max-width: 1440px) to ensure dashboards remain scannable without excessive eye travel. 

- **Grid:** 12-column layout on desktop, 4-column on mobile.
- **Rhythm:** A strict 4px base unit controls all spacing. 
- **Sidebars:** A fixed left navigation sidebar (240px) and an optional "Context/Inspector" right sidebar (320px) for incident details.
- **Density:** High density. Elements are packed closely to ensure maximum "above the fold" information, using `0.5rem` to `1rem` as the standard gap between functional units.

## Elevation & Depth

This design system eschews traditional soft shadows in favor of **Tonal Layers** and **Glassmorphism**.

1.  **Level 0 (Background):** Base surface (#0A0A0B).
2.  **Level 1 (Cards/Panels):** Raised surface (#141416) with a subtle 1px border (#262626).
3.  **Level 2 (Overlays/Modals):** Semi-transparent background blur (20px) with 40% opacity of the surface color.
4.  **Interaction:** On hover, cards should not lift; instead, the border color should shift to the Secondary Cyan (#00D1FF) at 30% opacity to indicate focus.

## Shapes

The shape language is "Soft-Technical." Elements use a 0.25rem (4px) base radius to maintain a precise, structured appearance that feels modern but not aggressive.

- **Standard Elements:** 4px radius (Buttons, Inputs, Cards).
- **Large Containers:** 8px radius (Modals, Main Dashboard Sections).
- **Status Pills:** Fully rounded (pill-shaped) to distinguish them from functional buttons.

## Components

### Buttons
- **Primary (Emergency):** Solid #FF4D4D with white text. High-contrast.
- **Secondary (Tech):** Outline #00D1FF with 10% fill.
- **Ghost:** No background, JetBrains Mono text for utility actions.

### Cards
- **Incident Card:** 1px solid border. Left-edge accent border (4px width) colored by priority status (Red for P0, Amber for P1).
- **Data Card:** Subtle glassy background with JetBrains Mono labels in the top-right corner.

### Inputs & Terminal
- **Input Fields:** Darker than the card surface (#0A0A0B) with a 1px border. Focus state uses a Cyan outer glow (0px 0px 0px 2px #00D1FF33).
- **Terminal View:** Pure black background, #00E676 (Success Green) text, and a blinking block cursor.

### Status Indicators
- **Pulse:** Emergency items should include a subtle 2s ease-in-out opacity pulse on the Primary Red background to denote real-time activity.
- **Progress Bars:** Thin 4px height. Unfilled state is #262626. Filled state uses a linear gradient from Secondary Cyan to Success Green.

### Additional Components
- **The "Kill Switch":** A distinct, guarded button component requiring a double-click or hold to trigger "Emergency Mode" system-wide.