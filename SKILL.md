---
name: saas-website-redesign
description: Redesign any SaaS, startup, edtech, or product website into an ultra-clean, human-crafted, Apple-grade editorial experience that never looks AI-generated. Always scrapes and extracts the target brand's real identity first (colors, logo, favicon, real photography, founder details, metrics, copy) and applies a refined system of Google Sans Flex typography, fixed warm atmospheric backgrounds with subtle corner dot matrices, flat frosted glass dock navigation, double-stroke borders, 3D scroll dashboard framing, bidirectional scroll-linked SVG wave ribbons, zero-bleed sticky ScrollStacks, interactive 3D folders, seamless founder portrait fades, minimalist oversized-wordmark footers, mobile-first smooth transitions, and universal static dist export.
---

# SaaS Website Redesign Skill

Transform any existing website into a **polished, editorial, human-crafted SaaS product site** that feels designed by a senior brand/product design team — **never generic AI boilerplate**.

> **Golden Rule: Scrape First, Never Reuse Another Brand's Identity.**
> Always inspect and extract the target website's **real** brand colors, logo SVG, favicon, copy, metrics, product names, founder photos, contact info, and legal entity **before** writing a single line of CSS or copy. Map the target brand's colors onto this design system's surface roles.

---

## When to Use This Skill

Use this skill whenever the user asks to:
- Redesign an existing website or landing page so it looks **smooth, minimal, professional, and not AI-generated**.
- Give a SaaS product a **modern Apple / editorial / Google-font aesthetic** with real interactive motion.
- Rebuild a site in **Next.js + React + TypeScript + Tailwind CSS v4 + Framer Motion** with strong SEO and universal static hosting (`dist/`).

---

## Step-by-Step Redesign Workflow

### Phase 1 — Scrape & Audit the Target Brand (Mandatory)

Before designing anything, inspect the live target site (or repo) and record:

1. **Brand Identity Tokens**
   - Primary ink color (headings, primary buttons, footer wordmark) — e.g. `#17191c`
   - Brand accent color (CTAs, active states, ribbon, folder, highlights)
   - Brand hover/deep accent (darker shade for hover, gradients, SVG strokes)
   - Soft brand tint (10–20% pastel wash for icon badges, fixed atmospheric backdrop, highlights)
   - Surface paper/cream background & hairline rule color
   - Muted slate copy colors (ensure WCAG AA contrast ≥ 4.5:1 on light surfaces)
2. **Logos & Icons**
   - Extract or recreate the **exact brand SVG mark** (simple geometric mark, never invent unrelated generic icons).
   - Build matching `src/app/icon.svg`, `src/app/apple-icon.svg`, and a multi-size `src/app/favicon.ico` (`16×16`, `32×32`, `48×48`). Replace default framework favicons.
3. **Real Content & Proof**
   - Product/engine names & concise one-line value propositions
   - Real numbers, case studies, or customer proof (never invent fake testimonials or dummy `Lorem ipsum` metrics)
   - Founders / team names, real photos (upscale with Lanczos preserving real faces if low-res), exact credentials, LinkedIn URLs
   - Real contact channels (WhatsApp link, email, phone, legal entity name, registration ID)
4. **IA & Routes**
   - Keep navigation crisp: 1 `Products` dropdown (if 2+ sub-products), 3–4 top-level links (`How it works`, `Evidence` / `Case studies`, `About us`, `Contact us`), and 1 solid black primary CTA (`Register` / `Get started`) routing cleanly to `/contact#contact-form`.
   - Avoid cluttering the navbar with a standalone `/faqs` page — fold SEO FAQs into a collapsed-by-default accordion at the bottom of the homepage with `FAQPage` JSON-LD.

---

### Phase 2 — Configure Design System & Fixed Brand Atmosphere

Load **`references/design-system.md`** and apply these exact foundations:

1. **Typography (Google Fonts)**
   - Primary UI/Display: **`Google Sans Flex`** (`opsz,wght@6..144,400..700`, `font-optical-sizing: auto`)
   - Code / micro-labels / tabular stats: **`Google Sans Code`** (`400;500`)
   - Tight display tracking (`-0.025em`), airy line height (`1.06`) on headlines, `tabular-nums` on every metric.
