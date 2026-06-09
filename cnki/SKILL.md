---
name: cnki
description: Search and extract from CNKI (中国知网) — keyword search, advanced/filtered search (author/journal/date/source category SCI·EI·CSSCI·北大核心·CSCD), paper details (abstract/keywords/fund), journal lookup, journal indexing & impact factors, citation export (GB/T 7714 text + Markdown table), download a paper's PDF/CAJ, and save a paper's record into Zotero. Use when the user wants to find Chinese academic papers, read a paper's abstract/metadata, check whether a journal is core/indexed, export references, download a paper, or ingest a paper into Zotero. Can also download a paper's PDF/CAJ, save its record into Zotero, and read its abstract. Does NOT bypass CAPTCHA.
---

# CNKI (中国知网) skill

Operate CNKI through the bundled **`chrome` plugin** against the user's logged-in Chrome. This skill provides CNKI URLs, selectors, and extraction scripts; the chrome plugin provides browser control.

## Prerequisites

1. The `chrome` plugin is enabled and its `node_repl` runtime is reachable.
2. The user is logged into CNKI in Chrome (export/detail need a session). If a page shows 未登录, ask the user to log in.
3. On first browser use this session, bootstrap the chrome runtime and acquire `tab` per the chrome plugin's SKILL.md.

## How to run one CNKI operation

Every operation is: navigate, then evaluate a function that returns structured JSON.

```js
await tab.playwright.goto(URL, { waitUntil: "domcontentloaded" });
const result = await tab.playwright.evaluate(FN);   // FN is copied from the relevant reference file
```

The evaluate functions already wait for their own selectors and check for CAPTCHA. If a function returns `{ error: 'captcha' }`, STOP and tell the user:
> 知网正在显示滑块验证码。请在 Chrome 中手动完成滑块验证，完成后告诉我继续。
Never attempt to solve the CAPTCHA programmatically. Do not navigate rapidly; pace operations.

## Routing — read the file for the requested operation

| User intent | Read |
|---|---|
| Keyword search; next/prev page; sort | `references/search.md` |
| Filtered search (author/journal/date/SCI·CSSCI·北大核心…) | `references/advanced-search.md` |
| A specific paper's abstract/keywords/fund/classification | `references/paper-detail.md` |
| Find a journal; is it core / which databases / impact factor | `references/journal.md` |
| Export citations (GB/T 7714 text or Markdown table) | `references/export.md` |
| Download a paper's PDF/CAJ | `references/download.md` |
| Save a paper into Zotero | `references/zotero.md` |
| Check/install Zotero · Connector · Jasminum, or before any download/save | `references/setup.md` |

## 组合流程：「收藏这篇论文」

对某篇论文一键收藏，按序执行；任一子步骤亦可单独调用：
1. `setup.md` 自检（Zotero 必需；缺则引导安装）。**任何下载/入库前都先自检。**
2. `paper-detail.md` 读题录 + 摘要（得到 `detail`）。
3. `download.md` 下载 PDF/CAJ（得到 `filePath`，best-effort）。
4. `zotero.md` Tier1 题录入库（必成）。
5. `zotero.md` Tier2 附件（磁盘兜底；失败不阻塞）。

验证码、未登录、无下载权限：按各 reference 的失败分类显式提示用户，绝不自研破解。

Shared CSS selectors and the export API are in `references/selectors.md` — read it when a selector seems stale or an extraction returns empty.

## Tabs

Journal detail pages open in a new tab: use the chrome plugin's `browser.user.openTabs()` / `claimTab(tab)` to switch, and `browser.tabs.finalize({ keep })` before ending the turn (verify these exact API names against the chrome plugin's own SKILL.md). Omit search/intermediate tabs from `keep`.

## Language

Match the user's language (Chinese question → Chinese answer).
