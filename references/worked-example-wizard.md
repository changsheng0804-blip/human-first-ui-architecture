# Worked Example: Multi-Step Form Wizard (Phase 0–6)

**English** | [简体中文](./worked-example-wizard.zh-CN.md)

A second worked example for this skill. The first is the exam-prep system the skill was distilled from (see provenance in `README.md`); this one proves the same phases transfer to a different app type — a 4-step employee onboarding wizard (Basic info → Role & team → Account & access → Review & submit).

---

## Phase 0: The Architecture Contract (written before any code)

1. **Target user & real device**: HR staff and new hires on office laptops; tightest real window `1224×572`.
2. **Screen modes**: The wizard is pure **Focus / Execution Mode**. There is no Browse Mode inside the flow — picking a step is not a decision, it is progress.
3. **Primary canvas budget**: `572 − 44 (top bar) − 52 (footer) = 476px`, i.e. **83%** of viewport height for the form.
4. **Scrollbar ownership**: The form stage owns scrolling if a step ever grows tall; the document itself never scrolls.
5. **Progressive disclosure**: Nothing is hidden behind placeholders here — but validation errors appear only after a field is touched, never pre-rendered as red text.
6. **Extensibility slots**: Steps are data (`STEPS = [{id, title, fields…}]`); adding a 5th step means appending one entry, not touching the shell.

---

## What was built

- **Focus Mode shell**: no navigation rail; `44px` merged top bar (`← Exit` + title + `Step 1 / 4`) with a `2px` progress line on its bottom edge.
- **Solo stage**: one step at a time, centered, `max-width: 760px`. No empty right column waiting for a summary — the review step is the only step that splits (left: entered data, right: items to confirm).
- **Anchored footer (`52px`)**: `← Previous` (disabled on step 1), a `Skip this step` text button, and a single solid primary CTA at bottom-right that transforms in place — `Next →` on steps 1–3, `Submit` on step 4. The CTA stays disabled until required fields are valid, so it never leads to a dead end.
- **Validation states**: helper text under each field; an error line appears only after blur on an empty required field.

---

## Phase 6: Measured audit (real browser, `1224×572`)

The audit script from `./anti-ai-checklist.md` was run twice. The first run caught two things code review did not.

### Run 1 — first pass

| Gate | Result |
|---|---|
| `docOverflowY` | `0` ✓ |
| `docOverflowX` | `0` ✓ |
| `minFontPx` | `13` ✓ |
| `primaryOverflowY` / `primaryHeightPx` / `viewportSharePct` | **`null` / `null` / `null`** — the stage had no `data-primary-canvas` tag, so the three primary-canvas gates were silently unmeasured |
| Contrast below `4.5:1` | **4 of 17** text nodes — all four helper/meta lines in muted grey `#7d93a6`, worst ratio **`2.85:1`** |

Two fixes, both one-liners:

1. Tag the stage: `<div class="stage" data-primary-canvas>`.
2. Darken the muted grey: `#7d93a6` → `#54687a` (the same grey the top-bar step counter already used).

### Run 2 — after fixes

| Gate | Result |
|---|---|
| `docOverflowY` / `docOverflowX` | `0` / `0` ✓ |
| `minFontPx` | `13` ✓ |
| `primaryOverflowY` | `0` ✓ |
| `primaryHeightPx` / `viewportSharePct` | `476px` / **`83%`** (≥ 75% target) ✓ |
| Contrast below `4.5:1` | **0 of 17** — worst ratio now `5.17:1` ✓ |

The same page was re-checked at `1280×680` with identical results — the budget mechanism is viewport-agnostic; `1224×572` is only the test size, not a hardcoded layout.

---

## Why this example matters

1. **The font-size floor cannot catch faint text.** All four failing lines were a legal `13px`. Only the contrast floor caught them — and the fix was a color change, not a redesign.
2. **An untagged canvas fails silently.** The first run looked green on every gate it could measure, while three gates returned `null`. Tagging is part of building, not part of auditing.
3. **The wizard exercises what the exam-prep example does not**: multi-step state transforms (CTA disabled → enabled → relabeled in place), validation error states, and helper microcopy as a first-class readability concern.
