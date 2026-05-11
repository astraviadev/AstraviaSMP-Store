# Design System Inspired by Astravia

## 1. Visual Theme & Atmosphere

Astravia's design system embodies a **dark, sophisticated gaming aesthetic** with subtle translucent surfaces and a modern minimalist sensibility. The visual language prioritizes clarity and premium feel through carefully layered glassmorphism effects, soft shadows, and a restrained color palette dominated by deep navy and charcoal tones. Accent colors are introduced sparingly—bright greens, purples, and warm oranges—to highlight rank categories and interactive elements, creating a vibrant contrast against the cool, calm foundation. The overall atmosphere is professional yet playful, designed for an active gaming community where product discovery and rank progression are paramount.

**Key Characteristics:**
- Glassmorphism with high-transparency surfaces (`rgba(255, 255, 255, 0.55)` for cards, `rgba(240, 242, 247, 0.72)` for navigation)
- Deep navy and charcoal foundation (`#0A0C14`, `#0A0C1E`)
- Accent-driven rank categorization with vibrant semantic colors
- Soft, layered shadows for subtle depth and premium feel
- Rounded, button-forward UI with generous whitespace
- Cool gray neutrals paired with warm accent highlights

## 2. Color Palette & Roles

### Primary
- **Deep Navy** (`#0A0C14`): Primary text, primary background, primary UI foundation. Used across headings, body copy, and dominant UI elements.
- **Dark Navy** (`#0A0C1E`): Slightly darker variant for enhanced contrast and specialized backgrounds.

### Accent Colors
- **Purple Accent** (`#A78BFA`): Secondary accent, rank highlights, special interactive states.
- **Bright Green** (`#4ADE80`): Success states and positive rank indicators (e.g., "AWAL" rank).
- **Lime Green** (`#84CC16`): Alternative accent for growth-focused messaging and tier highlights.
- **Warm Orange** (`#F97316`): Premium tier highlights and calls-to-action emphasis.

### Interactive
- **Primary CTA** (`#0A0C14`): Primary button background, high-priority actions.
- **Ghost/Secondary** (`#FFFFFF`): Secondary button background, alternative actions.
- **Tertiary Subtle** (`#4A5068`): Muted interactive states, filter tags, secondary labels.
- **Neutral Interactive** (`#8892A8`): Disabled states, reduced-emphasis interactive elements.

### Neutral Scale
- **White** (`#FFFFFF`): Pure white for maximum contrast, card overlays, primary backgrounds.
- **Light Gray** (`#F0F2F7`): Soft background, subtle surfaces.
- **Medium Gray** (`#E4E8F0`): Dividers, subtle borders, minimal contrast layers.
- **Dark Gray** (`#4A5068`): Secondary text, reduced emphasis labels.
- **Medium Gray** (`#8892A8`): Tertiary text, disabled states, muted information.
- **Black** (`#000000`): Pure black for maximum contrast in specialized contexts.

### Surface & Borders
- **Card Surface** (`rgba(255, 255, 255, 0.55)`): Primary card background with glassmorphic transparency.
- **Navigation Surface** (`rgba(240, 242, 247, 0.72)`): Header and navigation bar background.
- **Input Surface** (`rgba(255, 255, 255, 0.75)`): Form input backgrounds.
- **Subtle Border** (`rgba(10, 12, 30, 0.1)`): Primary border color for cards and inputs.
- **Accent Border Green** (`rgba(34, 197, 94, 0.25)`): Rank card accent borders.

### Semantic / Status
- **Success** (`#22C55E`): Positive feedback, completed actions, rank tier achievements.
- **Success Dark** (`#16A34A`): Darker success variant for emphasis.
- **Error** (`#EF4444`): Error states, destructive actions, failed transactions.
- **Warning** (`#EAB308`): Warning states, cautionary information, pending actions.

### Shadow Colors
- Shadow tones consistently use `rgba(10, 12, 30, 0.1)` to `rgba(10, 12, 30, 0.2)` for depth layering.

## 3. Typography Rules

### Font Family
**Primary Font:** `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`

**Secondary Font:** Same system stack (consistent throughout design system)

