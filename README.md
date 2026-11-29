# 岭南丝竹 · Gongche Studio

A Zero-Sample, Physics-Based Cantonese Traditional Music Studio

用纯 Web Audio 物理建模复原岭南丝竹，让古老的工尺谱可听、可玩、可识唱：在浏览器里合成高胡、扬琴与潮州筝，并把工尺谱变成可交互的演奏与视唱界面。

> **在线 Demo**：<https://tu-molo.github.io/lingnan-sizhu-studio/>
> 每次推送 `main` 后由 `.github/workflows/deploy.yml` 自动构建部署；本地也可 `npm run dev` 立即体验。

[![License: MIT](https://img.shields.io/badge/License-MIT-5A5A40.svg)](LICENSE)
[![CI](https://github.com/tu-MOLO/lingnan-sizhu-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/tu-MOLO/lingnan-sizhu-studio/actions/workflows/ci.yml)
![Node](https://img.shields.io/badge/Node-20%2B-339933?logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-19.0-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4.1-06B6D4?logo=tailwindcss&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-42-47848F?logo=electron&logoColor=white)

---

## 项目简介

- **目标用户**：对岭南丝竹、工尺谱与传统乐器感兴趣的听众、学习者，以及关注 Web Audio 与物理建模的开发者。
- **核心场景**：乐器音色试奏、麦克风识谱、曲谱视唱评分、工尺谱与潮州二四谱的对照科普。
- **设计原则**：零采样、纯前端、无需后端与 API Key。所有声音由声学模型实时合成，乐理与音频参数结构化，关键信号链路可用离线断言验证。
- **项目状态**：V1.0.0，网页与 Electron 桌面端均可构建；已配置 CI、GitHub Pages 部署与按标签发布的三平台 Release 工作流。

项目**不包含任何乐器录音素材**，音色来自物理模型；构建产物是纯静态文件，可托管到任意静态平台，也可打包为跨平台桌面应用。

---

## 功能特性

整套系统由四个模块构成「听 — 辨 — 谱 — 奏」的完整闭环：

| 模块 | 名称 | 你可以做什么 |
| --- | --- | --- |
| 粤鸣坊 | 乐器仿真探究 | 在工尺音位上点奏高胡 / 扬琴 / 潮州筝，音色全部由物理模型实时合成 |
| 琴韵处 | 音韵识别器 | 对着麦克风哼唱 / 拉奏，实时识别音高并换算、显示为工尺字，绘制音高曲线 |
| 乐律战 | 曲谱视唱互动 | 跟随《雨打芭蕉》《步步高》《彩云追月》的工尺谱，用键盘或麦克风跟弹视唱并获得准确率评分 |
| 释古法 | 岭南乐理科普 | 交互式对照工尺谱、潮州二四谱与正线 / 反线 / 乙反 / 活五调式，逐音试听 |

### 粤鸣坊 · 乐器仿真探究

- 在工尺音位上点奏高胡、扬琴与潮州筝，音色全部由物理模型实时合成。
- 高胡支持按住音位持续拉弦、按住拖过相邻音位换把，键盘空格 / 回车同样可演奏。
- 扬琴双弦微失谐形成合唱感，潮州筝提供「活五」按颤滑音包络。

![粤鸣坊 · 乐器仿真探究](docs/images/01-workshop.png)

### 琴韵处 · 音韵识别器

- 对着麦克风哼唱 / 拉奏，实时识别音高并换算、显示为工尺字，绘制音高曲线。
- 支持按当前调式（正线 1=C 或五声羽调 1=D）映射到最近的工尺字，并给出音分偏差。

![琴韵处 · 音韵识别器](docs/images/02-detector.png)

### 乐律战 · 曲谱视唱互动

- 跟随《雨打芭蕉》《步步高》《彩云追月》的工尺谱，用键盘或麦克风跟弹视唱并获得准确率评分。
- 支持三式谱切换、音分反馈与结算。

![乐律战 · 曲谱视唱互动](docs/images/03-challenge.png)

### 释古法 · 岭南乐理科普

- 交互式对照工尺谱、潮州二四谱与正线 / 反线 / 乙反 / 活五调式，逐音试听。

![释古法 · 岭南乐理科普](docs/images/04-theory.png)

### 界面与桌面端

- 满洲窗 / 宣纸主题，响应式四模块导航、音频激活与首次使用引导。
- Electron 打包 Windows / macOS / Linux 桌面端。

---

## 技术栈

| 层 | 选型 |
| --- | --- |
| 音频引擎 | Web Audio API：Karplus-Strong 数字波导、谐波合成、卷积混响、总线压缩（零采样） |
| 前端 | React 19 + TypeScript 5.8 + Vite 6.2 |
| 样式与动效 | Tailwind CSS 4.1 + Motion 12 + lucide-react |
| 测试 | Vitest 5（Node 环境）+ 自建离线 DSP 复刻 |
| 代码质量 | ESLint 9 + Prettier 3.9 + `tsc --noEmit` |
| 桌面端 | Electron 42 + electron-builder 26 |
| 运行环境 | Node.js 20 LTS 及以上；无后端、无 API Key |

---

## 目录结构

```
lingnan-sizhu-studio/
├── index.html                     # 页面入口与 meta
├── main.js                        # Electron 主进程
├── electron-builder.yml           # 桌面打包配置（Win / macOS / Linux）
├── vite.config.ts                 # Vite + React + Tailwind，相对 base
├── vitest.config.ts               # Vitest 单测配置（Node 环境）
├── eslint.config.js               # ESLint flat config
├── .prettierrc.json               # Prettier 代码风格
├── public/                        # favicon（满洲窗 + 工尺“尺”字）
├── src/
│   ├── App.tsx                    # 应用骨架、响应式四模块导航、音频激活、首次引导
│   ├── index.css                  # 满洲窗 / 宣纸主题（Tailwind CSS v4）
│   ├── types.ts
│   ├── data/musicData.ts          # 工尺谱 / 二四谱 / 调式 / 曲目领域数据
│   ├── utils/
│   │   ├── audioSynth.ts          # 物理建模音频引擎（波导 / 弓弦 / 卷积混响）
│   │   └── pitchDetector.ts       # 自相关基频检测与工尺映射
│   └── components/
│       ├── InstrumentWorkshop.tsx   # 粤鸣坊（含高胡持续拉弦 / 换把）
│       ├── PitchDetectorConsole.tsx # 琴韵处（含调式选择）
│       ├── GameChallenge.tsx        # 乐律战（三式谱切换 / 音分反馈 / 结算）
│       ├── MusicTheoryAtlas.tsx     # 释古法
│       ├── WelcomeGuide.tsx         # 首次使用引导
│       └── ManchurianWindow.tsx     # 满洲窗主题框架
├── test/
│   ├── theory.test.ts             # 乐理断言（40 项）
│   ├── acoustic.test.ts           # 声学 DSP 断言（19 项）
│   └── helpers/offline-dsp.ts     # 高胡链路的数学等价离线复刻
├── docs/
│   ├── images/                    # README 四模块截图
│   ├── ARCHITECTURE.md            # 音频引擎架构与参数手册
│   └── PHYSICAL_MODELING.md       # 物理建模科普长文
├── scripts/capture-screenshots.cjs  # 文档截图自动化脚本（Electron）
├── .github/workflows/
│   ├── ci.yml                     # 类型检查 / Lint / 格式 / 测试 / 构建
│   ├── deploy.yml                 # GitHub Pages 自动部署
│   └── release.yml                # 按 tag 三平台构建并发布 Release
├── CHANGELOG.md / CONTRIBUTING.md / CODE_OF_CONDUCT.md / SECURITY.md
└── LICENSE                        # MIT
```

---

## 快速开始

### 环境要求

- Node.js 20 LTS 及以上。
- 无需任何 API Key，无需后端服务。
- 现代浏览器（Chrome / Edge / Firefox / Safari）；麦克风识谱需授权。

### 安装与开发

```bash
# 安装依赖
npm install

# 启动网页开发服务器（http://localhost:3000）
npm run dev

# 生产构建（输出到 dist/，base 为相对路径，可托管到任意静态平台）
npm run build
npm run preview

# 类型检查 / Lint / 格式检查 / 单元测试（乐理 + 声学，共 59 项）
npm run typecheck
npm run lint
npm run format:check
npm test
```

### 打包桌面应用（Electron，跨平台）

`electron-builder.yml` 已配置三平台目标：Windows 便携版 `.exe` 与 NSIS 安装包、macOS `.dmg` 与 `.zip`、Linux `AppImage` 与 `tar.gz`。在对应操作系统上执行 `npm run dist` 即可打出当前平台安装包（产物在 `release-final/`）。

---

## 部署

### 静态网页

构建产物是纯静态文件，`vite.config.ts` 已设置 `base: './'`，可直接部署到 **GitHub Pages / Vercel / Cloudflare Pages**。仓库已内置 GitHub Pages 工作流（`.github/workflows/deploy.yml`），推送 `main` 分支即自动构建发布。

在线地址：<https://tu-molo.github.io/lingnan-sizhu-studio/>

### 桌面安装包与 Release

推送 `v*` 标签（如 `v1.0.0`）会触发 `.github/workflows/release.yml`，在 Windows / macOS / Linux 三个 Runner 上并行构建并发布到 GitHub Release；未配置代码签名 / 公证密钥时产出未签名包（说明见工作流注释）。

---

## 音频引擎与岭南乐理

### 零采样物理建模

与常见的「加载采样音频」不同，本项目**不包含任何乐器录音素材**，所有声音都从声学模型合成，源码集中在 [`src/utils/audioSynth.ts`](src/utils/audioSynth.ts)：

- **扬琴 / 潮州筝 —— 改进型 Karplus-Strong 数字波导弦振**
  分数延迟（fractional delay）支持连续滑音；环路低通模拟弦的能量耗散；按振动周期计的 T60 衰减补偿还原「高频先死、低音余音更长」的自然规律；扬琴双弦 ±4 音分微失谐形成合唱感；叠加琴竹 / 指甲的击拨弦瞬态。每个音离线确定性渲染为 `AudioBuffer` 并按音高缓存。潮州筝另有「活五」按颤滑音包络。
- **高胡 —— 弓弦乐器谐波合成（而非衰减型波导）**
  `PeriodicWave` 13 次谐波构建钢弦声源，循环滤波粉噪模拟弓毛摩擦声，琴筒 / 蟒皮以 1100 / 2300 / 3800 Hz 共振峰与 7 kHz 空气高频峰**只增强、不滤除**地整形（这是音色通透不发闷的关键）；支持连弓 75ms 换把滑音、起弓绰音、延迟启动的 5.2Hz 揉弦与平稳收弓。界面里可**按住音位持续拉弦、按住拖过相邻音位换把**，键盘空格 / 回车同样可演奏。
- **空间 —— 卷积混响与总线压缩**
  程序化生成含早期反射与指数衰减噪声尾的 2.8s 立体声厅堂脉冲响应（IR），与干声并行做卷积得到室内乐空间感；总线压缩保证多音齐发不削波。
- **麦克风识谱 —— 时域自相关基频检测**
  [`src/utils/pitchDetector.ts`](src/utils/pitchDetector.ts) 用自相关（ACF + 抛物线插值）估计基频，再按当前调式（**正线 1=C** 或 **五声羽调 1=D**）映射到最近的工尺字并给出音分偏差。

> 📐 完整信号链路、参数表与「高胡为什么不直接用 Karplus-Strong」的讨论，见
> [音频引擎架构](docs/ARCHITECTURE.md) 与科普长文[《零采样的岭南丝竹：物理建模技术文章》](docs/PHYSICAL_MODELING.md)。

### 工尺谱与岭南乐理

工尺谱是中国传统记谱法之一，以「合、四、一、上、尺、工、凡、六、五、乙」记音；潮州筝乐另有「二四谱」，并以轻六、重六、活五等调式表达不同情绪。本项目把这些口传心授的知识结构化为可计算的音位与调式数据，并据此校正了高胡定弦（G4–D5）、三首曲目的调式与配器：

- 《雨打芭蕉》—— 正线，扬琴 / 筝
- 《步步高》（《薪传步步高》）—— 正线，高胡软弓三件头
- 《彩云追月》—— 羽调（1=D）

**乐理参考与鸣谢**（公开资料）：

- 高胡形制与定弦：[百科·高胡](https://m.baike.com/wiki/%E9%AB%98%E8%83%A1/11768087)、[上海音乐学院东方乐器博物馆](https://bowuguan.shcmusic.edu.cn/2025/1027/c549a59170/pagem.htm)
- 广东音乐三调与江南丝竹：[广东音乐与江南丝竹教学参考（香港教育局）PDF](https://www.edb.gov.hk/attachment/tc/curriculum-development/kla/arts-edu/resources/mus-curri/guangdongyinyue-jiangnan-sizhu-c.pdf)
- 潮州二四谱：[潮州市文化馆](https://www.gdczwhg.cn/portal1/category/read?id=825&nid=67)
- 《彩云追月》曲谱：[国家中小学智慧教育平台 PDF](https://r3-ndr.ykt.cbern.com.cn/edu_product/esp/assets_document/a33b345c-b2b1-4d7e-896c-9c74c0b1c4bc.pkg/pdf.pdf)
- 广东音乐「软弓三件头」：[广州大学广府文化基地](https://gzgfwh.gzhu.edu.cn/info/1042/1347.htm)、[光明日报](http://www.gmw.cn/01gmrb/2005-08/05/content_284035.htm)

---

## 测试

单元测试基于 Vitest（Node 环境），覆盖乐理与声学 DSP，共 **59 项**：`test/theory.test.ts` 乐理断言 40 项、`test/acoustic.test.ts` 声学断言 19 项，另含 `test/helpers/offline-dsp.ts` 对高胡链路的数学等价离线复刻。

```bash
# 单次运行
npm test

# 监听模式
npm run test:watch
```

`.github/workflows/ci.yml` 在每次提交时依次执行类型检查、Lint、格式检查、测试与构建。

---

## 浏览器兼容与已知限制

- 推荐使用最新版 Chrome、Edge、Firefox 或 Safari；音频功能依赖 Web Audio API，首次进入需一次点击激活音频。
- 麦克风识谱需要浏览器授权，并且只在 `localhost` 或 HTTPS 页面可用。
- 桌面安装包未配置代码签名 / 公证密钥时，发布产物为未签名包。
- 音频为实时物理建模合成，不使用任何采样素材，音色与真实乐器存在差异。

---

## 贡献指南

欢迎 Issue 与 PR：乐器音色改进、曲谱与乐理勘误、新乐器 / 新曲目、代码质量与文档都在欢迎之列。开始前请阅读[贡献指南](CONTRIBUTING.md)（参与即表示同意[行为准则](CODE_OF_CONDUCT.md)）。提交前请确保

`npm run typecheck && npm run lint && npm run format:check && npm test && npm run build`

全部通过；**改动音频 DSP 或乐理 / 曲目数据时请同步补充 `test/` 断言**。安全问题请按[安全策略](SECURITY.md) 私下披露，版本变更见[更新日志](CHANGELOG.md)。

---

## 许可证

[MIT License](LICENSE) —— Copyright (c) 2026 **Molo**。

界面视觉灵感来自岭南满洲窗套色玻璃与传统宣纸；乐理内容整理自上述公开资料。感谢 React、Vite、Tailwind CSS、Electron、Motion 与 lucide-react 等开源项目。

---

Made with ❤️ by Molo
