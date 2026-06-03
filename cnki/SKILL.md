---
name: cnki
description: Search and extract from CNKI (中国知网) — keyword search, advanced/filtered search (author/journal/date/source category SCI·EI·CSSCI·北大核心·CSCD), paper details (abstract/keywords/fund), journal lookup, journal indexing & impact factors, and citation export (GB/T 7714 text + Markdown table). Use when the user wants to find Chinese academic papers, read a paper's metadata, check whether a journal is core/indexed, or export references. Does NOT download PDFs and does NOT bypass CAPTCHA.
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

Shared CSS selectors and the export API are in `references/selectors.md` — read it when a selector seems stale or an extraction returns empty.

## Tabs

Journal detail pages open in a new tab: use the chrome plugin's `browser.user.openTabs()` / `claimTab(tab)` to switch, and `browser.tabs.finalize({ keep })` before ending the turn (verify these exact API names against the chrome plugin's own SKILL.md). Omit search/intermediate tabs from `keep`.

## Language

Match the user's language (Chinese question → Chinese answer).
