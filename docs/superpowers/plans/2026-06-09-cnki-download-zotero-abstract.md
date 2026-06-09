# CNKI 下载 · Zotero · 摘要 — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 给 `cnki` skill 增加「自动下载论文 / 题录入 Zotero / 读摘要」三项能力，并把提取层从不被 codex chrome 插件支持的 `evaluate` 迁到 `domSnapshot()` + Playwright 定位器。

**Architecture:** 4 个职责单一的 reference 文件（`setup` 自检装依赖、`paper-detail` 去 evaluate 读题录/摘要、`download` 点官方按钮下载、`zotero` 题录入库+附件兜底）+ `SKILL.md` 编排「收藏这篇论文」。题录入库走已真机验证的 `POST localhost:23119/connector/saveItems`，不依赖 translator/扩展。

**Tech Stack:** codex `openai-bundled/chrome` 插件（node_repl + 受限 Playwright，**无 `evaluate`**）、Zotero 桌面端 Connector 本地服务（`:23119`）、Node `fs`/`fetch`、curl。

---

## 计划相对 spec 的细化（请知晓）

1. **Tier 2 附件**：spec 设想「装了 Connector 就用附件 URL 让扩展带 session 抓」。真机 spike 表明我们的入库走 **Node 直接 POST `saveItems`**（非扩展点击），这条路 Zotero 不会代抓 URL；且本地 API 默认关闭（403）。因此 **Tier 2 默认 = 磁盘兜底**（下载到磁盘 + 提示拖入条目 / 用 Jasminum），真正的自动附加列为 **spike 门控的可选 stretch**（Task 8），不在关键路径。
2. **evaluate 可用性**：spec §1.1 依据插件文档断定 `evaluate` 不可用。计划用 **Task 0 在 codex 真机确认**；无论结论如何，新提取代码都只用插件文档明确支持的 API（更稳）。仅 `export.md` 的 GB/T 批量导出依赖页面内 `fetch`，其去留由 Task 0 决定（Task 7）。
3. **验证标注**：每个验证步骤标 **[AUTO 此处可跑]**（运行时无关的 HTTP/curl，本会话直接验）或 **[USER in codex]**（需 codex chrome + 已登录知网，由用户在 codex 里跑给定 snippet 比对预期）。

---

## 文件结构

| 文件 | 动作 | 职责 |
|---|---|---|
| `cnki/references/setup.md` | 新增 | 跨平台环境自检 + 引导安装 Zotero/Connector/Jasminum + 下载目录探测 |
| `cnki/references/paper-detail.md` | 重写 | 去 evaluate，用定位器读题录/摘要，产出结构化题录对象 |
| `cnki/references/download.md` | 新增 | 点知网官方下载按钮 → `waitForEvent('download')` → 扫描下载目录定位文件 |
| `cnki/references/zotero.md` | 新增 | Tier1 题录 `saveItems` 入库；Tier2 磁盘兜底（+可选自动附加） |
| `cnki/SKILL.md` | 改 | 描述/路由表/「收藏这篇论文」组合流程/写操作前置自检 |
| `cnki/README.md` | 改 | 能力与前置条件（双语），移除「不支持下载/Zotero」 |
| `cnki/references/export.md` | 改 | 顶部标注 evaluate 依赖；按 Task 0 结论保留或降级 GB/T 导出 |

---

## Task 0: 真机运行时探针（门控，不改文件）

**Files:** 无（记录结论，决定后续 Task 2/7 分支）

- [ ] **Step 1: [AUTO 此处可跑] 确认 Zotero 入库链路（已在设计期验过，复跑留痕）**

Run:
```bash
curl -s -m5 http://127.0.0.1:23119/connector/ping
```
Expected: `<!DOCTYPE html><html><body>Zotero is running</body></html>`

若不通：先 `open -a Zotero`（macOS）/ 启动 Zotero，再复跑。

- [ ] **Step 2: [USER in codex] 确认 `tab.playwright.evaluate` 是否可用**

