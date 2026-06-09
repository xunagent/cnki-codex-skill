# cnki — Codex skill for CNKI (中国知网)

[English](#english) | [中文](#中文)

---

<a id="english"></a>

## English

Operate CNKI (中国知网) through Codex's bundled `chrome` plugin: paper search, paper details, advanced search, journal search, journal indexing & impact factors, and citation export (GB/T 7714 text + Markdown table), plus PDF/CAJ download, Zotero ingestion, and abstract reading.

### What it solves
Do CNKI searching and citation wrangling from the Codex CLI — no manual copy-paste, no extra scraper or MCP to install.

### When to use
- Find Chinese papers on a topic
- Read a paper's abstract / keywords / fund
- Check whether a journal is core, which databases index it, its impact factor
- Export results as GB/T 7714 citations or a Markdown table
- Download a paper's PDF/CAJ
- Save a paper's record into Zotero

### Prerequisites
1. Codex's `chrome` plugin is enabled (`chrome@openai-bundled` enabled in `~/.codex/config.toml`).
2. You're logged into CNKI in Chrome (export/detail need a session).
3. PDF/CAJ download and Zotero ingestion are supported; CAPTCHA is never auto-solved (it pauses for you to solve the slider manually).
4. For download/Zotero: Zotero desktop must be running (the skill checks and guides install); the Zotero Connector and Jasminum add-on are optional and improve attachment handling.

### Install
```bash
cp -r cnki ~/.codex/skills/cnki
```
Restart Codex, then trigger with natural language, e.g. "search CNKI for deep learning papers" / "is 计算机学报 a core journal?".

### Updating (optional)
Update logic does not live in the skill itself. For auto-sync, use a Codex SessionStart hook to run your installer/sync command; to update manually just `cp -r` again. Layering principle: the CLI installs, the hook decides when to update, and `SKILL.md` only describes the capability.

---

<a id="中文"></a>

## 中文

让 Codex 通过自带的 `chrome` 插件操作中国知网（CNKI）：论文检索、论文详情、高级检索、期刊检索、期刊收录与影响因子、导出引用（GB/T 7714 文本 + Markdown 表格），并支持下载 PDF/CAJ、题录入 Zotero、读取摘要。

### 解决什么问题
在 Codex 命令行里完成知网检索与引用整理，无需手动复制粘贴，无需额外安装爬虫或 MCP。

### 何时使用
- 想找某主题的中文论文
- 想看某篇论文的摘要/关键词/基金
- 想知道某期刊是不是核心、被哪些库收录、影响因子
- 想把检索结果导成 GB/T 7714 引用或 Markdown 表
- 下载某篇论文的 PDF/CAJ
- 把某篇论文题录存进 Zotero

### 前置条件
1. Codex 的 `chrome` 插件已启用（`~/.codex/config.toml` 中 `chrome@openai-bundled` enabled）。
2. Chrome 中已登录知网（导出/详情需要登录态）。
3. 支持 PDF/CAJ 下载与题录入 Zotero；不自动过验证码（遇验证码暂停请你手动完成）。
4. 下载/入库需 Zotero 桌面端在运行（skill 会自检并在缺失时引导安装）；Zotero Connector 与 Jasminum 插件可选，用于改善附件处理。

### 安装
```bash
cp -r cnki ~/.codex/skills/cnki
```
重启 Codex 后，自然语言触发即可，例如："在知网搜深度学习的论文""《计算机学报》是核心期刊吗"。

### 更新（可选）
更新逻辑不写进技能本体。如需自动同步，用 Codex 的 SessionStart hook 调你的安装器/同步命令；手动更新就重新 `cp -r`。分层原则：CLI 负责安装、Hook 负责更新时机、SKILL.md 只描述能力。
