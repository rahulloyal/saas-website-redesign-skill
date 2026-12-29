<div align="center">

<img src="./screenshots/altrope-icon.svg" alt="Altrope Reference Brand Icon" width="76" height="76" />

# SaaS Website Redesign Skill

**An AI Agent Skill (`SKILL.md`) that scrapes any website's real brand identity and redesigns it into a crisp, Apple-grade, human-crafted SaaS product site — never generic AI slop.**

Works seamlessly with **Claude Code**, **OpenAI Codex**, **Google Antigravity**, **Cursor AI**, **Windsurf / Devin (Codeium)**, and **GitHub Copilot**.

<p align="center">
  <a href="https://altrope.techburnerfp.workers.dev/">
    <img src="https://img.shields.io/badge/Reference%20Site-Cloudflare%20Workers-d2571f?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Live Reference Site on Cloudflare Workers" />
  </a>
  <img src="https://img.shields.io/badge/Agent%20Skill-SKILL.md-17191c?style=for-the-badge" alt="Agent Skill SKILL.md" />
  <img src="https://img.shields.io/badge/Next.js%2016-Tailwind%20v4-5d2a1a?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js 16 and Tailwind v4" />
  <img src="https://img.shields.io/badge/Framer%20Motion-60fps%20Mobile-b53a17?style=for-the-badge" alt="Framer Motion" />
</p>

