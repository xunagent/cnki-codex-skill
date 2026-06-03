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

Use `#export-id` as `filename` with the same GetExport call to get that paper's GB/T 7714 string.
