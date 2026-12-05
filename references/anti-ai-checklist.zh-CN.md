# 去 AI 味检查清单与浏览器量化验收脚本

[English](./anti-ai-checklist.md) | **简体中文**

在任何前端界面交付前，用这份清单逐项排查常见“AI 拼装感”与反人类交互习惯。

---

## 1. AI 常见坏习惯 vs 人类优先改法

| 检查维度 | 典型“AI 味”问题 | 人类优先架构改法 |
|---|---|---|
| **外壳与空间主权** | 宽侧栏 + 粗顶栏 + 独立进度条 + 空置右侧占位栏，把核心工作区挤进 `340px` 小盒子里硬加滚动条。 | 执行流程切换至 **沉浸执行态**：隐藏侧栏、合并顶栏与 2px 贴边进度（`<= 48px`）、底栏锚定（`<= 52px`）、采用独享居中 -> 渐进分栏。 |
| **面向受众克制** | 给普通业务/垂直领域用户强塞“跟随系统 / 浅色 / 深色”切换、多套换肤玩具或调试参数。 | 保留一套符合领域气质的柔和浅色方案；只把真正有用的舒适性控制（如字号大小）安放在设置页。 |
| **操作主次清晰** | 一屏同时出现好几个实心主色大按钮；筛选项排成一排散装带框按钮墙。 | **一屏最多 1 个实心主按钮**；次要动作降为描边或文字按钮；状态与筛选项合并为 **连体分段控件**。 |
| **去重与防误导** | 同屏两个“退出/返回”、两个“设置”入口，或者同一组统计数在顶部和下面重复出现两遍。 | 同屏坚持“一个动作只有一个主入口，一组数字只展示一次”。 |
| **视觉噪点控制** | 满屏红蓝绿灰小胶囊标签、虚线占位框、卡片套卡片、彩色系统 Emoji（`🔥 🚀 📊`）。 | 改用字重、柔和字色与中点 `·` 表达元信息；用 1px 发丝线网格和留白代替重边框；全站统一单色线性 SVG（`1.5–1.75px`）。 |
| **字体与可读性** | 出现 `< 12px` 蚂蚁字（`0.75rem`）、4 种以上混乱字号、给普通计数强行配等宽字体。 | 全页所有可见文字 **`>= 13px` 硬底线**；单一现代无衬线字体 + `tabular-nums`；正文锁定 3 档台阶（`18 / 15 / 13px`）。 |
| **微文案直白度** | “欢迎回来！”“正在为您开启——”破折号堆砌或把内部开发备注写进界面。 | 按钮直给结果（`开始练习 →`、`导出备份`、`清除筛选`），去废话、去破折号。 |
| **现代实现洁癖** | `transition: all`、手写 `z-index: 9999` 遮罩、跨版本叠 `override.css` 补丁。 | 显式声明过渡属性（`150–200ms`）、原生 `<dialog closedby="any">`、局部 `startViewTransition()`、单层干净源码。 |

---

## 2. 3 秒视觉扫视测试（Screenshot Squint Test）

打开真实窗口截图（优先看 `1224×572`，不要只看放大的 `1920×1080`），眯眼快速扫视 3 秒：

1. **第一眼落点在哪？** 如果视线先被侧栏、彩色小胶囊或空框吸引，而不是落在核心工作内容上，说明架构失败。
2. **核心正文第一行是否完整无遮挡？** 任何标题/题干首行被顶栏截断，或核心操作区出现内部滚动条，都属于阻断级缺陷。
3. **连续操作 10 次累不累？** 检查主流程按钮是否能在原地切换（鼠标几乎零位移），以及常用键盘流是否顺畅。
4. **像定制工具还是拼装模板？** 数一数当前屏幕上的非交互圆角胶囊数量——超过 2 个就立刻改成纯文字排印。

---

## 3. 浏览器控制台 / Playwright / BrowserOS 量化审计脚本

将下方脚本依次在 **`1224×572`**、**`1440×900`** 和 **`390×844`** 视口下运行。可按需替换 `SHELL_SEL`，但 **`PRIMARY_SEL` 必须严格保持 `'[data-primary-canvas]'`**（fail-closed，禁止回退命中 `main`）：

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

### 硬性通过标准
- **Fail-closed 标签原则**：若 `primaryOverflowY`、`primaryHeightPx` 或 `viewportSharePct` 返回 `null`，说明未打 `[data-primary-canvas]`，**直接判定未通过**。
- **桌面浏览态（`1224×572` 与 `1440×900`）**：`docOverflowY <= 0`、`docOverflowX <= 0`、`minFontPx >= 13`，切换所有标签页时 `shellRects` 坐标零位移（`0px`）。
- **桌面沉浸态（`1224×572`）**：辅助面板未展开前 `primaryOverflowY <= 0`、核心舞台高度占比 `viewportSharePct >= 75`、`minFontPx >= 13`。
- **移动端（`390×844`）**：`docOverflowX <= 0`、`minFontPx >= 13`，所有可点按钮完整可触达、无横向拖拽。
