# CNKI skill 扩展设计：自动下载 · 入 Zotero · 读摘要

- 日期：2026-06-09
- 状态：设计已与用户确认架构，待用户复审本文档
- 适用 skill：`cnki/`（运行于 codex `openai-bundled/chrome` 插件）

## 1. 背景与问题

现有 `cnki` skill 已能搜索、读期刊、导出 GB/T 7714 引用，但 README/SKILL.md 明确声明 **不下载 PDF、不接 Zotero**。用户要求补三件事：

1. 打开知网页面正常展示，并**自动下载论文**；
2. 论文**放进 Zotero**；
3. **读取论文摘要**。

### 1.1 关键约束（本次设计的根因发现）

skill 实际运行在 codex 的 `openai-bundled/chrome` 插件之上，其 Playwright 子集 **不提供 `tab.playwright.evaluate`**（插件 SKILL.md 明确："you do not have access to `evaluate`"）。而现有 `references/paper-detail.md` 与 `references/export.md` 的提取/导出**全部依赖 `evaluate` + 页面内 `fetch`**。

→ 结论：连"读摘要"这种既有功能在当前运行环境下都跑不通。本次改造必须把提取层从 `evaluate` 迁移到插件真正支持的 `domSnapshot()` + Playwright 作用域定位器（`innerText()`/`getAttribute()` 等单元素读取）。

### 1.2 生态调研结论

中文科研圈的 CNKI→Zotero 已有成熟方案，无人手写抓取：

- **Zotero Connector + 知网 translator**：知网页面点扩展"保存到 Zotero"，由维护中的 CNKI translator 抓题录 +（尽力）抓附件。
- **Jasminum（茉莉花）**：把下载好的 CAJ/PDF 拖进 Zotero，右键"抓取知网元数据"补全题录、被引数、核心期刊标记、章节书签。参考：`https://github.com/l0o0/jasminum`。

行业共识难点：**附件（PDF/CAJ）自动下载是最易失败的一环**，知网反爬强，连官方 translator 也常只拿到题录、拿不到附件。因此本设计将附件定位为"尽力而为 + 磁盘兜底"，绝不阻塞题录入库。

## 2. 前提与环境约定

- **四者同机**：codex 驱动的 Chrome、Zotero 桌面端、（可选）Connector 扩展、skill 本身在同一台机器。Connector 经 `localhost:23119` 与本机 Zotero 通信，这是唯一可联动方式。用户已确认同机使用。
- **跨平台**：Windows 与 macOS 均需支持；平台差异（安装方式、默认下载目录）隔离在 `setup.md`。
- **用户已登录知网**：下载/详情需要会话；未登录时按既有约定提示用户登录。
- **验证码**：一律停下提示用户手动完成，绝不自研破解。

### 2.1 已验证的事实（真机 spike，2026-06-09）

- Zotero 9.0.4 经 `brew install --cask zotero` 安装、启动后 `GET http://127.0.0.1:23119/connector/ping` 返回 `Zotero is running`。
- 手工拼 `journalArticle` 题录 `POST http://127.0.0.1:23119/connector/saveItems`（headers：`Content-Type: application/json`、`X-Zotero-Connector-API-Version: 3`，body：`{sessionID, uri, items:[...]}`）→ **HTTP 201**，条目落库（标签验证通过）。
- 即：**题录可由 skill 自建并直接入库，完全不依赖 translator/扩展**。这是入库主路径的事实基础。

## 3. 架构

4 个可独立测试的组件 + SKILL.md 编排层；提取层彻底告别 `evaluate`。

```
cnki/SKILL.md                 路由 + 组合流程「收藏这篇论文」
cnki/references/setup.md      环境自检 & 引导安装（跨平台）
cnki/references/paper-detail.md  读元数据/摘要（Playwright 定位器版，重写）
cnki/references/download.md   点知网官方按钮下载 PDF/CAJ
cnki/references/zotero.md     题录入库 + 附件（分级降级）
```

每个组件职责单一、接口清晰：
- `paper-detail.md` 产出一个**结构化题录对象**，是 `zotero.md` 与"读摘要"的共同上游。
- `download.md` 产出一个**本地文件路径**（或一个失败原因枚举）。
- `zotero.md` 消费题录对象（必做）与文件路径（尽力），不反向依赖其它组件。
- `setup.md` 是所有写操作前的守门人。

## 4. 组件详细设计

### 4.1 setup.md — 环境自检 & 引导安装

**检测（node_repl 内执行）：**
- Zotero 桌面端：`fetch('http://127.0.0.1:23119/connector/ping')` 通 = 就绪。
- Connector 扩展（可选）：用于提升附件成功率；缺失不阻塞入库。
- Jasminum（可选）：附件/元数据兜底。

**引导安装（"帮装"的诚实边界 = 开到正确页面 + 给对应平台命令 + 装后复检；运行安装包/授权仍需用户手动）：**
- Zotero 桌面端缺失：
  - macOS：`brew install --cask zotero`（无 brew 则给 dmg 下载页）。
  - Windows：开官网下载页取 exe。
  - 装完引导启动，再复检 ping。
- Connector 缺失：开 Chrome 应用商店 Zotero Connector 页，让用户点"添加至 Chrome"。
- Jasminum 缺失：引导从 GitHub releases 下 `.xpi`，Zotero → 工具 → 插件 → 从文件安装。

**默认下载目录探测（跨平台）：** macOS `~/Downloads`、Windows `%USERPROFILE%\Downloads`；允许 skill 指定独立目录以便定位刚下的文件。

