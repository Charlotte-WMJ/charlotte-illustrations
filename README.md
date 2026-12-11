# 夏洛手绘正文配图

> 把中文文章里的判断、流程、状态和隐喻，变成一张张白底、手绘、怪诞但清爽的正文配图。
>
> 16:9 横版 | 夏洛 IP | 纯白手绘 | 少量红橙蓝中文批注 | Codex Skill

---

## 这个仓库是什么?

夏洛手绘正文配图是一个 Codex Skill，用来指导 AI Agent 为中文文章、帖子、博客、Notion 文档和方法论内容生成正文配图。

它不是通用插画 prompt，也不是 PPT 信息图模板。它的核心目标是：先理解文章里的认知锚点，再把其中一个判断、流程、结构、状态或隐喻，变成一张有记忆点的 16:9 手绘解释图。

默认视觉 IP 是 Charlotte-WMJ 的原创角色「夏洛」。夏洛是一颗圆润略扁的五角星，身体以奶油黄 `#FFF0A8` 平涂，轮廓与五官为近黑 `#171717`，右侧单耳口译耳麦的耳罩为炭灰 `#353535`。夏洛用原有的星角完成核心动作，身体重心与道具反应共同表现用力、方向或情绪。

一句话：**让 AI 不只是“配一张图”，而是把文章里的一个关键认知动作画出来。**

---

## 适合谁用

特别适合：

- 写中文文章，需要正文配图和文章插图的人
- 做知识型内容、方法论内容、AI 工作流内容的人
- 想把抽象判断画成具体隐喻的人
- 想要一种比 PPT 信息图更轻、更怪、更有个人识别度的配图风格的人
- 用 Codex 做内容生产，希望稳定复用一套视觉语言的人

不适合：

- 想要商业插画、品牌 KV 或精致扁平插画的人
- 想要传统 PPT 信息图、复杂架构图或流程图的人
- 想要儿童卡通、可爱 IP、表情包风格的人
- 想把大量正文、长段解释或完整课程页塞进一张图里的人
- 需要严格可编辑矢量源文件的人

---

## 它会产出什么

默认输出：

- 16:9 横版正文配图
- 一篇文章的 4-8 张 shot list
- 每张图的主题、核心意思、结构类型、夏洛动作和中文标注建议
- 最终 PNG 图片，保存到 workspace 的 `assets/<article-slug>-illustrations/`

默认不输出：

- PPTX / PDF / Keynote
- SVG / HTML / Canvas 可编辑图
- 商业海报或封面 KV
- 大段文字型信息图

---

## 视觉风格

画风以[《最小闭环》细笔触版](xialuo-illustrations/assets/examples/02-minimum-loop.png)为标准：

- 纯白背景，不要纸纹、米色、阴影、渐变
- 夏洛和圆润简笔道具统一用细板绘笔触，轮廓有笔压变化和自然起伏
- 大量留白，主体只占画面约 40%-60%
- 图里所有文字用自然手写笔画，红、橙、蓝批注少量使用
- 一张图只表达一个核心动作、结构、状态或隐喻
- 夏洛必须参与核心动作，不能只是装饰
- 怪诞、有创意、清爽，但不幼稚、不卖萌

---

## 示例效果

### 两个断点

![两个断点](examples/images/01-two-breakpoints.png)

### 按目的分拣

![按目的分拣](examples/images/02-sort-by-purpose.png)

### 一鱼多吃

![一鱼多吃](examples/images/03-one-fish-many-uses.png)

### 承接路径

![承接路径](examples/images/04-handoff-path.png)

### 信息井

![信息井](examples/images/05-information-well.png)

### 想法压机

![想法压机](examples/images/06-idea-press.png)

### 内容发酵

![内容发酵](examples/images/07-content-fermentation.png)

### 信任桥

![信任桥](examples/images/08-trust-bridge.png)

这些图片是风格校准样例，不是构图模板。使用时应该从当前文章重新发明隐喻，不要照抄旧案例的物件和构图。

---

## 安装

克隆仓库：

```bash
git clone https://github.com/Charlotte-WMJ/charlotte-illustrations.git
cd charlotte-illustrations
```

复制 skill 到 Codex skills 目录：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./xialuo-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后，在 Codex 里使用：

```text
Use $xialuo-illustrations 为这篇中文文章设计并生成 5 张夏洛怪诞正文配图。
```

---

## 怎么用

### 只做配图规划