**[Live Reference Demo](https://altrope.techburnerfp.workers.dev/)** · **[Reference Repo](https://github.com/rahulloyal/Altrope)** · **[Read SKILL.md](./SKILL.md)** · **[Design System](./references/design-system.md)** · **[Component Blueprints](./references/components-blueprints.md)**

</div>

---

## Hero Preview

<p align="center">
  <a href="https://altrope.techburnerfp.workers.dev/">
    <img src="./screenshots/01-hero-desktop.png" alt="Desktop Hero — Frosted Glass Dock, Double-Stroke Pill, SplitText Gradient & 3D Dashboard" width="100%" />
  </a>
</p>

> Live reference implementation built with this exact system: **https://altrope.techburnerfp.workers.dev/**

---

## What Makes This Skill Different?

Most AI-generated websites share the same tired dark neon gradients, noisy eyebrow pills, clunky spacing, and broken mobile menus. This skill encodes a **real, production-tested redesign architecture** built from the ground up for **Altrope** — **adapted dynamically to any target brand**:

1. **Brand-First Scraping (Zero Hardcoding):** Forces the AI agent to scrape and extract the target website's *own* colors, logo SVG, favicon, real photography, founder details, metrics, and copy first — never reusing another brand's palette.
2. **Google Fonts Editorial Typography:** `Google Sans Flex` (variable optical sizing, tight `-0.025em` display tracking) paired with `Google Sans Code` for tabular stats and micro-labels.
3. **Fixed Atmospheric Background:** Non-scrolling warm brand-tinted radial washes + subtle dual-density corner dot matrix across one seamless canvas (zero harsh section dividers).
4. **Signature Double-Stroke Craft:** Thin high-contrast inner borders wrapped in soft low-opacity white outer halos on announcement pills, 3D dashboard frames, and portrait cards.
5. **Flat Frosted Glass Navigation Dock:** Scroll-compacting pill navbar with sibling `Products` glass dropdown (bypassing nested `backdrop-filter` bugs), animated 3-line-to-X mobile icon, and spring-unfolding drawer.
6. **Scroll-Linked Signature Motion:**
   - Per-character rising & blurring **`SplitText`** gradient headlines + hover lift
   - Cursor-proximity **`SpecularButton`** conic-gradient CTA ring
   - 3D perspective **`ContainerScroll`** dashboard frame (dedicated desktop & mobile UI images)
   - True arc-length **`TextLoop`** curved SVG wave ribbon moving bidirectionally with scroll
   - Zero-bleed sticky **`ScrollStack`** proof cards + interactive **`GhostFibers`** canvas (paused offscreen via `IntersectionObserver`)
   - Unified responsive **3D `Folder`** (works identically on mobile & desktop!) with straight centered portal card reader
   - Bidirectional scroll-drawn **`HowItWorksTimeline`** vertical rail + animated bar chart
7. **Anti-AI-Slop Copy Discipline:** No unnecessary eyebrow pills, no mid-sentence bullet dots (`·`) or em-dashes (`—`), concise point-to-point copy, equal heading weights, and single clear CTAs.
8. **Mobile-First 60fps & Universal Static `dist/`:** Smooth route transitions with automatic scroll-to-top (`template.tsx`), throttled `GradualBlur`, mobile GPU optimizations, SEO JSON-LD, and ready-to-drop static `dist/` export for **Cloudflare**, **Vercel**, and **AWS**.

---

## Visual Showcase (12 Live Screenshots)

### Desktop Sections

<table>
  <tr>
    <td width="50%">
      <strong>3D Dashboard & Bidirectional Wave Ribbon</strong><br/>
      <img src="./screenshots/02-dashboard-ribbon.png" alt="3D Dashboard and curved brand ribbon" width="100%" />
    </td>
    <td width="50%">
      <strong>Two-Column Product Bento</strong><br/>
      <img src="./screenshots/03-three-engines-bento.png" alt="Three Engines Bento layout" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Unified 3-Tab Insights Grid</strong><br/>
      <img src="./screenshots/04-unified-insights.png" alt="Unified 3-tab minimal insights section" width="100%" />
    </td>
    <td width="50%">
      <strong>Split CTA Card with Parallax Photo</strong><br/>
      <img src="./screenshots/05-cta-card.png" alt="Closing CTA card with scroll parallax photograph" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Our Founders (Double-Stroke + Seamless Fade)</strong><br/>
      <img src="./screenshots/06-our-founders.png" alt="Our Founders 3-column grid with seamless bottom fade" width="100%" />
    </td>
    <td width="50%">
      <strong>Interactive 3D Evidence Folder</strong><br/>
      <img src="./screenshots/08-evidence-folder.png" alt="Interactive 3D Case Files folder fanned open" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Scroll-Connected How It Works Timeline</strong><br/>
      <img src="./screenshots/09-how-it-works.png" alt="How it works 3-step scroll-connected vertical timeline" width="100%" />
    </td>
    <td width="50%">
      <strong>Minimal Centered Contact Us Page</strong><br/>
      <img src="./screenshots/10-contact-page.png" alt="Minimal centered Contact Us page with WhatsApp CTA and form" width="100%" />
    </td>
  </tr>
</table>

### Minimalist Footer with Dark Curved Input & Oversized Wordmark

<p align="center">
  <img src="./screenshots/07-footer.png" alt="Minimalist footer with centered logo, dark curved email pill, links, and oversized wordmark" width="100%" />
</p>

### Mobile Responsiveness (412×915)

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Mobile Hero · Single-Line Pill & Dedicated UI</strong><br/>
      <img src="./screenshots/11-mobile-hero.png" alt="Mobile hero with single-line announcement pill and mobile dashboard" width="320" />
    </td>
    <td width="50%" align="center">
      <strong>Mobile 3D Scroll-Linked Folder</strong><br/>
      <img src="./screenshots/12-mobile-evidence-folder.png" alt="Mobile 3D Case Files folder fanned open" width="320" />
    </td>
  </tr>
</table>

---

## Quick Install

Pick your AI coding agent (full guide in [`references/agent-compatibility.md`](./references/agent-compatibility.md)):

### Claude Code
```bash
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git ~/.claude/skills/saas-website-redesign
```

### Google Antigravity
```powershell
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git "$env:USERPROFILE\.gemini\config\skills\saas-website-redesign"
```

### OpenAI Codex
```bash
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git .agents/skills/saas-website-redesign
```

### Cursor AI
```bash
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git .cursor/skills/saas-website-redesign
```

### Windsurf / Devin (Codeium)
```bash
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git .windsurf/skills/saas-website-redesign
```

### Example Prompt
> Use the `saas-website-redesign` skill to inspect `https://example.com`, scrape its real brand colors, logo, favicon, photography, and copy, and redesign the entire website in Next.js + React + TypeScript + Tailwind CSS v4 + Framer Motion with smooth mobile scroll, SEO, and a universal static `dist/` build.

---

## Repository Structure

```text
saas-website-redesign-skill/
├── SKILL.md                           # Core skill instructions & 6-phase workflow
├── README.md                          # Overview, 12-screenshot showcase & install guide
├── references/
│   ├── design-system.md               # Brand token mapping, backdrop, glass & double-stroke CSS
│   ├── components-blueprints.md       # Blueprints for all 15+ signature interactive components
│   └── agent-compatibility.md         # Setup for Claude Code, Codex, Antigravity, Cursor, Windsurf
└── screenshots/
    ├── altrope-icon.svg               # Reference brand mark icon
    ├── 01-hero-desktop.png            # Hero, frosted glass dock & double-stroke pill
    ├── 02-dashboard-ribbon.png        # 3D dashboard showcase & curved wave ribbon
    ├── 03-three-engines-bento.png     # 2-column bento overview
    ├── 04-unified-insights.png        # 3-tab minimal insights grid
    ├── 05-cta-card.png                # Split CTA card with parallax photo
    ├── 06-our-founders.png            # Founders 3-column grid with seamless fade
    ├── 07-footer.png                  # Minimalist footer & oversized wordmark
    ├── 08-evidence-folder.png         # Interactive 3D Case Files folder (desktop)
    ├── 09-how-it-works.png            # Scroll-connected 3-step timeline
    ├── 10-contact-page.png            # Centered Contact Us page
    ├── 11-mobile-hero.png             # Mobile hero & single-line pill
    └── 12-mobile-evidence-folder.png  # Mobile 3D Case Files folder
```

---

## Developer & Credits

<div align="center">

| Role | Details |
| :--- | :--- |
| **Developer** | **Rahul Loyal Dalmas** ([@rahulloyal](https://github.com/rahulloyal)) |
| **Company** | **Shruhh INC** |
| **Live Reference Website** | [altrope.techburnerfp.workers.dev](https://altrope.techburnerfp.workers.dev/) |
| **Reference Source Repo** | [github.com/rahulloyal/Altrope](https://github.com/rahulloyal/Altrope) |

Crafted with care by **Rahul Loyal Dalmas** · **Shruhh INC**

</div>
