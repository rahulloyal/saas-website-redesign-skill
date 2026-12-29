# Design System Reference

Use this sheet to map **any target brand's scraped palette** onto a consistent, editorial, anti-AI-slop design system.

## 1. Brand Token Mapping

Replace the right-hand example values (from the Altrope reference build) with the **target brand's own scraped colors**:

```css
:root {
  /* Core neutrals */
  --ink: #17191c;          /* Primary headlines, solid CTA buttons, footer wordmark */
  --paper: #ffffff;        /* Pure surface highlights */
  --mist: #f2f2f3;         /* Subtle neutral fills */
  --slate: #696d77;        /* Secondary micro-labels */
  --slate-dark: #3c3f45;   /* Body copy (WCAG AA compliant) */
  --rule: #e5e2dc;         /* Hairline dividers & card borders */

  /* Target brand tokens (SCRAPE & REPLACE for every new brand) */
  --brand: #d2571f;        /* Primary brand accent (ribbon, icons, highlights, active bars) */
  --brand-hover: #b53a17;  /* Deeper shade (hover states, folder back, strong labels) */
  --brand-deep: #5d2a1a;   /* Dark brand ink (eyebrows, icon strokes, contact links) */
  --brand-tint: #fbe1d1;   /* Soft pastel tint (icon badge fills, selection highlight) */
  --warm: #fdf6ef;         /* Soft page surface base */
  --warm-card: #faf5ef;    /* Nested card fill */

  /* Motion curve */
  --ease-reveal: cubic-bezier(0.22, 1, 0.36, 1);
}
```

## 2. Typography (Google Fonts)

Load via `<head>` or `next/font/google`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossOrigin="anonymous" />
<link
  href="https://fonts.googleapis.com/css2?family=Google+Sans+Code:wght@400;500&family=Google+Sans+Flex:opsz,wght@6..144,400..700&display=swap"
  rel="stylesheet"