**Fallback Stack:** `Arial, sans-serif`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Display | -apple-system | 56px | 700 | 58.8px | 0px | Page hero title, largest emphasis |
| Heading 1 | -apple-system | 42px | 700 | 44.1px | 0px | Major section titles |
| Heading 2 | -apple-system | 32px | 700 | 33.6px | 0px | Card titles, secondary headings |
| Heading 3 | -apple-system | 24px | 700 | 25.2px | 0px | Subsection titles |
| Body Large | -apple-system | 16px | 400 | 26.4px | 0px | Primary body text, card descriptions |
| Body Regular | -apple-system | 14px | 400 | 23.1px | 0px | Secondary body text, list items |
| Body Small | -apple-system | 13px | 400 | 21.45px | 0px | Tertiary text, captions, helper text |
| Button | -apple-system | 11px–13px | 600–700 | normal | 0px | CTA labels, action text |
| Link | -apple-system | 15px | 650 | normal | 0px | Navigation links, primary actions |
| Link Pill | -apple-system | 13.5px | 600 | normal | 0px | Tag-style links, secondary navigation |
| Input | -apple-system | 14px | 400 | normal | 0px | Form field text |
| Caption | -apple-system | 12px | 500 | 19.8px | 0px | Labels, metadata, small emphasis |

### Principles
- **Hierarchy-driven:** Font weight and size create clear visual distinction; limit to 2–3 weights per page.
- **System font stack:** Ensures consistent rendering across all platforms and devices.
- **Generously spaced:** Line heights 1.5–1.65× font size for readability, especially in body text.
- **Accent weights:** Use 600–700 weights for interactive and button elements; 400 for passive content.
- **Consistency:** All headings use 700 weight; body text defaults to 400; interactive defaults to 600+.

## 4. Component Stylings

### Buttons

**Primary Button**
- Background: `rgb(10, 12, 20)`
- Text Color: `rgb(255, 255, 255)`
- Font Size: `13px`
- Font Weight: `600`
- Padding: `7px 14px`
- Border Radius: `999px`
- Border: `0px none`
- Box Shadow: `rgba(10, 12, 30, 0.2) 0px 2px 8px 0px, rgba(255, 255, 255, 0.12) 0px 1px 0px 0px inset`
- Height: `31px`
- Line Height: `normal`
- Hover State: Increase shadow to `rgba(10, 12, 30, 0.25) 0px 4px 12px 0px`
- Active State: Reduce shadow to `rgba(10, 12, 30, 0.15) 0px 1px 4px 0px`

**Secondary Button (Ghost)**
- Background: `rgb(255, 255, 255)`
- Text Color: `rgb(10, 12, 20)`
- Font Size: `11px`
- Font Weight: `700`
- Padding: `3px 9px`
- Border Radius: `999px`
- Border: `0px none`
- Box Shadow: `rgba(10, 12, 30, 0.1) 0px 1px 4px 0px`
- Height: `20px`
- Line Height: `normal`
- Hover State: Increase background opacity or add overlay
- Active State: Reduce shadow

**Tertiary Button (Outline)**
- Background: `rgba(0, 0, 0, 0)`
- Text Color: `rgb(136, 146, 168)`
- Font Size: `11px`
- Font Weight: `500`
- Padding: `3px 9px`
- Border Radius: `999px`
- Border: `0px none`
- Box Shadow: `none`
- Height: `20px`
- Line Height: `normal`
- Hover State: Background shift to `rgba(10, 12, 30, 0.04)`
- Active State: Background to `rgba(10, 12, 30, 0.08)`

**Icon Button**
- Background: `rgba(10, 12, 30, 0.06)`
- Text Color: `rgb(74, 80, 104)`
- Font Size: `13.33px`
- Font Weight: `400`
- Padding: `0px`
- Border Radius: `999px`
- Border: `1px solid rgba(10, 12, 30, 0.1)`
- Box Shadow: `none`
- Height: `32px`
- Width: `32px`
- Line Height: `normal`
- Hover State: Background to `rgba(10, 12, 30, 0.1)`
- Active State: Background to `rgba(10, 12, 30, 0.15)`

### Cards & Containers

**Premium Card (Rank Product)**
- Background: `rgba(255, 255, 255, 0.55)`
- Text Color: `rgb(10, 12, 20)`
- Font Size: `16px`
- Font Weight: `400`
- Padding: `0px`
- Border Radius: `28px`
- Border: `1px solid rgba(34, 197, 94, 0.25)` (can vary by rank category: purple `#A78BFA`, blue `#4A5068`, etc.)
- Box Shadow: `rgba(10, 12, 30, 0.1) 0px 8px 32px 0px, rgba(10, 12, 30, 0.06) 0px 2px 8px 0px, rgba(255, 255, 255, 0.8) 0px 1px 0px 0px inset`
- Line Height: `normal`
- Hover State: Slightly increase shadow, slight scale up (transform: scale(1.02))