2. **Fixed Non-Scrolling Atmospheric Backdrop**
   - Place two `position: fixed; inset: 0; z-index: 0; pointer-events: none; transform: translate3d(0,0,0)` layers behind the entire app (`<main>` and `<footer>` sit above with transparent backgrounds — **zero horizontal section seams**).
   - Layer 1: multi-point radial brand-tint washes (top-right accent wash, bottom-right warm wash, top-left soft tint, center bright paper glow) over a subtle cream/white linear base.
   - Layer 2: dual-density corner-masked dot-matrix texture (white crisp micro-dots + soft brand-accent dots, visible gently in opposite corners).
3. **Flat Frosted Glass Surfaces**
   - Floating dock navbar & cards use translucent white + `backdrop-filter: blur(...) saturate(...)`.
   - **Critical CSS rule:** Always put `-webkit-backdrop-filter` **before** unprefixed `backdrop-filter` so LightningCSS/Turbopack preserves both.
   - Keep glass **flat and refined** — avoid heavy 3D bevels or thick outer dark strokes on the navbar.
4. **Signature Double-Stroke System** (the hero craft detail)
   - **Announcement Pill:** Crisp thin inner stroke (`1px solid rgba(ink, 0.65)`) + soft low-opacity thick outer halo (`box-shadow: 0 0 0 3px rgba(255,255,255,0.42)`), single solid brand-accent dot (no concentric ripple rings), and optional dismiss `×` button. Keep `whitespace-nowrap` and compact font size on mobile so it stays on **one single line**.
   - **Showcase Frames & Founder Cards:** Two nested rounded wrappers:
     - Outer wrapper: `bg-white/30 border border-white/45 p-[7px..10px] rounded-[30px..34px]`
     - Inner wrapper: `bg-white/95 p-[5px..7px] rounded-[24px..26px]`
     - Content box inside: `rounded-[18px..20px] overflow-hidden`

---

### Phase 3 — Anti-AI-Slop Copy & Layout Rules

Apply strictly across **every** section and subpage:

- **Zero clutter eyebrow tags** above headings when the heading speaks for itself.
- **No mid-sentence bullet dots (`·`) or em-dashes (`—`)** separating words in headlines, cards, or founder titles — use clean commas, line breaks, or visual spacing instead.
- **Short, sharp, point-to-point sentences** (1–2 lines max per card description; centered headings with concise `max-w-lg` subtitles).
- **No trailing periods on big display headlines** where editorial impact reads cleaner (`One academic operating system`, `Three engines, one system`).
- **One primary action per section** — don't stack 3 competing buttons everywhere.
- **Consistent spacing rhythm:**
  - `max-w-[1320px]` container with `clamp(20px, 4vw, 64px)` horizontal padding
  - Section vertical padding `clamp(32px, 3.8vw, 56px)`
  - Equal visual weight across section `<h2>` headings (`text-[34px] sm:text-[48px]`).
- **Real visual rhythm:** Mix layout styles across pages — never apply `ScrollStack` to every single card on a page. Use `ScrollStack` only on the top 2 flagship proof/story cards, then transition to clean 2-column grids, interactive 3-tab switchers, or the 3D `Folder`.
- **Responsive imagery:** Never stretch a desktop dashboard screenshot onto a narrow phone screen. Render a dedicated mobile-aspect dashboard screenshot (`block md:hidden`) and desktop screenshot (`hidden md:block`) inside the hero `ContainerScroll`.

---

### Phase 4 — Signature Components & Motion Choreography

Load **`references/components-blueprints.md`** for exact production-tested implementations of every module:

| Component | Behavior & Craft Details |
| :--- | :--- |
| **`Navbar.tsx`** | Floating rounded frosted-glass dock that smoothly compacts on scroll (`maxWidth 1080 → 880`, `height 62 → 52`). Render desktop `Products` dropdown as a **sibling** of the dock (never nested inside a `backdrop-filter` parent!) with hairline dividers, no taglines, and auto-close on scroll. Mobile uses a frameless **3-line-to-X spring-morphing icon**, click-outside dim backdrop, spring-unfolding drawer (`origin-top`), staggered items, and collapsible `Products` accordion. |
| **`HeroAnnouncementPill`** | Double-stroke liquid glass pill (`whitespace-nowrap` on mobile), single solid brand dot, dismiss `×`. |
| **`SplitText.tsx`** | Per-character rise + blur (`y: 38 → 0`, `blur(6px) → 0`), smooth brand gradient across characters, spring `hoverEffect="lift"`, rotating phrases via `AnimatePresence mode="wait"` (~4.8s calm cadence). |
| **`SpecularButton.tsx`** | Dark solid hero CTA with cursor-proximity rotating `conic-gradient` highlight ring, soft glow, and inner radial sheen. |
| **`ContainerScroll`** | 3D perspective scroll-tilt frame (`rotateX: 16 → 0`, `scale: 0.96 → 1`) wrapped in the signature double-white border, switching cleanly between desktop & mobile product UI screenshots. |
| **`TextLoop.tsx`** | Curved SVG `<textPath>` wave ribbon repeating the **brand name** separated by the simplified brand SVG mark. Strictly **bidirectional scroll-linked** (`useScroll` + `useSpring`): scroll down moves forward, scroll up moves backward. Does NOT pause on hover. |
| **`ThreeEnginesBento.tsx`** | Clean 2-column bento (`1.28fr / 1fr`): left product screenshot card with brand title, 1-line description, and CTA link; right single stacked card with 5 hairline-separated icon+title+1-line rows (no extra tags or trailing buttons). |
| **`ScrollStack.tsx`** | Sticky stacked proof/story cards keeping **`opacity: 1`** and opaque backgrounds at all times so underlying text **never bleeds through**. |
| **`GhostFibers.tsx`** | Subtle interactive HTML5 `<canvas>` dot-fiber wave inside the dark comparison card with mouse focus ripple + click pulse, readability gradient scrim, and **`IntersectionObserver`** to pause offscreen. |
| **`UnifiedInsightsSection.tsx`** | Consolidate repetitive story sections into **one minimal 3-tab segmented switcher** (short single-row mobile labels, zero scrollbar, `layoutId` pill indicator, 2-col card grids with rise+blur `whileInView`). |
| **`ClosingCtaCard.tsx`** | Split editorial card with scroll-linked photo parallax/zoom, **mobile image on top** (`order-first lg:order-last`), staggered bullet entrance, and 1 solid brand-color CTA button. |
| **`FoundersSection.tsx`** | Double-white-stroked square (`aspect-square`) portrait cards with **multi-stop solid-to-transparent bottom fade** reaching 100% opaque card color *above* the image bottom edge (zero hover crease!). Icon-free `LinkedIn ↗` pill. Desktop: 3-col grid. Mobile: **edge-to-edge 3D perspective carousel** with blurred side cards (`blur(5.5px)`), no pagination dots, 8s auto-advance pausing on user swipe/tap. |
| **`HomeFaqSection.tsx`** | Minimal centered accordion, **all items collapsed by default**, emitting valid `FAQPage` JSON-LD schema. |
| **`Folder.tsx`** | Unified **responsive 3D terracotta/brand-accent folder** (same folder visual on **both mobile & desktop** — never degrade mobile to an awkward accordion list!). Features back shell + top tab, opaque tilting front flap, 3D pointer hover tilt when closed, bidirectional scroll-linked card fan (`useScroll` + `useSpring`), and a **React Portal (`createPortal`)** straight centered reader modal over a blurred backdrop with zero left/right arrows. |
| **`HowItWorksTimeline.tsx`** | 3-step vertical timeline with a **bidirectional scroll-drawn gradient line** (`scaleY` linked to `useScroll` + `useSpring`) + crisp horizontal animated bar chart. |
| **`ContactForm.tsx` & `/contact`** | Centered clean header with flat green `WhatsApp` button + `Contact Form` anchor button. Form and bottom 3 contact cards (`Chat on WhatsApp`, `Email`, `Phone`) share a flush `max-w-3xl` container. Contact cards flip to **horizontal icon-left rows on mobile** so they stay compact. |
| **`Footer.tsx` & `CurvedInput.tsx`** | Centered logo, concise tagline, separate clickable email & phone lines, dark pill `CurvedInput` (with browser autofill dark-background override and no focus outline!), clean horizontal nav links, **oversized edge-to-edge brand wordmark** (`25.5vw` mobile / `clamp(66px,19.8vw,286px)` desktop), and slim bottom bar (left logo + copyright, right social icons). |
| **`GradualBlur.tsx`** | Fixed bottom progressive blur edge fading out smoothly near the footer (`autoHide`), throttled with `requestAnimationFrame` and reduced to 3 layers on mobile. |
| **`template.tsx`** | Smooth route-switch fade + slight rise transition, clears `transform: none` after animation completes (critical so `position: sticky` and `fixed` work properly!), and always resets to `top: 0` (unless navigating to a `#hash` anchor). |

