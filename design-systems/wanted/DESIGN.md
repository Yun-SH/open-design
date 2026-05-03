# Design System Inspired by Wanted Montage

> Category: HR Tech & Career Platform
> Korean talent marketplace design system. Clean product UI, soft gray surfaces, vivid blue action color, and warm human imagery.

## 1. Visual Theme & Atmosphere

Wanted Montage is built for products that help people work, hire, apply, and grow with less friction. The visual tone should feel precise and calm, but not cold. The system combines a neutral SaaS foundation with warm editorial photography, approachable cards, and clear blue action states.

The interface should look like a modern Korean product platform: generous white space, thin dividers, highly legible Korean typography, restrained surfaces, and blue used only where the user can act. Avoid decorative complexity. The design should make forms, lists, profile cards, recruitment flows, and dashboard states feel trustworthy and easy to scan.

Key characteristics:
- Bright neutral background with soft gray section surfaces
- Wanted blue as the primary action color
- Pretendard or Wanted Sans style typography for Korean-first readability
- Rounded but not playful UI geometry
- Human photography with clean daylight, office, profile, and team contexts
- Dense product components that remain calm: tabs, forms, cards, tables, badges, profile blocks
- Clear hierarchy through size, weight, and spacing rather than heavy decoration

## 2. Color Palette & Roles

### Brand & Action
- **Wanted Blue** (`#3366FF`): Primary buttons, selected tabs, focused controls, active navigation, links, and key highlights.
- **Blue Hover** (`#2952CC`): Hover and pressed state for primary actions.
- **Blue Soft** (`#EAF0FF`): Selected row backgrounds, subtle info panels, active filter chips.

### Text
- **Text Primary** (`#171719`): Main headings, body text, high-emphasis labels.
- **Text Secondary** (`#37383C`): Sub-headings, important descriptions, card titles.
- **Text Tertiary** (`#6B6E76`): Metadata, helper text, secondary descriptions.
- **Text Disabled** (`#AEB2BA`): Disabled text, placeholders, low-priority metadata.

### Surfaces
- **Canvas** (`#FFFFFF`): Primary application background and card surfaces.
- **Page Background** (`#F7F8FA`): App shell background, section bands, dashboard background.
- **Subtle Surface** (`#F2F4F7`): Secondary cards, input fills, muted panels.
- **Elevated Surface** (`#FFFFFF`): Cards, modals, popovers, profile blocks.

### Borders & Dividers
- **Border Subtle** (`#EAECF0`): Standard card and input borders.
- **Border Strong** (`#DADDE3`): Table separators, focused neutral borders, component outlines.
- **Divider** (`#F0F1F5`): Section separation and table rows.

### Status
- **Success** (`#12B76A`): Completed states, verified badges, positive status.
- **Warning** (`#F79009`): Pending or cautionary states.
- **Danger** (`#F04438`): Error states, destructive actions.
- **Info** (`#3366FF`): Informational emphasis.

## 3. Typography Rules

### Font Family
- **Primary**: `Pretendard`, `Wanted Sans`, `Apple SD Gothic Neo`, `Noto Sans KR`, `system-ui`, sans-serif
- **Monospace**: `SFMono-Regular`, `Consolas`, `ui-monospace`, monospace

Wanted-style interfaces are Korean-first. Body copy must remain readable at product density. Prefer clean sans-serif text and avoid expressive display fonts unless the brief is explicitly marketing/editorial.

### Hierarchy

| Role | Size | Weight | Line Height | Use |
|---|---:|---:|---:|---|
| Display | 48px | 700 | 1.16 | Marketing hero, major announcement |
| Page Title | 36px | 700 | 1.22 | Landing sections, product page title |
| Section Title | 28px | 700 | 1.30 | Dashboard and page sections |
| Card Title | 20px | 700 | 1.40 | Job cards, profile cards, panels |
| Body Large | 18px | 500 | 1.55 | Intro copy, feature descriptions |
| Body | 16px | 400 | 1.60 | Standard reading text |
| Body Emphasis | 16px | 600 | 1.50 | Important labels and values |
| Small | 14px | 400 | 1.50 | Helper copy, metadata |
| Label | 13px | 600 | 1.40 | Form labels, table headers |
| Caption | 12px | 400 | 1.40 | Timestamps, badges, fine print |

### Principles
- Use font weight, spacing, and muted colors to build hierarchy.
- Keep body text at 15-16px or larger in app surfaces.
- Korean paragraph text should use relaxed line-height from 1.55 to 1.7.
- Avoid negative letter-spacing for Korean text unless the heading is very large and visually tested.
- Keep labels concise and action-oriented.

## 4. Component Stylings

### Buttons

Primary buttons:
- Background: `#3366FF`
- Text: `#FFFFFF`
- Radius: 8px
- Height: 44-48px for primary actions, 36-40px for compact actions
- Font: 15-16px, weight 600
- Hover: `#2952CC`

Secondary buttons:
- Background: `#FFFFFF`
- Text: `#37383C`
- Border: `1px solid #DADDE3`
- Radius: 8px
- Hover: `#F7F8FA`

Ghost buttons:
- Background: transparent
- Text: `#3366FF` for action links, `#6B6E76` for neutral actions
- Use in toolbars, lists, and low-emphasis flows.

### Cards

Use cards for discrete objects: jobs, applicants, company profiles, education items, saved templates, dashboards.