### 4.2 paper-detail.md — 读元数据/摘要（重写，去 evaluate）

输入：论文详情页 URL（搜索结果的 `kcms2/article/abstract` href）。
做法：导航 → `domSnapshot()` 取一次结构 → 作用域定位器单元素读取：
- 标题：`.brief h1` 的 `innerText()`（清洗"附视频/网络首发"尾巴）。
- 作者/单位：`h3.author` 内 `a` 的文本（注意 strict mode，必要时 `count()` 后按容器作用域读取，避免逐元素 `all()`+`getAttribute` 的高成本反模式）。
- 摘要：`.abstract-text` 的 `innerText()` ← **"读摘要"即此**。
- 关键词：`p.keywords a`；基金：`p.funds`；分类号：`.clc-code`；期刊：`.doc-top a`；出版信息：`.head-time`；网络首发标记：`.icon-shoufa`。

选择器以现有 `selectors.md` 为准，失效时刷新 `domSnapshot()` 重建定位器。
产出：结构化题录对象（title/authors/affiliations/abstract/keywords/fund/classification/journal/pubInfo/year/isOnlineFirst …），供入库与展示复用。

CAPTCHA 检测：定位到验证码容器即返回 `{error:'captcha'}` 语义并停下。

### 4.3 download.md — 自动下载 PDF/CAJ

输入：详情页（或已知论文）。
做法：
1. 详情页定位官方"下载"入口；优先 **PDF**，无 PDF 则 **CAJ**（CAJ 需 CAJViewer 打开，向用户说明）。
2. `const dl = await tab.playwright.waitForEvent('download', {timeoutMs})`，在此之前触发下载按钮点击。
3. 文件落入下载目录；记录绝对路径，回传给编排层/`zotero.md`。

失败分类（清晰交回用户，不静默）：
- 未登录 → 提示登录知网。
- 无下载权限/无附件 → 说明该文献当前账号不可下载。
- 验证码 → 停下提示手动完成。
- 仅有 CAJ → 告知格式与查看器需求。

### 4.4 zotero.md — 入库（分级，优雅降级）

**Tier 1 — 题录入库（必成，已 spike 验证）：**
- 用 4.2 的题录对象映射成 Zotero `journalArticle`（`itemType/title/creators/publicationTitle/date/abstractNote/tags/…`；中文作者按 `lastName=姓, firstName=名` 拆分）。
- `POST http://127.0.0.1:23119/connector/saveItems`，headers `Content-Type: application/json` + `X-Zotero-Connector-API-Version: 3`，body `{sessionID, uri, items:[item]}`。201 即成功。
- `sessionID` 每次用稳定且唯一的字符串；同 session 复用以支持后续附件关联。

**Tier 2 — 附件（尽力而为）：**
- 装了 Connector：用 saveItems 的 attachment（`{title, mimeType, url}`）让扩展带浏览器 session 抓 CNKI 下载 URL。
- 未装 Connector：把 4.3 下好的本地文件留在磁盘，明确提示用户「拖进该 Zotero 条目 / 用 Jasminum 右键『抓取知网元数据』」。
- 附件失败**不影响** Tier 1 已建好的题录。

### 4.5 SKILL.md — 路由与组合

- 更新 frontmatter `description`：移除"不下载/不接 Zotero"措辞，加入下载、Zotero、摘要能力。
- 路由表新增：自动下载 → `download.md`；入 Zotero → `zotero.md`；环境自检/装依赖 → `setup.md`；读摘要继续走 `paper-detail.md`。
- 组合流程「收藏这篇论文」：`setup 自检 → 读元数据/摘要 → 下载 → Tier1 入库 → Tier2 附件`；各子步骤亦可单独调用。
- 写操作前置：任何入库/下载前先跑 `setup.md` 自检。

## 5. 错误处理与降级哲学（贯穿全 skill）

- 验证码：永不自动解，停下交回用户。
- 附件：永远"尽力而为 + 磁盘兜底"，不阻塞题录。
- 登录/权限失败：分类显式提示，不静默吞掉。
- 跨平台差异：集中在 `setup.md`，其余组件平台无关。
- 节奏：不快速连续导航，避免触发反爬/验证码。

## 6. 验证计划

- **已完成**：saveItems 真机 spike（见 2.1）。
- **待实现期验证**（需真实登录知网 + 同机 Zotero）：
  1. `paper-detail.md` 重写后在真实详情页取到摘要/题录（去 evaluate）。
  2. `download.md` 在有下载权限账号上真机下到 PDF/CAJ。
  3. 端到端「收藏这篇论文」：题录入库 + 附件（装/不装 Connector 两条路径）。
  4. Windows 路径分支（下载目录、安装引导）走查。

## 7. 不做（YAGNI）

- 不自研验证码破解、不绕反爬、不绕权限。
- 不自建完整 translator；题录字段够用即可，深度元数据交给 Jasminum。
- 不做批量爬库、不做跨机远程 Zotero。

## 8. 受影响文件

- 改：`cnki/SKILL.md`（路由/描述/组合流程）、`cnki/references/paper-detail.md`（去 evaluate 重写）、`cnki/references/export.md`（去 evaluate 重写或标注与新路径关系）、`cnki/README.md`（能力描述、前置条件）。
- 增：`cnki/references/setup.md`、`cnki/references/download.md`、`cnki/references/zotero.md`。
- 参考：`cnki/references/selectors.md`（选择器对齐）。
