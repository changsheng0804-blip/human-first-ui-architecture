---
name: human-first-ui-architecture
description: Plan and audit the UI architecture of interactive web tools (workbenches, dashboards, editors, form wizards, study/exam apps) before writing CSS or styling skins. Enforces a two-stage, human-in-the-loop workflow: Stage 1 treats screen space, attention, and effort as finite budgets, articulates interaction essence, protagonist, trade-offs, scroll ownership, and an unstyled wireframe BEFORE coding, then pauses for confirmation; Stage 2 validates one key-screen mock (or 1-2 visual samples) before full build and browser verification. Not for landing pages, articles, or docs (强制“先整体架构、再小样手感、后全量开发”的人在环中两阶段工作流：把空间、注意力、操作作为有限预算，先亮出项目理解、取舍与无皮肤骨架并确认，再做关键屏小样确认与去 AI 味全量验证。不适用于官网、文章、文档).
license: MIT
metadata:
  version: "1.5.0"
  author: "changsheng"
---

# Human-First UI & Interaction Architecture

**English** | [简体中文](./SKILL.zh-CN.md)

> **Architecture before pixels. Humans before programmers. Restraint before decoration.**

AI-generated interfaces rarely fail because of missing CSS tricks; they fail because models **code as they go** ("做到哪里算哪里"): drawing a generic chrome shell first (thick header + wide sidebar + KPI card strip + placeholder side panel) and forcing the real user task into whatever cramped box remains—often starving it with an internal scrollbar and visual clutter.

Follow this **Two-Stage Workflow (Stage 1: Architecture First → Stage 2: Visual Skin, Content & Verification)** in order whenever designing or refactoring any interactive web interface, regardless of framework (vanilla HTML/CSS, React, Vue, Svelte, Next.js, Tailwind) or domain.

---

## First Principle: Space, Attention, and Effort Are Finite Design Resources

Screen area is finite; human attention is scarcer still. Treat them as budgets you keep accounts for, not a canvas you can keep piling onto: **every element you add must say which budget it spends and whose share it takes.**

| Budget | What it spends | Default allowance (tune per project) |
|---|---|---|
| Space | Viewport pixels | Protagonist `>= 75%`; navigation, bars, and auxiliary panes share the rest |
| Attention | The user's first glance and sustained focus | Per screen: 1 visual focal point, 1 solid primary CTA; the accent color used in one place (semantic right/wrong colors excepted); at most 1 moving element at a time; at most 3 type sizes |
| Effort | The user's energy | Clicks, pointer travel, and things to remember for high-frequency actions. E.g., answering a question takes `<= 2` actions with a stationary mouse |

The anti-AI-slop rules in Phase 3 (one primary CTA, three type sizes, no pills, no emojis…) are corollaries of the attention budget. When a situation is not covered by any rule, go back to the three budgets: is this element worth what it spends?

## Second Principle: Human in the Loop — Make the AI's Thinking Visible and Let the User Shape It

UI is the most direct channel between humans and machines, so designing it should itself be a human–AI collaboration. Users usually understand their own project one layer deeper than the AI does; if the AI's analysis stays buried in code, the user can neither see it nor correct it, and the work drifts back into "code as you go." The analysis and the early mock are therefore **necessary ways to pull the user into the loop, not optional courtesy**.

**Anti-pattern: wish-granting design.** The AI works heads-down and reveals the result all at once, like a wish waiting to be granted — the user never sees how it understood the project or why it laid things out that way, and can only say "like" or "don't like" to the finished product.

**Visibility is mandatory; approval pauses are unambiguous.** By default, stop and wait for user input at **two concrete pauses** (users who want even faster iteration can explicitly say *"skip confirmation and build directly"*):

| Checkpoint | Turn Rhythm (Default) | What the AI shows | What the user is asked |
|---|---|---|---|
| ① Understanding & ② Trade-offs (Stage 1) | **Pause 1 (End of Stage 1)** — show ① + ② together and stop *(pause after ① first only if requirements are genuinely unclear)* | One-sentence interaction essence, protagonist (`>= 75%`), ranked trade-offs, won't-do list, rejected alternative, and unstyled ASCII skeleton | "Did I understand right, and do you agree with what we give up?" |
| ③ Early Mock (Early Stage 2) | **Pause 2 (Before full build)** — build **only** the mock/samples and stop for feel feedback | **1 interactive mock of the single most important screen** (or **1–2 lightweight visual samples** when aesthetic direction is open), screenshot at tightest viewport, and how it honors the trade-offs | "Does it feel right in use?" — adjust on feedback, then build remaining screens |

