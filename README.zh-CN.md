# 人类优先的前端 UI 与交互架构技能（Human-First UI Architecture）

[English](./README.md) | **简体中文**

> **先定交互架构，再画像素细节；先看真实人类，再谈程序员习惯；用信息主权与留白代替装饰。**

一套可跨项目、跨前端技术栈、跨 AI 编程助手复用的个人 **UI 与交互架构通用技能包**（提供 **中文 `SKILL.zh-CN.md`** 与 **英文 `SKILL.md`** 双版本），用于统一不同 AI 模型在构建前端界面时的整体交互架构思维，彻底根治“AI 拼装感”和反人类使用习惯。

---

## 为什么要沉淀这套技能？

不同 AI 在做前端页面时，常常带着完全相同的 4 个毛病：
1. **先画外壳、反客为主**：不管什么功能都套进“粗顶栏 + 宽侧栏 + 进度卡片 + 右侧空占位框”，把真正的主任务区挤成带滚动条的小盒子，甚至首行被裁切。
2. **拿装饰当层级**：到处贴彩色圆角胶囊、卡片套卡片边框、用彩色系统 Emoji 当图标，噪点极高，真正该看的内容反而藏在后面。
3. **按程序员思维做开关**：给非技术普通用户强塞“跟随系统 / 浅色 / 深色”切换、多套主题或调试信息。
4. **只按 1080p 脑补页面**：忽略 `1224×572` / `1280×680` 等紧凑笔记本真实窗口，导致页面一打开就出现整页滚动或列表半行裁切。

本技能把经过真实浏览器像素级打磨的架构方法论沉淀为标准 `SKILL.md`，让任何 AI 动手写代码前先对齐同一套空间主权与人机工程准则。

> **出处**：沉淀自一次真实重构——13,889 题的离线备考系统按这套架构重做到 v4.1（2026 年 12 月），在真实浏览器 `1224×572` 下验收通过、零控制台报错。

> **适用范围（v1.5.0）**：适用于人们反复在里面干活的交互式工具（工作台、仪表盘、编辑器、表单向导、学习考试系统），不适用于官网、文章、文档。所有像素数值都是出处项目的默认值，请换成你自己实测的数值。

---

## 核心方法论（两阶段工作流：Stage 1 先构架 → Stage 2 再上皮肤与代码）

