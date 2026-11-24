---
name: Cinematic Obsidian
colors:
  surface: '#0e1320'
  surface-dim: '#0e1320'
  surface-bright: '#343947'
  surface-container-lowest: '#090e1b'
  surface-container-low: '#161b29'
  surface-container: '#1a1f2d'
  surface-container-high: '#252a38'
  surface-container-highest: '#303443'
  on-surface: '#dee2f5'
  on-surface-variant: '#cbc3d7'
  inverse-surface: '#dee2f5'
  inverse-on-surface: '#2b303e'
  outline: '#958ea0'
  outline-variant: '#494454'
  surface-tint: '#d0bcff'
  primary: '#d0bcff'
  on-primary: '#3c0091'
  primary-container: '#a078ff'
  on-primary-container: '#340080'
  inverse-primary: '#6d3bd7'
  secondary: '#ffb95f'
  on-secondary: '#472a00'
  secondary-container: '#ee9800'
  on-secondary-container: '#5b3800'
  tertiary: '#ffb0cd'
  on-tertiary: '#640039'
  tertiary-container: '#f751a1'
  on-tertiary-container: '#570032'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5516be'
  secondary-fixed: '#ffddb8'
  secondary-fixed-dim: '#ffb95f'
  on-secondary-fixed: '#2a1700'
  on-secondary-fixed-variant: '#653e00'
  tertiary-fixed: '#ffd9e4'
  tertiary-fixed-dim: '#ffb0cd'
  on-tertiary-fixed: '#3e0022'
  on-tertiary-fixed-variant: '#8c0053'
  background: '#0e1320'
  on-background: '#dee2f5'
  surface-variant: '#303443'
typography:
  headline-xl:
    fontFamily: Space Grotesk
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.03em
  headline-xl-mobile:
    fontFamily: Space Grotesk
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Space Grotesk
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: 0em
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: -0.01em
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0em
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
    letterSpacing: 0.01em
  label-lg:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.04em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '600'
    lineHeight: 12px
    letterSpacing: 0.06em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  gutter: 0.75rem
  gutter-desktop: 1.25rem
  margin: 1rem
  margin-desktop: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system delivers an immersive, pro-grade cinematic studio experience built natively for mobile directors, creators, and visual storytellers. The environment evokes the focused discipline of a Hollywood editing suite merged with the forward-facing power of generative AI. 

The aesthetic is anchored in **Cinematic Glassmorphism and Deep Void Minimalism**:
- **Atmospheric Void:** The interface recedes into multi-tiered obsidian black canvases, ensuring user-generated video renders, aspect ratios, and color grading pop with maximum luminance.
- **Neon Volumetrics:** Directed cinematic accents—electric violet, radiant magenta, and hot amber—are deployed strictly as communicative signals: active generative states, rendering pipelines, credit currencies, and playback heads.
- **Tactile Precision:** Touch targets are weighted, thumb-accessible, and physically responsive with micro-blur surfaces and frosted specular borders, giving creators instantaneous confidence during high-compute generative tasks.

## Colors

The palette establishes an OLED-optimized visual field with calibrated specular neon highlights.

### Surface Hierarchy
- **Canvas Base (`#0A0D14`):** The absolute grounding canvas; pure, cold obsidian void that prevents eye fatigue in dark production environments.
- **Surface Elevation 1 (`#101522`):** Structural panels, bottom sheets, navigation dock, and collapsed studio drawers.
- **Surface Elevation 2 (`#182032`):** Floating controls, active timeline blocks, and layered modal sheets.
- **Glass Frost (`rgba(16, 21, 34, 0.72)`): Backing fill for translucent overlay modules, contextual controls, and floating toolbars with native backdrop filters.

### Chromatic Accents & Semantic Roles
- **Electric Violet (`#8B5CF6` - Primary):** The signature AI engine color. Used for generative execution triggers, active node links, model selection, and core interactive states.
- **Cinematic Amber (`#F59E0B` - Secondary):** The currency and state tone. Dedicated to generative credit meters, camera angle markers, keyframe points, and playback heads.
- **Neon Magenta (`#EC4899` - Tertiary):** High-energy feedback. Reserved for style-blend filters, video upscaling triggers, and motion vector tags.
- **Text & Contrast Tokens:** 
  - Primary text: `#F8FAFC` (pure luminescent white-slate)
  - Secondary text: `#94A3B8` (cool muted slate)
  - Ghost border stroke: `rgba(255, 255, 255, 0.08)` to `rgba(139, 92, 246, 0.3)` on active states.

## Typography

The typographic hierarchy fuses the structured futuristic posture of **Space Grotesk** for cinematic headers with the ultra-legible clarity of **Inter** for dense prompt inputs and script settings. Technical metadata, timecodes, frame counters (FPS), and credit tokens use **JetBrains Mono** for monospaced tabular alignment.

### Application Rules
- **Display & Headings:** Rendered with tight tracking to evoke contemporary movie titles and technical studio monitors. Keep uppercase treatments strictly for short labels and screen titles (`headline-sm`).
- **Prompt Inputs & Narrative Text:** Inter at `body-md` and `body-lg` balances compact touch targets with prolonged reading comfort during storyboard generation.
- **Studio Metadata & Timecodes:** JetBrains Mono is mandatory across video duration counters, resolution badges (e.g., `4K // 60FPS`), and credit quantities to avoid optical jitter during real-time rendering count-ups.

## Layout & Spacing

