# 🎄 christmas-tree-v17.6

单文件 3D 粒子圣诞树（Grand Luxury Tree v17.6.7），提供两种打开方式。

| 方式 | 地址 | 说明 |
| --- | --- | --- |
| 在线 | **https://wcnnn.github.io/christmas-tree-v17.6/** | 打开即玩，依赖 CDN 加载 three.js / MediaPipe |
| 离线单文件 | **[offline.html](offline.html)** | 21.8 MB，双击本地打开，零网络请求 |

---

## 离线单文件（发给别人也能直接看）

`offline.html` 把所有依赖**内嵌进同一个 HTML**：

- three.js r160 与全部 addons（EffectComposer / RenderPass / UnrealBloomPass / RoomEnvironment 等）→ `importmap` + `data:` URI
- MediaPipe tasks-vision、wasm、`hand_landmarker.task` 模型 → base64 内嵌，运行时转 blob
- 7 套 Google 字体的 126 个 woff2 → base64 内联 `@font-face`

因此**双击就能用，不联网也不报错**。要求 Chrome / Edge / Safari 新版（需 WebGL2）。

> 唯一受限项：`file://` 下浏览器不允许注册 Service Worker，手势识别会自动跳过；其余功能（粒子树、四主题、照片挂饰、音乐、截图、分享链接）全部正常。想用手势就打开上面的在线地址。

---

## 在线版

仓库根目录 `index.html` 即线上页面。Pages 源：`Deploy from a branch → main / (root)`。

CDN 已切到 `fastly.jsdelivr.net` 镜像（`cdn.jsdelivr.net` 在部分网络下 TLS 握手失败，会导致页面卡在加载）。

## 快捷键

| 键 | 作用 |
| --- | --- |
| 空格 | 聚合成圣诞树 |
| Z | 散开为星云 |
| X | 抓取画面中央的照片 |
| S | 保存当前画面为 PNG |
| H | 隐藏 / 显示界面 |
| 方向键 | 手动旋转 |

手机端：单指拖动旋转、双指捏合缩放。

## 来源与致谢

- 上游：**[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)**（v17.6.5）
- 视觉增强版：**[sciyx/christmas-tree-v17.6-enhanced](https://github.com/sciyx/christmas-tree-v17.6-enhanced)**（v17.6.7）

原项目代码版权归原作者所有，本仓库仅做托管与离线打包。