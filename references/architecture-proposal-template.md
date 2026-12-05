# Stage 1: Project Architecture Proposal Template (Before Content & Skin)

**English** | [简体中文](./architecture-proposal-template.zh-CN.md)

Use this template in **Stage 1** whenever starting a new web tool or refactoring an existing UI. Deliver this proposal to the user **before** choosing colors, styling components, or writing production code.

---

## Copy-Ready Output Format for AI Agents

```markdown
## Stage 1: Interaction Architecture Proposal (No Skin / No Code Yet)

> Lead with 2–3 plain-language sentences: what this tool is, how I plan to arrange space around the protagonist, and the biggest trade-off. Keep the whole output under ~40 lines so you respect the user's attention budget.

### 1. Understanding & Baseline (Checkpoint ①)
- **Interaction essence**: <1 sentence + frequency / session length / success / worst mistake>
- **User & tightest viewport**: <real user, tightest desktop window (e.g., `1224×572`), dev toys excluded (e.g., no theme switcher)>

### 2. Protagonist, Flows & Scroll Ownership
- **Protagonist (`>= 75%` space & first glance)** *(sorted by frequency × importance)*: `<core task per view>` (supporting cast: `<what shrinks, hides, or moves to on-demand drawers>`)
- **Flow-by-flow space shift**: `<Flow A layout & visible chrome>` → `<Flow B layout & what disappears/merges>`
- **Scroll & disclosure rules**: Never clips/scrolls: `<protagonist>`; Owns scroll: `<secondary pane/grid>`; Hidden until triggered: `<inspector/overlays>`; Safety valve: `<how zoom >= 125% / Large text releases height lock>`

### 3. Trade-Offs & Design Budgets (Checkpoint ②)
| Rank | To get (X) | We give up (Y) | Because (Z) | Budget |
|---|---|---|---|---|
| 1 | `<top priority>` | `<what we drop>` | `<reason>` | space / attention / effort |
| 2 | ... | ... | ... | ... |
| 3 | ... | ... | ... | ... |
- **Won't-do & rejected**: Won't do `<items>`; Rejected `<1 alternative>` because `<reason>`
- **Attention & effort budget**: `<1 focal point, 1 solid CTA, <= 3 type sizes; actions & mouse travel per high-frequency task>`

### 4. Unstyled Skeleton & Questions for You
<1–2 compact ASCII wireframes (no colors/skins) showing tightest-viewport pixel budget + future extensibility slot>

- **I recommend**: `<one committed structure + one-line reason>`
- **Please confirm (a few words is enough)**:
  1. Did I understand right, and do you agree with what we give up?
  2. `<at most 1 open choice, with my recommendation>`
- **Next (Checkpoint ③)**: After your OK, I will build **only** 1 interactive mock of the key screen (or 1–2 visual samples if aesthetic direction is open) and show a screenshot for feel feedback before building the rest.
```

---

## How Stage 1 Adapts Across Different Domains

Never paste one fixed sidebar template blindly. Derive the flows from the project's actual work:

### Example A: Operations Log / Ticket Triage Workbench
- **Flows**: `Queue Triage` (Master-Detail split: auto-paginated compact ticket list on left + full ticket context & action bar on right) → `Deep Investigation` (collapse list on toggle so payload/trace + annotation split `1.35fr / 0.9fr`).
- **Scroll owner**: Ticket payload pane owns scroll; ticket header + verdict action bar stay pinned (`0px` displacement).

### Example B: Document / Spec Editor
- **Flows**: `Library Browse` (clean hairline grid of recent workspaces + search `/` modal) → `Drafting` (nav rail hides; `44px` top bar with save state + centered `740px` writing canvas; AI review/outline drawer opens only on demand).
- **Scroll owner**: Document body scrolls naturally inside the primary content pane; top bar and bottom status/export strip stay pinned.

### Example C: Multi-Step Assessment / Form Wizard
- **Flows**: `Overview / Selection` (compact daily bar + extensible module grid) → `Active Step` (full-width focus bar with `2px` edge progress, centered solo prompt before submit, progressive split explanation after submit, stationary primary CTA at bottom-right).
- **Scroll owner**: Only the post-submit explanation/inspector scrolls; the question/form prompt remains 100% unclipped above the fold.

---

### Example D (counter-example: dual-state does not fit): Monitoring Wall / On-Call Board
- **Essence**: "spot what's wrong from across the room at a glance" — there is no "focus on one thing" mode.
- **Trade-off**: to see everything at once, give up detail views and action entries (details live in the workbench); no sidebar, no primary CTA — the whole attention budget goes to anomaly highlighting.

### Example E (counter-example: the protagonist should scroll): Chat / Collaboration Tool
- **Essence**: conversation flows over time, newest at the bottom.
- **Scroll owner**: the message stream is the protagonist and scrolling it is correct; what must stay pinned is the composer at the bottom and the conversation title at the top.

---

## Stage 1 Exit Gate

Do **not** enter Stage 2 (Visual Skin, Anti-AI-Slop Polish, and Code Implementation) until:
1. The interaction essence, plus the protagonist and scroll owner of every view, are explicitly named.
2. The trade-off table has at least 3 "to get X, give up Y" rows, a won't-do list, and one rejected alternative.
3. The user confirms your understanding and the structural wireframe (or has explicitly instructed you to proceed directly without waiting for review, in which case this Stage 1 block still appears visibly *above* your code).
