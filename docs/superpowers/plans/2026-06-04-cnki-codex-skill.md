# cnki Codex Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a `cnki` skill for Codex that searches CNKI (中国知网), reads paper details, runs advanced/filtered searches, looks up journals and their indexing/impact factors, and exports citations as GB/T 7714 text + Markdown tables — driven through Codex's bundled `chrome` plugin.

**Architecture:** A single skill at `~/.codex/skills/cnki/` with a thin `SKILL.md` entry (<100 lines: description, prerequisites, the one canonical "drive the browser" pattern, and a routing table) plus per-operation files under `references/`. All browser work runs through the bundled `chrome` plugin's `node_repl` + Playwright `tab` runtime against the user's logged-in Chrome. CNKI-specific knowledge (URLs, selectors, extraction JS, the GetExport API) lives in the skill; browser-control bootstrap is delegated to the chrome plugin. Shared CSS selectors + the export API live in one `selectors.md` so a CNKI redesign touches one file.

**Tech Stack:** Markdown (SKILL.md + references), JavaScript snippets run via the chrome plugin's Playwright `tab` (`tab.playwright.goto` / `tab.playwright.evaluate`). No Python, no MCP install, no shipped scripts.

---

## Notes on "tests" for this skill

This skill is Markdown + JS-run-in-browser, so verification has two forms:

1. **Structural checks** (deterministic, automatable): frontmatter has `name`+`description`; `SKILL.md` is under 100 lines; every `references/*.md` named in `SKILL.md` exists.
2. **Live checks** (interactive, against the real CNKI site via the chrome plugin): run an operation's JS and confirm the returned JSON has the expected shape. These require the user's Chrome to be logged into CNKI. The implementing agent runs them in a Codex session with the chrome plugin active.

Task 1 establishes the live runtime and confirms selectors before any reference file is written ("先跑通再固化" from the spec). Treat a live check's "Expected" block as the pass condition.

---

### Task 1: Live-verification spike — confirm runtime API + selectors

Goal: drive CNKI once through the chrome plugin, capture the exact navigate/evaluate calls and confirm the source repo's selectors still work today. Output is a scratch notes file the later tasks read from.

**Files:**
- Create: `~/.codex/skills/cnki/references/_spike-notes.md` (temporary; deleted in Task 10)

- [ ] **Step 1: Bootstrap the chrome plugin runtime**

