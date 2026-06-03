# cnki — Codex skill for CNKI (中国知网)

[English](#english) | [中文](#中文)

---

<a id="english"></a>

## English

A [Codex](https://developers.openai.com/codex) skill that operates CNKI (中国知网) through Codex's bundled `chrome` plugin: search papers, read details, run advanced/filtered searches, look up journals and their indexing/impact factors, and export citations (GB/T 7714 text + Markdown table) — all from the Codex CLI.

### Highlights

- **Zero extra dependencies**: reuses Codex's bundled `chrome` plugin to drive your already-logged-in Chrome. No MCP to install, no launching Chrome with a debug port.
- **No screenshots / no OCR**: each operation injects a JS snippet that reads the DOM or calls CNKI's internal API and returns structured JSON — fast and reliable.
- **Progressive disclosure**: `SKILL.md` is a thin router (<100 lines); per-operation details load on demand, and shared selectors live in one file so a CNKI redesign usually means editing one place.

### Features

| Feature | Description |
|---------|-------------|
| Keyword search | Returns structured results (title / authors / journal / date / citations / downloads) |
| Pagination & sorting | Next / previous / jump to page; sort by date / citations / downloads |
| Advanced search | Author / title / journal / date range / source category (SCI·EI·CSSCI·北大核心·CSCD) |
| Paper detail | Abstract / keywords / fund / classification / author affiliations |
| Journal search | By name / ISSN / CN number |
| Journal indexing & impact factor | Whether it's core, which databases index it, impact factors |
| Export | GB/T 7714 citation text + Markdown table |

Not supported: PDF/CAJ download, automatic CAPTCHA solving (it pauses and asks you to solve the slider manually).

### Install

```bash
cp -r cnki ~/.codex/skills/cnki
```

Restart Codex, then trigger with natural language, e.g. "search CNKI for deep learning papers" / "is 计算机学报 a core journal?". See [`cnki/README.md`](cnki/README.md) for details.

### Prerequisites

- Codex's `chrome` plugin enabled
- Logged into CNKI in Chrome (export/detail need a session)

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

让 [Codex](https://developers.openai.com/codex) 通过自带的 `chrome` 插件操作中国知网（CNKI）：论文检索、论文详情、高级检索、期刊检索、期刊收录与影响因子、导出引用（GB/T 7714 文本 + Markdown 表格）—— 全部在 Codex 命令行里完成。

### 特点

- **零额外依赖**：复用 Codex 自带的 `chrome` 插件，操作你已登录的真实 Chrome，无需安装 MCP、无需带调试端口启动浏览器。
- **不截图不 OCR**：每个操作注入一段 JS 读 DOM 或调知网内部 API，返回结构化 JSON，快且稳。
- **渐进式披露**：`SKILL.md` 只做路由（<100 行），各操作细节按需加载；共享选择器集中在一个文件，知网改版多数只改一处。

### 功能

| 功能 | 说明 |
|------|------|
| 关键词检索 | 输入词返回结构化结果（标题/作者/期刊/日期/被引/下载） |
| 翻页与排序 | 下一页/上一页/跳页，按日期/被引/下载排序 |
| 高级检索 | 作者/篇名/期刊/时间范围/来源类别（SCI·EI·CSSCI·北大核心·CSCD） |
| 论文详情 | 摘要/关键词/基金/分类号/作者单位 |
| 期刊检索 | 按刊名/ISSN/CN 号查找 |
| 期刊收录与影响因子 | 是否核心、被哪些库收录、影响因子 |
| 导出 | GB/T 7714 引用文本 + Markdown 表格 |

不支持：PDF/CAJ 下载、自动过验证码（遇验证码会暂停请你手动完成）。

### 安装

```bash
cp -r cnki ~/.codex/skills/cnki
```

重启 Codex 后用自然语言触发，例如「在知网搜深度学习的论文」「《计算机学报》是核心期刊吗」。详见 [`cnki/README.md`](cnki/README.md)。

### 前置条件

- Codex 的 `chrome` 插件已启用
- Chrome 中已登录知网（导出/详情需要登录态）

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
