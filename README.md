# 🎄 christmas-tree-v17.6

单文件 3D 粒子圣诞树（Grand Luxury Tree v17.6.7），提供两种打开方式。

| 方式 | 地址 | 说明 |
| --- | --- | --- |
| 在线 | **https://wcnnn.github.io/christmas-tree-v17.6/** | 打开即玩，依赖 CDN 加载 three.js / MediaPipe |
| 离线单文件 | **[offline.html](offline.html)** | 29.7 MB，双击本地打开，零网络请求，**摄像头手势可用** |

---

## 离线单文件

`offline.html` 把所有依赖内嵌进同一个 HTML：

| 依赖 | 处理方式 |
| --- | --- |
| three.js r160 + 9 个 addons | `importmap` 直接映射到 `data:` URI 模块，无相对路径解析 |
| MediaPipe tasks-vision core | 官方 `vision_bundle` 以 `data:` URI 内嵌，按需 `import('mp-core')` |
| wasm loader + wasm（SIMD） | `data:text/javascript` / `data:application/wasm`，避免 `file://` 下 `blob:` 的 origin 限制 |
| `hand_landmarker.task` 手势模型 | `data:application/octet-stream` |
| 7 套 Google 字体 / 126 个 woff2 | base64 内联 `@font-face` |

### 摄像头手势

`file://` 在 Chrome / Edge 中属于**安全上下文**（`isSecureContext === true`），所以 `getUserMedia` 与 WebAssembly 都可用，手势识别在离线文件里同样工作：

1. 首次打开时地址栏会**弹出摄像头授权**，选择「允许」
2. 与摄像头保持 20–30 cm，手倾斜约 45°，光线充足
3. 张开手掌 = 散开，握拳 = 聚合，捏合 = 抓照片

若误点了「拒绝」，点右下角摄像框里的 **重试**；或点地址栏的摄像头图标改回允许后刷新。

> 说明：`file://` 下无法注册 Service Worker，本页已不依赖它（wasm 与模型都走 `data:` URI）。Safari 对 `file://` 的摄像头限制较严，若要在 macOS 上用摄像头，请改用上面的在线地址。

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