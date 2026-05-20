# HexaCore — Brand Guidelines

A reference for the colors and typography used in the HexaCore landing page design.

---

## Color Palette

### Primary Background Colors

| Role | Hex | RGB | Usage |
|------|-----|-----|-------|
| Deep Black | `#000000` | rgb(0, 0, 0) | Main page background, section backgrounds |
| Rich Black | `#0A0E12` | rgb(10, 14, 18) | Card backgrounds, secondary surfaces |
| Dark Navy | `#0F1418` | rgb(15, 20, 24) | Elevated cards, nested surfaces |

### Accent Colors (Teal / Cyan Gradient)

| Role | Hex | RGB | Usage |
|------|-----|-----|-------|
| Primary Teal | `#0E5A6B` | rgb(14, 90, 107) | Hero glow, brand accent |
| Cyan Glow | `#1B8A9E` | rgb(27, 138, 158) | Radial highlights, hover states |
| Deep Teal | `#073642` | rgb(7, 54, 66) | Gradient transitions, ambient lighting |
| Soft Cyan | `#4FB8C9` | rgb(79, 184, 201) | Subtle arcs, decorative curves, stat dividers |

### Text Colors

| Role | Hex | RGB | Usage |
|------|-----|-----|-------|
| Primary White | `#FFFFFF` | rgb(255, 255, 255) | Headings, primary text |
| Soft White | `#E8EAED` | rgb(232, 234, 237) | Body text, subheadings |
| Muted Gray | `#9AA0A6` | rgb(154, 160, 166) | Secondary text, descriptions |
| Subtle Gray | `#5F6368` | rgb(95, 99, 104) | Tertiary text, captions, labels |

### UI / Interactive Colors

| Role | Hex | RGB | Usage |
|------|-----|-----|-------|
| Button White | `#FFFFFF` | rgb(255, 255, 255) | Primary CTA ("Book a Call") |
| Button Dark | `#1A1F24` | rgb(26, 31, 36) | Secondary CTA ("Get Started") |
| Border Subtle | `#1F2428` | rgb(31, 36, 40) | Card borders, dividers |
| Border Accent | `#2A3338` | rgb(42, 51, 56) | Active borders, hover states |

---

## Gradient System

### Hero Radial Gradient
A signature teal-to-black radial glow used in the hero section.

```css
background: radial-gradient(
  circle at 30% 50%,
  #1B8A9E 0%,
  #0E5A6B 25%,
  #073642 50%,
  #000000 100%
);
```

### Stat Arc Gradient
The decorative curved line under the stats section.

```css
background: linear-gradient(
  90deg,
  transparent 0%,
  #4FB8C9 50%,
  transparent 100%
);
```

---

## Typography

### Font Family

The design uses a clean, modern sans-serif. Recommended pairings:

**Primary (Headings & Body):**
- `Inter` — primary recommendation
- `Geist` — alternative for a more technical feel
- Fallback stack: `'Inter', 'Geist', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`

### Type Scale

| Style | Size | Weight | Line Height | Letter Spacing | Usage |
|-------|------|--------|-------------|----------------|-------|
| Display / Hero | 56–64px | 500 (Medium) | 1.1 | -0.02em | "Transform Your Business..." |
| H1 | 40–48px | 500 (Medium) | 1.15 | -0.02em | Major section headlines |
| H2 | 32–36px | 500 (Medium) | 1.2 | -0.01em | "Our Expertise", "Why Companies Choose..." |
| H3 | 20–24px | 500 (Medium) | 1.3 | -0.01em | Card titles ("Cloud Solutions", "Cybersecurity") |
| Body Large | 16–18px | 400 (Regular) | 1.5 | 0 | Hero subtitle, intro paragraphs |
| Body | 14–15px | 400 (Regular) | 1.55 | 0 | Card descriptions, paragraphs |
| Small / Caption | 12–13px | 400 (Regular) | 1.4 | 0.02em | Stat labels ("satisfied clients") |
| Pill / Tag | 12px | 500 (Medium) | 1 | 0.02em | "Services", "Perks", "Testimonial", "Pricing" |
| Logo | 18–20px | 600 (SemiBold) | 1 | 0.15em | "HEXACORE" wordmark |

### Typography Rules

- **Headings** use Medium weight (500), never Bold (700) — this gives the refined, premium feel.
- **Logo "HEXACORE"** is uppercase with wide letter-spacing (~0.15em).
- **Section labels** (pill-shaped tags like "Services", "Perks") are small, uppercase or title case, centered above the section heading.
- **Body text** stays at Regular (400) weight for readability against dark backgrounds.
- **Avoid pure white** for large body text — use `#E8EAED` to reduce eye strain on black backgrounds.

---

## Component Patterns

### Buttons

**Primary Button (filled white):**
```css
background: #FFFFFF;
color: #000000;
padding: 12px 28px;
border-radius: 999px;
font-weight: 500;
font-size: 14px;
```

**Secondary Button (outline / dark):**
```css
background: #1A1F24;
color: #FFFFFF;
border: 1px solid #2A3338;
padding: 12px 28px;
border-radius: 999px;
font-weight: 500;
font-size: 14px;
```

### Cards

```css
background: #0A0E12;
border: 1px solid #1F2428;
border-radius: 16px;
padding: 24px;
```

### Pill Tags (Section Labels)

```css
background: #0F1418;
border: 1px solid #1F2428;
color: #9AA0A6;
padding: 6px 14px;
border-radius: 999px;
font-size: 12px;
```

---

## Design Principles

1. **Dark-first aesthetic** — pure black anchors the design; teal provides depth and energy without overwhelming.
2. **Generous whitespace** — let elements breathe; avoid cramming.
3. **Soft glows over hard shadows** — radial gradients create atmosphere; avoid heavy drop shadows.
4. **Rounded corners** — cards use 16px radius, buttons are fully pill-shaped (999px).
5. **Subtle borders** — 1px borders at low opacity define edges without harshness.
6. **Centered hero, grid-based sections** — symmetrical layouts convey trust and professionalism.
