# Paper detail — 题录 / 摘要提取（定位器版，无 evaluate）

驱动：导航到论文详情页 href（搜索结果里含 `kcms2/article/abstract`），用 Playwright 定位器读取。**不使用 `evaluate`**（codex chrome 插件不支持）。

```js
async function readPaperDetail(tab) {
  // 0) CAPTCHA：知网滑块激活时页面出现验证 iframe / 提示文案
  const capIframe = tab.playwright.locator('iframe#tcaptcha_iframe_dy, iframe[id*="tcaptcha"]');
  if (await capIframe.count() > 0 && await capIframe.first().isVisible()) {
    return { error: "captcha" };
  }
  // 1) 详情区
  const brief = tab.playwright.locator(".brief");
  if (await brief.count() === 0) return { error: "brief_not_found" };

  // 2) 标题（单元素读取 + 清洗尾巴）
  let title = (await brief.locator("h1").first().innerText({ timeoutMs: 8000 })) || "";
  title = title.replace(/\s*附视频\s*$/, "").replace(/\s*网络首发\s*$/, "").trim();

  // 3) 摘要 ← "读摘要"即此
  const absLoc = tab.playwright.locator(".abstract-text");
  const abstract = (await absLoc.count() > 0) ? (await absLoc.first().innerText().catch(() => "")).trim() : "";

  // 4) 作者 / 单位（各一次 allTextContents，作用域已限定，集合小）
  const authorRow = brief.locator("h3.author").first();
  const authors = (await authorRow.count() > 0)
    ? (await authorRow.locator("a").allTextContents()).map(s => s.replace(/\d+$/, "").trim()).filter(Boolean)
    : [];
  const affRow = brief.locator("h3.author").nth(1);
  const affiliations = (await brief.locator("h3.author").count() > 1)
    ? (await affRow.locator("a").allTextContents()).map(s => s.trim()).filter(Boolean)
    : [];

  // 5) 关键词 / 基金 / 分类号 / 期刊 / 出版信息 / 网络首发
  const kwLoc = tab.playwright.locator("p.keywords a");
  const keywords = (await kwLoc.count() > 0)
    ? (await kwLoc.allTextContents()).map(s => s.replace(/;$/, "").trim()).filter(Boolean)
    : [];
  const readText = async (sel) => {
    const l = tab.playwright.locator(sel);
    return (await l.count() > 0) ? (await l.first().innerText().catch(() => "")).trim() : "";
  };
  const fund = await readText("p.funds");
  const classification = await readText(".clc-code");
  const journal = await readText(".doc-top a");
  const pubInfo = await readText(".head-time");
  const isOnlineFirst = await brief.locator(".icon-shoufa").count() > 0;
  const year = (pubInfo.match(/(\d{4})/) || [])[1] || "";

  return { title, authors, affiliations, abstract, keywords, fund, classification, journal, pubInfo, year, isOnlineFirst };
}
const detail = await readPaperDetail(tab);
console.log(JSON.stringify(detail, null, 2));
```

展示：`## {title}`（`isOnlineFirst` 加 `[网络首发]`）、作者、`{journal} · {pubInfo}`、摘要、关键词（逗号连）、基金、分类号。

失败处理：
- `{error:'captcha'}` → 停下，提示用户在 Chrome 手动完成滑块后继续，**绝不自研破解**。
- `{error:'brief_not_found'}` → 页面可能仍在加载，`tab.reload()` 后重试一次再报错。
- 选择器失效 → 取一次 `await tab.playwright.domSnapshot()` 对照 `selectors.md` 重建定位器。
