# 新乡创客小镇 · 3D数字园区

手机和电脑浏览器均可访问的 Three.js 交互演示。

## 当前内容
- 严格四栋建筑的园区布局示意
- 俯瞰旋转、缩放、点击建筑查看
- 2号楼室内办公空间样板
- 昼夜切换、楼层切换
- 移动端自适应界面

## 说明
本项目为阶段性程序化模型，不是测绘级数字孪生。建筑外轮廓、尺寸、楼层、道路及室内房间布局仍需现场测量资料校准。Three.js 通过 CDN 加载，需要联网。

## 部署
GitHub Actions 工作流位于 `.github/workflows/pages.yml`。在仓库 Settings → Pages 中将 Build and deployment 的 Source 设为 GitHub Actions（如果尚未自动设置），随后推送 main 分支即可部署。