1. **第一原则：空间、注意力、操作都是有限的设计资源**：把屏幕像素、用户的第一眼与专注、用户的操作力气当成三本要记账的预算。每加一样东西，都要说清从哪本账里扣；“去 AI 味”的各条规则都是这三本账的推论。
2. **第二原则：人在环中**：UI 是最直接的人机交互通道，设计过程也应是人机协作。拒绝“许愿式设计”（埋头做完一次性揭晓）。默认在两处明确停顿等用户拍板——**第 1 次停顿**亮出 ① 理解 + ② 取舍与无皮肤骨架，**第 2 次停顿**亮出 ③ 关键界面小样（或 1–2 个轻量风格小样）试手感——用用户的语言、替用户省注意力，所有修正写回方案再铺开其余页面。
3. **Stage 1 整体架构前置硬门禁（先理解、再取舍、后构架）**：杜绝 AI“做到哪里算哪里”。动工写业务代码或挑配色前，必须先写出项目的交互本质，按「频率 × 重要度」判定主角，交付“为了什么、放弃什么”的取舍表，再给出心流空间分配、滚动条归属与无皮肤 ASCII 骨架图。AI 必须给出一个推荐方案，用户可以否决；迭代加功能时重返 Stage 1，不打补丁。
4. **从心流推导布局态（Phase 1 双态参考蓝图）**：按 Stage 1 拆出的真实心流分态，常见为 **浏览决策态**（瘦身常驻侧栏 + `100dvh` 零位移切页）与 **沉浸执行态**（自动隐藏侧栏 + `44px` 合并顶栏配 `2px` 贴边进度线 + `52px` 锚定底栏 + 动作前居中独享 / 动作后渐进分栏）。
5. **紧凑视口预算与滚动条主权（Phase 2）**：以 `1224×572` 为基准算高度预算，逐层传递 `min-height: 0`，滚动条只给次要面板或自适应分页列表，绝不压迫核心工作区。
6. **面向真实用户与“去 AI 味”七条铁律（Phase 3）**：克制程序员偏好开关、同屏零重复控件与指标、兼顾键盘流与鼠标零位移；单一领域浅色基调、一屏最多 1 个实心主按钮、分段控件、清零装饰胶囊与 Emoji、1px 发丝线网格、单字体 + `tabular-nums` + `>= 13px` 底线、对比度两档底线（正文 ≥ 4.5:1、大字与纯次要元信息 ≥ 3:1）、直白微文案，并合并了一轮界面经济性检查（文案、减法、布局、行为、一致性），改编自 [`deslop-ui`](https://github.com/gwevans/skills)。
7. **原生可扩展性与现代基元（Phase 4–5）**：配置驱动的 `main`/`foot` 导航注册表、`auto-fill` 网格与兜底图标、单层干净源码（禁止叠补丁覆写）、原生 `<dialog closedby="any">` 与局部 `startViewTransition()`。
8. **强制三端验收门禁（Phase 6）**：在 `1224×572`、`1440×900`、`390×844` 运行内置控制台审计脚本并做 3 秒视觉扫视复核。

---

## 仓库目录结构（中英双版）

```text
human-first-ui-architecture/
├── SKILL.md                                  # 英文主技能文件（默认标准入口）
├── SKILL.zh-CN.md                            # 简体中文完整版技能文件
├── README.md                                 # 英文仓库说明
├── README.zh-CN.md                           # 中文仓库说明
├── LICENSE                                   # MIT 开源协议
└── references/
    ├── architecture-proposal-template.md       # 英文 Stage 1 架构先行输出模板
    ├── architecture-proposal-template.zh-CN.md # 中文 Stage 1 架构先行输出模板
    ├── architecture-patterns.md              # 英文架构模式、像素预算与 CSS 骨架
    ├── architecture-patterns.zh-CN.md        # 中文架构模式、像素预算与 CSS 骨架
    ├── anti-ai-checklist.md                  # 英文去 AI 味对照清单与审计脚本
    ├── anti-ai-checklist.zh-CN.md            # 中文去 AI 味对照清单与审计脚本
    ├── worked-example-wizard.md              # 英文实战案例：多步表单向导（Phase 0–6）
    └── worked-example-wizard.zh-CN.md        # 中文实战案例：多步表单向导（Phase 0–6）
```

---

## 一键安装到各类 AI 编程工具

### 1. Google Antigravity（全局技能或单项目技能）

```bash
# 全局安装（所有工作区生效）
git clone https://github.com/changsheng0804-blip/human-first-ui-architecture.git \
  ~/.gemini/config/skills/human-first-ui-architecture

# 或安装到单个项目仓库
git clone https://github.com/changsheng0804-blip/human-first-ui-architecture.git \
  .agents/skills/human-first-ui-architecture
```

### 2. Claude Code

```bash
git clone https://github.com/changsheng0804-blip/human-first-ui-architecture.git \
  ~/.claude/skills/human-first-ui-architecture
```

### 3. OpenAI Codex CLI / Cursor / 其他支持 `SKILL.md` 的 Agent

```bash
git clone https://github.com/changsheng0804-blip/human-first-ui-architecture.git \
  ~/.agents/skills/human-first-ui-architecture
```

### 切换默认中文版入口（可选）

大多数工具默认读取仓库根目录的 `SKILL.md`（其触发描述已同时覆盖中英文关键词）。如果你希望工具默认直接加载全中文版 `SKILL.zh-CN.md`，安装后执行一行即可：

```bash
cd ~/.gemini/config/skills/human-first-ui-architecture   # 替换为你的安装目录
cp SKILL.zh-CN.md SKILL.md
```

---

## 推荐搭配技能

本技能专注解决**整体交互架构、空间主权与克制美学**，可与以下技能无缝叠加：
- **`gemini-frontend-design`**：负责视觉气质、字体编排与设计细节抛光；
- **`modern-web-guidance`**：负责现代 Web 原生 API（`<dialog closedby="any">`、View Transitions、无障碍与性能规范）。

**推荐顺序**：先按 `human-first-ui-architecture`（Phase 0–2）定死双态骨架与视口预算，再在安全边界内做视觉风格与现代交互增强。
