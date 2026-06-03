# Spec: `cnki` — Codex 知网技能

- **日期**: 2026-06-04
- **状态**: 已批准，待写实现计划
- **作者**: brainstorming with user
- **参考来源**: [cookjohn/cnki-skills](https://github.com/cookjohn/cnki-skills)（Claude Code 版）；Agentara《Skill 101》系列（如何写好 Skill / 并行多任务 / 可自动更新的 Skill）

## 1. 目标

为 Codex 提供一个**简单易上手**的知网（CNKI 中国知网）技能：让用户在 Codex 里完成论文检索、看详情、高级筛选、查期刊收录、导出引用。仿照原 Claude Code 版 `cnki-skills` 的核心思路（注入 JS 读 DOM / 调知网内部 API，不截图不 OCR），但适配 Codex 的运行时与方法论。

### 成功标准

- 一次安装即可用：把 `cnki/` 放进 `~/.codex/skills/`，无需额外装 MCP。
- 用户说"搜深度学习的论文""这篇摘要是什么""《计算机学报》是核心吗""把这几篇导成引用"等自然语言，能正确触发并完成。
- 知网改版时，维护者多数情况下只需改一个 `references/selectors.md`。

## 2. 范围

### 包含的功能（7 项）

1. 关键词检索（返回结构化结果列表）
2. 翻页与排序
3. 高级检索（作者 / 篇名 / 期刊 / 时间范围 / 来源类别 SCI/EI/CSSCI/北大核心/CSCD）
4. 论文详情（摘要 / 关键词 / 基金 / 分类号 / 作者单位）
5. 期刊检索（按刊名 / ISSN / CN 号）
6. 期刊收录与影响因子（是否核心、被哪些库收录、影响因子）
7. 导出：**GB/T 7714 引用文本** + **Markdown 表格**（两种均零依赖）

### 非目标（YAGNI）

- 期刊目录浏览
- PDF/CAJ 下载（依赖登录态 + 验证码，最不稳定，留待后续可选扩展）
- Zotero 推送、`.ris` / `.bib` / `.enw` 文件导出
- 自动绕过验证码（不可行，也不应做）
- 并行多任务（功能间虽多为读型低耦合，但共享同一个 Chrome 会话，按《Skill 101》建议**串行更稳**，不强行并行）

## 3. 后端：Codex 自带 chrome 插件

不自行实现浏览器控制，**复用 Codex 已启用的 `chrome` 插件**（`browser-use@openai-bundled` / `chrome@openai-bundled`）。

- 通过 `node_repl` 的 `js` 工具 bootstrap，拿到 Playwright `tab`，操作**用户已登录的真实 Chrome**（自带知网登录态，无需手动带 `--remote-debugging-port` 启动 Chrome）。
- 每个知网操作 = 一段 `tab.playwright.evaluate(async () => {...})`，注入 JS 读 DOM 或调知网内部 API，返回结构化 JSON。等价于原仓库的 `evaluate_script` 模式。
- SKILL.md 只提供知网领域知识（URL、选择器、提取脚本、API），浏览器控制的 bootstrap 指向 chrome 插件自身的 SKILL.md，不重复实现。

## 4. 文件布局

```
~/.codex/skills/cnki/
├── SKILL.md                 # 入口，<100 行：description + 前置条件 + 路由表
├── README.md                # 给人看的：装什么、怎么用、怎么更新
└── references/
    ├── search.md            # 关键词检索 + 翻页 + 排序
    ├── advanced-search.md   # 高级检索
    ├── paper-detail.md      # 论文详情
    ├── journal.md           # 期刊检索 + 收录/影响因子
    ├── export.md            # GB/T 7714 + Markdown 表格
    └── selectors.md         # 共享：CSS 选择器表 + GetExport API 参考
```

无 `scripts/` 目录——导出两种方式都用 node_repl 里的 JS 完成，无需 Python。

### SKILL.md 职责（保持 <100 行）

- `description`：写清"什么时候用 + 用来干啥"，覆盖检索/详情/高级检索/期刊/导出的触发语义；并写明"不做下载/不做自动验证码"。
- 前置条件：chrome 插件已启用；用户已在 Chrome 手动登录知网；首次会话 claim 一个知网 tab。
- 路由表：根据用户意图 → `Read references/<操作>.md`。
- 横切规则索引：验证码暂停、登录态检查、标签管理、选择器统一在 `selectors.md`。

## 5. 各操作的数据契约

每个操作返回结构化对象，便于组合（如"搜索 → 取详情 → 导出"）。

| 操作 | 入口 / 动作 | 返回 |
|---|---|---|
| 关键词检索 | 导航 `https://kns.cnki.net/kns8s/search` → 填 `input.search-input` → 点 `input.search-btn` | `{query, total, page, results[]}`，每条含 `title, href, exportId, authors, journal, date, citations, downloads` |
| 翻页与排序 | 结果页点翻页 / 排序控件 | 同上，更新后的 results |
| 高级检索 | 高级检索表单填字段 + 勾选来源类别 | 同检索 |
| 论文详情 | 导航到 result 的 `href` | `{title, authors, abstract, keywords, fund, classification}` |
| 期刊检索 | 期刊检索入口，按刊名/ISSN/CN | `{name, issn, cn, sponsor, frequency, ...}` |
| 期刊收录/影响因子 | 期刊详情页（新标签，需切 tab） | `{indexing[], impactComposite, impactComprehensive, paperCount, ...}` |
| 导出 | 结果页批量调 `GetExport` API | GB/T 7714 文本数组 + Markdown 表格 |

### 导出实现要点（复用原仓库关键发现）

- 结果页 `input.cbItem` 的 `value` == 详情页的 export-id（同一加密 ID）。
- 可在结果页**批量**调 `POST https://kns.cnki.net/dm8/API/GetExport`，body `displaymode: GBTREFER`（GB/T 7714）、`uniplatform: NZKPT`，无需逐篇进详情页。
- GB/T 7714：直接取 API 返回的 `GBTREFER` 字段文本。
- Markdown 表格：用检索时已抓到的结构化字段（标题/作者/期刊/年份/被引）拼装，不需要额外请求。

## 6. 横切关注点

- **验证码**：检测 `#tcaptcha_transform_dy` 且 `getBoundingClientRect().top >= 0`（真正可见，非预加载的 `top:-1000000`）时**暂停**，提示用户在 Chrome 手动完成滑块，确认后继续。绝不尝试自动绕过。
- **登录态**：导出/详情前若页面显示"未登录"，提醒用户登录。
- **标签管理**：期刊详情在新标签打开，用 chrome 插件的 `browser.user.openTabs()` / `claimTab()` 切换；turn 结束按其约定 `browser.tabs.finalize({keep})`。
- **节奏**：不要快速连续翻页/导航，避免触发反爬。
- **语言**：跟随用户语言（中文问→中文答）。
- **更新机制**：按《Skill 101》第三篇——**不把更新逻辑写进 SKILL.md**。README 给出安装方式与可选的 `SessionStart` hook / 安装器说明；SKILL.md 正文保持干净。

## 7. 测试与迭代（遵循《Skill 101》方法论）

- **先跑通再固化**：实现前，先用 chrome 插件手动在知网跑一遍 检索 → 详情 → 导出，确认当前 URL / 选择器 / `GetExport` API 仍可用（知网会改版），把验证过的选择器写进 `selectors.md`。
- **eval 用例**（3–5 个触发 prompt，验证 description 触发与路由正确）：
  1. "在知网搜深度学习的论文" → 触发 → 路由到 `search.md`
  2. "这篇论文的摘要和关键词" → 路由到 `paper-detail.md`
  3. "帮我筛 2020-2025 的 CSSCI 人工智能论文" → 路由到 `advanced-search.md`
  4. "《计算机学报》是核心期刊吗，被哪些库收录" → 路由到 `journal.md`
  5. "把前 5 篇导成 GB/T 7714 引用和一个 Markdown 表" → 路由到 `export.md`

## 8. 设计原则对照（来自《Skill 101》）

- **description 是唯一触发器**：含"何时用 + 干啥 + 不做什么"。
- **渐进式披露**：SKILL.md <100 行只做索引，操作细节在 `references/`。
- **共享不重复**：选择器与 API 集中在 `selectors.md`，知网改版只改一处（避免多 skill 重复的反模式）。
- **脚本优先**：本技能确定性步骤（调 API、拼表）足够短，用 node_repl JS 即可，无需独立脚本文件。
- **更新是横切关注点**：交给 hook/安装器，不进正文。
