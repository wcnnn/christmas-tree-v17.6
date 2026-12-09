# 🎄 christmas-tree-v17.6

单文件 3D 粒子圣诞树（Grand Luxury Tree v17.6.7），直接以 GitHub Pages 静态托管。

在线地址：**https://wcnnn.github.io/christmas-tree-v17.6/**

---

## 这是什么

一棵用 Three.js 粒子拼出来的圣诞树：Bloom 泛光、雪、星尘、照片挂饰、背景音乐、MediaPipe 手势控制，桌面与手机都自适应。整站就是**一个 `index.html`**，零构建、零后端、零 `package.json`，依赖全部走 CDN。

| 能力 | 说明 |
| --- | --- |
| 聚合 / 散开 | `空格` 聚合成树，`Z` 散成星云 |
| 抓照片 | `X` 抓取画面中央的挂饰照片并放大对焦 |
| 存图 | `S` 把当前画面导出为 PNG |
| 界面开关 | `H` 隐藏 / 显示 UI |
| 手动旋转 | 方向键，手机端单指拖动旋转、双指捏合缩放 |
| 四套主题 | 经典金绿 / 冰蓝极光 / 香槟玫瑰 / 赛博霓虹，同步改背景、雾、粒子材质、灯光与树顶星 |
| 祝福语定制 | 两行文字、六种字体、字号、颜色，可「复制分享链接」把配置写进 URL hash |
| 资源管理 | 上传照片、上传 mp3 背景音乐，存浏览器 IndexedDB，不上传服务器 |
| 手势控制 | 张开手掌散开、握拳聚合、捏合抓照片（需摄像头权限） |

## 部署方式

仓库根目录直接放 `index.html`，Pages 源选 **Deploy from a branch → main / (root)**。

```
index.html      单文件应用（CSS + HTML + ES module）
404.html        兜底页，5 秒后自动回首页
.nojekyll       跳过 Jekyll，避免以下划线开头的文件被吞
README.md
```

> `file://` 下 ES module 与摄像头都不可用，本地预览必须起 http 服务：
> `python -m http.server 8123` 然后开 <http://127.0.0.1:8123/>。

## 依赖（CDN）

- `three@0.160.0`（jsdelivr）：EffectComposer / RenderPass / UnrealBloomPass / RoomEnvironment
- `@mediapipe/tasks-vision@0.10.3` + `hand_landmarker.task`（jsdelivr / storage.googleapis.com）
- Google Fonts：Cinzel、Playfair Display、Cormorant Garamond、Great Vibes、Abril Fatface、Ma Shan Zheng、Marcellus

首次加载依赖网络，页面内置 12 秒加载超时提示与重试入口；`github.io` 与 jsdelivr 在部分地区偶有超时，换网络或稍后重试即可。

## 已知限制

- 分享链接只带文字与主题；照片和音乐存在本机 IndexedDB，不随链接同步。
- 为可靠截图，`WebGLRenderer` 开启了 `preserveDrawingBuffer: true`，有轻微性能开销。
- 手势识别建议距离 20–30 cm、手倾斜约 45°、光线充足。

## 来源与致谢

- 上游：**[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)** —— Grand Luxury Tree v17.6.5，代码最初整理自飞书文档《12.13号圣诞树代码V17.6版本》。
- 视觉增强版：**[sciyx/christmas-tree-v17.6-enhanced](https://github.com/sciyx/christmas-tree-v17.6-enhanced)** —— v17.6.7，本仓库的 `index.html` 即取自该版本，未做二次改动。

原项目代码版权归原作者所有。本仓库仅作静态托管与部署使用，如需下架请提 issue。