# Signature Component Blueprints

Production-tested architectural patterns extracted from the **Altrope** reference build. Always adapt colors, icons, labels, and copy to the **target brand**.

---

## 1. Floating Glass Dock Navbar (`Navbar.tsx`)

- **Scroll compaction:** Uses Framer Motion `useScroll()` + `useMotionValueEvent(scrollY, "change")` (`latest > 36`):
  - Desktop width smoothly springs from `1080px` → `880px`, height `62px` → `52px`, logo scales `1 → 0.93`.
- **Nested `backdrop-filter` fix:** Render the desktop `Products` dropdown as a **sibling** of the dock pill under `<motion.header>` so the dropdown's own `backdrop-filter: blur(28px)` genuinely blurs page content scrolling beneath it.
- **Auto-close dropdown on scroll** and on click outside.
- **Animated Mobile Menu Icon:** Three `2px` bars in a `22×16` flex container that spring-morph into an `X` (`rotate: ±45`, middle bar `opacity: 0, scaleX: 0.4`).
- **Animated Mobile Drawer:** Subtle fading backdrop dim (`bg-[#17191c]/12`), `origin-top` spring-unfolding glass panel, staggered links (`delay: 0.08 + idx * 0.035`), collapsible `Products` accordion.

---

## 2. Hero Choreography

- **`HeroAnnouncementPill`:** Double-stroke glass pill, **single solid brand dot** (no pulsing outer ring), `whitespace-nowrap` with `text-[11px] min-[400px]:text-[11.5px] sm:text-[13.5px]` so it fits on **one single line** on phones, dismiss `×` button.
- **`SplitText`:** Splits text into word wrappers (preventing awkward mid-word wraps) and animates each character with `initial={{ y: 38, opacity: 0, filter: "blur(6px)" }}` → `animate={{ y: 0, opacity: 1, filter: "blur(0px)" }}`. Applies an RGB-interpolated brand gradient (`deep → primary → warm`) per character and spring `whileHover={{ y: -10, scale: 1.06 }}`. Cycle 3 concise phrases calmly (~`4800ms`).
- **`SpecularButton`:** Tracks pointer position within `proximity: 260px` to rotate a `conic-gradient` highlight ring around a solid `#17191c` pill with subtle soft blur glow and inner radial cursor sheen.

---

## 3. 3D Scroll Dashboard Frame (`ContainerScroll`)

- Perspective `1200px`, scroll-linked spring (`stiffness: 110, damping: 26`).
- Transforms: `rotateX: [16, 0]` (mobile `[10, 0]`), `scale: [0.96, 1]`.
- Wrapped in the double-white border recipe (`bg-white/30` outer + `bg-white/95` inner).
- Render **two separate images**: desktop UI (`hidden md:block`) and a tailored vertical mobile UI (`block md:hidden`).

---

## 4. Bidirectional Scroll Wave Ribbon (`TextLoop`)

- Samples a sine wave table (`buildWaveTable`) by **true arc length** (`sampleAtArcLength`) so repeated brand words and rotated inline SVG logo marks align flawlessly on every curve — zero broken/bunched glyphs.
- Links horizontal offset directly to `useScroll` + `useSpring`:
  - Scrolling down → moves forward.
  - Scrolling up → reverses smoothly.
  - Never pauses on hover.
- Renders a blurred soft drop shadow copy of the wave path underneath for subtle depth.

---

## 5. Two-Column Product Bento (`ThreeEnginesBento`)

- Grid: `grid-cols-1 lg:grid-cols-[1.28fr_1fr] gap-6 items-stretch`.
- Left card: dashboard preview image with gentle hover zoom, brand title, 1-line description, single arrow link.
- Right card: single stacked glass card with `divide-y` separating 5 concise core capabilities (rounded tinted icon square + title + 1-line description; zero clutter badges or trailing buttons).

---

## 6. Non-Bleed Sticky `ScrollStack` & `GhostFibers`

- **Critical fix:** Keep `opacity: 1` and **100% opaque backgrounds** (`bg-[#fffdfb]` / `bg-[#17191c]`) on every stacked card. Use subtle scale-down (`[1, 0.965]`) and sticky vertical stagger (`top: 108 + index * 20` desktop, `88 + index * 14` mobile).
- **`GhostFibers`:** Layered HTML5 `<canvas>` wave of brand-colored dots reacting to pointer hover (focus depth-of-field ripple) and clicks (radial wave pulse). Always pair with:
  - A dark gradient readability scrim over the canvas.
  - An `IntersectionObserver` pausing `requestAnimationFrame` when offscreen.
  - Lower dot columns, thread count, and DPR cap (`1.25`) on narrow widths.