**Card Content Wrapper**
- Background: `rgba(0, 0, 0, 0)`
- Text Color: `rgb(10, 12, 20)`
- Font Size: `16px`
- Font Weight: `400`
- Padding: `20px`
- Border Radius: `0px`
- Border: `0px none`
- Box Shadow: `none`
- Line Height: `normal`

**Card Divider/Section**
- Background: `rgba(255, 255, 255, 0.4)`
- Text Color: `rgb(10, 12, 20)`
- Font Size: `16px`
- Font Weight: `400`
- Padding: `14px 20px`
- Border Radius: `0px`
- Border: `1px solid rgba(10, 12, 30, 0.06)`
- Box Shadow: `none`
- Line Height: `normal`

### Inputs & Forms

**Text Input / Search Field**
- Background: `rgba(255, 255, 255, 0.75)`
- Text Color: `rgb(10, 12, 20)`
- Font Size: `14px`
- Font Weight: `400`
- Padding: `10px 40px`
- Border Radius: `999px`
- Border: `1px solid rgba(255, 255, 255, 0.7)`
- Box Shadow: `rgba(10, 12, 30, 0.06) 0px 1px 3px 0px, rgba(10, 12, 30, 0.04) 0px 1px 2px 0px`
- Height: `40px`
- Line Height: `normal`
- Placeholder Color: `rgba(10, 12, 20, 0.5)`
- Focus State: Border `1px solid rgba(10, 12, 20, 0.2)`, shadow increase to `rgba(10, 12, 30, 0.1) 0px 2px 8px 0px`
- Disabled State: Background `rgba(255, 255, 255, 0.4)`, text color `rgba(10, 12, 20, 0.4)`

### Navigation

**Header Navigation Bar**
- Background: `rgba(240, 242, 247, 0.72)`
- Text Color: `rgb(10, 12, 20)`
- Font Size: `16px`
- Font Weight: `400`
- Padding: `0px 24px`
- Border Radius: `0px`
- Border: `0px none`
- Box Shadow: `rgba(10, 12, 30, 0.04) 0px 1px 0px 0px, rgba(10, 12, 30, 0.04) 0px 4px 16px 0px`
- Height: `56px`
- Line Height: `normal`

**Navigation Link**
- Background: `rgba(0, 0, 0, 0)`
- Text Color: `rgb(10, 12, 20)`
- Font Size: `15px`
- Font Weight: `650`
- Padding: `0px`
- Border Radius: `0px`
- Border: `0px none`
- Box Shadow: `none`
- Height: `30px`
- Line Height: `normal`
- Hover State: Text opacity to 0.8
- Active State: Background `rgba(10, 12, 30, 0.08)`, border-bottom `2px solid rgb(10, 12, 20)`

**Navigation Tag / Filter Pill**
- Background: `rgba(10, 12, 30, 0.08)`
- Text Color: `rgb(10, 12, 20)`
- Font Size: `13.5px`
- Font Weight: `600`
- Padding: `6px 12px`
- Border Radius: `999px`
- Border: `0px none`
- Box Shadow: `none`
- Height: `29px`
- Line Height: `normal`
- Active State: Background `rgb(10, 12, 20)`, text color `rgb(255, 255, 255)`

**Navigation Tag / Secondary Pill**
- Background: `rgba(0, 0, 0, 0)`
- Text Color: `rgb(74, 80, 104)`
- Font Size: `13.5px`
- Font Weight: `500`
- Padding: `6px 12px`
- Border Radius: `999px`
- Border: `0px none`
- Box Shadow: `none`
- Height: `29px`
- Line Height: `normal`
- Hover State: Background `rgba(10, 12, 30, 0.04)`
- Active State: Text color to `rgb(10, 12, 20)`, background `rgba(10, 12, 30, 0.08)`

### Badges & Labels

