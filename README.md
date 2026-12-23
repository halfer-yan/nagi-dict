# Nagi辞書 · 产品主页

离线优先的日语学习词典 App「Nagi辞書」的独立产品宣传与下载站。

- 线上地址：<https://halfer-yan.github.io/nagi-dict/>
- 仓库：<https://github.com/halfer-yan/nagi-dict>
- 安装包分发：GitHub Releases（当前 v1.6.48）

## 页面结构

```
index.html              产品主页（单页：Hero / 数据 / 功能 / 设计理念 / 数据来源 / 下载 / FAQ）
assets/style.css        样式（含深色模式与移动端适配）
assets/icon-512.png     App 图标（亦作 favicon）
assets/og.png           社交分享卡片图（1200×630）
```

纯静态页面，无构建步骤、无外部依赖，直接改 HTML / CSS 后推送即可。

## 日常更新

1. **发新版本**：先在 GitHub 建 Release 并上传 APK（例如 `v1.6.49` / `nagi-dict-v1.6.49.apk`）。
2. 更新 `index.html` 里的版本号、下载链接、大小、SHA-256（以及 JSON-LD 中的 `softwareVersion` / `downloadUrl`）。
3. `git add -A && git commit && git push`，GitHub Pages 会自动重新发布。

## 关联入口

「halfer 的工具箱」发布页通过 `data/meta.json` 的 `web_links` 将 Nagi辞書 卡片直接指向本主页：
<https://halfer-yan.github.io/my101projects66/>

## 本地预览

```bash
python3 -m http.server 8770
# 打开 http://127.0.0.1:8770/
```
