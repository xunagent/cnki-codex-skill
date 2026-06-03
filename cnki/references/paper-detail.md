# Paper detail extraction

Driver: navigate to the paper `href` (from a search result; contains `kcms2/article/abstract`), then evaluate.

```javascript
() => {
  const c=document.querySelector('#tcaptcha_transform_dy'); if(c&&c.getBoundingClientRect().top>=0) return {error:'captcha'};
  const brief=document.querySelector('.brief'); if(!brief) return {error:'Paper detail section (.brief) not found'};
  const title=brief.querySelector('h1')?.innerText?.trim()?.replace(/\s*附视频\s*$/,'')?.replace(/\s*网络首发\s*$/,'')||'';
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
