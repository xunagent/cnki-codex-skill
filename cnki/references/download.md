# Download — 自动下载 PDF / CAJ（官方按钮）

前置：先跑 `setup.md` 拿到 `downloadDir`；在论文详情页操作。优先 **PDF**，无则 **CAJ**（CAJ 需 CAJViewer 打开，需向用户说明）。`PlaywrightDownload` 不暴露文件路径，故下载后**扫描下载目录取最新文件**定位。

```js
async function downloadPaper(tab, downloadDir) {
  const fs = await import("node:fs/promises");
  const path = await import("node:path");

  // CAPTCHA 守门
  const capIframe = tab.playwright.locator('iframe#tcaptcha_iframe_dy, iframe[id*="tcaptcha"]');
  if (await capIframe.count() > 0 && await capIframe.first().isVisible()) return { error: "captcha" };

  // 记录下载前目录快照
  const before = new Set(await fs.readdir(downloadDir).catch(() => []));

  // 定位下载入口：优先 PDF，再 CAJ（文案随页面，count() 选存在者）
  const pdf = tab.playwright.getByText("PDF下载", { exact: false });
  const caj = tab.playwright.getByText("CAJ下载", { exact: false });
  let trigger = null, fmt = null;
  if (await pdf.count() > 0) { trigger = pdf.first(); fmt = "pdf"; }
  else if (await caj.count() > 0) { trigger = caj.first(); fmt = "caj"; }
  else {
    // 兜底：通用"下载"入口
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
