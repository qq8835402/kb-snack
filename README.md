# KB-Snack v1.2

纯前端、零构建、离线可用的壶铃微训练 PWA。记录、配置和计时器状态只保存在设备浏览器的 `localStorage` 中。

v1.2 默认启用每日 6 组科学处方，提供 7 套离线动态 SVG 动作示范、握力熔断保护、自由训练模式及真人视频教学抽屉。旧版 `kb-snack-v1` 本地记录和 JSON 备份保持兼容。

## 本地与局域网启动

在本目录运行：

```powershell
python -m http.server 8080 --bind 0.0.0.0
```

电脑预览：`http://localhost:8080/`。

同一 Wi-Fi 下，在 PowerShell 用 `ipconfig` 查找电脑的 IPv4 地址，然后在 iPhone / iPad Safari 打开 `http://电脑IPv4:8080/`。注意：Service Worker 和 PWA 离线安装通常要求 HTTPS；`localhost` 是例外，但局域网 HTTP 地址不是。正式设备安装建议部署到 GitHub Pages 或 Cloudflare Pages（均自动提供 HTTPS）。

## 添加到 iPhone / iPad 主屏幕

1. 用 Safari 打开 HTTPS 部署地址。
2. 点击“分享”图标。
3. 选择“添加到主屏幕”，确认名称为 KB-Snack。
4. 首次联网打开一次，资源缓存完成后即可离线全屏使用。

## 数据与隐私

- 所有数据仅保存在当前浏览器；清理 Safari 网站数据会删除记录。
- “备份 JSON”可下载完整状态；“恢复 JSON”在人工确认后覆盖本机现有状态。
- “导出今日 Markdown”会尝试复制到剪贴板，并同时下载 `.md` 文件。

## 文件结构

- `index.html`：响应式界面与内联样式
- `app.js`：动作库、推荐算法、持久化、导出与计时器
- `manifest.json`：PWA 元数据
- `sw.js`：离线缓存
- `icon.svg`：可缩放内联 SVG 应用图标

## 算法说明

握力分数按过去 120 分钟线性衰减：每条记录贡献 `grip_load × (1 - 已过去分钟 / 120)`。黄灯（3–4）或红灯（≥5），以及上一组握力为 3 时，只推荐握力为 1 的动作；随后优先排除与上一组相同的目标肌群。今日任何一组标记为 `RIR ≤2` 后，后续默认次数按 80% 向下取整。
