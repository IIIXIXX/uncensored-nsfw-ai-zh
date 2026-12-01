# 无审查 NSFW AI 工具导航（简体中文版）

> **仅限成年人（18+）**：本项目为 [uncensored-nsfw-ai.pages.dev](https://uncensored-nsfw-ai.pages.dev/) 的简体中文汉化开源版本，收录 54 款支持成人内容创作的 AI 图像、视频与大语言模型工具，并附带 8 款主流开源模型的实测示例与分步上手指南。

- **在线预览（GitHub Pages）**：https://paipiange.github.io/uncensored-nsfw-ai-zh/
- **英文原站**：https://uncensored-nsfw-ai.pages.dev/（原作者：[@alannnfx](https://x.com/alannnfx)）

## 汉化与适配内容

- **全量简体中文汉化**：覆盖 18+ 年龄确认弹窗、Hero 主视觉、8 款精选模型参数与教程、12 款在线/本地快速上手卡片、全部 54 款工具卡片及页脚说明。
- **提示词原词保留**：模型教程中的正/负向示例提示词保留英文原文，可直接点击“复制”粘贴到 Forge Neo / ComfyUI 中复现效果。
- **中英文混合搜索**：在每张卡片的 `data-q` 检索索引中同时保留英文原名与中文关键词，搜索英文名（如 `ComfyUI`、`Wan 2.2`）或中文词（如 `视频`、`二次元`、`本地`、`免费`）均可命中。
- **中文排版与交互适配**：补充中文字体回退栈并微调标题字距与行高；完成 JS 动态计数、复制反馈与出生日期下拉框（年/月/日）本地化。
- **离线化静态资源**：完整镜像原站全部 60 个 `media/` 资源（56 张 WebP、1 张 PNG、3 段 MP4），零构建依赖，支持 GitHub Pages / Cloudflare Pages 一键静态托管。

## 本地预览

由于首页点阵画布（`media/venus-dots.png`）使用 `<canvas>` 读取像素，请通过本地 HTTP 服务打开（不要直接双击 `file://` 打开）：

```bash
python -m http.server 8000
```

随后浏览器访问 `http://localhost:8000/` 即可。

## 目录结构

```text
.
├── index.html     # 单页静态站点（内联 CSS 与 JS）
├── media/         # 60 个静态图像与示例视频资源
├── .nojekyll      # 禁用 GitHub Pages 的 Jekyll 构建
└── README.md
```

## 致谢与声明

- 原始内容整理与页面设计归属原作者 [@alannnfx](https://x.com/alannnfx)（[原站](https://uncensored-nsfw-ai.pages.dev/)）。
- 页面展示图片与视频均为各项目的官方示例、OG 预览图或应用截图，本项目与所列工具无商业关联。
- 主视觉素材：米洛的维纳斯（卢浮宫，公有领域照片）；波浪背景图：Christian Ferrer，CC BY-SA 4.0，Wikimedia Commons。
- 本项目不收录任何涉及未成年人、未经同意的真实人物、深度伪造（Deepfake）或脱衣（Undress）类应用。请遵守各站点服务条款及你所在地区的法律法规。