在 codex 里（已 bootstrap chrome 运行时、`tab` 已就绪）跑：
```js
try {
  const r = await tab.playwright.evaluate(() => 1 + 1);
  console.log("EVALUATE_AVAILABLE", r);
} catch (e) {
  console.log("EVALUATE_UNAVAILABLE", String(e).slice(0, 120));
}
```
Expected：打印 `EVALUATE_UNAVAILABLE ...`（依据插件文档的预期）。若打印 `EVALUATE_AVAILABLE 2`，记下——Task 7 可保留 `export.md` 的 GetExport 路径。

- [ ] **Step 3: 记录结论**

把两步结果记到本会话（无需提交）。下游：Task 2 的提取实现**与本结论无关**（始终用定位器）；Task 7 的 export 去留**取决于**本结论。

---

## Task 1: setup.md — 环境自检 & 引导安装（跨平台）

**Files:**
- Create: `cnki/references/setup.md`

- [ ] **Step 1: 写文件**

写入以下内容到 `cnki/references/setup.md`：

````markdown
# Setup — 环境自检 & 引导安装（跨平台）

任何**下载/入库**操作前先跑本自检。Zotero 桌面端必需；Connector、Jasminum 可选。

## 1. Zotero 桌面端（必需）

node_repl 内检测：
```js
let zoteroUp = false;
try {
  const r = await fetch("http://127.0.0.1:23119/connector/ping");
  zoteroUp = (await r.text()).includes("Zotero is running");
} catch {}
console.log("ZOTERO_UP", zoteroUp);
```

`zoteroUp === false` 时按平台引导（"帮装"=开页面/给命令/装后复检；运行安装包与授权仍需用户手动）：
- **macOS**：优先 `brew install --cask zotero`；无 Homebrew 则开下载页 `https://www.zotero.org/download/` 让用户取 dmg。装完让用户启动 Zotero。
- **Windows**：开 `https://www.zotero.org/download/` 取 64-bit 安装包，用户运行后启动 Zotero。
- 启动后复跑上面的 ping，直到 `ZOTERO_UP true`。

## 2. Zotero Connector 扩展（可选，提升附件成功率）

无法编程探测扩展是否安装；若用户想要自动附件能力，引导其安装：开 `https://www.zotero.org/download/connectors` 或 Chrome 应用商店，点"添加至 Chrome"。缺失**不阻塞**题录入库。

## 3. Jasminum 茉莉花（可选，附件/元数据兜底）

引导从 `https://github.com/l0o0/jasminum/releases` 下最新 `.xpi`，Zotero → 工具 → 插件 → 齿轮 → 从文件安装。用于把下载好的 CAJ/PDF 右键"抓取知网元数据"。

## 4. 下载目录探测（download.md 用来定位刚下的文件）

```js
const os = await import("node:os");
const path = await import("node:path");
const downloadDir = path.join(os.homedir(), "Downloads"); // macOS / Windows 默认
console.log("DOWNLOAD_DIR", downloadDir);
```
Windows 同为 `%USERPROFILE%\Downloads`（`os.homedir()` 已跨平台）。若用户自定义了 Chrome 下载目录，让用户告知绝对路径并覆盖 `downloadDir`。
````

- [ ] **Step 2: [AUTO 此处可跑] 验证 ping 段可用**

Run:
```bash
curl -s -m5 http://127.0.0.1:23119/connector/ping
```
Expected: 含 `Zotero is running`（Zotero 已在本机运行）。

- [ ] **Step 3: Commit**

```bash
git add cnki/references/setup.md
git commit -m "feat(cnki): add cross-platform setup & install-guidance reference"
```

---

## Task 2: paper-detail.md — 去 evaluate 读题录/摘要（重写）

**Files:**
- Modify (整体重写): `cnki/references/paper-detail.md`

- [ ] **Step 1: 重写文件**

用以下内容**整体替换** `cnki/references/paper-detail.md`（只用插件支持的定位器；尽量减少跨边界调用：标题/摘要/期刊用单次 `innerText()`，作者/关键词用单次 `allTextContents()`）：

````markdown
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

  // 3) 摘要 ← “读摘要”即此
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
  const year = (pubInfo.match(/(\d{4})/) || [])[1] || (await readText(".head-time")).match?.(/\d{4}/)?.[0] || "";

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
````

- [ ] **Step 2: [USER in codex] 真机验证**

