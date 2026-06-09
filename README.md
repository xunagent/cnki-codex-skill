# cnki — Codex skill for CNKI (中国知网)

[English](#english) | [中文](#中文)

---

<a id="english"></a>

## English

A [Codex](https://developers.openai.com/codex) skill that operates CNKI (中国知网) through Codex's bundled `chrome` plugin: search papers, read details and abstracts, run advanced/filtered searches, look up journals and their indexing/impact factors, export citations (GB/T 7714 text + Markdown table), **download a paper's PDF/CAJ**, and **save a paper's record into Zotero** — all from the Codex CLI.

### Highlights

- **Zero extra dependencies for search/read**: reuses Codex's bundled `chrome` plugin to drive your already-logged-in Chrome. No MCP to install, no launching Chrome with a debug port. (Download/Zotero additionally need the Zotero desktop app running — the skill checks and guides install.)
- **No screenshots / no OCR**: each operation reads the DOM through Playwright locators (or calls CNKI's internal API) and returns structured JSON — fast and reliable. The detail/download/Zotero paths avoid `evaluate`, which the bundled `chrome` plugin does not expose.
- **Zotero without a translator**: records go straight into your running Zotero via its local Connector server (`saveItems`), so metadata quality is under the skill's control and no browser extension is required for ingestion.
- **Progressive disclosure**: `SKILL.md` is a thin router; per-operation details load on demand, and shared selectors live in one file so a CNKI redesign usually means editing one place.

### Features

| Feature | Description |
|---------|-------------|
| Keyword search | Returns structured results (title / authors / journal / date / citations / downloads) |
| Pagination & sorting | Next / previous / jump to page; sort by date / citations / downloads |
| Advanced search | Author / title / journal / date range / source category (SCI·EI·CSSCI·北大核心·CSCD) |
| Paper detail / abstract | Abstract / keywords / fund / classification / author affiliations (locator-based, no `evaluate`) |
| Journal search | By name / ISSN / CN number |
| Journal indexing & impact factor | Whether it's core, which databases index it, impact factors |
| Export | GB/T 7714 citation text + Markdown table |
| Download | A paper's PDF/CAJ via CNKI's official download button (needs download entitlement) |
| Save to Zotero | Title / authors / journal / date / abstract / keywords into a running Zotero; PDF/CAJ kept on disk to attach |

CAPTCHA is never auto-solved — the skill pauses and asks you to complete the slider manually. Attachment auto-download is best-effort (CNKI anti-scraping makes it unreliable even for dedicated tools), so the downloaded file is left on disk for you to drag onto the Zotero item or process with the [Jasminum](https://github.com/l0o0/jasminum) add-on.

### Install

```bash
cp -r cnki ~/.codex/skills/cnki
```

Restart Codex, then trigger with natural language, e.g. "search CNKI for deep learning papers" / "is 计算机学报 a core journal?". See [`cnki/README.md`](cnki/README.md) for details.

### Prerequisites

- Codex's `chrome` plugin enabled
- Logged into CNKI in Chrome (export/detail/download need a session)
- For download/Zotero: the Zotero desktop app running on the same machine (the skill self-checks via `localhost:23119` and guides install if missing); the Zotero Connector and Jasminum add-on are optional and improve attachment handling

### Layout

```
cnki/                       # the skill
├── SKILL.md                # entry: description + prerequisites + routing table
├── README.md               # install / usage / update
└── references/             # per-operation details + shared selectors
docs/superpowers/           # design spec and implementation plan
```

### License

MIT

---

<a id="中文"></a>

## 中文

让 [Codex](https://developers.openai.com/codex) 通过自带的 `chrome` 插件操作中国知网（CNKI）：论文检索、论文详情与摘要、高级检索、期刊检索、期刊收录与影响因子、导出引用（GB/T 7714 文本 + Markdown 表格）、**下载论文 PDF/CAJ**、**把题录存进 Zotero** —— 全部在 Codex 命令行里完成。

### 特点

- **检索/阅读零额外依赖**：复用 Codex 自带的 `chrome` 插件，操作你已登录的真实 Chrome，无需安装 MCP、无需带调试端口启动浏览器。（下载/入 Zotero 另需 Zotero 桌面端在运行——skill 会自检并在缺失时引导安装。）
- **不截图不 OCR**：每个操作通过 Playwright 定位器读 DOM（或调知网内部 API）返回结构化 JSON，快且稳。详情/下载/Zotero 路径不使用 `evaluate`（自带 `chrome` 插件不提供它）。
- **入 Zotero 不靠 translator**：题录经本机 Zotero 的 Connector 本地服务（`saveItems`）直接入库，元数据质量由 skill 自己掌控，入库无需任何浏览器扩展。
- **渐进式披露**：`SKILL.md` 只做路由，各操作细节按需加载；共享选择器集中在一个文件，知网改版多数只改一处。

### 功能

| 功能 | 说明 |
|------|------|
| 关键词检索 | 输入词返回结构化结果（标题/作者/期刊/日期/被引/下载） |
| 翻页与排序 | 下一页/上一页/跳页，按日期/被引/下载排序 |
| 高级检索 | 作者/篇名/期刊/时间范围/来源类别（SCI·EI·CSSCI·北大核心·CSCD） |
| 论文详情 / 摘要 | 摘要/关键词/基金/分类号/作者单位（基于定位器，不用 `evaluate`） |
| 期刊检索 | 按刊名/ISSN/CN 号查找 |
| 期刊收录与影响因子 | 是否核心、被哪些库收录、影响因子 |
| 导出 | GB/T 7714 引用文本 + Markdown 表格 |
| 下载 | 通过知网官方下载按钮下载 PDF/CAJ（需账号有下载权限） |
| 存入 Zotero | 标题/作者/期刊/日期/摘要/关键词写入正在运行的 Zotero；PDF/CAJ 留在磁盘待附加 |

不自动过验证码——遇验证码会暂停请你手动完成滑块。附件自动下载为尽力而为（知网反爬强，连专用工具也常拿不到附件），下载到的文件会留在磁盘，供你拖到 Zotero 条目上，或用 [Jasminum](https://github.com/l0o0/jasminum) 插件处理。

### 安装

```bash
cp -r cnki ~/.codex/skills/cnki
```

重启 Codex 后用自然语言触发，例如「在知网搜深度学习的论文」「《计算机学报》是核心期刊吗」。详见 [`cnki/README.md`](cnki/README.md)。

### 前置条件

- Codex 的 `chrome` 插件已启用
- Chrome 中已登录知网（导出/详情/下载需要登录态）
- 下载/入 Zotero：同机运行 Zotero 桌面端（skill 经 `localhost:23119` 自检，缺失时引导安装）；Zotero Connector 与 Jasminum 插件可选，用于改善附件处理

### 目录

```
cnki/                       # 技能本体
├── SKILL.md                # 入口：description + 前置条件 + 路由表
├── README.md               # 安装/使用/更新
└── references/             # 各操作细节 + 共享选择器
docs/superpowers/           # 设计 spec 与实现计划
```

### License

MIT
