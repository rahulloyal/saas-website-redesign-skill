# Agent Compatibility & Installation

Drop this skill into **any** major AI coding agent so it automatically reads `SKILL.md` and applies the full SaaS redesign system to your website.

---

## Claude Code

```bash
# Global (all projects)
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git ~/.claude/skills/saas-website-redesign

# Or per-project
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git .claude/skills/saas-website-redesign
```

Prompt example:
> Use the `saas-website-redesign` skill to scrape `https://your-site.com`, keep its real brand colors/logo/content, and redesign it into a clean Next.js + Tailwind v4 + Framer Motion website with a static `dist/` build.

---

## Google Antigravity

```powershell
# Windows
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git "$env:USERPROFILE\.gemini\config\skills\saas-website-redesign"
```

```bash
# macOS / Linux
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git ~/.gemini/config/skills/saas-website-redesign
```

---

## OpenAI Codex

Clone into your project (or `~/.codex/skills/saas-website-redesign`) and reference it in your prompt or `AGENTS.md`:

```bash
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git .agents/skills/saas-website-redesign
```

> Read `.agents/skills/saas-website-redesign/SKILL.md` and redesign this website using its own brand identity.

---

## Cursor AI

```bash
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git .cursor/skills/saas-website-redesign
```

Or paste `SKILL.md` + `references/` directly into Cursor Rules (`.cursor/rules/saas-website-redesign.mdc`) or reference `@SKILL.md` in Composer / Agent mode.

---

## Windsurf / Devin (Codeium)

```bash
git clone https://github.com/rahulloyal/saas-website-redesign-skill.git .windsurf/skills/saas-website-redesign
```

Then ask Cascade:
> Read `.windsurf/skills/saas-website-redesign/SKILL.md` and `references/` and redesign my site while preserving its brand colors, logo, and real copy.

---

## GitHub Copilot

Add `SKILL.md` to `.github/skills/saas-website-redesign/` or link it from `.github/copilot-instructions.md`.