---

### Phase 5 — Mobile Smoothness & Performance Checklist

Always verify every one of these before shipping:

1. **Remove global `scroll-behavior: smooth`** from `html` so route switches snap immediately to the top without fighting animations.
2. **GPU-promote fixed atmospheric layers** (`transform: translate3d(0,0,0); will-change: transform`).
3. **Disable heavy per-card `backdrop-filter`** below `768px` (bump card background opacity from `0.86` to `0.94` instead) and lighten mobile dock blur so mobile scrolling stays buttery 60fps.
4. **Pause offscreen `<canvas>` loops** via `IntersectionObserver` and cap DPR + dot count on narrow screens.
5. **Throttle `GradualBlur` scroll checks** with `requestAnimationFrame` and cut stacked blur layers to `3` on mobile.
6. **Prevent nested `backdrop-filter` bugs:** Dropdown panels and portal modals must never be DOM children of another `backdrop-filter` element.
7. **Fix React 19 strict ESLint patterns:** Use `useSyncExternalStore` for hydration/media-query checks instead of synchronous `setState` in `useEffect`.
8. **Prevent horizontal overflow seams:** Use `overflow-x: clip` (never `overflow: hidden`, which breaks `position: sticky` on `ScrollStack`!).

---

### Phase 6 — SEO, Verification & Universal Static `dist/` Build

1. **Metadata & Structured Data:** Per-page `title`, `description`, `alternates.canonical`, `Organization` JSON-LD in `layout.tsx`, `FAQPage` JSON-LD in `HomeFaqSection.tsx`, plus `src/app/sitemap.ts` and `src/app/robots.ts` with `export const dynamic = "force-static";`.
2. **Universal Static Export (`next.config.ts`):**
   ```ts
   const nextConfig: NextConfig = {
     output: "export",
     trailingSlash: true,
     images: { unoptimized: true },
   };
   ```
   Remove `cacheComponents` / `partialPrefetching` if incompatible with `output: "export"`.
3. **Add `build:dist` script to `package.json`:**
   ```json
   "build:dist": "next build && node -e \"const fs=require('fs');fs.rmSync('dist',{recursive:true,force:true});fs.cpSync('out','dist',{recursive:true});console.log('Static dist folder ready at ./dist');\""
   ```
   Ignore `dist/**` in `eslint.config.mjs` and `.gitignore`.
4. **Verify Before Finishing:**
   - `npm run lint` → 0 errors, 0 warnings
   - `npm run build:dist` → all routes pre-rendered cleanly
   - Smoke-test `dist/` locally (check HTTP 200 on all routes, assets, icons, `sitemap.xml`, `robots.txt`)
   - Visually inspect **both desktop (`1440×900`) and mobile (`390×844` / `412×915`)** screenshots: hero pill single line, zero text clipping, morphing mobile menu, 3D folder fanning cleanly, seamless founder portrait fade, oversized footer wordmark.

---

## Reference Files

Read these on demand during implementation:
- [`references/design-system.md`](./references/design-system.md) — Complete CSS tokens, atmospheric background, double-stroke recipes, autofill override, mobile GPU rules
- [`references/components-blueprints.md`](./references/components-blueprints.md) — Production patterns for all 15 signature interactive components & animation choreography
- [`references/agent-compatibility.md`](./references/agent-compatibility.md) — Setup instructions for Claude Code, OpenAI Codex, Antigravity, Windsurf/Codeium, Cursor, and GitHub Copilot
