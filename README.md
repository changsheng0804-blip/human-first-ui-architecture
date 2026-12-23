# Human-First UI Architecture Skill

**English** | [简体中文](./README.zh-CN.md)

> **Architecture before pixels. Humans before programmers. Restraint before decoration.**

A portable, framework-agnostic, domain-agnostic Agent Skill (`SKILL.md`, available in both **English** and **Simplified Chinese**) that aligns how different AI coding assistants plan **interaction architecture, spatial sovereignty, and anti-AI-slop visual restraint** *before* writing HTML, CSS, or components.

---

## Why This Skill Exists

Different AI models often fall into the exact same frontend failure modes:
1. **Drawing the chrome shell first**: Locking every screen into a wide sidebar + thick header + progress strip + empty sidebox, starving the real user task inside a cramped scrolling box.
2. **Replacing hierarchy with clutter**: Scattering colorful status pills, card-in-card borders, and system emojis (`🚀 ✨`) instead of clear typography and breathing room.
3. **Designing for programmers instead of end users**: Injecting `System / Light / Dark` toggles, multi-palette pickers, or debug noise into tools meant for everyday domain users.
4. **Assuming 1080p+ screens only**: Ignoring compact laptop windows (`1224×572` / `1280×680`), where stacked bars immediately clip headlines and slice list rows in half.

This skill gives every AI agent **one unified architectural mental model** before a single line of CSS is written.

> **Provenance**: distilled from a real refactor — a 13,889-question offline exam-prep system rebuilt to v4.1 (Dec 2026) under this architecture and verified in a real browser at `1224×572` with zero console errors.

> **Scope (v1.5.0)**: for interactive tools people work in (workbenches, dashboards, editors, wizards, study/exam apps), not for landing pages, articles, or docs. All pixel values are defaults from the origin project; replace them with your own measured values.

---

## Core Architecture Pillars