在 codex 里导航到任一知网论文详情页（`kcms2/article/abstract`），粘贴上面的 `readPaperDetail` 块运行。
Expected：打印的 JSON 里 `title` 非空、`abstract` 非空。若 `abstract` 为空但页面有摘要 → 取 `domSnapshot()` 核对 `.abstract-text` 选择器并在 `selectors.md` 同步修正后重试。

- [ ] **Step 3: Commit**

```bash
git add cnki/references/paper-detail.md
git commit -m "refactor(cnki): rewrite paper-detail extraction off evaluate (locators)"
```

---

## Task 3: download.md — 自动下载 PDF/CAJ

**Files:**
- Create: `cnki/references/download.md`

- [ ] **Step 1: 写文件**

写入 `cnki/references/download.md`：

````markdown
# Download — 自动下载 PDF / CAJ（官方按钮）

前置：先跑 `setup.md` 拿到 `downloadDir`；在论文详情页操作。优先 **PDF**，无则 **CAJ**（CAJ 需 CAJViewer 打开，需向用户说明）。`PlaywrightDownload` 不暴露文件路径，故下载后**扫描下载目录取最新文件**定位。

```js
async function downloadPaper(tab, downloadDir) {
  const fs = await import("node:fs/promises");
  const path = await import("node:path");

  // CAPTCHA 守门
  const capIframe = tab.playwright.locator('iframe#tcaptcha_iframe_dy, iframe[id*="tcaptcha"]');
  if (await capIframe.count() > 0 && await capIframe.first().isVisible()) return { error: "captcha" };

  // 记录下载前目录快照（按 mtime）
  const before = new Set(await fs.readdir(downloadDir).catch(() => []));

  // 定位下载入口：优先 PDF，再 CAJ（文案随页面，count() 选存在者）
  const pdf = tab.playwright.getByText("PDF下载", { exact: false });
  const caj = tab.playwright.getByText("CAJ下载", { exact: false });
  let trigger = null, fmt = null;
  if (await pdf.count() > 0) { trigger = pdf.first(); fmt = "pdf"; }
  else if (await caj.count() > 0) { trigger = caj.first(); fmt = "caj"; }
  else {
    // 兜底：通用“下载”入口
    const dl = tab.playwright.getByText("下载", { exact: false });
    if (await dl.count() === 0) return { error: "no_download_button" };
    trigger = dl.first(); fmt = "unknown";
  }

  // 触发下载并等待事件
  let downloaded = false;
  try {
    const ev = tab.playwright.waitForEvent("download", { timeoutMs: 20000 });
    await trigger.click({ timeoutMs: 8000 });
    await ev; downloaded = true;
  } catch (e) {
    // 可能是未登录/无权限弹层，或事件未触发
  }

  // 扫描新增文件（排除 .crdownload 临时文件）
  let newFile = null;
  for (let i = 0; i < 10 && !newFile; i++) {
    const now = await fs.readdir(downloadDir).catch(() => []);
    const added = now.filter(f => !before.has(f) && !f.endsWith(".crdownload"));
    if (added.length) {
      // 取 mtime 最新
      const stats = await Promise.all(added.map(async f => ({ f, m: (await fs.stat(path.join(downloadDir, f))).mtimeMs })));
      stats.sort((a, b) => b.m - a.m);
      newFile = path.join(downloadDir, stats[0].f);
    } else { await tab.playwright.waitForTimeout(1000); }
  }

  if (!newFile) {
    return { error: downloaded ? "file_not_found_after_download" : "download_not_triggered", hint: "可能未登录/无下载权限/验证码" };
  }
  return { ok: true, format: fmt, filePath: newFile };
}
```

失败分类，显式交回用户（不静默）：
- `captcha` → 提示手动过滑块。
- `no_download_button` / `download_not_triggered` → 多为未登录或该账号无该文献下载权限；提示登录知网或换有权限账号。
- `file_not_found_after_download` → 下载可能被浏览器拦截或目录不对；让用户确认 Chrome 下载目录并覆盖 `downloadDir`。
- `format:"caj"` → 告知文件为 CAJ，需 CAJViewer 打开。
````

- [ ] **Step 2: [USER in codex] 真机验证（需有下载权限账号）**

详情页跑 `downloadPaper(tab, downloadDir)`。
Expected：返回 `{ok:true, format:"pdf"|"caj", filePath:"/.../Downloads/xxx"}`，且该文件确实存在。无权限账号预期返回上面某个 error——属正常分类，不算失败。

