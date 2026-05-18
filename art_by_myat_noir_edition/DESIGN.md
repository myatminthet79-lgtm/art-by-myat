---
name: Art By Myat Noir Edition
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#cfc4c5'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#988e90'
  outline-variant: '#4c4546'
  surface-tint: '#c6c6c6'
  primary: '#c6c6c6'
  on-primary: '#303030'
  primary-container: '#000000'
  on-primary-container: '#757575'
  inverse-primary: '#5e5e5e'
  secondary: '#ffb599'
  on-secondary: '#5a1c00'
  secondary-container: '#7f2b02'
  on-secondary-container: '#ff9c75'
  tertiary: '#c6c6c6'
  on-tertiary: '#303030'
  tertiary-container: '#000000'
  on-tertiary-container: '#757575'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#ffdbce'
  secondary-fixed-dim: '#ffb599'
  on-secondary-fixed: '#370e00'
  on-secondary-fixed-variant: '#7f2b02'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 24px
  section-gap: 120px
---

## Brand & Style

The design system is anchored in **Noir Elegance**, a dramatic evolution of bridal artistry that emphasizes high-contrast mystery and high-end modernism. It targets a bold, avant-garde clientele who views bridal beauty through a lens of editorial fashion and cinematic drama.

The visual direction follows a **Pitch Black Minimalism** approach. By utilizing an absolute black primary palette against a dark environment, the system creates an "infinite depth" feel. The emotional response is one of powerful sophistication, exclusivity, and intense focus, where the makeup artistry emerges from the shadows like a spotlight in a dark gallery.

## Colors

The palette shifts from soft bridal tones to a commanding **Shadow & Ember** scheme, optimized for a deep dark mode experience.

*   **Primary (Obsidian Black):** The core identity. Used for primary surfaces and branding elements to create a seamless, infinite backdrop.
*   **Secondary (Burnt Sienna):** A deep, earthy orange (#7C2900) used for interactive states, call-to-action highlights, and accents. It provides a warm, glowing contrast to the monochromatic base.
*   **Surface (Pitch Black):** The foundation of the UI. It utilizes true blacks (#000000) to maintain a "Noir" aesthetic, allowing imagery to pop with maximum vibrance.
*   **Neutral (Cool Grays):** Reserved for secondary typography and borders to ensure legibility without breaking the dark immersion.

Avoid light-colored backgrounds. Content should feel as though it is illuminated by a singular, warm light source within a dark room.

## Typography

The typographic hierarchy relies on the contrast between the classic, high-contrast **Playfair Display** and the modern, geometric **Plus Jakarta Sans**.

*   **Headlines:** Use Playfair Display for all titles. Large display type should use a slight negative letter-spacing to enhance the editorial feel.
*   **Body Text:** Plus Jakarta Sans provides a clean, breathable reading experience. Use generous line-heights (1.5x minimum) to reinforce the "airy" brand pillar, ensuring high readability against dark surfaces.
*   **Labels & Buttons:** Use uppercase Plus Jakarta Sans with increased letter-spacing for a sophisticated, "boutique" navigation feel.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model to maintain a sense of structured elegance. 

*   **Desktop:** 12-column grid with wide 80px side margins to force content into a central, focused column. 
*   **Mobile:** 4-column grid with 24px margins.
*   **Rhythm:** An 8px base unit governs all padding and margins. Vertical rhythm is intentionally loose; sections are separated by significant gaps (`120px+`) to emphasize a premium, unhurried browsing experience.
*   **Alignment:** Headlines are typically centered for landing sections, while body content remains left-aligned for readability in service descriptions and forms.

## Elevation & Depth

Visual hierarchy is achieved through **Obsidian Layering** and **Ember Glows**.

1.  **The Base:** Pure Black (#000000) is the lowest layer, creating a sense of infinite void.
2.  **Floating Elements:** Cards and containers use a very subtle tonal lift (Dark Charcoal) and a sharp, low-opacity border rather than heavy shadows to maintain a clean, modern look.
3.  **Accent Depth:** Interactive elements use a soft, diffused outer glow using the Secondary color (#7C2900) to mimic a light source behind the component.
4.  **Glassmorphism:** Navigation bars and selection overlays use a heavy backdrop blur (20px) with a semi-transparent Black fill (90% opacity).
5.  **Dividers:** Use hairline strokes (1px) in 10% opacity Burnt Sienna to separate content elegantly without introducing visual clutter.

## Shapes

The shape language is **Softly Structured**. 

*   **Radius:** Standard components like buttons and input fields use a `0.5rem` (8px) radius. This provides a balance between the severity of the black palette and the softness of bridal artistry.
*   **Larger Containers:** Testimonial cards or image galleries should use `1.5rem` (24px) to feel welcoming.
*   **Buttons:** Call-to-action buttons are fully rounded (pill-shaped) to distinguish them as the primary interactive elements.
*   **Imagery:** Portfolio photos should occasionally use "Arch" shapes or circular crops to break the rigidity of the grid and evoke classic architectural elegance.

## Components

*   **Buttons:** Primary buttons feature a solid Burnt Sienna fill with White text. Text is uppercase for a premium feel. Secondary buttons use a Black fill with a Burnt Sienna border.
*   **Input Fields:** Ghost-style inputs with a bottom-only border in Burnt Sienna. Focus states use a soft Sienna glow to guide the user.
*   **Cards:** Minimalist cards using tonal layering (slightly lighter than background) and the "Obsidian Layering" defined in the Elevation section.
*   **Chips:** Used for "Service Tags". These are semi-transparent Burnt Sienna with White text.
*   **Background Accents:** Deploy minimal, high-contrast graphic elements at 5% opacity to act as "watermarks" within the black environment.
*   **Booking Widget:** A dedicated high-surface-area component with a deep Burnt Sienna gradient to draw the eye for conversions.