1. **First Principle — Space, Attention, and Effort Are Finite Design Resources**: Treat viewport pixels, the user's first glance and focus, and the user's effort as three budgets to account for. Every element must say which budget it spends; the anti-AI-slop rules are corollaries of these budgets.
2. **Second Principle — Human in the Loop**: UI is the most direct human–machine channel, so designing it is a collaboration. No wish-granting design (working heads-down, then one big reveal). Visibility is mandatory, and the default stops at two explicit pauses — **Pause 1** after ① Understanding + ② Trade-offs & ASCII skeleton, and **Pause 2** after ③ 1 key-screen mock (or 1–2 visual samples when aesthetic direction is open) — using the user's words, respecting their attention budget, and writing every correction back into the proposal.
3. **Stage 1 Architecture-First Gate (Understand, Trade Off, Then Structure)**: Refuse to "code as you go." Before applying colors or writing components, state the project's interaction essence, pick the protagonist by frequency × importance, deliver a "what we give up, and for what" trade-off table, then the flow-by-flow space allocation, scroll ownership, and unstyled ASCII wireframe. The AI commits to one recommendation the user can veto; when adding features later, return to Stage 1 instead of patching.
4. **Flow-Derived Dual-State Architecture (Phase 1)**: Map project flows into clean states—typically **Browse / Decision Mode** (slim persistent rail + `100dvh` 0px-shift shell) vs. **Focus / Execution Mode** (auto-hide rail + merged `44px` header with `2px` edge progress + anchored `52px` footer + solo-to-progressive-split canvas).
5. **Viewport Budget & Scrollbar Sovereignty (Phase 2)**: Compute layout budgets for `1224×572` first, pass `min-height: 0` consistently, keep primary task prompts unclipped with zero internal scrollbars, and dynamically paginate dense lists so bottom rows are never sliced.
6. **Human-First Restraint ("Anti-AI-Slop", Phase 3)**: Single domain-authentic palette by default, max 1 solid primary CTA per screen, connected segmented controls, zero decorative pills/emojis, 1px hairline grids, uniform linear SVG icons, `>= 13px` type floor + `tabular-nums`, two-tier contrast floors (body `>= 4.5:1`, large text & purely secondary metadata `>= 3:1`), direct microcopy, and a merged interface-economy pass (copy, less UI, layout, behavior, consistency) adapted from [`deslop-ui`](https://github.com/gwevans/skills).
7. **Day-1 Extensibility & Verification Gate (Phase 4–6)**: Config-driven `main`/`foot` navigation registries, adaptive `auto-fill` grids with icon fallbacks, single-layer clean code, native `<dialog closedby="any">` & scoped `startViewTransition()`, and mandatory browser verification at `1224×572`, `1440×900`, and `390×844`.

---

## Repository Structure

```text
human-first-ui-architecture/
├── SKILL.md                                  # Core skill (English, default entrypoint)
├── SKILL.zh-CN.md                            # Core skill (Simplified Chinese / 简体中文完整版)
├── README.md                                 # Documentation (English)
├── README.zh-CN.md                           # Documentation (Simplified Chinese)
├── LICENSE                                   # MIT License
└── references/
    ├── architecture-proposal-template.md       # Stage 1 visible architecture proposal template (EN)
    ├── architecture-proposal-template.zh-CN.md # Stage 1 visible architecture proposal template (ZH-CN)
    ├── architecture-patterns.md              # Dual-state CSS skeletons & patterns (EN)
    ├── architecture-patterns.zh-CN.md        # Dual-state CSS skeletons & patterns (ZH-CN)
    ├── anti-ai-checklist.md                  # AI smell audit & DevTools script (EN)
    ├── anti-ai-checklist.zh-CN.md            # AI smell audit & DevTools script (ZH-CN)
    ├── worked-example-wizard.md              # Worked example: multi-step form wizard, Phase 0–6 (EN)
    └── worked-example-wizard.zh-CN.md        # Worked example: multi-step form wizard, Phase 0–6 (ZH-CN)
```

---

## Installation Across AI Coding Agents

### 1. Google Antigravity (`~/.gemini/config/skills/` or `.agents/skills/`)

```bash
# Personal global skill (available across all projects)
git clone https://github.com/changsheng0804-blip/human-first-ui-architecture.git \
  ~/.gemini/config/skills/human-first-ui-architecture

# Or inside a single project
git clone https://github.com/changsheng0804-blip/human-first-ui-architecture.git \
  .agents/skills/human-first-ui-architecture
```

### 2. Claude Code

```bash
git clone https://github.com/changsheng0804-blip/human-first-ui-architecture.git \
  ~/.claude/skills/human-first-ui-architecture
```

### 3. OpenAI Codex CLI / Cursor / Other `SKILL.md` Agents

```bash
git clone https://github.com/changsheng0804-blip/human-first-ui-architecture.git \
  ~/.agents/skills/human-first-ui-architecture
```

### Using the Simplified Chinese Entrypoint (`SKILL.zh-CN.md`)

Most skill loaders read `SKILL.md` by default (which already contains bilingual EN+ZH trigger keywords in its `description`). If you prefer your agent to read the Simplified Chinese guide directly as its default entrypoint:

```bash
cd ~/.gemini/config/skills/human-first-ui-architecture   # or your chosen install path
cp SKILL.zh-CN.md SKILL.md
```

---

## Pairing With Other Frontend Skills

This skill governs **architecture, layout hierarchy, and human ergonomics**. It pairs cleanly with:
- **`gemini-frontend-design`** — bespoke typography, editorial pacing, and visual craft.
- **`modern-web-guidance`** — modern HTML/CSS/DOM APIs (`<dialog closedby="any">`, View Transitions, `@starting-style`, accessibility).

**Recommended order**: Lock the dual-state structure and spatial budget with `human-first-ui-architecture` (Phase 0–2) first, then apply modern primitives and visual refinement inside those boundaries.
