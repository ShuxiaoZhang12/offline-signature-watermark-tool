# 一字流线签名 · Yizi Signature

> 纯前端的书法签名 / 水印生成器：一根环绕飘带穿过一枚毛笔字，再盖一方篆体小印。
> **单文件、免构建、断网可用**，导出一律 3 倍高清透明 PNG，可直接叠到照片上。

<p>
  <img alt="offline" src="https://img.shields.io/badge/offline-ready-2ea44f">
  <img alt="single file" src="https://img.shields.io/badge/single--file-HTML-e34f26">
  <img alt="fonts" src="https://img.shields.io/badge/fonts-14%20embedded-8957e5">
  <img alt="license" src="https://img.shields.io/badge/code-MIT-blue">
</p>

![鎏金横版效果](docs/preview-gold.png)

## 效果预览

| 银白竖版 · 朱红飘带 | 客单黑字 · 狂草红带 |
|---|---|
| ![竖版](docs/preview-vertical.png) | ![客单](docs/preview-ribbon.png) |

右侧设置面板：

<img src="docs/preview-panel.png" width="320" alt="设置面板">

## 功能

- **14 款内嵌字体**：志莽行书、龙藏行书、建茂狂草、善政楷书、三极泼墨、字屿云游、鸿雷行书、东方大楷、正风毛笔、黄凯桦律师手写、悠然小楷、秋鸿楷、鸿雷板书、云峰飞云，外带系统行楷
- **环绕飘带**：5 种走向（经典绕圈 / 双圈缠绕 / 高挑长尾 / 侧绕飘尾 / 横向飘带），笔刷式变宽带子，两端收尖渐隐；线永远压在字底下穿过
- **排版**：横版 / 竖版，2–5 字自动均分，全部字对齐在同一基线上
- **配色**：鎏金 / 银白 / 朱砂 / 墨黑 / 青碧，线色可单独指定或自定义取色
- **小字**：留空自动生成拼音（6763 字全拼音表），也可切宋体小字
- **印章**：篆体印文 1–4 字
- **简繁切换**：一键把文字转繁体；输入繁体字时会自动匹配字形，不出豆腐块
- **一键预设**：客单黑字 · 狂草红带 / 鎏金绕圈 / 银白细线
- **导出**：横版 2640×1500、竖版 1560×2640，透明底 PNG
- **零依赖**：全部计算在浏览器本地完成，图片不上传、不联网

## 快速开始

### 方式一：直接在线用（GitHub Pages）

1. 打开 <https://你的用户名.github.io/yizi-signature/>
2. 输入 2–5 个字 → 挑字体 → 选横/竖版
3. 点「↓ 导出透明 PNG」

> 首次打开需要下载约 52–72MB 的字体数据（14 款字体全内嵌），之后会被浏览器缓存。

### 方式二：下载离线单文件

下载仓库里的 [`index.html`](index.html)，双击用浏览器打开即可，断网也能用。

### 部署到 GitHub Pages

1. 新建仓库（例如 `yizi-signature`），把本目录推上去
2. 仓库 **Settings → Pages → Build and deployment**
   - Source 选 **Deploy from a branch**
   - Branch 选 `main`，目录选 `/ (root)`
3. 保存后等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`

## 使用说明

更细的操作说明见 [docs/使用说明.md](docs/使用说明.md)。

> 小提示：三极泼墨笔画很粗，4–5 字时把「文字大小」调到 80–90% 更不容易顶边。

## 目录结构

```
.
├── index.html          # 工具本体（单文件，字体全部内嵌）
├── docs/
│   ├── 使用说明.md      # 详细说明
│   ├── FONTS.md        # 内嵌字体来源与版权
│   └── preview-*.png   # 预览图
├── LICENSE
└── README.md
```

## 字体与版权

- **代码**（HTML / CSS / JS）以 [MIT](LICENSE) 协议开源。
- **内嵌字体**版权归各原作者所有，不适用 MIT。字体均来自公开免费字库，作者与来源见 [docs/FONTS.md](docs/FONTS.md)。如需商用请以各字体原作者授权为准。

## 说明

- 这是一个纯静态网页，没有构建步骤、没有后端。改样式或逻辑直接编辑 `index.html` 即可（JS 在文件末尾的 `<script>` 里）。
- 文件大是因为 14 款字体的字形数据（WOFF2 子集）以 base64 内嵌，以保证单文件离线可用。