**Rank Category Badge**
- Background: Semantic color matching rank tier (Green `#4ADE80`, Purple `#A78BFA`, Orange `#F97316`, etc.)
- Text Color: `rgb(10, 12, 20)`
- Font Size: `12px`
- Font Weight: `600`
- Padding: `4px 10px`
- Border Radius: `12px`
- Border: `0px none`
- Box Shadow: `none`
- Line Height: `normal`

**Rank Tier Label (Small)**
- Background: Varies by category (light tint of category color)
- Text Color: `rgb(10, 12, 20)`
- Font Size: `11px`
- Font Weight: `500`
- Padding: `2px 8px`
- Border Radius: `6px`
- Border: `0px none`
- Box Shadow: `none`
- Line Height: `normal`

## 5. Layout Principles

### Spacing System

**Base Unit:** `4px`

**Spacing Scale:**
- `4px` — micro gaps between tightly-grouped elements
- `8px` — small gaps, compact list spacing
- `12px` — small padding within contained elements
- `16px` — standard padding, moderate spacing
- `20px` — card content padding, section gaps
- `24px` — header padding, navigation spacing
- `32px` — section margins, component separation
- `40px` — major section breaks
- `60px` — hero section padding
- `80px` — full-page section spacing
- `96px` — major layout divisions
- `180px` — extended vertical spacing (hero to content)

**Usage Context:**
- Buttons: `7px 14px` (custom proportions)
- Card padding: `20px`
- Navigation padding: `24px`
- Section margins: `32px–96px` (depending on visual hierarchy)
- Hero spacing: `60px–180px`

### Grid & Container

**Max Width:** `1440px` (navigation bar width reference)

**Column Strategy:** 12-column responsive grid; 3-column card layout on desktop (as seen in rank product display)

**Section Patterns:**
- Full-width hero with centered content (56px display text)
- 3-column card grid for product tiers, with `32px` gap
- Single-column search and filter controls above grid
- Flexible footer with navigation links

**Container Padding:** `24px` horizontal on sides (matches navigation padding)

### Whitespace Philosophy

The design embraces **generous whitespace** to create premium, uncluttered feel. Glassmorphic surfaces naturally create breathing room; layered shadows add depth without requiring additional spacing. Vertical rhythm follows the spacing scale strictly—no arbitrary margins. Large negative space around hero content emphasizes importance; compact spacing around filters and navigation maintains quick access. Cards are spaced `32px` apart (grid gap), and sections are separated by `60px–96px` to create natural visual breaks.

### Border Radius Scale

- `6px` — small badges, compact labels
- `12px` — medium badges, small interactive elements
- `28px` — card corners, large rounded containers
- `999px` — pill buttons, fully rounded interactive elements

**Component Contexts:**
- Buttons: `999px` (fully rounded)
- Cards: `28px` (generous rounded corners)
- Input fields: `999px` (pill-shaped)
- Badges: `6px–12px` (context-dependent)
- Icon buttons: `999px` (circular)

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (None) | `box-shadow: none` | Static text, labels, disabled states, background elements |
| Subtle (sm) | `rgba(10, 12, 30, 0.1) 0px 8px 32px 0px, rgba(10, 12, 30, 0.06) 0px 2px 8px 0px, rgba(255, 255, 255, 0.8) 0px 1px 0px 0px inset` | Cards, glassmorphic surfaces, primary containers |
| Soft (md) | `rgba(10, 12, 30, 0.1) 0px 1px 4px 0px` | Secondary buttons, input fields, light hover states |
| Medium (lg) | `rgba(10, 12, 30, 0.2) 0px 2px 8px 0px, rgba(255, 255, 255, 0.12) 0px 1px 0px 0px inset` | Primary buttons, elevated interactive elements |
| Deep (xl) | `rgba(10, 12, 30, 0.2) 0px 2px 12px 0px` | Button hover states, maximum elevation, modals (inferred) |

**Shadow Philosophy:** Shadows consistently use the primary dark color (`#0A0C14`) at low opacity (0.04–0.2) for a cohesive, subtle depth system. Inset white highlights (`rgba(255, 255, 255, 0.8–0.12)`) add premium glassmorphic effect. Elevation is restrained—no dramatic stacking—to maintain the clean, modern aesthetic. Shadows increase proportionally with interactivity: buttons at lg/xl, cards at sm, inputs at md.

## 7. Do's and Don'ts

