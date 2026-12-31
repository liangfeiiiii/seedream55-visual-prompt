<div align="center">

# 即梦 Seedream 5.5 视觉提示词助手 · seedream55-visual-prompt

> *把零散想法、参考图和修图要求，直接变成拿来就能贴进即梦的中英文双语 Prompt*

[![Agent Skill](https://img.shields.io/badge/AI-Agent%20Skill-1D1D1F)](seedream55-visual-prompt/SKILL.md)
[![Seedream](https://img.shields.io/badge/Model-Seedream%205.5-0071E3)](#支持场景)
[![Output](https://img.shields.io/badge/输出-中英双语-2E7D32)](#输出效果示例)
[![License](https://img.shields.io/badge/License-MIT-FF8C00)](LICENSE)

<br>

**面向即梦 Seedream 5.5 的 AI Agent Skill，覆盖文生图、单图局部改图、多图参考、商业海报文字、原生 RGBA 透明底与组图创作。**

默认每次输出中英文双语 Prompt 与简短操作建议，不编造商业事实，不堆砌无效画质词。
纯 Markdown 规则包，零外部依赖，支持 Antigravity、Claude Code、Cursor、Codex 等主流 AI Agent。

[为什么做这个](#为什么做这个) · [交给 AI Agent（推荐）](#交给-ai-agent推荐) · [手动安装](#手动安装) · [支持场景](#支持场景) · [输出效果示例](#输出效果示例) · [项目结构](#项目结构) · [许可证](#许可证)

</div>

---

## 为什么做这个

用即梦 Seedream 5.5 生图和改图时，模型对自然语言、局部保留、密集文字排版和原生透明通道的理解已经很强，但平时写提示词还是常踩几个坑：

- 局部修图时把整张图重写一遍，结果没想改的地方跟着飘了；
- 塞了多张参考图，却只写一句“参考这些图”，模型分不清哪张给主体、哪张给光线；
- 做电商海报时，AI 顺手编造了不存在的品牌名、价格或活动日期；
- 画面里要写中文标题，切到英文 Prompt 时又被顺手翻译成了英文。

这套 Skill 把 Seedream 5.5 常用场景的写法拆成主规则、10 类任务细则和完整示范。平时只需要用大白话告诉 Agent 你想出什么图或改哪里，它会直接整理成结构清楚的中文与英文两版 Prompt，顺带标出界面比例、分辨率和生成后需要核对的细节。

---

## 交给 AI Agent（推荐）

支持 **Antigravity、Claude Code、Cursor、Codex** 等支持 `SKILL.md` 规范的 AI Agent，复制下面两步发给它即可。

### 第一步：让 Agent 自动下载并安装为全局 Skill

把下面这句话直接发给你的 AI Agent：

```text
帮我克隆 https://github.com/liangfeiiiii/seedream55-visual-prompt.git 到本地，把其中的 seedream55-visual-prompt 目录安装配置成你的全局技能。
```

### 第二步：直接派活，生成中英文双语 Prompt

装好之后，把你的想法、参考图说明或修图要求丢给它，例如：

**场景 1：带中文文案的商业海报**

```text
用 seedream55-visual-prompt 帮我写一张新品冷萃咖啡的竖版商业海报提示词，主标题写“夏夜冷萃”，副标题写“低温慢萃 12 小时”，品牌名和价格先留占位符。
```

**场景 2：单图局部修改（保持原图其他部分不变）**

```text
用 seedream55-visual-prompt 帮我改图：图1里人物穿的是黑色皮夹克，我只想把外套换成浅卡其色灯芯绒夹克，人物脸部、动作和背景街景全部不要动。
```

**场景 3：原生 RGBA 透明底素材**

```text
用 seedream55-visual-prompt 帮我写一个 3D 毛绒小熊猫坐姿玩偶的透明背景素材提示词，要求边缘绒毛干净，直接出透明底 PNG。
```

---

## 手动安装

如果你想手动克隆并放到本地技能目录：

```bash
# 克隆仓库
git clone https://github.com/liangfeiiiii/seedream55-visual-prompt.git
```

然后把仓库里的 `seedream55-visual-prompt/` 文件夹复制到对应工具的全局技能目录：

- **Antigravity**：`~/.gemini/config/skills/seedream55-visual-prompt/`
- **其他兼容 Agent**：放入各自的 `skills/` 或 `.agents/skills/` 目录即可。

---

## 支持场景

| 你会用到 | 它解决什么 |
|---|---|
| 中英文双语同步输出 | 默认同时给中文 Prompt 与 English Prompt，语义一致；中文用 `@图片1`，英文用 `Image 1`，画面内中文文案在英文版中原样保留不乱译 |
| 单图编辑与多轮微调 | 采用“只写本轮增量 + 明确不变锚点”写法，避免局部修图时把未改动区域一起重绘 |
| 多图参考与图生图 | 逐张写明 `@图片1`、`@图片2`、`@图片3` 各自负责主体、光线还是场景，避免照搬无关文字与商标 |
| 海报与密集文字排版 | 用双引号准确包裹逐字文案，同时交代字体风格、颜色、位置与字号层级，不编造未提供的价格或品牌信息 |
| 原生 RGBA 透明底素材 | 将透明背景要求前置，明确排除白底与棋盘格，并补充发丝、毛绒、薄纱、玻璃等边缘细节写法 |
| 组图与系列视觉 | 覆盖连续动作图、多格分镜、角色三视图与系列套图，锁定跨图一致性锚点并逐项写明变化 |
| 扩图与界面参数解耦 | 正文只写构图方向与留白，画幅比例（如 `3:4`、`16:9`）和分辨率（`2K`、`4K`）统一在“建议”栏提醒于界面设置 |

完整 10 类任务执行细则见 [seedream55-visual-prompt/references/task-guides.md](seedream55-visual-prompt/references/task-guides.md)。

---

## 输出效果示例

每次调用默认输出三段固定结构，可直接复制使用（更多示范见 [examples.md](seedream55-visual-prompt/references/examples.md)）：

### 中文 Prompt
> 以 @图片1 为底图，仅修改画面中人物身上穿的黑色皮夹克，将其替换为浅卡其色灯芯绒外套，保留自然折痕与袖口厚度，衣领和拉链结构自然贴合身形。保持人物面部五官、发型、表情、站姿、手部动作、裤子、背景街景、原构图与光线方向完全不变，新外套的受光面与阴影和原图环境光自然融合。

### English Prompt
> Using Image 1 as the base image, edit only the black leather jacket the person is wearing and replace it with a light khaki corduroy jacket, featuring natural fabric folds, realistic cuff thickness, and a collar and zipper that fit the body naturally. Keep the person's facial features, hairstyle, expression, posture, hands, pants, street background, original framing, and lighting direction completely unchanged. Match the new jacket's highlights and shadows seamlessly to the ambient light of Image 1.

### 建议
1. 在即梦输入框中上传原图并通过 `@` 关联为 `@图片1`。
2. 生成后重点检查领口、手腕与原图皮肤或背景交界处的边缘是否自然。

---

## 项目结构

```text
seedream55-visual-prompt/
├── seedream55-visual-prompt/
│   ├── SKILL.md                     # 主技能入口（核心原则、引用规则、双语规范与输出格式）
│   └── references/
│       ├── task-guides.md           # 10 类任务的细分执行标准（按需加载）
│       └── examples.md              # 4 组典型场景的双语完整示范（按需加载）
├── README.md
└── LICENSE
```

---

## 许可证

本项目基于 [MIT License](LICENSE) 开源，允许自由使用、修改和分发（包括商业用途），前提是保留原始版权声明与许可声明。完整条款请参阅 [LICENSE](LICENSE) 文件。

Copyright © 2026 FEIS DESIGN
