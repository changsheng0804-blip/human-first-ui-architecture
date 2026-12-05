# Anti-AI-Slop Checklist & Verification Script

**English** | [简体中文](./anti-ai-checklist.zh-CN.md)

Use this checklist to catch generic AI UI habits before shipping any interface.

---

## 1. AI Smell vs. Human-First Fix

| Category | Classic AI Smell | Human-First Fix |
|---|---|---|
| **Chrome & Space** | Wide sidebar + thick topbar + extra progress bar + empty right panel starving the main task inside a `340px` scroll box. | Switch execution tasks to **Focus Mode**: hide rail, merge header + 2px edge progress (`<= 48px`), anchor footer (`<= 52px`), use solo -> progressive split. |
| **Audience Fit** | Injecting `System / Light / Dark` theme switchers, multi-palette pickers, or debug telemetry for regular users. | Ship one calm, glare-free palette matching the domain; expose only genuine user comfort controls (e.g., text size) in Settings. |
| **Action Clarity** | Multiple solid primary buttons competing on the same screen; scattered button walls for filters. | **Max 1 solid primary CTA per screen.** Demote secondary actions to outline/text. Group filters into connected Segmented Controls. |
| **Redundancy** | Two `Exit` buttons, duplicate `Settings` entries, or repeating the same KPI counts twice in one viewport. | Enforce 1 canonical control per action and 1 canonical display per metric on any screen. |
| **Visual Noise** | Rainbow status pills/capsules everywhere; dashed placeholders; cards inside cards; colorful system emojis (`🔥 🚀`). | Use typography + subtle color + `·` separators for metadata. Use 1px hairline grids + whitespace. Use unified monochrome linear SVGs (`1.5–1.75px`). |
| **Typography** | Tiny `< 12px` captions (`0.75rem`), 4+ font sizes, unnecessary monospace fonts on ordinary counters. | **Hard floor `>= 13px`** on all visible text. 1 sans-serif family + `tabular-nums`, 3 clear body steps (`18 / 15 / 13px`). |
| **Microcopy** | Cheerleader greetings ("Welcome! Let's get started —"), em-dashes, leaked implementation hints. | Direct outcome labels (`Start →`, `Save Backup`, `Clear Filter`). Zero fluff. |
| **Motion & Layering** | `transition: all`, manual `z-index: 9999` div overlays, CSS/JS patch files overriding older templates. | Explicit transitions (`150–200ms`), native `<dialog closedby="any">`, scoped `startViewTransition()`, single clean source layer. |

---

## 2. The 3-Second Human Squint Test

Open a screenshot at `1224×572` (not zoomed out at `1920×1080`) and squint for 3 seconds:

1. **Where do your eyes land first?** If your eyes hit a sidebar, badge cluster, or empty box before the core prompt/canvas, architecture failed.
2. **Is the first line of the real work completely visible without scrolling?** Any clipped headline or internal scrollbar on the main prompt is a blocking defect.
3. **Can a tired user finish 10 repetitive steps with minimal mouse movement?** Verify the primary action stays stationary in place across step transitions and supports crisp keyboard navigation.
4. **Does it feel calm and purpose-built, or assembled from template widgets?** Count pills/badges—if there are more than 2 non-interactive capsules on screen, strip them into typographic metadata.

---

## 3. Programmatic Layout Audit Script (DevTools / Playwright / BrowserOS)

Run this in the browser console across **`1224×572`**, **`1440×900`**, and **`390×844`**. Customize `SHELL_SEL` for your app, but keep `PRIMARY_SEL = '[data-primary-canvas]'` strict (fail-closed — never fall back to `main`):

```js
(() => {
  const PRIMARY_SEL = '[data-primary-canvas]';
  const SHELL_SEL = '.app-shell, .topbar, .nav-rail';

  const docOverflowY = document.documentElement.scrollHeight - document.documentElement.clientHeight;
  const docOverflowX = document.documentElement.scrollWidth - document.documentElement.clientWidth;

  const visibleFonts = [];
  const walker = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT);
  let node;
  while ((node = walker.nextNode())) {
    if (!node.nodeValue || !node.nodeValue.trim()) continue;
    const el = node.parentElement;
    if (!el) continue;
    const style = getComputedStyle(el);
    if (style.display === 'none' || style.visibility === 'hidden' || Number(style.opacity) === 0) continue;
    const rect = el.getBoundingClientRect();
    if (rect.width === 0 || rect.height === 0) continue;
    visibleFonts.push({ size: parseFloat(style.fontSize), text: node.nodeValue.trim().slice(0, 32) });
  }
  visibleFonts.sort((a, b) => a.size - b.size);

  const primaryEl = document.querySelector(PRIMARY_SEL);
  const primaryRect = primaryEl ? primaryEl.getBoundingClientRect() : null;
  const primaryOverflowY = primaryEl ? (primaryEl.scrollHeight - primaryEl.clientHeight) : null;

  const shellRects = Array.from(document.querySelectorAll(SHELL_SEL)).map((el) => {
    const r = el.getBoundingClientRect();
    return { sel: el.className, x: Math.round(r.x), y: Math.round(r.y), w: Math.round(r.width), h: Math.round(r.height) };
  });

  return {
    viewport: `${window.innerWidth}x${window.innerHeight}`,
    docOverflowY,
    docOverflowX,
    minFontPx: visibleFonts[0]?.size ?? null,
    smallestSample: visibleFonts.slice(0, 3),
    primaryOverflowY,
    primaryHeightPx: primaryRect ? Math.round(primaryRect.height) : null,
    viewportSharePct: primaryRect ? Math.round((primaryRect.height / window.innerHeight) * 100) : null,
    shellRects,
  };
})();
```

### Pass Thresholds
- **Fail-closed tagging**: `primaryOverflowY`, `primaryHeightPx`, or `viewportSharePct` returning `null` means `[data-primary-canvas]` is missing — **gate NOT passed**.
- **Desktop Browse (`1224×572` & `1440×900`)**: `docOverflowY <= 0`, `docOverflowX <= 0`, `minFontPx >= 13`, `shellRects` unchanged (`0px` shift) across every browse tab.
- **Desktop Focus (`1224×572`)**: `primaryOverflowY <= 0` before secondary inspector opens, `viewportSharePct >= 75` for active stage, `minFontPx >= 13`.
- **Mobile (`390×844`)**: `docOverflowX <= 0`, `minFontPx >= 13`, all interactive controls reachable without horizontal panning.
