# html-to-one-pptx

**将任意 HTML 页面像素级还原为单张 PowerPoint 幻灯片的 Claude Code Skill。**

> One HTML → One Slide, pixel-faithful, no manual tweaking.

---

## 简介

`html-to-one-pptx` 是一个 Claude Code Skill，让 AI 自动完成从 HTML 设计稿到 `.pptx` 文件的全流程转换。无论是数据报告、产品介绍、架构图还是风格化封面，只要有 HTML 文件，AI 就能将其还原为可直接投影的 PPT 幻灯片。

**核心能力：**
- 像素级坐标换算 — HTML 像素精确映射到 PPT EMU 坐标系
- 图表原生渲染 — 自动检测 Chart.js / ECharts 数据并转为原生 PPT 图表（非截图）
- 多页合并 — 多个 HTML 文件自动合并为一份多页 PPTX
- 色彩保真 — Color Master 阶段确保颜色对比度与视觉层次完全还原

---

## Demo

画布尺寸：**1017 × 720 px**（对应 PPT 10.59" × 7.50" @ 96dpi）

| HTML 主题 | 预览 | 描述 |
|-----------|------|------|
| **Mystery Intrusion** | ![](demo/theme1-mystery-intrusion.PNG) | 暗色调网络安全态势报告 |
| **Minecraft** | ![](demo/theme2-minecraft.PNG) | 像素风游戏风格展示页 |
| **Ancient Epic** | ![](demo/theme3-ancient-epic.PNG) | 国风史诗主题封面 |
| **Boss Report** | ![](demo/theme4-boss-report.PNG) | 商务汇报简洁风格 |
| **Architecture** | ![](demo/theme5-architecture.PNG) | 技术架构图多列布局 |
| **AI Product** | ![](demo/theme6-ai-product.PNG) | AI 产品介绍深色主题 |

所有 Demo 的源文件在 [`demo/`](demo/) 目录，最终合并成品为 [`demo/final.pptx`](demo/final.pptx)。

---

## 使用方式

### 触发关键词

在 Claude Code 会话中，上传 HTML 文件并说以下任意一句即可触发：

```
把这个 HTML 转成 PPT
convert to PowerPoint
一比一还原为 PPT
turn this into slides
make a PowerPoint from this HTML
```

### 单文件转换

```
用户：[上传 slide.html]  一比一还原为 PPT
Claude：自动执行 5 个阶段 → 输出 tmp/output.pptx
```

### 多文件转换（合并为一份 PPTX）

```
用户：[上传 slide1.html slide2.html slide3.html]  转成一份 PPT
Claude：逐页处理 → 合并 → 输出 tmp/final.pptx
```

---

## 转换流程（5 阶段）

```
① 解析 HTML      Claude 读取 HTML，提取所有布局、形状、文字、图表
                 输出 tmp/parsehtml.md（坐标表格 + 嵌套结构分析）

② 检测图表       python3 scripts/detect_charts.py slide.html --out tmp/
                 提取 Chart.js / ECharts 数据 → tmp/charts.json
                 （无图表则跳过）

③ Color Master   审查所有颜色的对比度与可见性
                 输出 tmp/colors.md（修正后的颜色映射表）

④ 生成 gen.js    依据 parsehtml.md + charts.json + colors.md
                 Claude 编写 PptxGenJS 脚本 → tmp/gen.js

⑤ 执行输出       node tmp/gen.js  →  tmp/output.pptx  ✅
```

多文件流程在最后追加：
```
python3 scripts/merge_slides.py --slides-dir ./tmp  →  tmp/final.pptx
```

---

## 技术设计原则

| 原则 | 说明 |
|------|------|
| **One HTML = One Slide** | 每个 HTML 文件对应一张幻灯片，独立子目录隔离 |
| **Fit-to-page** | `SCALE = min(slide_w/html_w, slide_h/html_h)` 保证不溢出 |
| **Charts = Native PPT** | 图表用 `addChart()` 而非截图，可在 PPT 中二次编辑 |
| **Never Batch** | gen.js 逐个编写执行，绝不批量循环，确保每页质量 |
| **Color Master First** | 颜色审查在写代码前完成，一次通过 |

---

## 项目结构

```
html-to-one-pptx/
├── skill.md              # Skill 主文件（Claude Code 读取）
├── pptxgenjs.md          # PptxGenJS API 参考手册
├── scripts/
│   ├── detect_charts.py  # 图表数据提取脚本
│   └── merge_slides.py   # 多页 PPTX 合并脚本
├── demo/
│   ├── theme1-mystery-intrusion.html  + .PNG
│   ├── theme2-minecraft.html          + .PNG
│   ├── theme3-ancient-epic.html       + .PNG
│   ├── theme4-boss-report.html        + .PNG
│   ├── theme5-architecture.html       + .PNG
│   ├── theme6-ai-product.html         + .PNG
│   └── final.pptx        # 6 页合并成品
└── README.md
```

---

## 依赖环境

| 工具 | 用途 | 安装 |
|------|------|------|
| Node.js ≥ 18 | 运行 gen.js | [nodejs.org](https://nodejs.org) |
| pptxgenjs | PPT 生成库 | `npm install pptxgenjs` |
| Python ≥ 3.9 | 图表检测 / 合并脚本 | [python.org](https://python.org) |
| python-pptx | PPTX 合并 | `pip install python-pptx` |
| BeautifulSoup4 | HTML 解析 | `pip install beautifulsoup4` |

---

## 关联 Skill

配合 [`html-report`](https://github.com/anthropics/claude-code) Skill 使用效果最佳：

```
html-report   →  生成多页 HTML 数据报告
html-to-one-pptx  →  将每页 HTML 一比一转为 PPT 幻灯片
```

先用 `html-report` 把数据分析结果渲染成 HTML，再用本 Skill 转为可直接演示的 PPTX。

---

## License

MIT
