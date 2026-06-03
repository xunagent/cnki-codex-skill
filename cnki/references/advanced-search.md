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