- Background: `#FFFFFF`
- Border: `1px solid #EAECF0`
- Radius: 12px
- Padding: 20-24px
- Shadow: none by default; use a soft shadow only for hover or floating panels
- Hover: slightly stronger border or subtle lift, never dramatic

### Inputs & Forms

- Height: 44-48px
- Background: `#FFFFFF`
- Border: `1px solid #DADDE3`
- Radius: 8px
- Text: `#171719`
- Placeholder: `#AEB2BA`
- Focus: `1px solid #3366FF` plus a soft `#EAF0FF` focus ring
- Error: `#F04438` border and concise helper text

### Tabs & Filters

Tabs:
- Active: `#171719` text with blue underline or soft blue pill
- Inactive: `#6B6E76`
- Divider: `#EAECF0`

Filter chips:
- Radius: 999px
- Default: white background, subtle border
- Active: `#EAF0FF` background, `#3366FF` text

### Badges

Use badges sparingly for status and categorization.

- Radius: 999px
- Padding: 4px 8px
- Font: 12-13px, weight 600
- Neutral: `#F2F4F7` background, `#6B6E76` text
- Blue: `#EAF0FF` background, `#3366FF` text
- Success: light green background, `#12B76A` text

### Navigation

- Keep navigation bright, simple, and readable.
- Use white or very light gray backgrounds.
- Primary navigation text should be medium weight.
- Active navigation should use Wanted Blue or a dark text/blue underline treatment.
- Avoid complex gradients, dark chrome, or overly decorative navigation.

### Image Treatment

Photography should feel human, professional, and realistic:
- Korean office, profile, interview, and team contexts
- Soft daylight and clean neutral backgrounds
- Rounded 12-16px corners
- Avoid dark stock-photo overlays
- Avoid overly cinematic or luxury imagery

## 5. Layout Principles

### Spacing

Use an 8px-based spacing system:
- 4px: micro gaps
- 8px: compact internal gaps
- 12px: badges, form groups
- 16px: card inner spacing
- 24px: section and grid gaps
- 32px: page-level grouping
- 48px: major section separation
- 64px+: marketing hero and landing rhythm

### Grid

- App pages: constrained content width from 1080px to 1280px.
- Marketing pages: wider hero and section containers up to 1200px.
- Dashboard pages: dense but aligned grids with clear row rhythm.
- Mobile: stack cards and forms into a single column with 16px margins.

### Density

Wanted-style product UI should support repeated work. Avoid oversized decorative cards where a compact list, table, or profile block would be more useful. Marketing pages may breathe more, but product workflows should remain scannable.

## 6. Depth & Elevation

| Level | Treatment | Use |
|---|---|---|
| Flat | White or `#F7F8FA`, no shadow | Page background |
| Surface | White card + `#EAECF0` border | Cards, lists, panels |
| Raised | Soft shadow `0 8px 24px rgba(17, 24, 39, 0.08)` | Popovers, hover cards |
| Modal | Larger shadow `0 16px 40px rgba(17, 24, 39, 0.14)` | Dialogs, drawers |

Do not overuse shadows. Structure should mostly come from spacing, borders, and background contrast.

## 7. Do's and Don'ts

### Do
- Use Wanted Blue only for actions, selected states, and important links.
- Build forms, cards, filters, and profile surfaces with quiet precision.
- Use Korean-first typography with generous line-height.
- Keep cards and tables aligned to a strict grid.
- Use warm human imagery when the page needs emotional context.
- Prefer light UI with soft gray surfaces.

### Don't
- Do not turn the palette into a blue-heavy monochrome interface.
- Do not use decorative gradients as the primary background.
- Do not use dark luxury styling unless explicitly requested.
- Do not make every element a rounded card.
- Do not center long Korean body copy.
- Do not use heavy drop shadows or glassmorphism.

## 8. Responsive Behavior

Breakpoints:
- Mobile: below 640px
- Tablet: 640px to 1024px
- Desktop: 1024px and above

Mobile rules:
- Stack cards and form fields.
- Keep primary CTA visible and full-width when appropriate.
- Maintain minimum 44px touch target height.
- Reduce section padding, but preserve readable line-height.
- Use horizontal chip scrolling only for filter groups.

## 9. Agent Prompt Guide

Quick color reference:
- Primary action: `#3366FF`
- Primary text: `#171719`
- Secondary text: `#6B6E76`
- Page background: `#F7F8FA`
- Surface: `#FFFFFF`
- Subtle surface: `#F2F4F7`
- Border: `#EAECF0`

Example component prompts:
- "Create a hiring dashboard on `#F7F8FA` with white cards, 12px radius, `#EAECF0` borders, and Wanted Blue primary actions."
- "Build a candidate profile card with a soft portrait, name/title hierarchy, skill chips, and a primary `#3366FF` CTA."
- "Design a job listing table with 16px body text, muted metadata in `#6B6E76`, and active filters using `#EAF0FF` background with `#3366FF` text."
- "Create a Korean SaaS landing page with clean white sections, warm office photography, and a single blue CTA per viewport."

Iteration guide:
1. Start from light neutral surfaces.
2. Add blue only to the main action path.
3. Use 8px spacing and 8-12px radius.
4. Keep Korean text left-aligned and readable.
5. Use human imagery for trust, not decoration.
