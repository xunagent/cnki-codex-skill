> ⚠️ 运行时说明：本文件的 A/C 段（GB/T 7714 通过 `GetExport`）依赖在**页面内执行 `fetch`**，
> 即依赖 `tab.playwright.evaluate`。codex `openai-bundled/chrome` 插件可能不提供 `evaluate`。
> B 段（Markdown 表格）是纯数据拼装，**不依赖 evaluate**，始终可用。

# Export — GB/T 7714 citations + Markdown table

Two zero-dependency outputs. No files written, no Zotero.

## A. GB/T 7714 citation text (batch, from a results page)

`input.cbItem` value == detail `#export-id`. Call GetExport directly — no need to open detail pages.

若 `evaluate` 不可用：跳过 GetExport，改用 `paper-detail.md` 的 `detail` 题录对象，按 GB/T 7714 期刊文章格式手工拼接：`作者. 题名[J]. 期刊, 年份.`（信息不足时如实标注缺项）。

```javascript
async () => {
  const c=document.querySelector('#tcaptcha_transform_dy'); if(c&&c.getBoundingClientRect().top>=0) return {error:'captcha'};
  const checkboxes=document.querySelectorAll('.result-table-list tbody input.cbItem');
  if(checkboxes.length===0) return {error:'No results on page'};
  const indices=null; // or e.g. [0,2,4] for papers #1,#3,#5
  const cites=[];
  const errors=[];
  for(let i=0;i<checkboxes.length;i++){
    if(indices && !indices.includes(i)) continue;
    const resp=await fetch('https://kns.cnki.net/dm8/API/GetExport',{ method:'POST',
      headers:{'Content-Type':'application/x-www-form-urlencoded'},
      body:new URLSearchParams({ filename:checkboxes[i].value, displaymode:'GBTREFER', uniplatform:'NZKPT' }) });
    const data=await resp.json();
    if(data.code===1){ const m=data.data.find(x=>x.mode==='GBTREFER')||data.data[0]; cites.push((m?.value?.[0]||'').trim()); }
    else { errors.push({ index:i, msg:data.msg||'export_failed' }); }
  }
  return { count:cites.length, citations:cites, errors };
}
```

To export only some papers, set `indices` (0-based) before running. Print each citation as a numbered list, ready to paste.

## B. Markdown table (from already-extracted results)

No extra request — reuse the `results[]` from `search.md`/`advanced-search.md`:

| # | 标题 | 作者 | 期刊 | 日期 | 被引 | 下载 |
|---|---|---|---|---|---|---|
Build one row per result: `| {n} | {title} | {authors} | {journal} | {date} | {citations} | {downloads} |`.
Escape any `|` inside fields as `\|`.

## C. Single paper (on a detail page)

若 `evaluate` 不可用：跳过 GetExport，改用 `paper-detail.md` 的 `detail` 题录对象，按 GB/T 7714 期刊文章格式手工拼接：`作者. 题名[J]. 期刊, 年份.`（信息不足时如实标注缺项）。

Use `#export-id` as `filename` with the same GetExport call to get that paper's GB/T 7714 string.