---

## 7. Unified 3-Tab Insights (`UnifiedInsightsSection`)

- Merges repetitive marketing sections into **one centered 3-tab segmented switcher** with Framer Motion `layoutId` active pill.
- Short single-line mobile labels (`How it works`, `Decisions`, `Raw score`) with `flex-nowrap` and zero horizontal scrollbar.
- Uses `grid-cols-2 gap-3.5 sm:gap-5` on compact card panels and rise+blur `whileInView` reveals (`viewport={{ once: true, amount: "some" }}`).

---

## 8. Interactive 3D Responsive Folder (`Folder.tsx`)

- **Unified design on both mobile and desktop** (`264×182` phone, `380×256` tablet, `440×284` desktop) — back shell + rounded folder tab, fanned inner sheets, opaque tilting front flap (`linear-gradient(160deg, brand, brandHover)`).
- **3D tilt on hover** (desktop pointer) when closed (`rotateX`, `rotateY` springs).
- **Bidirectional scroll trigger** (`useScroll` + `useSpring`) fans sheets out as you scroll into view and tucks them back in when scrolling away.
- **Straight centered reader modal via `createPortal(..., document.body)`** — clicking any sheet pops it straight and upright to the center of the viewport over a blurred backdrop while sibling sheets remain softly blurred behind it. Zero prev/next arrows; closes via `×`, `Escape`, or clicking outside.
- Uses `useSyncExternalStore` for hydration & `matchMedia` mobile checks (clean under React 19 strict ESLint).

---

## 9. Scroll-Connected Workflow Timeline (`HowItWorksTimeline.tsx`)

- Vertical rail with a neutral base track (`bg-[#e5e2dc]`) overlaid by a `scaleY` brand-gradient line (`transformOrigin: "top center"`) driven smoothly by `useScroll` + `useSpring`.
- Circular outlined icon nodes anchored at each step card.
- Paired with a crisp animated horizontal bar chart (`initial={{ width: 0 }}` → `whileInView={{ width: "${val}%" }}`).

---

## 10. Seamless Founder Cards & Mobile 3D Carousel (`FoundersSection.tsx`)

- **Zero hover seam trick:** Place a multi-stop vertical gradient overlay **outside** the `<img>` scaling container, reaching **100% opaque card background (`#fffbf7`) at `6%` above the bottom edge** (`#fffbf7 0%, #fffbf7 6%, rgba(...,0.92) 15%, ... rgba(...,0) 60%`). Add `-mt-5` on the text block underneath so `group-hover:scale-[1.03]` never exposes a hard horizontal line.
- Icon-free `LinkedIn ↗` dark pill button.
- **Desktop:** clean 3-column grid.
- **Mobile:** edge-to-edge `overflow-x-clip` draggable 3D carousel (`rotateY: ±18deg`, `scale: 0.78`, `opacity: 0.42`, `filter: blur(5.5px)` on flanking cards), zero pagination dots, `8000ms` auto-rotation that resets cleanly on user swipe or tap.

---

## 11. Minimalist Footer & Oversized Wordmark (`Footer.tsx` + `CurvedInput.tsx`)

1. Centered brand logo (`size="lg"`)
2. Concise 1–2 line description
3. Separate clickable email and phone lines
4. Dark curved email pill (`CurvedInput`, `#17191c` surface + brand-colored submit pill + autofill override + zero focus outline)
5. Single horizontal row of clean links (`About`, `Contact Us`, `How it works`, `Evidence`, `Privacy`, `Terms`)
6. **Oversized edge-to-edge wordmark:** `text-[25.5vw] tracking-[-0.04em] sm:text-[clamp(66px,19.8vw,286px)] font-semibold sm:tracking-[0.015em] leading-[0.86]`
7. Slim bottom divider bar: left logo + copyright, right social icons.

---

## 12. Route Transitions (`src/app/template.tsx`) & `GradualBlur.tsx`

- **`template.tsx`**: Wraps each page in `<motion.div initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }}>`, sets `transform: "none"` in `onAnimationComplete` (prevents breaking `sticky`/`fixed` descendants), and resets scroll to `top: 0` on route change (or smooth-scrolls to `#hash` targets).
- **`GradualBlur`**: Fixed bottom edge progressive blur stack with `autoHide` fading out when near the footer (`distanceFromBottom <= 140`). Uses `requestAnimationFrame` throttling and drops from `8` layers to `3` on mobile.