```text
Use $xialuo-illustrations 先不要生图。
请分析下面这篇文章哪里值得配图，输出 5 张左右的 shot list。
每张图写清楚：放在哪段后、主题、核心意思、结构类型、夏洛在做什么、建议中文标注词。

<粘贴文章>
```

### 直接生成正文配图

```text
Use $xialuo-illustrations 把下面这篇文章生成 4 张夏洛怪诞正文配图。
要求：16:9 横版、纯白背景、有轻重变化、转弯带起伏的近黑手绘细线、少量红橙蓝中文手写批注。

<粘贴文章>
```

### 为单个概念生成一张图

```text
Use $xialuo-illustrations 为“信任不是喊出来的，而是一块证据一块证据铺过去”生成一张正文配图。
画面要怪诞但清爽，夏洛必须承担核心动作。
```

### 去掉图里的标题或错误文字

```text
Use $xialuo-illustrations 帮我编辑这张图，去掉左上角的“流程图”标题，其他内容保持不变。
```

更多示例见 [examples/prompts.md](examples/prompts.md)。

---

## 工作流程

这个 skill 的流程是：

1. 读取文章、Markdown、Notion 内容、截图或用户给的主题
2. 提炼核心观点、认知转折、流程结构和适合视觉化的段落
3. 先输出 shot list：每张图只选一个认知锚点
4. 为每张图选择结构类型：Workflow、系统局部、前后对比、角色状态、概念隐喻、方法分层、地图路线或小漫画分镜
5. 重新发明一个低科技、怪诞但成立的物理隐喻
6. 让夏洛承担核心动作
7. 每张图单独调用图像模型生成
8. 按 QA checklist 检查：白底、留白、夏洛动作、中文标注、非 PPT 感、非旧案例复刻
9. 保存最终 PNG，并报告用途和路径

---

## 目录结构

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── assets/
│   └── ian-wechat-qr.jpg
├── examples/
│   ├── images/
│   │   ├── 01-two-breakpoints.png
│   │   ├── 02-sort-by-purpose.png
│   │   └── ...
│   └── prompts.md
└── xialuo-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   ├── xialuo-reference.png
    │   └── examples/
    └── references/
        ├── style-dna.md
        ├── xialuo-ip.md
        ├── composition-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

真正需要安装到 Codex 的是子目录：

```text
xialuo-illustrations/
```

根目录的 README、LICENSE、NOTICE 和 examples 是 GitHub 分享文档。

---

## 注意事项

- 图片里的中文文字越短越稳定。
- 每张图只讲一个核心结构，不要把文章做成说明书。
- 夏洛必须承担核心动作；如果去掉夏洛画面仍然完全成立，说明夏洛太装饰了。
- 示例图只用于校准线条密度、留白、颜色克制和夏洛参与方式，不要复刻构图。
- AI 图像模型可能出现错字、幻觉标签、风格漂移或多余标题，生成后需要检查。
- 如果中文错字严重，优先减少标注词并重生成。

---

## 相关项目

- [Ian Handdrawn PPT](https://github.com/helloianneo/ian-handdrawn-ppt) — 中文手绘技术 PPT-style 页面图生成 Skill
- [Awesome Claude Code Skills](https://github.com/helloianneo/awesome-claude-code-skills) — Claude Code Skills / Agents / Plugins 精选合集
- [Obsidian + Claude AI Second Brain](https://github.com/helloianneo/obsidian-ai-second-brain) — Obsidian + Claude AI 个人知识库搭建指南

---

## 上游项目与致谢

本项目的夏洛 IP 由 [Charlotte-WMJ](https://github.com/Charlotte-WMJ) 原创。Skill 工作流源自 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)。

**上游作者 Ian (伊恩)** — 产品设计师 / AI Builder

GitHub 万星、Dribbble 万粉，用 AI 做好玩的东西，探索 AI + 自由。

- 网站：[ianneo.xyz](https://www.ianneo.xyz)
- X/Twitter：[@ianneo_ai](https://x.com/ianneo_ai)
- GitHub：[helloianneo](https://github.com/helloianneo)
- Indie Builders 社群：[ianneo.xyz/ib](https://ianneo.xyz/ib)

交流合作加我微信，备注来意：

<p>
  <img src="assets/ian-wechat-qr.jpg" alt="Ian 微信二维码" width="120">
</p>

扫不了就搜微信号 `ianneoxyz`。

---

## License

MIT License. See [LICENSE](LICENSE).