How to collaborate:
- **Respect the user's attention budget too**: keep Stage 1 scannable (~30–40 lines visible), lead with a 2–3 sentence plain-language summary, and use the user's words—not CSS jargon (*"while answering, the sidebar tucks away"*, not *"focus-mode rail auto-hide"*).
- **Make questions answerable in a few words**: commit to one recommended direction so the user can reply "yes" or tweak one line.
- **Write corrections back into the proposal**: if understanding or trade-offs change, re-derive the skeleton before editing code.
- **When unattended or told "just build it"**: never drop checkpoints—run a consistency self-check, print the full Stage 1 Architecture Proposal visibly above your code, and end with *"trade-offs for you to confirm afterwards"* so the user can still veto.

---

## Scope & Defaults

- **Use for**: interactive tools people *work in* repeatedly — workbenches, dashboards, editors, admin/SaaS screens, form wizards, study and exam apps.
- **Do not use for**: landing pages, marketing sites, articles, blogs, documentation, long legal/consent text, or any page whose content is meant to be read top-to-bottom. Normal page scrolling is correct there.
- **Every number in this skill is a default, not a law.** `1224×572`, `204px` rail, `44/52px` bars, `18/15/13px` type, `1.35fr/0.9fr` split, `760px` stage all come from the origin project. Keep the rules; replace the numbers with values measured from your own users and content.

---

## Stage 1 (Phase 0): Understand the Project, Make Trade-offs, Then Fix the Architecture (Hard Gate)

**Never write production UI code, full CSS, or visual skins in the first pass.** When starting a new UI or refactoring an existing one, stop and deliver a **visible, project-specific Architecture Proposal** using `./references/architecture-proposal-template.md`. Understanding the project is only the starting point; **the proposal earns its value through trade-offs**:

1. **Interaction Essence (One Sentence)**: State what this tool fundamentally is in one sentence, then answer four questions: How often is it used? How long is one session? What counts as success? What mistake hurts most? Every structural decision must follow from these answers; anything that does not is template-copying. *Example*: an exam bank = "long, highly repetitive practice sessions where progress comes from revisiting mistakes" — so keyboard flow, long-session reading comfort, and mistakes-first review are derived, not decorative.
2. **Target User & Tightest Viewport**: Who uses this daily (non-technical domain user, analyst, editor, student, developer?) and what is the tightest real desktop window (e.g., `1224×572` or `1280×680`, not `1920×1080`)? Explicitly name which programmer-centric controls must be left out.
3. **Protagonist by Frequency × Importance (Not by Gut Feel)**: Sort features into four groups — frequent and important → **protagonist**, owning `>= 75%` of the viewport and the first glance; important but rare → secondary page or on-demand overlay; frequent but unimportant → shortcut or small top-bar entry; neither → delete or move into Settings. Each core screen gets exactly **one** protagonist.
4. **Trade-off Table (What We Give Up, and For What)**: Against the three budgets (see First Principle), write:
   - the top 3 priorities, ranked;
   - each as "to get X, we give up Y, because Z" (e.g., to keep answering distraction-free, we give up a persistent sidebar, because nobody switches channels mid-question);
   - a "won't do" list;
   - at least one structural alternative you considered and rejected, with the reason.
   If you cannot name what you give up, you have not made a trade-off yet and the proposal fails.
5. **Flow-by-Flow Space Reallocation**: Derive the actual user flows of *this* project (do not blindly copy a sidebar template). Specify across each flow which chrome stays, merges, or auto-hides so the protagonist never fights navigation for space.
6. **Scrollbar & Progressive Disclosure Ownership**: Name the exact container that owns vertical scrolling in each flow (**secondary panels/lists own scrollbars; the primary prompt/canvas never gets starved or clipped**) and what auxiliary drawers/inspectors stay hidden until triggered.
7. **Unstyled Structural Skeleton & Spatial Budget**: Present 1–2 crisp ASCII wireframes (no colors, fonts, or decorative skins yet) plus pixel budget math at the tightest viewport and extensibility slots.
8. **AI Recommends, Human Can Veto**: Commit to **one recommended structure** with its trade-off reasoning (never dump an unranked menu of options), then follow the **Pause 1 / Pause 2** rhythm in the Second Principle before building the rest of the app.

> Once Stage 1 is confirmed (or explicitly bypassed), enter **Stage 2 (Phases 1–6)**: start with **Checkpoint ③** (1 core-screen mock or 1–2 visual samples -> **Pause 2** for feel feedback), then build the full extensible system and run browser verification.

---

## Stage 2 · Phase 1: Derive Layout States From User Flows (Dual-State Reference Blueprint)