- [ ] **Step 3: Commit**

```bash
git add cnki/references/download.md
git commit -m "feat(cnki): add official-button PDF/CAJ download reference"
```

---

## Task 4: zotero.md — 题录入库（Tier1 必成）+ 磁盘兜底（Tier2）

**Files:**
- Create: `cnki/references/zotero.md`

- [ ] **Step 1: 写文件**

写入 `cnki/references/zotero.md`：

````markdown
# Zotero — 题录入库（Tier1）+ 附件兜底（Tier2）

前置：`setup.md` 自检过 `ZOTERO_UP true`。题录由 `paper-detail.md` 的 `detail` 对象生成，**直接 POST 到本机 Connector 服务，不依赖 translator/扩展**。条目会进入 Zotero 当前选中的文库/分类（用户在 Zotero 里选好集合即可）。

## Tier 1 — 题录入库（必成，已真机验证 HTTP 201）

中文作者拆分：`lastName = 姓（首字）`，`firstName = 名（其余）`。

```js
async function saveToZotero(detail, sourceUrl) {
  const creators = (detail.authors || []).map(full => {
    const name = String(full).trim();
    return { creatorType: "author", lastName: name.slice(0, 1), firstName: name.slice(1) };
  });
  const item = {
    itemType: "journalArticle",
    title: detail.title || "",
    creators,
    publicationTitle: detail.journal || "",
    date: detail.year || detail.pubInfo || "",
    abstractNote: detail.abstract || "",
    tags: (detail.keywords || []).map(k => ({ tag: k })),
    extra: [
      detail.fund ? `基金: ${detail.fund}` : "",
      detail.classification ? `分类号: ${detail.classification}` : "",
    ].filter(Boolean).join("\n"),
    url: sourceUrl || "",
  };
  const body = {
    sessionID: "cnki-skill-" + (detail.title || "item").replace(/\W+/g, "").slice(0, 24) + "-" + (detail.year || ""),
    uri: sourceUrl || "https://kns.cnki.net/",
    items: [item],
  };
  const resp = await fetch("http://127.0.0.1:23119/connector/saveItems", {
    method: "POST",
    headers: { "Content-Type": "application/json", "X-Zotero-Connector-API-Version": "3" },
    body: JSON.stringify(body),
  });
  return { status: resp.status, ok: resp.status === 201, sessionID: body.sessionID };
}
```
`status === 201` 即入库成功。失败（非 201）→ 多为 Zotero 未运行；回到 `setup.md` 重启 Zotero。

## Tier 2 — 附件（默认磁盘兜底）

`download.md` 已把 PDF/CAJ 下到 `filePath`。默认**不自动附加**（Connector 协议下 Node 直 POST 无法可靠代抓本地文件；本地 API 默认关闭）。处理：
- 告知用户文件路径，并提示二选一：
  1. 把文件**拖到刚建好的 Zotero 条目**上作为附件；
  2. 用 **Jasminum**：把文件拖入 Zotero，右键“抓取知网元数据”一并补全。
- 附件失败/跳过**绝不影响** Tier 1 已建好的题录。

> 可选自动附加（stretch）见 plan Task 8，需额外 spike，不在默认流程。
````

- [ ] **Step 2: [AUTO 此处可跑] 用样例 detail 真机验证入库**

Run（模拟 `saveToZotero` 的 HTTP 行为，运行时无关）：
```bash
curl -s -m15 -w "\n[%{http_code}]\n" -X POST http://127.0.0.1:23119/connector/saveItems \
 -H "Content-Type: application/json" -H "X-Zotero-Connector-API-Version: 3" \
 --data '{"sessionID":"cnki-skill-task4-verify","uri":"https://kns.cnki.net/x","items":[{"itemType":"journalArticle","title":"【CNKI-skill Task4 验证】可删除","creators":[{"creatorType":"author","lastName":"李","firstName":"四"}],"publicationTitle":"测试","date":"2026","abstractNote":"task4","tags":[{"tag":"cnki-skill-spike"}]}]}'
```
Expected: `[201]`。可选复核：
```bash
sqlite3 "file:$HOME/Zotero/zotero.sqlite?immutable=1" "SELECT COUNT(*) FROM tags WHERE name='cnki-skill-spike';"
```
Expected: ≥ 1。

