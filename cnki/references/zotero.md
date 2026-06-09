# Zotero — 题录入库（Tier1）+ 附件兜底（Tier2）

前置：`setup.md` 自检过 `ZOTERO_UP true`。题录由 `paper-detail.md` 的 `detail` 对象生成，**直接 POST 到本机 Connector 服务，不依赖 translator/扩展**。条目会进入 Zotero 当前选中的文库/分类（用户在 Zotero 里选好集合即可）。

## Tier 1 — 题录入库（必成，已真机验证 HTTP 201）

中文作者拆分：默认 `lastName = 姓（首字）`，`firstName = 名（其余）`；复姓取两字；英文名或单字用 Zotero 单字段 `name`。

```js
const COMPOUND = new Set(["欧阳","司马","上官","夏侯","诸葛","东方","皇甫","尉迟","公孙","慕容","长孙","宇文","司徒","鲜于","令狐","钟离","闾丘","澹台","太史","端木","百里","东郭","南宫","万俟","闻人"]);
async function saveToZotero(detail, sourceUrl) {
  const creators = (detail.authors || []).map(full => {
    const name = String(full).trim();
    if (/[A-Za-z]/.test(name) || name.length < 2) return { creatorType: "author", name }; // 英文名/单字
    const sLen = COMPOUND.has(name.slice(0, 2)) ? 2 : 1;
    return { creatorType: "author", lastName: name.slice(0, sLen), firstName: name.slice(sLen) };
  });
  const item = {
    itemType: "journalArticle",
    title: detail.title || "",
    creators,
    publicationTitle: detail.journal || "",
    date: detail.year || (String(detail.pubInfo || "").match(/\d{4}/) || [])[0] || "",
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
  2. 用 **Jasminum**：把文件拖入 Zotero，右键"抓取知网元数据"一并补全。
- 附件失败/跳过**绝不影响** Tier 1 已建好的题录。

> 可选自动附加（stretch）见实现计划 Task 8，需额外 spike，不在默认流程。
