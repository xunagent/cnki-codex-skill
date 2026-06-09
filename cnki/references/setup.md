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