- [ ] **Step 3: Commit**

```bash
git add cnki/references/zotero.md
git commit -m "feat(cnki): add Zotero saveItems ingestion + disk-fallback attachment"
```

---

## Task 5: SKILL.md — 路由 / 描述 / 组合流程

**Files:**
- Modify: `cnki/SKILL.md`

- [ ] **Step 1: 改 frontmatter description**

把第 3 行 `description:` 末尾的 `Does NOT download PDFs and does NOT bypass CAPTCHA.` 改为：
`Can also download a paper's PDF/CAJ, save its record into Zotero, and read its abstract. Does NOT bypass CAPTCHA.`
并在能力枚举里加入 `download (PDF/CAJ), Zotero ingestion, abstract`。

- [ ] **Step 2: 路由表新增三行**

在 SKILL.md 的 Routing 表（`| User intent | Read |`）中追加：
```markdown
| Download a paper's PDF/CAJ | `references/download.md` |
| Save a paper into Zotero | `references/zotero.md` |
| Check/install Zotero · Connector · Jasminum, or before any download/save | `references/setup.md` |
```
（"读摘要"继续走已存在的 `references/paper-detail.md` 行，无需新增。）

- [ ] **Step 3: 加「收藏这篇论文」组合流程小节**

在 Routing 表后插入：
````markdown
## 组合流程：「收藏这篇论文」

对某篇论文一键收藏，按序执行；任一子步骤亦可单独调用：
1. `setup.md` 自检（Zotero 必需；缺则引导安装）。**任何下载/入库前都先自检。**
2. `paper-detail.md` 读题录 + 摘要（得到 `detail`）。
3. `download.md` 下载 PDF/CAJ（得到 `filePath`，best-effort）。
4. `zotero.md` Tier1 题录入库（必成）。
5. `zotero.md` Tier2 附件（磁盘兜底；失败不阻塞）。

验证码、未登录、无下载权限：按各 reference 的失败分类显式提示用户，绝不自研破解。
````

- [ ] **Step 4: [AUTO 此处可跑] 一致性校验**

Run:
```bash
grep -c "references/setup.md\|references/download.md\|references/zotero.md" cnki/SKILL.md
```
Expected: ≥ `3`。并确认 description 不再含 "Does NOT download"：
```bash
grep -c "Does NOT download" cnki/SKILL.md
```
Expected: `0`。

- [ ] **Step 5: Commit**

```bash
git add cnki/SKILL.md
git commit -m "feat(cnki): route download/zotero/setup and add 收藏这篇论文 flow"
```

---

## Task 6: README.md — 能力与前置条件（双语）

**Files:**
- Modify: `cnki/README.md`

- [ ] **Step 1: 改英文段**

- "Operate CNKI ... and citation export ..." 一句末尾加：`, plus PDF/CAJ download, Zotero ingestion, and abstract reading`。
- "When to use" 列表加：`- Download a paper's PDF/CAJ` 和 `- Save a paper's record into Zotero`。
- "Prerequisites" 第 3 条 `Not supported: PDF/CAJ download, ...` 改为：`PDF/CAJ download and Zotero ingestion are supported; CAPTCHA is never auto-solved (it pauses for manual solving).` 并新增一条：`For download/Zotero: Zotero desktop must be running (the skill checks and guides install); the Zotero Connector and Jasminum add-on are optional and improve attachment handling.`

- [ ] **Step 2: 改中文段（对称修改）**

- "让 Codex ... 导出引用 ..." 末尾加：`，并支持下载 PDF/CAJ、题录入 Zotero、读取摘要`。
- "何时使用" 加：`- 下载某篇论文的 PDF/CAJ` 和 `- 把某篇论文题录存进 Zotero`。
- "前置条件" 第 3 条 `不支持：PDF/CAJ 下载...` 改为：`支持 PDF/CAJ 下载与题录入 Zotero；不自动过验证码（遇验证码暂停请你手动完成）。` 新增一条：`下载/入库需 Zotero 桌面端在运行（skill 会自检并在缺失时引导安装）；Zotero Connector 与 Jasminum 插件可选，用于改善附件处理。`

