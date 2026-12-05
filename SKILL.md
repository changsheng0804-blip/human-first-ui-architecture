---
name: human-first-ui-architecture
description: Plan and audit the UI architecture of interactive web tools (workbenches, dashboards, editors, form wizards, study/exam apps) before writing CSS or styling skins. Enforces a two-stage workflow: Stage 1 analyzes this specific project's protagonist, flow-based spatial allocation, scroll ownership, and wireframe BEFORE coding content; Stage 2 applies human-first visual restraint, extensibility, and browser verification. Not for landing pages, articles, docs, or other content meant to be scrolled (强制“先整体交互架构定稿，再上视觉皮肤与业务代码”两阶段工作流：Stage 1 先针对当前项目做主角判定、心流空间分配、滚动归属与骨架方案；Stage 2 再做去 AI 味设计与浏览器验收。不适用于官网、文章、文档等内容页).
license: MIT
metadata:
  version: "1.3.0"
  author: "changsheng"
---

# Human-First UI & Interaction Architecture

**English** | [简体中文](./SKILL.zh-CN.md)

> **Architecture before pixels. Humans before programmers. Restraint before decoration.**

AI-generated interfaces rarely fail because of missing CSS tricks; they fail because models **code as they go** ("做到哪里算哪里"): drawing a generic chrome shell first (thick header + wide sidebar + KPI card strip + placeholder side panel) and forcing the real user task into whatever cramped box remains—often starving it with an internal scrollbar and visual clutter.

Follow this **Two-Stage Workflow (Stage 1: Architecture First → Stage 2: Visual Skin, Content & Verification)** in order whenever designing or refactoring any interactive web interface, regardless of framework (vanilla HTML/CSS, React, Vue, Svelte, Next.js, Tailwind) or domain.

---

## Scope & Defaults

- **Use for**: interactive tools people *work in* repeatedly — workbenches, dashboards, editors, admin/SaaS screens, form wizards, study and exam apps.
- **Do not use for**: landing pages, marketing sites, articles, blogs, documentation, long legal/consent text, or any page whose content is meant to be read top-to-bottom. Normal page scrolling is correct there.
- **Every number in this skill is a default, not a law.** `1224×572`, `204px` rail, `44/52px` bars, `18/15/13px` type, `1.35fr/0.9fr` split, `760px` stage all come from the origin project. Keep the rules; replace the numbers with values measured from your own users and content.

---

## Stage 1 (Phase 0): Stop & Design Project Architecture First (Hard Gate)

**Never write production UI code, full CSS, or visual skins in the first pass.** When starting a new UI or refactoring an existing one, stop and deliver a **visible, project-specific Architecture Proposal** to the user using `./references/architecture-proposal-template.md` **before** implementing components or colors:

1. **Target User & Tightest Viewport**: Who uses this daily (non-technical domain user, analyst, editor, student, developer?) and what is the tightest real desktop window (e.g., `1224×572` or `1280×680`, not `1920×1080`)? Explicitly name which programmer-centric controls must be left out.
2. **Protagonist Definition (Who Owns the Stage?)**: On each core screen, name the **single primary protagonist** that deserves `>= 75%` of visual attention and spatial budget, and demote everything else to supporting cast.
3. **Project-Specific Flow Analysis (Flow-by-Flow Space Reallocation)**: Derive the actual user cognitive flows of *this* project (do not blindly copy a sidebar template). Specify across each flow which chrome stays, merges, or auto-hides so the protagonist never fights navigation for space.
4. **Scrollbar & Progressive Disclosure Ownership**: Name the exact container that owns vertical scrolling in each flow (**secondary panels/lists own scrollbars; the primary prompt/canvas never gets starved or clipped**) and what auxiliary drawers/inspectors stay hidden until triggered.
5. **Unstyled Structural Skeleton & Spatial Budget**: Present 1–2 crisp ASCII layout wireframes (no colors, fonts, or decorative skins yet) plus pixel budget math at the tightest viewport and extensibility slots—then **ask the user to confirm (or pick between 1–2 structural directions) before Stage 2**.
6. **Direct-Build Exception**: Only if the user explicitly says *"skip planning/confirmation and code directly"* (or asks for a quick single-turn sample) may you code in the same turn—and even then, you **must still print this Architecture Proposal visibly above your code** so every layout decision obeys it.

> Once Stage 1 is confirmed (or explicitly bypassed), enter **Stage 2 (Phases 1–6)**: lock layout mechanics, apply human-first visual skin, build with clean extensibility, and run browser verification.

