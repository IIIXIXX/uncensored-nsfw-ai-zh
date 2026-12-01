# 无审查 NSFW AI 工具导航（多语言开源版）

> **仅限成年人（18+）**：本项目为 [uncensored-nsfw-ai.pages.dev](https://uncensored-nsfw-ai.pages.dev/) 的多语言开源版本，默认简体中文，并支持 **中文 / English / Español / 日本語 / 한국어 / Français / Tiếng Việt / العربية（完整 RTL 布局）** 八语实时一键切换。收录 54 款支持成人内容创作的 AI 图像、视频与大语言模型工具，并附带 8 款主流开源模型的实测示例与分步上手指南。

- **在线预览（GitHub Pages）**：https://paipiange.github.io/uncensored-nsfw-ai-zh/
  - 支持 URL 直达语言参数：`?lang=zh` / `?lang=en` / `?lang=es` / `?lang=ja` / `?lang=ko` / `?lang=fr` / `?lang=vi` / `?lang=ar`
- **英文原站**：https://uncensored-nsfw-ai.pages.dev/（原作者：[@alannnfx](https://x.com/alannnfx)）

## 特性与适配内容

- **八语实时无缝切换**：年龄验证弹窗与顶部导航栏均提供语言选择器，自动记忆所选语言；按需加载 `locales/{zh,en,es,ja,ko,fr,vi,ar}.json`，默认中文首屏零闪烁。
- **阿拉伯语完整 RTL 支持**：切换至 العربية 时自动切换 `dir="rtl"`、翻转导航/角标/箭头与列表方向、清零字距以保持阿拉伯语连写，并强制保持英文提示词代码块为 LTR。
- **提示词原词保留**：模型教程中的正/负向示例提示词保留英文原文，可直接点击复制粘贴到 Forge Neo / ComfyUI 中复现效果。
- **多语 + 英文混合搜索**：每张工具卡片的检索索引在切换语言时同步更新，支持使用当前界面语言或英文原名混合检索。
- **离线化静态资源**：完整镜像原站全部 60 个 `media/` 资源（56 张 WebP、1 张 PNG、3 段 MP4），零构建依赖，支持 GitHub Pages / Cloudflare Pages 一键静态托管。

## 本地预览

由于首页点阵画布（`media/venus-dots.png`）使用 `<canvas>` 读取像素，且语言包通过 `fetch()` 按需加载，请通过本地 HTTP 服务打开（不要直接双击 `file://` 打开）：

```bash
python -m http.server 18080
```

随后浏览器访问 `http://localhost:18080/` 即可。

## 目录结构

```text
.
├── index.html          # 单页静态站点（默认简体中文，内联 CSS 与核心 JS）
├── i18n.js             # 八语实时切换与 RTL 引擎
├── locales/            # 八语完整翻译包（zh / en / es / ja / ko / fr / vi / ar）
├── media/              # 60 个静态图像与示例视频资源
├── .nojekyll           # 禁用 GitHub Pages 的 Jekyll 构建
└── README.md
```

## 致谢与声明

- 原始内容整理与页面设计归属原作者 [@alannnfx](https://x.com/alannnfx)（[原站](https://uncensored-nsfw-ai.pages.dev/)）。
- 页面展示图片与视频均为各项目的官方示例、OG 预览图或应用截图，本项目与所列工具无商业关联。
- 主视觉素材：米洛的维纳斯（卢浮宫，公有领域照片）；波浪背景图：Christian Ferrer，CC BY-SA 4.0，Wikimedia Commons。
- 本项目不收录任何涉及未成年人、未经同意的真实人物、深度伪造（Deepfake）或脱衣（Undress）类应用。请遵守各站点服务条款及你所在地区的法律法规。
