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
| Publication info / date | `.head-time` |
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
