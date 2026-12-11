# AI 视频广告 · 策展放映厅

静态广告视频对比与评审页面，包含 15 组、30 个视频。

网站：https://darknessc.github.io/video-review-lab/

## 本地预览

在此目录运行 `python3 -m http.server 8765`，访问 `http://localhost:8765`。

## 更新网站

修改 `index.html` 或替换同目录中的 MP4 文件，提交并推送至 `main` 分支，GitHub Pages 会自动发布。
视频文件名须与 `index.html` 中的引用一致。

## 发布设置

仓库 Settings → Pages → Deploy from a branch → `main` / `(root)`。
保留 `.nojekyll`，直接发布静态文件。
