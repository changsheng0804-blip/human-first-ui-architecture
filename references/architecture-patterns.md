# UI & Interaction Architecture Patterns

**English** | [简体中文](./architecture-patterns.zh-CN.md)

Concrete blueprints for translating Phase 1–4 into production markup and CSS across any framework.

---

## 1. Dual-State Shell (Browse Mode vs. Focus Mode)

Avoid forcing execution screens to live inside the navigation chrome. Toggle a single root attribute (`data-shell="browse"` vs. `data-shell="focus"`) on your app container.

```text
BROWSE MODE (100dvh, overflow: hidden on >= 860px)
+--------------+----------------------------------------------------+
|              | [Page Title]             [Search / Action]         | <- 50px borderless topbar
|  Nav Rail    +----------------------------------------------------+
|  (204px)     |                                                    |
|              |  .view-body (flex: 1; min-height: 0)               |
|  - Main (v)  |  Scoped view-transition container                  |
|  - Foot      |  (0px outer shell shift across tabs)               |
|    (pinned)  |                                                    |
+--------------+----------------------------------------------------+

FOCUS MODE (100dvh, overflow: hidden on >= 860px)
+-------------------------------------------------------------------+
| [<- Exit]  [Compact Context]        [Tool Trigger] [Count 12/40]  | <- 44px merged header
|=========================------------------------------------------| <- 2px bottom-edge progress
+-------------------------------------------------------------------+
|                                                                   |
|        Primary Task Canvas (Centered solo OR Progressive Split)   | <- >= 78% viewport height
|        NO sidebar. NO unrequested placeholders.                   |
|                                                                   |
+-------------------------------------------------------------------+
| [<- Prev]    [Secondary Utility]                 [Primary CTA ->] | <- 52px anchored footer
+-------------------------------------------------------------------+
```

### Minimal CSS Skeleton

```css
:root {
  --rail-w: 204px;
  --topbar-h: 50px;
  --focus-bar-h: 44px;
  --focus-foot-h: 52px;
}

.app-shell {
  display: grid;
  grid-template-columns: var(--rail-w) minmax(0, 1fr);
  height: 100dvh;
  overflow: hidden;
}

.app-shell[data-shell="focus"] {
  grid-template-columns: minmax(0, 1fr);
}

.app-shell[data-shell="focus"] .nav-rail {
  display: none;
}

.shell-main {
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
}

.view-body {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  view-transition-name: stage;
}

@media (max-width: 768px) {
  .app-shell {
    display: flex;
    flex-direction: column;
    height: auto;
    min-height: 100dvh;
    overflow: visible;
  }
}
```

---

## 2. Viewport Height Budget Calculator (`1224×572` Target)

Always run this arithmetic before adding borders, padding, or secondary banners:

| Region | Browse Mode Budget | Focus Mode Budget | Rule |
|---|---|---|---|
| Total window height | `572px` | `572px` | Compact laptop baseline |
| Top bar + edge progress | `50px` | `44px` | Merge title, exit, and `2px` progress bar |
| Bottom action bar | `0px` (or inline pane footer) | `52px` | Fixed height; primary CTA transforms in place |
| Vertical shell margins | `20px–28px` | `16px–24px` | Keep outer padding tight (`8px–12px`) |
| **Available Primary Canvas** | **`~495px` (`86%`)** | **`~455px` (`80%`)** | **Zero clipping; zero internal scroll on primary prompt** |

**Danger threshold**: Whenever stacked headers, breadcrumbs, alert banners, and card paddings reduce the core task stage below `380px` at `572px` viewport height, delete chrome—never add a scrollbar to compensate.

---

## 3. Progressive Split Canvas (Solo -> Split)

When a task has a **primary action stage** (prompt, form, code/doc block, record editor) and an **inspector / feedback / explanation stage**, never render an empty placeholder right column before it has meaningful content.