### Do
- **Use the full spacing scale consistently.** Maintain 4px rhythm across all margins and padding—never deviate to arbitrary values.
- **Apply glassmorphic transparency on surfaces.** Cards and navigation backgrounds benefit from `rgba(255, 255, 255, 0.55–0.75)` for premium feel.
- **Leverage semantic colors for rank categories.** Green (`#4ADE80`) for "AWAL," blue for "CITY," purple for "OFFICIAL," orange for war/elite tiers.
- **Prioritize button clarity.** Use primary (`#0A0C14`) for high-intent actions, secondary (white) for alternatives, pill-shaped (`999px` radius) consistently.
- **Layer shadows subtly.** Combine shadow layers (sm, md, lg) for depth without overdoing it; inset white highlights add sophistication.
- **Respect the typography hierarchy.** Display (56px) for hero, Heading 2 (32px) for cards, Body (16px) for descriptions—never skip levels.
- **Use accent colors sparingly.** Bright greens, purples, and oranges are for highlights and rank badges; don't oversaturate.
- **Round pill-style interactive elements.** All buttons, inputs, and tag pills should use `999px` border-radius for cohesive feel.
- **Maintain card visual consistency.** All rank cards follow the same pattern: glassmorphic background, rounded corners, soft shadow, semantic border color.
- **Test contrast for accessibility.** Ensure text always meets WCAG AA standards, especially gray text on transparent backgrounds.

### Don't
- **Don't use hard lines or sharp corners on interactive elements.** Keep buttons, inputs, and cards rounded.
- **Don't apply strong shadows gratuitously.** Reserve deep shadows (xl) for primary actions; overuse cheapens the design.
- **Don't exceed 2–3 font weights per page.** Stick to 400 (body), 600–650 (interactive), and 700 (headings).
- **Don't force colorful backgrounds.** Neutral and white backgrounds are default; accent colors are for badges and highlights only.
- **Don't break the spacing scale.** Never use values outside the defined scale (4, 8, 12, 16, 20, 24, 32, 40, 60, 80, 96, 180px).
- **Don't hide interactive elements.** Buttons should always have clear visual affordance—never use invisible borders or micro-sized hit targets.
- **Don't neglect padding within containers.** Cards require `20px` internal padding; navigation requires `24px` horizontal padding.
- **Don't mix transparent and opaque surfaces carelessly.** Transparent overlays must maintain sufficient contrast with backgrounds.
- **Don't rely on color alone.** Always combine color with text labels (e.g., "AWAL" badge + green color) for rank distinction.
- **Don't deviate from the system font stack.** Use `-apple-system` and fallbacks; avoid web fonts for performance.

## 8. Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | 320px–639px | Single-column card layout, full-width inputs, `16px` horizontal padding, hamburger navigation |
| Tablet | 640px–1023px | 2-column card grid, `20px` horizontal padding, simplified navigation |
| Desktop | 1024px–1439px | 3-column card grid, `24px` horizontal padding, full navigation bar |
| Large Desktop | 1440px+ | Max-width container (1440px), 3-column grid maintained, centered layout |

### Touch Targets

- **Minimum Height:** `44px` (navigation links, buttons on mobile)
- **Minimum Width:** `44px` (icon buttons, close buttons)
- **Button Padding:** `12px 16px` (mobile), `14px 24px` (desktop) for comfortable tap targets
- **Spacing Between Targets:** Minimum `8px` to prevent accidental taps
- **Card Tap Area:** Full card should be tappable (not just title); ensure `60px` minimum height for touch

### Collapsing Strategy

- **Hero Section:** Display text reduces from `56px` (desktop) to `32px` (tablet) to `24px` (mobile); spacing adjusts from `180px` to `80px` to `40px`.
- **Navigation:** Desktop nav bar (`56px` height) collapses to hamburger menu on mobile (`48px` height) with vertical stacking.
- **Card Grid:** Desktop 3-column → Tablet 2-column → Mobile 1-column; gap reduces from `32px` to `24px` to `16px`.
- **Padding:** Container padding scales: `24px` (desktop) → `20px` (tablet) → `16px` (mobile).
- **Inputs:** Full-width on mobile/tablet; constrained width on desktop.
- **Typography:** Body text remains `16px` minimum for readability; captions scale to `11px` on mobile if necessary.
- **Cards:** On mobile, card padding reduces from `20px` to `16px`; border-radius remains `28px` for consistency.