---

## Stage 2 · Phase 1: Derive Layout States From User Flows (Dual-State Reference Blueprint)

Do not force every screen into one rigid "sidebar + header + box" frame. Map the flows identified in Stage 1 into clean structural states—for most interactive tools, this splits into **Browse / Decision Mode** vs. **Focus / Execution Mode** (adapt the count and proportions to fit your project's Stage 1 analysis):

### 1.1 Browse / Decision Mode (Home, Catalogs, Dashboards, Lists, Settings)
- **User intent**: Orient, compare options, filter, inspect details, pick the next task, manage records.
- **Structure**: Slim persistent navigation rail (`196px–216px`) + compact borderless top bar (`48px–52px`) + single-viewport workspace (`calc(100dvh - 50px)`).
- **Desktop Viewport Lock (`>= 860px`)**: Outer document stays locked (`height: 100dvh; overflow: hidden`), switching tabs/views inside the inner dynamic stage with **0px outer shell shift**.
- **Master-Detail or Auto-Paginated Lists**: Long catalogs/tables paginate cleanly to fit available row height or scroll strictly inside a bounded secondary pane.

### 1.2 Focus / Execution Mode (Editing, Form/Wizard Flow, Reviewing, Testing, Composing)
- **User intent**: Deep concentration on one active unit of work. Navigation menus, marketing banners, and empty sideboxes are space thieves.
- **Rules**:
  1. **Auto-hide the navigation rail** upon entering execution mode; restoring it happens cleanly via the single exit control.
  2. **Merge top chrome + progress**: Collapse channel header and progress indicator into one `44px–48px` bar with a `2px` bottom-edge progress line (zero extra vertical rows).
  3. **Solo-to-Split Progressive Canvas**:
     - *Before trigger/submission*: Give the primary task a clean centered stage (`max-width: 720px–820px`) with zero empty placeholder sidebars.
     - *After trigger/submission* (e.g., running an action, opening an inspector, submitting a step): Smoothly expand into a balanced asymmetric split (e.g., `1.35fr` primary canvas + `0.9fr` bounded secondary panel).
  4. **Anchored Action Footer (`48px–54px`)**: Pin primary flow controls (`Previous`, `Save`, primary `Submit / Continue`) to the viewport bottom edge—never trapped inside a scrolling card.
  5. **On-Demand Overlays**: Secondary utilities (outline navigator, jump grid, quick settings, search) live behind top-bar triggers inside native modal dialogs, not permanently pinned walls.

See `./references/architecture-patterns.md` for concrete layout diagrams, pixel math, and CSS skeletons.

---

## Phase 2: Viewport Budget & Scrollbar Sovereignty

1. **Design for Compact Laptops First (`1224×572` / `1280×680`)**: Never assume `900px+` vertical room. Compute the exact pixel budget of every fixed bar so the core content has breathing room above the fold.
2. **Enforce `min-height: 0` Discipline**: In any vertical flex or CSS grid layout (`height: 100dvh`), every nested flex/grid wrapper leading to a scrollable or auto-paginated pane *must* include `min-height: 0` (and `min-width: 0` on split columns) so children never force unexpected page overflow.
3. **Zero Outer Shell Shift**: Switching routes or tabs in Browse Mode must produce **0px delta** on the outer frame, sidebar, and header bounding boxes.
4. **No Starved Primary Canvases & No Half-Clipped Rows**:
   - The first line of the primary task must never clip behind a header or require scrolling inside a tiny box.
   - Paginated lists must calculate page size dynamically from the rendered container height (`Math.floor(availableHeight / rowHeight)`) so the final visible row is complete, never sliced in half.

5. **Overflow Safety Valve (Never Clip to Stay "One Screen")**: The one-screen lock is a goal for the default zoom and type size, not a reason to hide content. When the user enlarges text (an in-app *Large* setting, browser zoom `>= 125%`, OS text scaling) or the window is shorter than your budget, content that no longer fits must become **scrollable**, preferably inside its owning container and otherwise on the page. Gate the lock behind a height condition (e.g., `@media (min-height: 560px)`) or detect overflow and release it; never let `overflow: hidden` silently cut off a question, a field, or a button. This is also the WCAG 1.4.10 Reflow requirement.

---

## Phase 3: Human-First Ergonomics & Anti-AI Visual Restraint ("去 AI 味")

### 3.1 Audience & Control Discipline
- **Respect the actual user**: Never ship developer-centric toys (`System / Light / Dark` switchers, multi-theme dropdowns, JSON dumps, telemetry badges, dev notes) in tools built for non-technical or domain users unless explicitly requested. Keep genuine comfort controls (e.g., text size) tucked cleanly in Settings. Dark appearance is not a developer toy: you may skip the toggle, but honor `prefers-color-scheme: dark` automatically when users plausibly work at night, and run the contrast floors on both palettes if you ship it.
- **Zero Duplicate Controls or Metrics**: Never place two `Back / Exit` buttons, two `Settings` links, or repeat the same KPI numbers in both a summary banner and adjacent cards on the same screen.
- **Dual Ergonomics (Keyboard + Stationary Mouse)**:
  - Keyboard: Logical shortcuts (`/` search, `Enter`/`Space` advance, number/arrow keys where natural, `Esc` to close dialogs) without trapping focus unexpectedly.
  - Mouse: Transform the primary CTA in place across workflow states (e.g., `Submit` → `Next →` at the exact same bottom-right coordinates) so repetitive work requires zero pointer travel.

- **Domain Conventions Beat Visual Tidiness**: Keep the labels, numbering, units, and layouts users already know from the real world (exam options `A–D`, statute and clause numbers, report and invoice formats, local date/number formats). If content refers to those labels ("both A and C", "options A, B, C are all wrong", "see clause 6.2.2"), renaming them for a cleaner look breaks meaning. *Real case*: the origin project switched option badges from `A–D` to `1–4`; 6 questions whose options read "A, B, C are all wrong" and 22 explanations citing letters stopped matching. Shortcut keys may still be numbers — only the visible labels must stay conventional.

### 3.2 Seven Anti-AI-Slop Visual Rules
1. **Single Domain-Authentic Light Palette by Default**: Derive one calm, glare-free palette from the subject matter (page canvas, slightly brighter primary surface, subtle secondary tint, 1px hairline border, deep readable ink, one deliberate accent + minimal semantic status colors). Avoid unrequested warm-beige defaults or neon-on-slate clichés.
2. **At Most 1 Solid Primary CTA Per Screen**: Only the screen's single decisive action receives a solid accent fill. Everything else steps down to outline, ghost, or plain text links. Group related filter/mode switches into **connected Segmented Controls**—never rows of scattered bordered buttons.
3. **Zero Decorative Capsules, Badges & Card-in-Card Nesting**:
   - Replace colorful status pills (`[Single] [Draft] [Updated]`) with typographic hierarchy: weight, muted ink, and clean middle dots (`Active · Category · 2 updates`).
   - Replace nested boxed cards with **1px hairline grids**, subtle background tint shifts, and generous whitespace.
4. **Uniform Monochrome Linear SVG Icons**: Use one consistent `1.5px–1.75px` stroke weight across navigation and module grids. Ban colorful system emojis (`🚀 📊 ✨ 🔥`) from production UI chrome.
5. **Strict 3-Step Body Scale + `>= 13px` Floor**: Use **one** modern sans-serif family + `font-variant-numeric: tabular-nums` for aligned counts/timers (no extra monospace font unless building code/terminal UI). Lock body sizes to three clear steps (e.g., `18px` stage heading/prompt · `15px` primary options/body · `13px` metadata/captions). **Zero visible text may render below `13px`.**
6. **Two-Tier Contrast Floors (WCAG ratios, measured on rendered pixels)**: Body text and primary controls **≥ 4.5:1**; large text (≥ 18px) and purely secondary metadata **≥ 3:1**; disabled controls exempt. The muted-grey habit is the most common failure the font-size floor cannot catch — a `13px` helper in `#7d93a6` on a mist-blue canvas measures only `2.85:1` and reads as a smudge (see `./references/worked-example-wizard.md` for a measured before/after). On gradient or image backgrounds, never compute contrast from an ancestor's `background-color`; sample rendered pixels or verify by eye.
7. **Direct, Calm Microcopy**: Cut filler ("Welcome back!", "Get started with...", "Powered by...", excessive em-dashes `—`). Label buttons with exact outcomes (`Start Practice →`, `Export Backup`, `Retry Wrong Items`).

---

## Phase 4: Day-1 Extensibility & Clean Layering

1. **Config-Driven Navigation Registry**: Define navigation via structured data split into two slots:
   - `main` (scrollable primary channel group)
   - `foot` (pinned system utilities + compact status summary)
   Adding a future module or route means appending one registry entry and view renderer—zero shell layout rewrites.
2. **Adaptive Grids with Safe Fallbacks**: Render collections inside `grid-template-columns: repeat(auto-fill, minmax(250px, 1fr))` wrapped in a bounded `flex: 1; min-height: 0; overflow-y: auto` region (so 6, 9, or 15 modules scale cleanly without squeezing headers above). Always provide a generic fallback SVG icon when an item lacks a custom icon.
3. **Single-Layer Clean Architecture (No Override Patch Stacking)**: Never stack `v2_override.css` / `v3_patch.js` on top of legacy markup across iterations. Consolidate tokens, layout rules, and state renderers cleanly in one coherent source layer to prevent selector collisions and sticky-layout drift.

---

## Phase 5: Modern Web Primitives & Responsive Fallback

- **Modals**: Prefer native `<dialog closedby="any">` (with `@starting-style` entry transitions and backdrop click fallback where needed) instead of manual `div` overlays and competing `z-index` stacks.
- **View Transitions**: Scope `document.startViewTransition()` strictly to the inner dynamic container (`.view-body`) rather than the outer frame, honoring `prefers-reduced-motion: reduce`.
- **Intentional Motion & Focus**: Animate only explicit properties (`background-color`, `border-color`, `color`, `opacity`, `transform`) at `150ms–200ms cubic-bezier(0.22, 1, 0.36, 1)`—never `transition: all`. After route changes, route focus to `#viewHeading` (`tabindex="-1"`) with `:focus:not(:focus-visible) { outline: none }` so screen readers track navigation without drawing unwanted focus boxes on titles.
- **Mobile (`<= 768px`)**: Release the desktop `100dvh` overflow lock (`height: auto; overflow-y: visible`), convert the desktop sidebar into a clean bottom bar or compact drawer, keep touch targets `>= 44px`, and stack split panels vertically in natural reading order.

---

## Phase 6: Mandatory Visual & Programmatic Verification Gate

Never treat UI work as finished from code inspection alone. Before concluding:

### Before running the audit
- **Tag the primary canvas at build time** with `data-primary-canvas`. The script cannot find it otherwise, and an untagged canvas silently reports `null` for the primary-canvas gates.
- **Treat `null` as not measured — gate not passed** (fail-closed, never fail-open).
- **The primary canvas is the whole focus stage** (heading included), not the inner scrollable pane. Distinguish the **primary prompt** (must never scroll or clip) from a **primary content pane** (a log, document, or table that scrolls by design); the `primaryOverflowY <= 0` gate applies to the prompt, not to a pane that is meant to scroll.

1. Run the programmatic layout audit script in `./references/anti-ai-checklist.md` in a real headless or live browser across:
   - **Compact Laptop**: `1224×572` (critical height test)
   - **Standard Desktop**: `1440×900`
   - **Mobile**: `390×844`
2. Verify **all 5 hard gates**:
   - `docOverflowY === 0` in desktop Browse & Focus shells
   - `0px` outer frame/header shift when switching tabs
   - `0` vertical overflow and `0` top/bottom clipping inside the primary execution canvas at `1224×572`
   - `minFontPx >= 13` across all visible text
   - Zero horizontal overflow (`scrollWidth <= clientWidth`) at `390×844`
3. Inspect rendered screenshots using the **3-Second Human Squint Test** in `./references/anti-ai-checklist.md` and resolve every remaining AI-slop smell before shipping.

4. Also verify what the five gates cannot see:
   - **Zoom & large type**: repeat the `1224×572` pass with the in-app *Large* text setting and with browser zoom at `150%`. Expect scrolling to appear (see Phase 2 Safety Valve); fail only if anything is clipped or unreachable.
   - **Edge states**: empty (zero records, first launch), loading (slow data), error (failed load, invalid import), and overflow (longest real title or prompt, maximum item count). Each state needs its own designed layout and one clear next action, not a blank box or a raw error string.
   - **Real data volume**: run the audit against the production dataset or a copy of it, never only against 3 placeholder rows.
   - **Domain conventions**: scan visible labels against content that references them (Phase 3.1).

---

### Companion References
- Stage 1 visible proposal template (before coding/styling): `./references/architecture-proposal-template.md`
- Blueprints, pixel budgets & CSS skeletons: `./references/architecture-patterns.md`
- Audit table, visual squint test & DevTools verification script: `./references/anti-ai-checklist.md`
- Worked example (multi-step form wizard, Phase 0–6 with measured before/after): `./references/worked-example-wizard.md`
