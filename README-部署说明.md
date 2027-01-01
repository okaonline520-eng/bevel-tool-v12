# 倒角工具 v12 · GitHub Pages 网络部署版

本项目为静态网页，无需安装 Node.js、npm、Python 或本地启动器。

## 部署
本仓库使用 GitHub Actions 发布 GitHub Pages。推送到 main 后会自动部署；首次启用时如 GitHub 提示配置 Pages，请在 Settings → Pages → Build and deployment 中选择 GitHub Actions。

## 运行
网页由浏览器直接运行。Three.js、brepjs 和 OCCT WASM 通过 CDN 加载，首次访问需要联网。

## 当前版本边界
- Alpha 1 仅有 2×2×2 立方体测试夹具。
- 尚未完成任意 OBJ/FBX 网格拓扑到 OCCT B-Rep 的稳定重建。
- OCCT 逐边不同宽度倒角尚未完成。
- OCCT WASM 在不同 CDN / 浏览器环境中的端到端兼容性仍需实测。

## 文件
- index.html：网页入口
- src/main.js：双内核实验逻辑
- src/custom-kernel.js：自研网格内核
- src/style.css：界面样式