## 9. Agent Prompt Guide

### Quick Color Reference

- **Primary CTA:** Primary (`#0A0C14`)
- **Secondary CTA:** Ghost/White (`#FFFFFF`)
- **Background (Default):** White or Light Gray (`#FFFFFF`, `#F0F2F7`)
- **Surface (Card):** Glassmorphic White (`rgba(255, 255, 255, 0.55)`)
- **Navigation Background:** Light Gray Transparent (`rgba(240, 242, 247, 0.72)`)
- **Heading Text:** Deep Navy (`#0A0C14`)
- **Body Text:** Deep Navy (`#0A0C14`)
- **Secondary Text:** Medium Gray (`#8892A8`)
- **Tertiary Text:** Dark Gray (`#4A5068`)
- **Success/Achievement:** Bright Green (`#22C55E`)
- **Error State:** Red (`#EF4444`)
- **Warning State:** Amber (`#EAB308`)
- **Rank Category Accents:** Green (`#4ADE80`), Purple (`#A78BFA`), Orange (`#F97316`), Lime (`#84CC16`)
- **Border (Subtle):** `rgba(10, 12, 30, 0.1)`
- **Border (Accent):** Category-specific (e.g., `rgba(34, 197, 94, 0.25)` for green)

### Iteration Guide

1. **Start with the spacing scale.** All margins, padding, and gaps must use values from: `4, 8, 12, 16, 20, 24, 32, 40, 60, 80, 96, 180px`. Never invent intermediate values.

2. **Button pattern is always pill-shaped.** Apply `border-radius: 999px` to all buttons, inputs, tags, and interactive pills. No sharp corners on interactive elements.

3. **Cards are glassmorphic by default.** Use `background: rgba(255, 255, 255, 0.55)`, `border-radius: 28px`, `border: 1px solid rgba(34, 197, 94, 0.25)` (or category-appropriate color), and the full "sm" shadow: `rgba(10, 12, 30, 0.1) 0px 8px 32px 0px, rgba(10, 12, 30, 0.06) 0px 2px 8px 0px, rgba(255, 255, 255, 0.8) 0px 1px 0px 0px inset`.

4. **Typography hierarchy is strict.** Display `56px 700` for heroes, Heading 2 `32px 700` for card titles, Body `16px 400` for descriptions, Button/Link `13px 600+` for interactive text. Do not mix sizes within a role.

5. **Font is system-stack only.** Use `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`. No web fonts; performance is paramount.

6. **Shadows scale with interactivity.** Flat elements: `none`. Cards: sm. Inputs: md. Secondary buttons: md. Primary buttons & hover states: lg/xl.

7. **Semantic colors for rank tiers.** Green (`#4ADE80`/`#22C55E`) for AWAL/success, Blue/Cyan for CITY/COUNCIL, Purple (`#A78BFA`) for OFFICIAL, Orange (`#F97316`) for WAR/ELITE, Yellow (`#EAB308`) for ROYAL, Green (`#84CC16`) for RICH. Borders use low-opacity variant of category color.

8. **Accessibility first.** Ensure WCAG AA contrast on all text. Minimum touch target is `44px`. Never use color alone to convey information—pair with text or icons.

9. **Responsive grid is 1-2-3 columns.** Mobile single-column, tablet 2-column, desktop 3-column. Card gap: `32px` desktop, `24px` tablet, `16px` mobile. Padding: `24px`, `20px`, `16px` respectively.

10. **Navigation bar is fixed and glassmorphic.** `background: rgba(240, 242, 247, 0.72)`, `height: 56px`, `padding: 0 24px`, shadow `rgba(10, 12, 30, 0.04) 0px 1px 0px 0px, rgba(10, 12, 30, 0.04) 0px 4px 16px 0px`. Links are `15px 650` weight and active state includes bg highlight and border-bottom.

11. **Input fields are transparent and generous.** `background: rgba(255, 255, 255, 0.75)`, `padding: 10px 40px`, `height: 40px`, `border-radius: 999px`, `border: 1px solid rgba(255, 255, 255, 0.7)`. Focus state: border to `rgba(10, 12, 20, 0.2)`, shadow increase.

12. **Hover and active states are mandatory.** All interactive elements require defined hover (often slight scale or shadow increase) and active (stronger visual feedback) states. Never leave interaction feedback ambiguous.
