# Keyword search, pagination, sorting

Driver: navigate to `https://kns.cnki.net/kns8s/search`, then `tab.playwright.evaluate(FN)`.

## Keyword search (one evaluate, replace YOUR_KEYWORDS)

```javascript
async () => {
  const query = "YOUR_KEYWORDS";
  await new Promise((r, j) => { let n=0; const c=()=>{ if(document.querySelector('input.search-input')) r(); else if(++n>30) j('timeout'); else setTimeout(c,500);}; c(); });
  let cap = document.querySelector('#tcaptcha_transform_dy'); if (cap && cap.getBoundingClientRect().top>=0) return { error:'captcha' };
  const input = document.querySelector('input.search-input');
  if (!input) return { error: 'search_input_not_found' };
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
  const action="ACTION"; const pageLinks=document.querySelectorAll('.pages a'); const prev=document.querySelector('.countPageMark')?.innerText||'__none__';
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
