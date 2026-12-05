# Stage 1: Project Architecture Proposal Template (Before Content & Skin)

**English** | [简体中文](./architecture-proposal-template.zh-CN.md)

Use this template in **Stage 1** whenever starting a new web tool or refactoring an existing UI. Deliver this proposal to the user **before** choosing colors, styling components, or writing production code.

---

## Copy-Ready Output Format for AI Agents

```markdown
## Stage 1: Interaction Architecture Proposal (No Skin / No Code Yet)

> Open with 2–3 plain-language sentences: what I understand this project to be, how I plan to lay it out, and the biggest trade-off. The tables below are for readers who want the detail.

### 0. Interaction Essence (Checkpoint ①: confirm my understanding)
- **One-sentence essence**: <e.g., long, highly repetitive practice where progress comes from revisiting mistakes>
- **How often / how long per session**: <e.g., daily, 30–90 minutes>
- **What counts as success**: <e.g., fewer repeated mistakes, passing the exam>
- **Worst mistake**: <e.g., a question clipped out of view; option labels that don't match the explanations>
- **Please confirm**: <"Did I understand this right? Correct any line in a few words.">

### 1. Target User & Real Viewport Baseline
- **Primary user**: <e.g., operations analyst / HR coordinator / non-technical domain learner>
- **Tightest real desktop window**: <e.g., 1280×680 or 1224×572> (plus mobile fallback `390×844` if applicable)
- **Developer-chrome exclusions**: <controls deliberately omitted, e.g., no Light/Dark switcher, no raw debug panels>

### 2. Protagonist Definition (Who Owns the Stage?)
Sort first by frequency × importance: frequent and important → protagonist; important but rare → secondary page/overlay; frequent but unimportant → shortcut/small entry; neither → delete or move to Settings.

| Screen / View | Primary Protagonist (>= 75% attention) | Supporting Cast (Secondary / On-Demand) |
|---|---|---|
| `<View A>` | `<single core task>` | `<navigation, filters, metadata>` |
| `<View B>` | `<single core work canvas>` | `<inspector, history, quick-jump>` |

### 2b. Trade-off Table & Three Budgets (Checkpoint ②: confirm what we give up)
| Rank | To get (X) | We give up (Y) | Because (Z) | Budget spent |
|---|---|---|---|---|
| 1 | `<top priority>` | `<what we drop>` | `<reason>` | space / attention / effort |
| 2 | ... | ... | ... | ... |
| 3 | ... | ... | ... | ... |

- **Won't-do list**: <features or decoration deliberately left out>
- **Considered and rejected**: <alternative + why it lost>
- **Attention budget**: <focal points, solid CTAs, accent-color uses, type sizes per screen>
- **Effort budget**: <actions per high-frequency task; does the mouse need to move?>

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

### 6. Recommendation, Extensibility & Questions for You
- **I recommend**: <one committed structure + one-line reason (never just a menu of options)>
- **Future module slot**: <where new channels/modules attach without moving outer chrome>
- **Please answer (a few words is enough)**:
  1. Did I understand the project right?
  2. Do you agree with what we give up?
  3. <at most one genuinely open structural choice, with my recommendation>
- **Next**: after you confirm, I build a mock of only the most important screen (Checkpoint ③) and show you a screenshot before building the rest.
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
