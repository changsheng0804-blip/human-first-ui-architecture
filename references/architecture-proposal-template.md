# Stage 1: Project Architecture Proposal Template (Before Content & Skin)

**English** | [简体中文](./architecture-proposal-template.zh-CN.md)

Use this template in **Stage 1** whenever starting a new web tool or refactoring an existing UI. Deliver this proposal to the user **before** choosing colors, styling components, or writing production code.

---

## Copy-Ready Output Format for AI Agents

```markdown
## Stage 1: Interaction Architecture Proposal (No Skin / No Code Yet)

### 1. Target User & Real Viewport Baseline
- **Primary user**: <e.g., operations analyst / HR coordinator / non-technical domain learner>
- **Tightest real desktop window**: <e.g., 1280×680 or 1224×572> (plus mobile fallback `390×844` if applicable)
- **Developer-chrome exclusions**: <controls deliberately omitted, e.g., no Light/Dark switcher, no raw debug panels>

### 2. Protagonist Definition (Who Owns the Stage?)
| Screen / View | Primary Protagonist (>= 75% attention) | Supporting Cast (Secondary / On-Demand) |
|---|---|---|
| `<View A>` | `<single core task>` | `<navigation, filters, metadata>` |
| `<View B>` | `<single core work canvas>` | `<inspector, history, quick-jump>` |

### 3. Flow-by-Flow Space Reallocation
- **Flow 1 — <e.g., Orient & Select>**:
  - Layout state: <e.g., slim nav rail + compact topbar + bounded catalog>
  - Chrome present / merged / hidden: <explicitly state what stays and what hides>
- **Flow 2 — <e.g., Deep Execution / Editing>**:
  - Layout state: <e.g., full-width focus canvas, auto-hidden nav rail, merged bar>
  - Before primary action vs. after action: <e.g., solo centered stage -> progressive split>

### 4. Scrollbar & Disclosure Ownership
- **Never scrolls (or never clips)**: `<primary canvas / prompt / active editor header>`
- **Owns vertical scrolling**: `<secondary inspector pane / bounded module grid / master-detail body>`
- **Progressive disclosure triggers**: `<what stays hidden until clicked or submitted>`
- **Overflow safety valve**: `<how zoom >= 125% or Large text releases the height lock gracefully>`

### 5. Unstyled Structural Skeleton (Wireframe Only — No Colors/Skins)
<1-2 clean ASCII layout diagrams showing regions, height budget at tightest desktop viewport, and primary CTA placement>

### 6. Extensibility & Open Decisions
- **Future module slot**: <where new channels/modules attach without moving outer chrome>
- **Decisions for user sign-off**: <1-2 concise architectural choices, if any, before we move to Stage 2 visual skin & implementation>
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

## Stage 1 Exit Gate

Do **not** enter Stage 2 (Visual Skin, Anti-AI-Slop Polish, and Code Implementation) until:
1. The protagonist and scroll owner of every view are explicitly named.
2. The user confirms the structural wireframe (or has explicitly instructed you to proceed directly without waiting for review, in which case this Stage 1 block still appears visibly *above* your code).