```text
STATE A: Before Action (data-split="solo")
+-------------------------------------------------------------------+
|                   Centered Solo Canvas (max 760px)                |
|                   Full vertical & horizontal air                  |
+-------------------------------------------------------------------+

STATE B: After Action / Inspector Open (data-split="open")
+-------------------------------------+-----------------------------+
|  Primary Canvas (1.35fr)            |  Secondary Inspector (0.9fr)|
|  min-width: 0                       |  overflow-y: auto           |
|  Stays unclipped & stationary       |  SCROLLBAR LIVES HERE ONLY  |
+-------------------------------------+-----------------------------+
```

```css
.focus-stage {
  flex: 1;
  min-height: 0;
  display: grid;
  grid-template-columns: minmax(0, 760px);
  justify-content: center;
  align-content: start;
  gap: 20px;
  padding: 16px 24px;
}

.focus-stage[data-split="open"] {
  grid-template-columns: minmax(0, 1.35fr) minmax(300px, 0.9fr);
  justify-content: stretch;
  align-content: stretch;
}

.primary-pane {
  min-width: 0;
  min-height: 0;
}

.inspector-pane {
  min-width: 0;
  min-height: 0;
  overflow-y: auto;
  padding-right: 4px;
}

@media (max-width: 860px) {
  .focus-stage[data-split="open"] {
    grid-template-columns: minmax(0, 1fr);
    align-content: start;
  }
  .inspector-pane {
    overflow-y: visible;
  }
}
```

---

## 4. Bounded Auto-Paginated List & Master-Detail

For dense lists (queues, tables, logs, catalog items) inside a fixed `100dvh` browse screen, clipped bottom rows look broken. Measure the real rendered pane height and compute rows per page dynamically:

```js
function computePageSize(listEl, rowEstimatePx = 88, reservePx = 56) {
  const h = listEl?.clientHeight || 360;
  return Math.max(3, Math.floor((h - reservePx) / rowEstimatePx));
}
```

Re-run on `ResizeObserver` (debounced via `requestAnimationFrame`) so resizing a window from `900px` down to `572px` immediately fits whole rows without slicing the last card in half.

---

## 5. Extensible Navigation Registry & Hairline Module Grid

Keep navigation structure data-driven so adding new routes or plugins never requires rewriting CSS grid tracks:

```js
export const NAV_ITEMS = [
  { id: 'overview', group: 'main', label: 'Overview', icon: 'grid' },
  { id: 'queue',    group: 'main', label: 'Review Queue', icon: 'layers', badgeKey: 'dueCount' },
  // Future modules append cleanly here without altering the outer shell:
  // { id: 'reports', group: 'main', label: 'Reports', icon: 'chart' },
  { id: 'settings', group: 'foot', label: 'Preferences', icon: 'sliders' },
];
```

Render nav rail with a scrollable `main` zone and pinned `foot` zone:

```css
.nav-rail {
  display: flex;
  flex-direction: column;
  min-height: 0;
  border-right: 1px solid var(--line);
}
.nav-main {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
}
.nav-foot {
  flex-shrink: 0;
  border-top: 1px solid var(--line);
}
```

For multi-module dashboards/launchers, prefer **1px Hairline Grids** over nested cards:

```css
.hairline-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 1px;
  background: var(--line);
  border: 1px solid var(--line);
  border-radius: 10px;
  overflow: hidden;
}

.hairline-cell {
  background: var(--surface);
  padding: 16px 18px;
}
```

---

## 6. Pattern Selection Matrix

| App / Screen Archetype | Recommended Mode | Scrollbar Owner | Auxiliary Tools Placement |
|---|---|---|---|
| **Dashboard / Launcher** | Browse (`100dvh`) | Bounded module grid (`overflow-y: auto`) | Top-bar modal triggers (`/` search) |
| **Form / Exam / Step Wizard** | Focus (no rail) | Right/bottom feedback pane only (post-action) | Top-bar `<dialog>` navigator |
| **Catalog / Directory / Log** | Browse (`100dvh`) | Master-detail detail pane; auto-paginated list | Top single-line Segmented filters |
| **Document / Record Editor** | Focus (or collapsible rail) | Document canvas / inspector separately (`min-height: 0`) | On-demand inspector drawer |
| **Preferences / Data Tools** | Browse (`100dvh`) | Section grid (`overflow-y: auto` on short heights) | Segmented controls + single primary import/save |