In a Codex session with the `chrome` plugin enabled, run its first-browser-cell bootstrap (from the chrome plugin's `SKILL.md`) via the `node_repl` `js` tool:

```js
if (!globalThis.agent) {
  const { setupAtlasRuntime } = await import("<chrome-plugin-root>/scripts/browser-client.mjs");
  await setupAtlasRuntime({ globals: globalThis });
}
if (!globalThis.browser) { globalThis.browser = await agent.browsers.get("extension"); }
await browser.nameSession("🔎 cnki spike");
if (typeof tab === "undefined") { globalThis.tab = await browser.tabs.selected(); }
```

Expected: no error; `tab` is defined.

- [ ] **Step 2: Confirm navigate + evaluate calls work on CNKI search**

```js
await tab.playwright.goto("https://kns.cnki.net/kns8s/search", { waitUntil: "domcontentloaded" });
const probe = await tab.playwright.evaluate(() => ({
  hasInput: !!document.querySelector('input.search-input'),
  hasBtn: !!document.querySelector('input.search-btn'),
  url: location.href,
}));
console.log(JSON.stringify(probe));
```

Expected: `{"hasInput":true,"hasBtn":true,"url":"...kns8s/search..."}`. If `goto`/`evaluate` are not the right method names on `tab.playwright`, discover the correct ones via the chrome plugin SKILL.md and record them.

- [ ] **Step 3: Confirm the four other entry pages + their key selectors**

Navigate each and probe one signature selector:

```js
const checks = [
  ["https://kns.cnki.net/kns/AdvSearch?classid=7NS01R8M", "#txt_1_value1"],
  ["https://navi.cnki.net/knavi", "input.researchbtn"],
];
for (const [url, sel] of checks) {
  await tab.playwright.goto(url, { waitUntil: "domcontentloaded" });
  const ok = await tab.playwright.evaluate((s) => !!document.querySelector(s), sel);
  console.log(url, sel, ok);
}
```

Expected: both print `true`. (Paper-detail and journal-detail pages are reached by navigating to a result `href`, verified in Tasks 6–7.)

- [ ] **Step 4: Confirm the GetExport API responds**

Do a keyword search for `深度学习` (fill `input.search-input`, click `input.search-btn`, wait for `条结果`), then:

```js
const out = await tab.playwright.evaluate(async () => {
  const cb = document.querySelector('.result-table-list tbody input.cbItem');
  if (!cb) return { error: 'no results' };
  const resp = await fetch('https://kns.cnki.net/dm8/API/GetExport', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({ filename: cb.value, displaymode: 'GBTREFER', uniplatform: 'NZKPT' })
  });
  const data = await resp.json();
  return { code: data.code, sample: data.data?.[0]?.value?.[0]?.slice(0, 80) };
});
console.log(JSON.stringify(out));
```

Expected: `{"code":1,"sample":"[1]..."}` (a GB/T 7714 citation string). If `code !== 1`, record the actual `displaymode`/params that work.

- [ ] **Step 5: Record findings**

Write `references/_spike-notes.md` capturing, verbatim: the exact navigate call, the exact evaluate call, any selector that changed vs. the source repo, and the working GetExport params. Later tasks copy from this file.

- [ ] **Step 6: Commit**

```bash
cd ~/.codex/skills/cnki && git -C /Users/bytedance/CNKI-skill add -A 2>/dev/null; \
git init -q 2>/dev/null; git add references/_spike-notes.md && \
git commit -q -m "chore(cnki): live-verify runtime API and selectors"
```

Note: the skill lives in `~/.codex/skills/cnki/`. Keep its own git history there, OR develop in `/Users/bytedance/CNKI-skill/cnki/` and symlink/copy into `~/.codex/skills/`. **Decision for this plan: develop under `/Users/bytedance/CNKI-skill/cnki/` (the existing repo) and install via copy in Task 10.** Adjust the spike file path to `/Users/bytedance/CNKI-skill/cnki/references/_spike-notes.md` and run the spike against that copy's intent. Re-run committing in the repo:

```bash
cd /Users/bytedance/CNKI-skill && mkdir -p cnki/references && \
git add cnki/references/_spike-notes.md && \
git commit -m "chore(cnki): live-verify runtime API and selectors"
```

---

### Task 2: Scaffold skill dir + SKILL.md entry

**Files:**
- Create: `/Users/bytedance/CNKI-skill/cnki/SKILL.md`

- [ ] **Step 1: Write `SKILL.md`** (keep under 100 lines)

````markdown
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

Journal detail pages open in a new tab: use the chrome plugin's `browser.user.openTabs()` / `claimTab(tab)` to switch, and `browser.tabs.finalize({ keep })` before ending the turn. Omit search/intermediate tabs from `keep`.

## Language

Match the user's language (Chinese question → Chinese answer).
````

- [ ] **Step 2: Structural check**

```bash
cd /Users/bytedance/CNKI-skill && \
awk 'NR==1&&/^---/{f=1} f&&/^name:/{n=1} f&&/^description:/{d=1} END{print "name="n" desc="d}' cnki/SKILL.md && \
echo "lines=$(wc -l < cnki/SKILL.md)"
```

Expected: `name=1 desc=1` and `lines` < 100.

- [ ] **Step 3: Commit**

```bash
cd /Users/bytedance/CNKI-skill && git add cnki/SKILL.md && \
git commit -m "feat(cnki): add SKILL.md entry with routing table"
```

---

### Task 3: references/selectors.md — shared selectors + export API

**Files:**
- Create: `/Users/bytedance/CNKI-skill/cnki/references/selectors.md`

- [ ] **Step 1: Write the file** (merge the source repo's verified tables; update any selector the spike found changed)

````markdown
# CNKI verified selectors & API reference

CAPTCHA detection (used by every evaluate function): the Tencent slider SDK preloads at `top:-1000000px` (inactive). Only treat it as active when visible:
`const c = document.querySelector('#tcaptcha_transform_dy'); if (c && c.getBoundingClientRect().top >= 0) return { error: 'captcha' };`

## Search results page (`kns.cnki.net/kns8s/search`)

| Element | Selector | Notes |
|---|---|---|
| Search input | `input.search-input` | id `txt_search` |
| Search button | `input.search-btn` | type=button |
| Result count | `.pagerTitleCell` | "共找到 X 条结果" |
| Page indicator | `.countPageMark` | "1/300" |
| Result rows | `.result-table-list tbody tr` | one paper each |
| Title link | `td.name a.fz14` | has `href` |
| Export checkbox | `input.cbItem` | `value` == detail `#export-id` |
| Authors | `td.author a.KnowledgeNetLink` | |
| Journal | `td.source a` | |
| Date | `td.date` | |
| Citations | `td.quote` | |
| Downloads | `td.download` | |

## Pagination & sorting

| Element | Selector |
|---|---|
| Page links | `.pages a` (text 上一页/下一页/N) |
| Page counter | `.countPageMark` |
| Sort options | `#orderList li` |
| 相关度/发表时间/被引/下载/综合 | `li#FFD` / `li#PT` / `li#CF` / `li#DFR` / `li#ZH` |
| Active sort | `#orderList li.cur` |

## Advanced search (old-style: `kns.cnki.net/kns/AdvSearch?classid=7NS01R8M`)

Only the old-style interface has source-category checkboxes. Visible `<select>` elements are indexed via `Array.from(document.querySelectorAll('select')).filter(s=>s.offsetParent!==null)`.

| Element | Selector / index |
|---|---|
| Row1 field type | `selects[0]` (SU主题/TI篇名/KY关键词/TKA篇关摘/AB摘要) |
| Row1 keyword | `#txt_1_value1` |
| Row-to-row logic | `selects[5]` (AND并且/OR或者/NOT不含) |
| Row2 field type | `selects[6]` |
| Row2 keyword | `#txt_2_value1` |
| Author | `#au_1_value1` |
| Journal/source | `#magazine_value1` |
| Start year | `selects[14]` / `#startYear` |
| End year | `selects[15]` / `#endYear` |
| Search button | `div.search` (NOT input/button) |
| Source: 全部 | `#gjAll` (default checked; uncheck before others) |
| Source: SCI/EI/北大核心/CSSCI/CSCD | `#SCI` / `#EI` / `#hx` / `#CSSCI` / `#CSCD` |

## Paper detail page (`kcms2/article/abstract`)

| Data | Selector |
|---|---|
| Section | `.brief` |
| Title | `.brief h1` |
| Authors | `.brief h3.author:first-of-type a` (trailing sup numbers) |
| Affiliations | `.brief h3.author:nth-of-type(2) a` |
| Abstract | `.abstract-text` |
| Keywords | `p.keywords a` |
| Fund | `p.funds` |
| Classification | `.clc-code` |
| Journal | `.doc-top a` |
| Online-first flag | `.brief .icon-shoufa` |
| Export id | `#export-id` (== results `input.cbItem` value) |

## Journal search (`navi.cnki.net/knavi`) & detail (`navi.cnki.net/knavi/detail`)

| Data | Selector / pattern |
|---|---|
| Search button | `input.researchbtn` |
| Search input | `input[placeholder*="检索词"]` |
| Type select | first `select` (ISSN / CN auto-detected) |
| Journal result links | `a[href*="knavi/detail"]` |
| Detail title | `h3.titbox, h3.titbox1` (line1 CN, line2 EN) |
| Indexing tags | text contains 北大核心/CSSCI/CSCD/SCI/EI/CAS/JST/WJCI/AMI/Scopus |
| Basic/eval info | text patterns `主办单位：` `ISSN：` `CN：` `出版周期：` `复合影响因子：` `综合影响因子：` `出版文献量：` |

## Export API

`POST https://kns.cnki.net/dm8/API/GetExport`, body `application/x-www-form-urlencoded`:
- `filename` = encrypted id (results `input.cbItem` value, or detail `#export-id`)
- `displaymode` = `GBTREFER` (GB/T 7714). Comma-join more modes if needed (e.g. `GBTREFER,EndNote`).
- `uniplatform` = `NZKPT`
Response `{ code:1, data:[{ mode, value:[string] }] }`; `data[i].value[0]` is the formatted citation. `code!==1` → return `data.msg`.
````

- [ ] **Step 2: Live-verify two stale-prone selectors**

Re-run, on a results page, the probe from Task 1 Step 4 plus:
```js
await tab.playwright.evaluate(() => ({
  rows: document.querySelectorAll('.result-table-list tbody tr').length,
  firstTitle: document.querySelector('td.name a.fz14')?.innerText?.slice(0,20)
}));
```
Expected: `rows` > 0 and a non-empty `firstTitle`.

- [ ] **Step 3: Commit**

```bash
cd /Users/bytedance/CNKI-skill && git add cnki/references/selectors.md && \
git commit -m "docs(cnki): add shared selectors and export API reference"
```

---

### Task 4: references/search.md — keyword search + pagination + sort

**Files:**
- Create: `/Users/bytedance/CNKI-skill/cnki/references/search.md`

- [ ] **Step 1: Write the file**

````markdown
# Keyword search, pagination, sorting

Driver: navigate to `https://kns.cnki.net/kns8s/search`, then `tab.playwright.evaluate(FN)`.

## Keyword search (one evaluate, replace YOUR_KEYWORDS)

```javascript
async () => {
  const query = "YOUR_KEYWORDS";
  await new Promise((r, j) => { let n=0; const c=()=>{ if(document.querySelector('input.search-input')) r(); else if(++n>30) j('timeout'); else setTimeout(c,500);}; c(); });
  let cap = document.querySelector('#tcaptcha_transform_dy'); if (cap && cap.getBoundingClientRect().top>=0) return { error:'captcha' };
  const input = document.querySelector('input.search-input');
  input.value = query; input.dispatchEvent(new Event('input',{bubbles:true}));
  document.querySelector('input.search-btn')?.click();
  await new Promise((r, j) => { let n=0; const c=()=>{ if(document.body.innerText.includes('条结果')) r(); else if(++n>30) j('timeout'); else setTimeout(c,500);}; c(); });
  cap = document.querySelector('#tcaptcha_transform_dy'); if (cap && cap.getBoundingClientRect().top>=0) return { error:'captcha' };
  const rows = document.querySelectorAll('.result-table-list tbody tr');
  const checkboxes = document.querySelectorAll('.result-table-list tbody input.cbItem');
  const results = Array.from(rows).map((row,i)=>{
    const t = row.querySelector('td.name a.fz14');
    const authors = Array.from(row.querySelectorAll('td.author a.KnowledgeNetLink')||[]).map(a=>a.innerText?.trim());
    return { n:i+1, title:t?.innerText?.trim()||'', href:t?.href||'', exportId:checkboxes[i]?.value||'',
      authors:authors.join('; '), journal:row.querySelector('td.source a')?.innerText?.trim()||'',
      date:row.querySelector('td.date')?.innerText?.trim()||'', citations:row.querySelector('td.quote')?.innerText?.trim()||'',
      downloads:row.querySelector('td.download')?.innerText?.trim()||'' };
  });
  return { query, total: document.querySelector('.pagerTitleCell')?.innerText?.match(/([\d,]+)/)?.[1]||'0',
    page: document.querySelector('.countPageMark')?.innerText||'1/1', results };
}
```

Report as a numbered list: title / authors · journal · date / citations · downloads, plus `found {total} results (page {page})`.
To open a paper, navigate to its `href` (do not click — clicking opens a new tab).

## Pagination (replace ACTION with "next" | "previous" | "page 3")

```javascript
async () => {
  let cap=document.querySelector('#tcaptcha_transform_dy'); if(cap&&cap.getBoundingClientRect().top>=0) return {error:'captcha'};
  const action="ACTION"; const pageLinks=document.querySelectorAll('.pages a'); const prev=document.querySelector('.countPageMark')?.innerText;
  if(action==='next'){const x=Array.from(pageLinks).find(a=>a.innerText.trim()==='下一页'); if(!x) return {error:'no_next_page'}; x.click();}
  else if(action==='previous'){const x=Array.from(pageLinks).find(a=>a.innerText.trim()==='上一页'); if(!x) return {error:'no_previous_page'}; x.click();}
  else {const num=action.replace(/\D/g,''); const x=Array.from(pageLinks).find(a=>a.innerText.trim()===num); if(!x) return {error:'page_not_found', available:Array.from(pageLinks).map(a=>a.innerText.trim())}; x.click();}
  await new Promise((r,j)=>{let n=0; const c=()=>{const m=document.querySelector('.countPageMark')?.innerText; if(m&&m!==prev) r(); else if(++n>30) j('timeout'); else setTimeout(c,500);}; setTimeout(c,1000);});
  cap=document.querySelector('#tcaptcha_transform_dy'); if(cap&&cap.getBoundingClientRect().top>=0) return {error:'captcha'};
  return { action, total:document.querySelector('.pagerTitleCell')?.innerText?.match(/([\d,]+)/)?.[1]||'0', page:document.querySelector('.countPageMark')?.innerText||'?', url:location.href };
}
```
After paginating, re-run the keyword-search extraction block (the `rows`→`results` mapping) to read the new page.

## Sorting (replace SORT with relevance|date|citations|downloads|comprehensive)

```javascript
async () => {
  let cap=document.querySelector('#tcaptcha_transform_dy'); if(cap&&cap.getBoundingClientRect().top>=0) return {error:'captcha'};
  const map={relevance:'FFD',date:'PT',citations:'CF',downloads:'DFR',comprehensive:'ZH'}; const id=map["SORT"];
  if(!id) return {error:'invalid_sort', valid:Object.keys(map)};
  const li=document.querySelector('#orderList li#'+id); if(!li) return {error:'sort_option_not_found'};
  const prev=document.querySelector('.countPageMark')?.innerText; li.click();
  await new Promise((r,j)=>{let n=0; const c=()=>{const m=document.querySelector('.countPageMark')?.innerText; if(m&&m!==prev) r(); else if(++n>30) j('timeout'); else setTimeout(c,500);}; setTimeout(c,1000);});
  return { sortBy:"SORT", total:document.querySelector('.pagerTitleCell')?.innerText?.match(/([\d,]+)/)?.[1]||'0', page:document.querySelector('.countPageMark')?.innerText||'?', activeLi:document.querySelector('#orderList li.cur')?.innerText?.trim(), url:location.href };
}
```
````

- [ ] **Step 2: Live-verify**

Navigate to the search page, run the keyword block with `query="深度学习"`.
Expected: `total` is a non-zero number string and `results.length > 0` with the first result having a non-empty `title` and `exportId`.

- [ ] **Step 3: Commit**

```bash
cd /Users/bytedance/CNKI-skill && git add cnki/references/search.md && \
git commit -m "feat(cnki): add keyword search, pagination, sorting"
```

---

### Task 5: references/advanced-search.md

**Files:**
- Create: `/Users/bytedance/CNKI-skill/cnki/references/advanced-search.md`

- [ ] **Step 1: Write the file**

````markdown
# Advanced (filtered) search

Use the **old-style** interface — only it has source-category checkboxes.
Driver: navigate to `https://kns.cnki.net/kns/AdvSearch?classid=7NS01R8M`, then evaluate.

Fill the config block from the user's criteria, then run (one evaluate):

```javascript
async () => {
  const query="KEYWORDS"; const fieldType="SU";   // SU主题 TI篇名 KY关键词 TKA篇关摘 AB摘要
  const query2=""; const fieldType2="KY"; const rowLogic="AND"; // AND OR NOT
  const sourceTypes=["CSSCI"];                      // any of SCI EI hx CSSCI CSCD ; [] = all
  const startYear=""; const endYear=""; const author=""; const journal="";
  await new Promise((r,j)=>{let n=0; const c=()=>{ if(document.querySelector('#txt_1_value1')) r(); else if(n++>30) j('timeout'); else setTimeout(c,500);}; c();});
  let cap=document.querySelector('#tcaptcha_transform_dy'); if(cap&&cap.getBoundingClientRect().top>=0) return {error:'captcha'};
  const selects=Array.from(document.querySelectorAll('select')).filter(s=>s.offsetParent!==null);
  if(sourceTypes.length>0){ const all=document.querySelector('#gjAll'); if(all&&all.checked) all.click();
    for(const st of sourceTypes){ const cb=document.querySelector('#'+st); if(cb&&!cb.checked) cb.click(); } }
  selects[0].value=fieldType; selects[0].dispatchEvent(new Event('change',{bubbles:true}));
  const input=document.querySelector('#txt_1_value1'); input.value=query; input.dispatchEvent(new Event('input',{bubbles:true}));
  if(query2){ selects[5].value=rowLogic; selects[5].dispatchEvent(new Event('change',{bubbles:true}));
    selects[6].value=fieldType2; selects[6].dispatchEvent(new Event('change',{bubbles:true}));
    const i2=document.querySelector('#txt_2_value1'); i2.value=query2; i2.dispatchEvent(new Event('input',{bubbles:true})); }
  if(author){ const a=document.querySelector('#au_1_value1'); if(a){a.value=author; a.dispatchEvent(new Event('input',{bubbles:true}));} }
  if(journal){ const m=document.querySelector('#magazine_value1'); if(m){m.value=journal; m.dispatchEvent(new Event('input',{bubbles:true}));} }
  if(startYear){ selects[14].value=startYear; selects[14].dispatchEvent(new Event('change',{bubbles:true})); }
  if(endYear){ selects[15].value=endYear; selects[15].dispatchEvent(new Event('change',{bubbles:true})); }
  document.querySelector('div.search')?.click();
  await new Promise((r,j)=>{let n=0; const c=()=>{ if(document.body.innerText.includes('条结果')) r(); else if(n++>40) j('timeout'); else setTimeout(c,500);}; setTimeout(c,2000);});
  cap=document.querySelector('#tcaptcha_transform_dy'); if(cap&&cap.getBoundingClientRect().top>=0) return {error:'captcha'};
  return { query, fieldType, query2, fieldType2, rowLogic, sourceTypes, startYear, endYear, author, journal,
    total:document.querySelector('.pagerTitleCell')?.innerText?.match(/([\d,]+)/)?.[1]||'0',
    page:document.querySelector('.countPageMark')?.innerText||'1/1', url:location.href };
}
```

The results page is identical to `search.md` — re-run that file's extraction block to read rows, and its pagination/sort blocks still apply.
````

- [ ] **Step 2: Live-verify**

Run with `query="人工智能"`, `sourceTypes=["CSSCI"]`, `startYear="2020"`, `endYear="2025"`.
Expected: returns a `total` number string > 0 and the page URL contains a results listing (then the search.md extraction yields rows).

- [ ] **Step 3: Commit**

```bash
cd /Users/bytedance/CNKI-skill && git add cnki/references/advanced-search.md && \
git commit -m "feat(cnki): add advanced filtered search"
```

---

### Task 6: references/paper-detail.md

**Files:**
- Create: `/Users/bytedance/CNKI-skill/cnki/references/paper-detail.md`

- [ ] **Step 1: Write the file**

````markdown
# Paper detail extraction

Driver: navigate to the paper `href` (from a search result; contains `kcms2/article/abstract`), then evaluate.

```javascript
() => {
  const c=document.querySelector('#tcaptcha_transform_dy'); if(c&&c.getBoundingClientRect().top>=0) return {error:'captcha'};
  const brief=document.querySelector('.brief'); if(!brief) return {error:'Paper detail section (.brief) not found'};
  const title=brief.querySelector('h1')?.innerText?.trim()?.replace(/\s*附视频\s*$/,'')?.replace(/\s*网络首发\s*$/,'');
  const authorH3s=brief.querySelectorAll('h3.author'); const authors=[];
  if(authorH3s[0]) authorH3s[0].querySelectorAll('a').forEach(a=>{ const name=a.innerText?.replace(/\d+$/,'').trim(); const m=a.innerText?.match(/(\d+)$/); authors.push({name, affiliationNum:m?m[1]:''}); });
  const affiliations=[]; if(authorH3s.length>1) authorH3s[1].querySelectorAll('a').forEach(a=>affiliations.push(a.innerText?.trim()));
  const abstract=document.querySelector('.abstract-text')?.innerText?.trim()||'';
  const kp=document.querySelector('p.keywords');
  const keywords=kp?Array.from(kp.querySelectorAll('a')).map(a=>a.innerText?.replace(/;$/,'').trim()):[];
  const fund=document.querySelector('p.funds')?.innerText?.trim()||'';
  const classification=document.querySelector('.clc-code')?.innerText?.trim()||'';
  const journal=document.querySelector('.doc-top a')?.innerText?.trim()||'';
  const pubInfo=document.querySelector('.head-time')?.innerText?.trim()||'';
  const isOnlineFirst=!!brief.querySelector('.icon-shoufa');
  return { title, authors, affiliations, abstract, keywords, fund, classification, journal, pubInfo, isOnlineFirst };
}
```

Present as: `## {title}` (+ `[网络首发]` if `isOnlineFirst`), authors with affiliation numbers, journal + pubInfo, abstract, keywords (comma-joined), fund, classification.

If `.brief` is missing, the page may still be loading — re-navigate and retry once before reporting failure.
````

- [ ] **Step 2: Live-verify**

From a `深度学习` search, take the first result's `href`, navigate, run the function.
Expected: non-empty `title`, `abstract`, and `keywords.length > 0`.

- [ ] **Step 3: Commit**

```bash
cd /Users/bytedance/CNKI-skill && git add cnki/references/paper-detail.md && \
git commit -m "feat(cnki): add paper detail extraction"
```

---

### Task 7: references/journal.md — journal search + indexing/impact

**Files:**
- Create: `/Users/bytedance/CNKI-skill/cnki/references/journal.md`

- [ ] **Step 1: Write the file**

````markdown
# Journal search + indexing / impact factor

Driver: navigate to `https://navi.cnki.net/knavi`, then evaluate.

## Journal search (replace QUERY — name, ISSN, or CN)

```javascript
async () => {
  const query="QUERY";
  await new Promise((r,j)=>{let n=0; const c=()=>{ if(document.querySelector('input.researchbtn')) r(); else if(++n>30) j('timeout'); else setTimeout(c,500);}; c();});
  const cap=document.querySelector('#tcaptcha_transform_dy'); if(cap&&cap.getBoundingClientRect().top>=0) return {error:'captcha'};
  const select=document.querySelector('select');
  if(select){ if(/^\d{4}-\d{3}[\dXx]$/.test(query)) select.value='ISSN'; else if(/^\d{2}-\d{4}/.test(query)) select.value='CN'; select.dispatchEvent(new Event('change',{bubbles:true})); }
  const input=document.querySelector('input[placeholder*="检索词"]'); if(input) input.value=query;
  document.querySelector('input.researchbtn')?.click();
  await new Promise((r,j)=>{let n=0; const c=()=>{ if(document.body.innerText.includes('条结果')) r(); else if(++n>30) j('timeout'); else setTimeout(c,500);}; c();});
  const tabs=document.querySelectorAll('li a'); for(const a of tabs){ if(a.innerText.trim()==='期刊'){a.click(); break;} }
  await new Promise(r=>setTimeout(r,1500));
  const body=document.body.innerText; const cm=body.match(/共\s*(\d+)\s*条结果/)||body.match(/找到\s*(\d+)\s*条结果/);
  const results=[]; document.querySelectorAll('a[href*="knavi/detail"]').forEach(link=>{
    const text=link.innerText?.trim(); if(!text||text.length<2) return;
    const parent=link.closest('li, .list-item')||link.parentElement?.parentElement; const pt=parent?.innerText||'';
    results.push({ name:text.split('\n')[0]?.trim(), url:link.href,
      issn:pt.match(/ISSN[：:]\s*(\S+)/)?.[1]||'', cn:pt.match(/CN[：:]\s*(\S+)/)?.[1]||'',
      cif:pt.match(/复合影响因子[：:]\s*([\d.]+)/)?.[1]||'', aif:pt.match(/综合影响因子[：:]\s*([\d.]+)/)?.[1]||'',
      sponsor:pt.match(/主办单位[：:]\s*(.+?)(?=\n|ISSN)/)?.[1]?.trim()||'' });
  });
  return { query, count: cm?parseInt(cm[1]):0, results };
}
```

## Indexing / impact factor (on a journal detail page)

A journal's detail page opens in a **new tab**. Switch to it with `browser.user.openTabs()` + `claimTab(tab)`, wait for text `该刊被以下数据库收录`, then evaluate:

```javascript
() => {
  const body=document.body.innerText;
  const titleEl=document.querySelector('h3.titbox, h3.titbox1'); const parts=(titleEl?.innerText?.trim()||'').split('\n').map(s=>s.trim()).filter(Boolean);
  const knownTags=['北大核心','CSSCI','CSCD','SCI','EI','CAS','JST','WJCI','AMI','Scopus','卓越期刊','网络首发'];
  const indexedIn=knownTags.filter(t=>body.includes(t));
  return { nameCN:parts[0]||'', nameEN:parts[1]||'', indexedIn,
    sponsor:body.match(/主办单位[：:]\s*(.+?)(?=\n)/)?.[1]||'', frequency:body.match(/出版周期[：:]\s*(\S+)/)?.[1]||'',
    issn:body.match(/ISSN[：:]\s*(\S+)/)?.[1]||'', cn:body.match(/CN[：:]\s*(\S+)/)?.[1]||'',
    paperCount:body.match(/出版文献量[：:]\s*(.+?)(?=\n)/)?.[1]||'',
    impactComposite:body.match(/复合影响因子[：:]\s*([\d.]+)/)?.[1]||'',
    impactComprehensive:body.match(/综合影响因子[：:]\s*([\d.]+)/)?.[1]||'' };
}
```

Present: `## {nameCN} ({nameEN})`, 收录数据库 = `indexedIn` joined by ` | `, then ISSN/CN/主办/周期/出版文献量 and 复合/综合影响因子. If `indexedIn` is empty, the page may need its "更多介绍" expanded — tell the user what was found and offer to expand.
````

- [ ] **Step 2: Live-verify**

Run journal search with `query="计算机学报"`. Expected: `count > 0`, first result `name` contains 计算机学报 and has a `url`.
Then claim its detail tab and run the indexing function. Expected: `nameCN` non-empty and `indexedIn` includes at least one of 北大核心/EI/CSCD.

- [ ] **Step 3: Commit**

```bash
cd /Users/bytedance/CNKI-skill && git add cnki/references/journal.md && \
git commit -m "feat(cnki): add journal search and indexing/impact lookup"
```

---

### Task 8: references/export.md — GB/T 7714 text + Markdown table

**Files:**
- Create: `/Users/bytedance/CNKI-skill/cnki/references/export.md`

- [ ] **Step 1: Write the file**

````markdown
# Export — GB/T 7714 citations + Markdown table

Two zero-dependency outputs. No files written, no Zotero.

## A. GB/T 7714 citation text (batch, from a results page)

`input.cbItem` value == detail `#export-id`. Call GetExport directly — no need to open detail pages.

```javascript
async () => {
  const c=document.querySelector('#tcaptcha_transform_dy'); if(c&&c.getBoundingClientRect().top>=0) return {error:'captcha'};
  const checkboxes=document.querySelectorAll('.result-table-list tbody input.cbItem');
  if(checkboxes.length===0) return {error:'No results on page'};
  const indices=null; // or e.g. [0,2,4] for papers #1,#3,#5
  const cites=[];
  for(let i=0;i<checkboxes.length;i++){
    if(indices && !indices.includes(i)) continue;
    const resp=await fetch('https://kns.cnki.net/dm8/API/GetExport',{ method:'POST',
      headers:{'Content-Type':'application/x-www-form-urlencoded'},
      body:new URLSearchParams({ filename:checkboxes[i].value, displaymode:'GBTREFER', uniplatform:'NZKPT' }) });
    const data=await resp.json();
    if(data.code===1){ const m=data.data.find(x=>x.mode==='GBTREFER')||data.data[0]; cites.push((m?.value?.[0]||'').trim()); }
  }
  return { count:cites.length, citations:cites };
}
```

To export only some papers, set `indices` (0-based) before running. Print each citation as a numbered list, ready to paste.

## B. Markdown table (from already-extracted results)

No extra request — reuse the `results[]` from `search.md`/`advanced-search.md`:

| # | 标题 | 作者 | 期刊 | 日期 | 被引 | 下载 |
Build one row per result: `| {n} | {title} | {authors} | {journal} | {date} | {citations} | {downloads} |`.
Escape any `|` inside fields as `\|`.

## C. Single paper (on a detail page)

Use `#export-id` as `filename` with the same GetExport call to get that paper's GB/T 7714 string.
````

- [ ] **Step 2: Live-verify**

On a `深度学习` results page, run block A.
Expected: `count` equals the number of result rows and each `citations[i]` is a non-empty string starting with `[` (a GB/T 7714 entry). Then build a Markdown table from the search results and confirm it renders with one row per paper.

- [ ] **Step 3: Commit**

```bash
cd /Users/bytedance/CNKI-skill && git add cnki/references/export.md && \
git commit -m "feat(cnki): add GB/T 7714 + Markdown table export"
```

---

### Task 9: README.md — human-facing install & usage

**Files:**
- Create: `/Users/bytedance/CNKI-skill/cnki/README.md`

- [ ] **Step 1: Write the file**

````markdown
# cnki — Codex 知网技能

让 Codex 通过自带的 `chrome` 插件操作中国知网（CNKI）：论文检索、论文详情、高级检索、期刊检索、期刊收录与影响因子、导出引用（GB/T 7714 文本 + Markdown 表格）。

## 解决什么问题
在 Codex 命令行里完成知网检索与引用整理，无需手动复制粘贴，无需额外安装爬虫或 MCP。

## 何时使用
- 想找某主题的中文论文
- 想看某篇论文的摘要/关键词/基金
- 想知道某期刊是不是核心、被哪些库收录、影响因子
- 想把检索结果导成 GB/T 7714 引用或 Markdown 表

## 前置条件
1. Codex 的 `chrome` 插件已启用（`~/.codex/config.toml` 中 `chrome@openai-bundled` enabled）。
2. Chrome 中已登录知网（导出/详情需要登录态）。
3. 不支持：PDF/CAJ 下载、自动过验证码（遇验证码会暂停请你手动完成）。

## 安装
```bash
cp -r cnki ~/.codex/skills/cnki
```
重启 Codex 后，自然语言触发即可，例如：“在知网搜深度学习的论文”“《计算机学报》是核心期刊吗”。

## 更新（可选）
更新逻辑不写进技能本体。如需自动同步，用 Codex 的 SessionStart hook 调你的安装器/同步命令；手动更新就重新 `cp -r`。详见《Skill 101：可以自动更新的 Skill》的分层原则（CLI 装、Hook 定时机、SKILL.md 只描述能力）。
````

- [ ] **Step 2: Commit**

```bash
cd /Users/bytedance/CNKI-skill && git add cnki/README.md && \
git commit -m "docs(cnki): add README"
```

---

### Task 10: End-to-end eval, cleanup, install

**Files:**
- Delete: `/Users/bytedance/CNKI-skill/cnki/references/_spike-notes.md`
- Modify: none (install copies to `~/.codex/skills/`)

- [ ] **Step 1: Structural lint — every routed file exists & SKILL.md is lean**

```bash
cd /Users/bytedance/CNKI-skill/cnki && \
for f in search advanced-search paper-detail journal export selectors; do \
  test -f references/$f.md && echo "ok references/$f.md" || echo "MISSING references/$f.md"; done && \
echo "SKILL lines=$(wc -l < SKILL.md)"
```
Expected: six `ok` lines, no `MISSING`, `SKILL lines` < 100.

- [ ] **Step 2: Eval prompts (run in a Codex session with the skill installed)**

Install first: `cp -r /Users/bytedance/CNKI-skill/cnki ~/.codex/skills/cnki`. Then in Codex, run each prompt and confirm it triggers the `cnki` skill and routes to the right reference:

1. "在知网搜深度学习的论文" → search.md → numbered results
2. "第一篇的摘要和关键词" → paper-detail.md → abstract + keywords
3. "帮我筛 2020-2025 的 CSSCI 人工智能论文" → advanced-search.md → filtered results
4. "《计算机学报》是核心期刊吗，被哪些库收录" → journal.md → indexing list
5. "把前 5 篇导成 GB/T 7714 引用和一个 Markdown 表" → export.md → citations + table

Expected: all five trigger and produce the described output (pausing politely if CAPTCHA appears). Record any miss; if a prompt fails to trigger, tighten `SKILL.md` `description` and re-test.

- [ ] **Step 3: Remove the spike notes and commit**

```bash
cd /Users/bytedance/CNKI-skill && rm -f cnki/references/_spike-notes.md && \
git add -A && git commit -m "chore(cnki): remove spike notes; skill complete"
```

- [ ] **Step 4: Final install**

```bash
rm -rf ~/.codex/skills/cnki && cp -r /Users/bytedance/CNKI-skill/cnki ~/.codex/skills/cnki && \
echo "installed:" && ls ~/.codex/skills/cnki ~/.codex/skills/cnki/references
```
Expected: `SKILL.md README.md references/` and the six reference files.

---

## Self-Review

**Spec coverage:**
- Keyword search → Task 4 ✓ · Pagination/sort → Task 4 ✓ · Advanced search → Task 5 ✓ · Paper detail → Task 6 ✓ · Journal search → Task 7 ✓ · Journal indexing/impact → Task 7 ✓ · Export GB/T 7714 + Markdown → Task 8 ✓
- Backend = chrome plugin → Task 1 (runtime confirm) + SKILL.md driver section (Task 2) ✓
- Single-skill + progressive disclosure layout → Tasks 2–9 ✓ · shared selectors one file → Task 3 ✓
- CAPTCHA pause / login / tab management → SKILL.md (Task 2) + per-file checks ✓
- Update mechanism out of SKILL.md, in README → Task 9 ✓
- Non-goals (download, Zotero, .ris/.bib, toc, parallel) → not implemented ✓
- "先跑通再固化" + eval prompts → Task 1 + Task 10 ✓

**Placeholder scan:** JS snippets carry intentional fill-ins (`YOUR_KEYWORDS`, `ACTION`, `SORT`, `QUERY`, the advanced-search config block) — these are documented runtime parameters, not plan gaps; each is explained where it appears. No `TBD`/`TODO`.

**Type/name consistency:** result objects use the same field names across files (`title, href, exportId, authors, journal, date, citations, downloads`); export reuses `exportId`/`input.cbItem`/`#export-id`; sort id map (`FFD/PT/CF/DFR/ZH`) and source ids (`SCI/EI/hx/CSSCI/CSCD`) match `selectors.md`.
