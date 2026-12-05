# UI 与交互架构模式库（Architecture Patterns）

[English](./architecture-patterns.md) | **简体中文**

将 Phase 1–4 落地为可直接复用的结构蓝图、像素预算与生产级 CSS 骨架（不绑定任何框架或业务领域）。

---

## 1. 双态外壳（浏览决策态 vs 沉浸执行态）

不要把深度执行界面硬塞进常驻导航壳子里。通过根容器上的单个状态属性（`data-shell="browse"` vs `data-shell="focus"`）彻底切换工作态。

```text
浏览决策态 Browse Mode（>= 860px 时锁定 100dvh, overflow: hidden）
+--------------+----------------------------------------------------+
|              | [页面标题]               [全局搜索 / 快捷触发]      | <- 50px 无色块极简顶栏
|  左侧导航栏   +----------------------------------------------------+
|  (204px)     |                                                    |
|              |  .view-body (flex: 1; min-height: 0)               |
|  - 主区 (可滚) |  局部 View Transition 容器                          |
|  - 底部       |  （切换标签时外框与顶栏保持 0px 位移）                |
|    (固定)     |                                                    |
+--------------+----------------------------------------------------+

沉浸执行态 Focus Mode（>= 860px 时锁定 100dvh, overflow: hidden）
+-------------------------------------------------------------------+
| [<- 退出]  [紧凑上下文标题]             [按需工具]   [计数 12/40]  | <- 44px 合并顶栏
|=========================------------------------------------------| <- 2px 贴边进度线
+-------------------------------------------------------------------+
|                                                                   |
|        主任务画布（操作前居中独享 -> 动作后渐进分栏）                | <- 占视口 >= 78% 高度
|        无左侧栏，无提前占位的空框。                                 |
|                                                                   |
+-------------------------------------------------------------------+
| [<- 上一项]    [辅助动作]                        [主流程按钮 ->]    | <- 52px 锚定底栏
+-------------------------------------------------------------------+
```

### 最小可用 CSS 骨架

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

## 2. 紧凑视口高度预算表（以 `1224×572` 为基准）

在加任何边框、内边距或顶部提示条之前，先做一遍高度减法：

| 区域 | 浏览态预算 | 沉浸态预算 | 设计约束 |
|---|---|---|---|
| 窗口总高度 | `572px` | `572px` | 真实矮桌面笔记本基准 |
| 顶栏 + 贴边进度线 | `50px` | `44px` | 退出、上下文与 `2px` 进度线合一 |
| 底部操作栏 | `0px`（或面板底沿） | `52px` | 高度锁定；主 CTA 原地状态切换 |
| 垂直外边距与缝隙 | `20px–28px` | `16px–24px` | 外框留白收紧（`8px–12px`） |
| **主任务可用高度** | **`~495px`（`86%`）** | **`~455px`（`80%`）** | **零截断，核心工作区禁止内部滚动条** |

**危险阈值**：一旦多层顶栏、面包屑、提示横幅和卡片内边距叠加，导致 `572px` 窗口下的主工作区可用高度跌破 `380px`，必须果断删减多余壳层——绝不能用内嵌滚动条妥协。

---

## 3. 渐进分栏画布（Solo -> Split）

当一个流程同时包含**核心操作区**（题干/表单/编辑器/审核条目）与**辅助检视区**（解析/属性检视/参考资料）时，在辅助区真正产生内容之前，严禁在右侧留一个空框抢占宽度。

```text
状态 A：动作触发前（data-split="solo"）
+-------------------------------------------------------------------+
|                   主工作区居中独享（最大宽 760px）                   |
|                   充足的横向与纵向呼吸空间                           |
+-------------------------------------------------------------------+

状态 B：动作或检视触发后（data-split="open"）
+-------------------------------------+-----------------------------+
|  主工作区（1.35fr）                  |  次要检视/解析区（0.9fr）    |
|  min-width: 0                       |  overflow-y: auto           |
|  保持完整无截断、位置稳定             |  滚动条只允许出现在这里        |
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

## 4. 自适应高度分页列表与主从视图

在锁死 `100dvh` 的浏览态页面里，列表最后一行被切掉一半是最常见的观感缺陷。应实时测量列表容器高度并动态算出一页放几行：

```js
function computePageSize(listEl, rowEstimatePx = 88, reservePx = 56) {
  const h = listEl?.clientHeight || 360;
  return Math.max(3, Math.floor((h - reservePx) / rowEstimatePx));
}
```

挂载 `ResizeObserver`（配合 `requestAnimationFrame` 防抖），确保窗口从 `900px` 缩矮到 `572px` 时，列表立刻重算页容量，始终展示完整行。

---

## 5. 可扩展导航注册表与 1px 发丝线网格

用纯数据配置驱动导航结构，后续新增功能模块无需改写外壳布局代码：

```js
export const NAV_ITEMS = [
  { id: 'overview', group: 'main', label: '概览', icon: 'grid' },
  { id: 'queue',    group: 'main', label: '待处理', icon: 'layers', badgeKey: 'dueCount' },
  // 后续新频道直接在此追加，外壳零改动：
  // { id: 'reports', group: 'main', label: '统计报表', icon: 'chart' },
  { id: 'settings', group: 'foot', label: '偏好设置', icon: 'sliders' },
];
```

左侧栏划分为可滚动 `main` 区与底部固定 `foot` 区：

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

对于首页模块入口、目录卡片群等并列区块，优先采用 **1px 发丝线网格（Hairline Grid）** 代替边框套边框的厚重卡片：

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

## 6. 应用场景架构选型矩阵

| 页面 / 应用类型 | 推荐工作态 | 滚动条归属 | 辅助工具放置方式 |
|---|---|---|---|
| **工作台首页 / 模块导航** | 浏览决策态（`100dvh`） | 有界模块网格（`overflow-y: auto`） | 顶栏触发 `<dialog>`（如 `/` 全局搜索） |
| **表单向导 / 测验 / 审批流** | 沉浸执行态（无侧栏） | 仅动作后的右侧/底部辅助区 | 顶栏触发原生 `<dialog>` 快速跳转面板 |
| **目录 / 清单 / 错题或记录库** | 浏览决策态（`100dvh`） | 右侧详情区；左侧自动算行分页 | 顶部单行分段筛选条 |
| **文档 / 工单 / 内容编辑器** | 沉浸执行态（或可收起侧栏） | 主编辑画布与检视区各自独立 `min-height: 0` | 按需展开右侧检视抽屉 |
| **设置 / 偏好与数据管理** | 浏览决策态（`100dvh`） | 矮屏下内部栅格容器自滚 | 分段控件 + 唯一主操作按钮 |
