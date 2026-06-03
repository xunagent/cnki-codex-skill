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
  const input=document.querySelector('input[placeholder*="检索词"]'); if(input){ input.value=query; input.dispatchEvent(new Event('input',{bubbles:true})); }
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