The layout is architected around a mobile-first viewport with thumb-zone optimization for one-handed studio operations.

### Grid & Ergonomics
- **Mobile (Phone):** Fluid 4-column layout with `1rem` safe-margin edges and `0.75rem` gutters. Primary action controls anchor within the lower 35% thumb zone.
- **Tablet / Large Mobile Foldable:** Fluid 8-column layout. Storyboard and preview monitors take top/left priority while timeline and parameter decks snap to bottom/right split planes.
- **Desktop / Web Preview:** 12-column fixed workspace bounded by `1440px` max-width with `1.25rem` gutters and `2rem` margins.

### Vertical Rhythm
Interface modules follow a consistent 4px/8px incremental base rhythm. Timeline scene clips snap strictly to horizontal intervals governed by `space-sm` (`0.5rem`) gaps, ensuring scene strips remain visually segmented without border clutter.

## Elevation & Depth

Visual hierarchy uses frosted optical depth, translucent layering, and subtle neon atmospheric light bleed.

### Surface Tiers
- **Tier 0 (Backdrop Void):** `#0A0D14` canvas. Unlit, matte, non-interactive base.
- **Tier 1 (Glass Containers):** `#101522` mixed at 75% opacity with `20px` background blur (`backdrop-filter: blur(20px)`), bound by a 1px perimeter highlight (`rgba(255, 255, 255, 0.08)`).
- **Tier 2 (Modals, Overlays & Scrubbers):** `#182032` at 85% opacity with `24px` backdrop blur and top-edge specular gradient (`linear-gradient(180deg, rgba(255,255,255,0.15) 0%, rgba(255,255,255,0) 100%)`).

### Neon Luminescence & Drop Shadows
- **Quiescent Shadow:** `0 8px 32px 0 rgba(0, 0, 0, 0.6)` applied across all floating cards.
- **Electric Violet Radiance (Active Generation / Focus):** `0 0 24px 0 rgba(139, 92, 246, 0.35), 0 4px 12px 0 rgba(0, 0, 0, 0.8)`.
- **Amber Luminescence (Credit Burn / Active Keyframe):** `0 0 18px 0 rgba(245, 158, 11, 0.35)`.
- Outlines never exceed 1px, preserving a sleek hardware-monitor edge profile.

## Shapes

This design system employs a **Pill-shaped (`3`) geometry scale** for actionable, handheld controls, balanced against softer structural framing for video viewports.

- **Badges, Action Buttons, and Credit Meters:** Full pill geometry (`roundedness: 3`, with `rounded-xl` reaching `3rem` and standard buttons reaching `9999px`). This creates a friendly, tactile juxtaposition against the razor-sharp video frames.
- **Timeline Clips & Viewports:** Standardized at `0.75rem` (`12px`) to preserve usable display real estate without cutting into critical video frame corners.
- **Bottom Drawers & Studio Toolbars:** Outer top radii at `1.5rem` (`24px`), smoothly framing the thumb dock.

## Components

### 1. Primary Action Buttons (Generate / Render)
- **Geometry & Fill:** Full pill radius, minimum height of `52px` for tactile mobile tapping. Filled with a high-energy gradient: `linear-gradient(135deg, #8B5CF6 0%, #EC4899 100%)`.
- **Specular Highlight:** 1px inset border at `rgba(255, 255, 255, 0.3)`.
- **Glow & State:** On press, trigger an instant scale transform (`scale(0.97)`) with an intensified outer glow `0 0 28px rgba(139, 92, 246, 0.5)`. Monospaced action labels are paired with an amber generation icon.

### 2. Credit Badges
- **Form:** Pill badge with `28px` height, surface background `rgba(245, 158, 11, 0.12)`, and a perimeter stroke of `rgba(245, 158, 11, 0.4)`.
- **Content:** Glowing amber pulse dot (`#F59E0B`) on the left, followed by tabular monospaced credit amount (e.g., `✦ 1,450 CR`) in `label-sm`.

### 3. Glassmorphic Prompt & Studio Cards
- **Structure:** `backdrop-filter: blur(20px)`, surface fill `rgba(16, 21, 34, 0.7)`, border `1px solid rgba(255, 255, 255, 0.07)`.
- **Interaction:** Inner padding of `space-md` (`1rem`). On focus or selection, the border smoothly transitions to `rgba(139, 92, 246, 0.5)`.

### 4. Scene Timeline Bars
- **Track Layout:** Horizontal scrolling strip with `48px` track height, divided into modular scene blocks spaced by `space-xs`.
- **Scene Chips:** Thumbnail previews nested inside `8px` rounded rectangles with duration timecode overlay in `label-sm` (`00:03.2s`).
- **Scrubber Head:** 2px vertical neon amber line (`#F59E0B`) capped with a tactile diamond or pill grab handle radiating an amber drop shadow.

### 5. Input Fields (Prompt Studio)
- **Style:** Flat obsidian surface (`#0A0D14`) with a recessed border `1px solid rgba(255, 255, 255, 0.1)`.
- **Active State:** Border glows with electric violet `rgba(139, 92, 246, 0.6)` with inner atmospheric bloom. Placeholder text set to `Inter` `body-md` in `#64748B`.

### 6. Chips & Camera Parameter Selectors
- **Visuals:** Height `34px`, pill-shaped, surface `#182032` with a subtle white stroke.
- **Active Selection:** Solid violet `#8B5CF6` background, crisp white label, accompanied by tactile haptic feedback on mobile clients.