- [ ] **Step 3: [AUTO 此处可跑] 校验**

Run:
```bash
grep -c "不支持：PDF/CAJ 下载\|Not supported: PDF/CAJ download" cnki/README.md
```
Expected: `0`。
```bash
grep -c "Zotero" cnki/README.md
```
Expected: ≥ `2`（中英各至少一处）。

- [ ] **Step 4: Commit**

```bash
git add cnki/README.md
git commit -m "docs(cnki): document download/Zotero/abstract capabilities (bilingual)"
```

---

## Task 7: export.md — 按 Task 0 结论对齐 evaluate 依赖

**Files:**
- Modify: `cnki/references/export.md`

- [ ] **Step 1: 顶部加依赖标注（两种结论都加）**

在 `export.md` 文件最上方插入：
```markdown
> ⚠️ 运行时说明：本文件的 A/C 段（GB/T 7714 通过 `GetExport`）依赖在**页面内执行 `fetch`**，
> 即依赖 `tab.playwright.evaluate`。codex `openai-bundled/chrome` 插件可能不提供 `evaluate`
> （见 Task 0 结论）。B 段（Markdown 表格）是纯数据拼装，**不依赖 evaluate**，始终可用。
```

- [ ] **Step 2: 若 Task 0 = EVALUATE_UNAVAILABLE，则降级 A/C 段**

在 A 段与 C 段各自开头加：
```markdown
若 `evaluate` 不可用：跳过 GetExport，改用 `paper-detail.md` 的 `detail` 题录对象，
按 GB/T 7714 期刊文章格式手工拼接：`作者. 题名[J]. 期刊, 年份.`（信息不足时如实标注缺项）。
```
若 Task 0 = EVALUATE_AVAILABLE：保留原 A/C 段不动，仅保留 Step 1 的标注。

- [ ] **Step 3: [AUTO 此处可跑] 校验**

Run:
```bash
grep -c "不依赖 evaluate\|依赖 .tab.playwright.evaluate." cnki/references/export.md
```
Expected: ≥ `1`。

- [ ] **Step 4: Commit**

```bash
git add cnki/references/export.md
git commit -m "docs(cnki): note evaluate dependency in export, add no-evaluate fallback"
```

---

## Task 8 (可选 stretch): 自动附加附件 spike

**Files:** 无（先 spike，通过再决定是否落 `zotero.md`）

- [ ] **Step 1: spike 候选 A — 复制 connector 附件协议**

研究 `/connector/saveAttachment`（或 `saveStandaloneAttachment`/`saveSingleFile`）：以 `saveItems` 返回的 `sessionID` 为关联，POST 文件二进制 + `X-Metadata` 头。用真实 PDF 试，Zotero 条目下出现附件即通过。

- [ ] **Step 2: spike 候选 B — 本地 API**

引导用户在 Zotero 设置里开启 Local API（默认关闭，spike 期实测 403），通过 `:23119/api` 创建条目并上传附件。仅当用户愿意开启时可行。

- [ ] **Step 3: 决策**

任一候选稳定通过 → 在 `zotero.md` Tier2 增加"自动附加（需 X 前置）"分支，磁盘兜底仍为默认。都不稳 → 保持磁盘兜底，关闭本 Task。

---

## Self-Review（已执行）

- **Spec 覆盖**：①下载→Task3；②入 Zotero→Task4(Tier1);③读摘要→Task2(摘要)；去 evaluate→Task2/Task0/Task7；跨平台自检装依赖→Task1；编排「收藏这篇论文」→Task5；文档→Task6。spec §4 各组件均有对应 Task。
- **Placeholder 扫描**：无 TBD/TODO；每个代码步骤含完整代码；验证含具体命令与预期。
- **类型一致**：`detail` 对象字段（title/authors/abstract/keywords/journal/year/pubInfo/fund/classification/isOnlineFirst）在 Task2 产出、Task4 消费，命名一致；`downloadDir`(Task1)→Task3 一致；`filePath`(Task3)→Task4 Tier2 一致；`saveItems` 头/体与 Task0 spike 一致。
- **细化披露**：Tier2 默认磁盘兜底、evaluate 由 Task0 门控——已在顶部「相对 spec 的细化」声明。
