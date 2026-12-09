# 🎄 christmas-tree-v17.6

单文件 3D 粒子圣诞树（Grand Luxury Tree v17.6.7），三种用法。

| 方式 | 地址 | 说明 |
| --- | --- | --- |
| 在线 | **https://wcnnn.github.io/christmas-tree-v17.6/** | 打开即玩，依赖 CDN 加载 three.js / MediaPipe |
| 离线单文件 | **[offline.html](offline.html)** | 29.7 MB，双击本地打开，零网络请求，摄像头手势可用 |
| 手机定制 | **[maker.html](maker.html)** | 手机上选照片 + 音乐 → 生成带素材的单文件 |

---

## 手机定制（maker.html）

把照片和背景音乐打包进成品，生成一个可以直接发给别人的 HTML。

1. 手机浏览器打开 **https://wcnnn.github.io/christmas-tree-v17.6/maker.html**
2. 填两行祝福语、选照片（最多 12 张）、选音乐、选主题
3. 点「生成并下载」

实现要点：

- 模板用 `fetch('offline.html')` 拉取（31 MB），**按字节数组处理**，不做 UTF-16 字符串转换，避免手机上内存翻倍
- 只做两处字节级替换：`const EXPORTED_DATA = null;` → 实际数据；`</body>` 前插入主题切换脚本
- 照片在浏览器端用 canvas 压到最长边 1200px / JPEG q0.82，每张约 60–120 KB
- 结果用 `Blob([before, payload, after], {type:'text/html'})` 组装后触发下载，不额外复制 31 MB

`?selftest=1` 是自检模式，会在页面里输出模板大小、标记偏移与产物大小。

---

## 离线单文件

`offline.html` 把所有依赖内嵌进同一个 HTML：

| 依赖 | 处理方式 |
| --- | --- |
| three.js r160 + 9 个 addons | `importmap` 直接映射到 `data:` URI 模块，无相对路径解析 |
| MediaPipe tasks-vision core | 官方 `vision_bundle` 以 `data:` URI 内嵌，按需 `import('mp-core')` |
| wasm loader + wasm（SIMD） | `data:text/javascript` / `data:application/wasm`，避开 `file://` 下 `blob:` 的 origin 限制 |
| `hand_landmarker.task` 手势模型 | `data:application/octet-stream` |
| 7 套 Google 字体 / 126 个 woff2 | base64 内联 `@font-face` |

### 摄像头手势

`file://` 在 Chrome / Edge 中属于安全上下文（`isSecureContext === true`），`getUserMedia` 与 WebAssembly 都可用：

1. 首次打开会弹摄像头授权，选「允许」
2. 距离 20–30 cm、手倾斜约 45°、光线充足
3. 张开手掌 = 散开，握拳 = 聚合，捏合 = 抓照片

误点「拒绝」时，点右下角摄像框的**重试**，或改回允许后刷新。

> `file://` 下无法注册 Service Worker，本页不依赖它。Safari 对 `file://` 摄像头限制较严，macOS 上用手势建议走在线地址。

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