/>
```

Scale & hierarchy:
- **Hero `<h1>`**: `text-[40px] sm:text-[62px] lg:text-[78px]`, weight `500`, `tracking-[-0.025em]`, `leading-[1.06]`
- **Section `<h2>`**: `text-[34px] sm:text-[48px]`, weight `500`, centered, concise
- **Card `<h3>`**: `text-[20px] sm:text-[26px]` (featured) or `text-[15.5px] sm:text-[19px]` (compact grid)
- **Body**: `text-[15.5px] sm:text-[17px]`, `leading-relaxed`, color `--slate-dark`
- **Stats / Metrics**: `font-variant-numeric: tabular-nums`
- **Micro-labels**: `font-mono` (`Google Sans Code`), `text-[11px..12px]`, uppercase, `tracking-[0.08em..0.12em]`

## 3. Fixed Non-Scrolling Atmospheric Backdrop

Place both `aria-hidden` divs directly inside `<body>` before `<Navbar />`. All sections stay `background: transparent` so the site reads as **one unified canvas with zero horizontal seams**.

```css
.brand-fixed-bg {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  transform: translate3d(0, 0, 0);
  will-change: transform;
  background:
    radial-gradient(58% 58% at 94% 6%, rgba(var(--brand-rgb), 0.52) 0%, rgba(var(--brand-tint-rgb), 0.46) 36%, transparent 74%),
    radial-gradient(56% 56% at 86% 86%, rgba(var(--brand-rgb), 0.30) 0%, rgba(var(--brand-tint-rgb), 0.48) 38%, transparent 76%),
    radial-gradient(52% 48% at 6% 12%, rgba(var(--brand-tint-rgb), 0.68) 0%, rgba(255, 255, 255, 0.38) 46%, transparent 78%),
    radial-gradient(56% 50% at 10% 90%, rgba(var(--brand-tint-rgb), 0.50) 0%, rgba(255, 255, 255, 0.25) 45%, transparent 76%),
    radial-gradient(60% 52% at 50% 42%, rgba(255, 255, 255, 0.88) 0%, rgba(255, 250, 245, 0.42) 60%, transparent 100%),
    linear-gradient(135deg, #fff5ec 0%, #fffaf6 48%, #fdeee3 100%);
}

.brand-fixed-dots {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  transform: translate3d(0, 0, 0);
  will-change: transform;
  background-image:
    radial-gradient(rgba(255, 255, 255, 0.72) 1.25px, transparent 1.25px),
    radial-gradient(rgba(var(--brand-rgb), 0.18) 1.1px, transparent 1.1px);
  background-size: 20px 20px, 34px 34px;
  background-position: 0 0, 10px 10px;
  mask-image:
    radial-gradient(ellipse 46% 48% at 90% 18%, rgba(0, 0, 0, 0.95) 0%, rgba(0, 0, 0, 0.35) 55%, transparent 82%),
    radial-gradient(ellipse 44% 46% at 12% 86%, rgba(0, 0, 0, 0.85) 0%, rgba(0, 0, 0, 0.25) 52%, transparent 80%);
  -webkit-mask-image:
    radial-gradient(ellipse 46% 48% at 90% 18%, rgba(0, 0, 0, 0.95) 0%, rgba(0, 0, 0, 0.35) 55%, transparent 82%),
    radial-gradient(ellipse 44% 46% at 12% 86%, rgba(0, 0, 0, 0.85) 0%, rgba(0, 0, 0, 0.25) 52%, transparent 80%);
  mask-composite: add;
  -webkit-mask-composite: source-over;
}
```

## 4. Flat Frosted Glass Dock & Double-Stroke Recipes

> **LightningCSS / Turbopack Pitfall:** Always place `-webkit-backdrop-filter` **before** unprefixed `backdrop-filter`, otherwise the standard property gets stripped during CSS compilation.

```css
/* Floating Navbar Dock (flat, clean, zero 3D bevel) */
.brand-glass-dock {
  background: rgba(255, 252, 249, 0.58);
  -webkit-backdrop-filter: blur(22px) saturate(190%);
  backdrop-filter: blur(22px) saturate(190%);
  border: 1px solid rgba(255, 255, 255, 0.72);
  box-shadow: 0 10px 30px -14px rgba(23, 25, 28, 0.14);
}

.brand-glass-dock-scrolled {
  background: rgba(255, 251, 247, 0.72);
  -webkit-backdrop-filter: blur(28px) saturate(210%);
  backdrop-filter: blur(28px) saturate(210%);
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 12px 34px -14px rgba(23, 25, 28, 0.18);
}

/* Signature Double-Stroke Announcement Pill */
.brand-liquid-pill {
  background: linear-gradient(180deg, rgba(255, 252, 249, 0.72) 0%, rgba(253, 244, 236, 0.58) 100%);
  -webkit-backdrop-filter: blur(20px) saturate(190%);
  backdrop-filter: blur(20px) saturate(190%);
  border: 1px solid rgba(23, 25, 28, 0.65); /* Crisp dark inner stroke */
  box-shadow:
    0 0 0 3px rgba(255, 255, 255, 0.42),   /* Soft low-opacity thick white outer halo */
    inset 0 1px 0 rgba(255, 255, 255, 0.85),
    0 10px 26px -10px rgba(93, 42, 26, 0.14);
}

/* Standard Elevated Glass Card */
.brand-card {
  background: rgba(255, 255, 255, 0.86);
  -webkit-backdrop-filter: blur(18px) saturate(160%);
  backdrop-filter: blur(18px) saturate(160%);
  border: 1px solid rgba(255, 255, 255, 0.9);
  border-radius: 24px;
  box-shadow:
    0 0 0 1px rgba(229, 226, 220, 0.8),
    inset 0 1px 0 rgba(255, 255, 255, 0.95),
    0 12px 32px -18px rgba(93, 42, 26, 0.14);
}
```

### Double-White Frame Markup (Dashboard Showcase & Founder Cards)

```tsx
{/* Outer low-opacity thick white ring */}
<div className="rounded-[34px] bg-white/30 p-[8px] sm:p-[10px] border border-white/45">
  {/* Inner crisp thicker white frame */}
  <div className="rounded-[26px] bg-white/95 p-[5px] sm:p-[7px] shadow-[inset_0_1px_0_rgba(255,255,255,1)]">
    <div className="overflow-hidden rounded-[20px]">
      {/* Media / Card content */}
    </div>
  </div>
</div>
```

## 5. Dark Input Autofill Fix

Prevents Chrome/Edge from injecting a bright blue/white rectangle inside dark rounded email pills (`CurvedInput`):

```css
input:-webkit-autofill,
input:-webkit-autofill:hover,
input:-webkit-autofill:focus,
input:-webkit-autofill:active {
  -webkit-text-fill-color: #fffaf5 !important;
  -webkit-box-shadow: 0 0 0 1000px #17191c inset !important;
  box-shadow: 0 0 0 1000px #17191c inset !important;
  caret-color: #fffaf5;
  transition: background-color 9999s ease-in-out 0s;
}
```

## 6. Mobile 60fps Rules

```css
html, body {
  overflow-x: clip; /* NEVER overflow: hidden — breaks position: sticky! */
  overscroll-behavior-x: none;
}

@media (max-width: 767px) {
  .brand-card {
    background: rgba(255, 255, 255, 0.94);
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
  }
  .brand-glass-dock {
    -webkit-backdrop-filter: blur(16px) saturate(170%);
    backdrop-filter: blur(16px) saturate(170%);
  }
  .brand-glass-dock-scrolled {
    -webkit-backdrop-filter: blur(18px) saturate(180%);
    backdrop-filter: blur(18px) saturate(180%);
  }
}
```