Do not force every screen into one rigid "sidebar + header + box" frame. Map the flows identified in Stage 1 into clean structural states—for most interactive tools, this splits into **Browse / Decision Mode** vs. **Focus / Execution Mode** (adapt the count and proportions to fit your project's Stage 1 analysis):

> **Dual-state is the most common answer, not the default one.** A monitoring wall must be read at a glance and has no "focus on one thing" mode; in a chat tool the protagonist is the conversation stream, and the message list is meant to scroll. If Stage 1 does not lead to two states, do not force them.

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

All seven are corollaries of the attention budget: every extra color block, pill, emoji, or type size spends the user's first glance.

1. **Single Domain-Authentic Light Palette by Default**: Derive one calm, glare-free palette from the subject matter (page canvas, slightly brighter primary surface, subtle secondary tint, 1px hairline border, deep readable ink, one deliberate accent + minimal semantic status colors). Avoid unrequested warm-beige defaults or neon-on-slate clichés.
2. **At Most 1 Solid Primary CTA Per Screen**: Only the screen's single decisive action receives a solid accent fill. Everything else steps down to outline, ghost, or plain text links. Group related filter/mode switches into **connected Segmented Controls**—never rows of scattered bordered buttons.
3. **Zero Decorative Capsules, Badges & Card-in-Card Nesting**:
   - Replace colorful status pills (`[Single] [Draft] [Updated]`) with typographic hierarchy: weight, muted ink, and clean middle dots (`Active · Category · 2 updates`).
   - Replace nested boxed cards with **1px hairline grids**, subtle background tint shifts, and generous whitespace.
4. **Uniform Monochrome Linear SVG Icons**: Use one consistent `1.5px–1.75px` stroke weight across navigation and module grids. Ban colorful system emojis (`🚀 📊 ✨ 🔥`) from production UI chrome.
5. **Strict 3-Step Body Scale + `>= 13px` Floor**: Use **one** modern sans-serif family + `font-variant-numeric: tabular-nums` for aligned counts/timers (no extra monospace font unless building code/terminal UI). Lock body sizes to three clear steps (e.g., `18px` stage heading/prompt · `15px` primary options/body · `13px` metadata/captions). **Zero visible text may render below `13px`.**
6. **Two-Tier Contrast Floors (WCAG ratios, measured on rendered pixels)**: Body text and primary controls **≥ 4.5:1**; large text (≥ 18px) and purely secondary metadata **≥ 3:1**; disabled controls exempt. The muted-grey habit is the most common failure the font-size floor cannot catch — a `13px` helper in `#7d93a6` on a mist-blue canvas measures only `2.85:1` and reads as a smudge (see `./references/worked-example-wizard.md` for a measured before/after). On gradient or image backgrounds, never compute contrast from an ancestor's `background-color`; sample rendered pixels or verify by eye.
7. **Direct, Calm Microcopy**: Cut filler ("Welcome back!", "Get started with...", "Powered by...", excessive em-dashes `—`). Label buttons with exact outcomes (`Start Practice →`, `Export Backup`, `Retry Wrong Items`).

### 3.3 Interface Economy & Microcopy (merged from `gwevans/skills` → `deslop-ui`)

Applies to every screen you build or clean up. These rules extend 3.1–3.2; when they conflict with the project's own design rules, the project wins, and when they conflict with domain conventions (3.1), the conventions win. Use this list as a final pass after the squint test.

**Copy**
- Delete every line of text the user can act without; don't over-explain, especially with sublabels. Put helpful-but-secondary explanations in tooltips, not on the page.
- Use the words customers use, one term per concept on every surface; never leak codebase names or technical jargon into the UI.
- Show each fact once per page. An HTML input needs exactly one label; add a sublabel only to display an error.
- Write plain, literal copy: no slogans, cute headings, or "X, not Y" phrasing. No eyebrow labels, zero-padded numbering ("01"), or all-caps text unless the domain itself uses them (3.1).
- Do not glue words together with separator characters (`a · b | c`). Keep middle dots to at most 2–3 short metadata facts; for anything longer, use layout instead.

**Less UI**
- Be as minimal as is reasonable: a page must not feel busy. Delete low-value data (counts, timestamps, KPI tiles, share bars) unless the user can act on it.
- Use the fewest borders possible, never nest them, and never use a colored left border as an accent.
- Use a badge only for an exception the user must notice, never for the default case or plain metadata. Use color only for meaning.
- No glows, decorative gradients, pulsing dots, or decorative icons. Never use sparkle icons (`IconSparkles`); pick an icon that matches the meaning.
- Hide a section that doesn't apply; show an empty state with a CTA only when the user can add the missing data.

**Layout**
- Apply proximity everywhere: related items sit close; larger gaps separate groups.
- Put each control next to the thing it changes, give sibling controls the same size, and align items exactly.
- Keep the main content above the fold at the tightest viewport, and check narrow widths. Give each view one dominant element.
- Use the project's shared page container if it has one; inside it, use the available width before wrapping or truncating, and don't add extra max widths to text.
- No layout shift: reserve space for loading, hover, and selected states, and never change font weight on selection.

**Behavior**
- Make the full row clickable, with a cue visible before hover.
- Show a summary first; cap long lists behind "Show more".
- Use one skeleton that matches the final layout. Never chain skeletons or flash an empty state while loading.
- Never nest modals; find or propose a different mechanism.
- Keep tabs and filters in the URL so views are shareable and survive a refresh.

**Consistency**
- Reuse the existing component and apply each change to all sibling pages. Keep pages simple but not bland, with one strong visual anchor.
- Use monospace only for literal machine text (code, commands, IDs); menus and dropdown options use the body font.
- Draw charts with straight lines and square marks; always show isolated points.
- Show a real logo instead of words for brands, dependencies, and integrations when one exists; chrome icons still follow 3.2.4.

**Process**
- For a large redesign, sketch ~3 structurally different options in a design tool (Paper, Figma, Subframe) when one is available, then wait for a choice before coding.
- Study Mobbin or an equivalent for inspiration, critique your own screen, delete more, and only then show it. When removing UI, clean up the obsolete plumbing and zombie code.

---

## Phase 4: Day-1 Extensibility & Clean Layering

1. **Config-Driven Navigation Registry**: Define navigation via structured data split into two slots:
   - `main` (scrollable primary channel group)
   - `foot` (pinned system utilities + compact status summary)
   Adding a future module or route means appending one registry entry and view renderer—zero shell layout rewrites.
2. **Adaptive Grids with Safe Fallbacks**: Render collections inside `grid-template-columns: repeat(auto-fill, minmax(250px, 1fr))` wrapped in a bounded `flex: 1; min-height: 0; overflow-y: auto` region (so 6, 9, or 15 modules scale cleanly without squeezing headers above). Always provide a generic fallback SVG icon when an item lacks a custom icon.
3. **Single-Layer Clean Architecture (No Override Patch Stacking)**: Never stack `v2_override.css` / `v3_patch.js` on top of legacy markup across iterations. Consolidate tokens, layout rules, and state renderers cleanly in one coherent source layer to prevent selector collisions and sticky-layout drift.
4. **Return to Stage 1 When Iterating — Don't Patch**: "Code as you go" happens most when adding features. Before building one, answer three questions: Which flow does it belong to? Does it compete with the protagonist? Which entry in the trade-off table does it trade against? If you cannot answer, update the Architecture Proposal (trade-off table, skeleton) first, then write code.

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
3. Inspect rendered screenshots using the **3-Second Human Squint Test** in `./references/anti-ai-checklist.md`, then walk the 3.3 interface-economy list and delete one more round. Resolve every remaining AI-slop smell before shipping.

4. Also verify what the five gates cannot see:
   - **Zoom & large type**: repeat the `1224×572` pass with the in-app *Large* text setting and with browser zoom at `150%`. Expect scrolling to appear (see Phase 2 Safety Valve); fail only if anything is clipped or unreachable.
   - **Edge states**: empty (zero records, first launch), loading (slow data), error (failed load, invalid import), and overflow (longest real title or prompt, maximum item count). Each state needs its own designed layout and one clear next action, not a blank box or a raw error string.
   - **Real data volume**: run the audit against the production dataset or a copy of it, never only against 3 placeholder rows.
   - **Domain conventions**: scan visible labels against content that references them (Phase 3.1).

5. **Reconcile Against Stage 1**:
   - Does the protagonist actually get its agreed share of space at the tightest viewport?
   - Is the attention budget overspent (count solid primary CTAs, accent-color uses, simultaneously moving elements, type sizes)?
   - Has anything from the trade-off table's "give up" side quietly come back?
   - Are high-frequency actions within the effort budget?
   If over budget, either return to Stage 1 and revise the trade-off table with a stated reason, or remove it.

---

### Companion References
- Stage 1 visible proposal template (before coding/styling): `./references/architecture-proposal-template.md`
- Blueprints, pixel budgets & CSS skeletons: `./references/architecture-patterns.md`
- Audit table, visual squint test & DevTools verification script: `./references/anti-ai-checklist.md`
- Worked example (multi-step form wizard, Phase 0–6 with measured before/after): `./references/worked-example-wizard.md`
