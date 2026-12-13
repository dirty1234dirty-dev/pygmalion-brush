<p align="center">
  <img src="assets/banner.jpg" alt="Pygmalion Brush — Mousai Atelier 07" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/pygmalion-brush"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-pygmalion--brush-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-F472B6?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/pygmalion-brush/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/pygmalion-brush?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/pygmalion-brush/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Pygmalion Brush · 角色与画风流水线

> Mousai Atelier（缪思工坊）系列第 07 个项目 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush) 制作。


把角色需求、参考图与故事，变成可重复使用的设置资产、生成计划与通过检查的图片。Mousai Atelier（缪思工坊）系列项目之一，单独安装即可使用。

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 制作与维护；Agent 要稳定跑起来，还需要一个可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush) 是 OLITHM 自营的 **统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；稳定分组可用率 99%+，上游真出错才自动切换，模型绝不降级，按量计费、逐条可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush"><img alt="模型广场" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush"><img alt="API 文档" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客户端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 这是什么

AI 出图最常见的浪费，不是算力，而是没有资产管理：同一角色每张图都重新发明，画风每次靠形容词猜，批量生成没有顺序，失败图又被拿去当下一次的参考。

Pygmalion Brush 处理四件事：

- **角色设置**：从文本或群像抽出角色，创建头部正背面、身体正背面、服装与状态变体。
- **画风蒸馏**：判断媒介大类，抽取视觉语法与材质锚点，用多轮测试收敛成画风卡。
- **生成计划**：把生成拆成有顺序、有输出路径、有参考图角色、有验收条件的任务表；缺省不直接提交生成。
- **品质检查**：用七个固定维度检查每张图，给出可用、只作气氛、退回三种判定。

适合：个人插画、漫画、角色设置、游戏美术前期、需要跨批量维持身份一致的小团队。

不适合：只要单张、一次性、不需要延续性的图；也不处理授权谈判或真实人物肖像的合规判断。

## 安装

每个 Agent 客户端都有自己的 skills 目录。把本文件夹拷贝进去，并将文件夹改名为 `pygmalion-brush`：

```bash
# 取得项目
git clone https://github.com/dirty1234dirty-dev/pygmalion-brush.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R pygmalion-brush ~/.claude/skills/pygmalion-brush

# Codex
mkdir -p ~/.codex/skills
cp -R pygmalion-brush ~/.codex/skills/pygmalion-brush

# OpenCode（装在项目内）
mkdir -p .opencode/skills
cp -R pygmalion-brush .opencode/skills/pygmalion-brush
```

其他支持 Agent Skills 的客户端（Qoder、Cursor、Gemini CLI 等），把文件夹放进它的 skills 目录即可，路径以官方文档为准。安装后开新会话，直接说需求，Agent 会依 `description` 自动加载。

> 一次只装你要的项目，不要把整个系列仓库塞进 skills 目录。

## 快速开始

```text
帮我设计角色三视图并批量出图，先给设置卡和计划，不要直接生成。
```

```text
从这张参考图蒸馏出可复用的画风；有生图工具就做两轮测试，没有就给我测试矩阵与提示词。
```

```text
检查这批生成图的身份一致性和手部伪影，告诉我哪些只能当气氛参考。
```

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Pygmalion Brush 15 秒自动播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 会自动循环播放；[点击打开有声 MP4](assets/demo.mp4)（1280×720，附原创环境音）。

画面为以生成式工具制作的原创示意，用来说明工作流与交付型态；视频由主视觉的慢速运镜、功能字幕与进度条构成，不是实际软件接口，也不含第三方商标图像或素材。

## 自动触发怎么运作

- `description` 同时写了能力、英文意图与双语触发词，例如「角色三视图」「画风蒸馏」「批量出图」「character sheet」「style distill」。
- 用户提到角色设置、立绘正背面、漫画页、参考图资产、生成图质检时，应命中本技能。
- 若只是排版、海报或演示文稿，不应命中；这些属于视觉设计决策，不需要角色资产流程。
- 要缩小触发范围，改 `SKILL.md` 的 description 即可，工作流不必动；要扩大，加入你团队实际会说的词。

## 工作流

| 阶段 | 产出 | 完成条件 |
|---|---|---|
| 读懂演示文稿 | 一页需求摘要 | 用途、角色、禁用元素、交付数与验收方式齐全 |
| 定画风锚点 | 画风卡＋测试图或测试矩阵 | 有工具时两轮四类已读图；无工具时标记未渲染 |
| 建角色设置卡 | 身份锚点＋独立视图 | 背景干净、无混景别、命名入库 |
| 写生成计划 | 任务表 | 每列有路径、参考角色与验收句 |
| 按序生成 | 图片与参数纪录 | 只引用已验收参考，失败图不回链 |
| 品质检查 | 逐张判定 | 七维度有结论，退回有指令 |
| 重做或登记 | registry | 可用图有用途，退回图移出参考目录 |
| 批量一致性 | 并排比对结论 | 偏离项有处理，数量对得上 |

## 目录结构

```text
pygmalion-brush/
├── SKILL.md                        # 自动触发入口与内核工作流
├── README.md                     # 使用说明
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                    # 1792×1024 主视觉
│   ├── demo.mp4                    # 15 秒、720p 演示视频（有声）
│   └── demo.webp                    # 15 秒自动播放 WebP（20 fps）
├── references/
│   ├── style-distillation.md       # 媒介判断、视觉语法、四类测试、画风卡
│   ├── character-sheets.md         # 角色抽取、必要视图、身份锚点、命名
│   └── plan-and-qc.md              # 生成计划表、七维度质检、重做循环
└── examples/
    ├── prompts.md                  # 六条会路由到本技能的提示词
    └── character-sheet.md          # 可拷贝的角色设置卡模板
```

## 独立性

本项目是完整、可单独发布的 Skill：自带入口、方法文档、范例与 AGPL-3.0 授权，不依赖系列中的其他项目，也不引用项目外路径。缺少生图工具时，会降级为计划、提示词与检查表，工作流仍可走完。版本与更新以本文件夹为单位。

## 客制化

可以改：

- `description` 的触发词，对齐团队用语。
- 画风卡的字段与材质清单。
- 命名规则、目录层级、registry 字段。
- 品质检查的判定门槛（例如更严格地拒绝手部瑕疵）。

不要破坏：

- 生成前必须有计划与验收句。
- 身份参考只能来自已验收的设置图。
- 退回图不得留在参考链。
- 缺省不提交生成，需用户明确要求。

## 系列导览

十个项目彼此独立；你现在看的是第 07 个。只安装这一个也能完整运作。

| # | 项目 | 一句话 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求变成有镜头语言的动画与视频提示词 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 从游戏企划到 2D 可玩原型，管手感、关卡与数值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 学术检索、精读、写作、润色、审稿回复的完整流水线 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 论文配图从分析、定风格、出图到可编辑 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、写稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海报、信息图、演示文稿、Logo、公众号排版的视觉决策 |
| 07 | **Pygmalion Brush**（本项目） | 角色设置、风格蒸馏、漫画分页与批量出图质检 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 变更计划、合并冲突、架构图、HTML 原型与 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的制作路线、检查表与交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、验证、评测、维护你自己的 Agent Skill |

## 由 OLITHM 制作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush"><img src="https://img.shields.io/badge/OLITHM-olithm.com-F472B6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多项目"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush) 的开源 Agent Skills 系列。若你需要 LLM API 中转、下载工具、自动化或客制技能，欢迎从官网开始。

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/pygmalion-brush/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/pygmalion-brush&max=100&columns=14" alt="Pygmalion Brush · 角色绘图工坊 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/pygmalion-brush/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个技能由社群一起打磨：回报触发错误、补充范例、修正文档，都会让它更可靠。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/pygmalion-brush/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 授权

本项目以 GNU AGPL-3.0 授权发布。可商用、可修改、可再发布；所有文本、示例与程序均为原创，项目内不含其他项目的代码，也不标注来源。若将修改版作为网络服务提供，必须依 AGPL 提供对应源码。

## English summary

Pygmalion Brush is a standalone Agent Skill for AI image production. It turns a brief, a reference image, or a story into reusable character sheets, style cards, batch generation plans, and QC records. It classifies the medium before distilling style, defines required character views and identity anchors, keeps failed assets out of the reference chain, and defaults to planning rather than submitting generations. It runs without any other project in the series and without a built-in image tool, falling back to plans, prompts, and checklists.

---

<details>
<summary>🔎 关键词 / Keywords：图像资产 Agent Skill · 角色设置 · 画风蒸馏 · 批量生成（点开展开）</summary>

**繁中**：图像资产技能、绘图 Agent Skill、角色设置、角色三视图、角色立绘、画风蒸馏、批量生成、生图提示词、漫画分页、品质检查、身份一致性、手部伪影

**English**: character sheet agent skill · character turnaround · style distillation · batch image generation · image prompts · manga pages · art QC · identity consistency · artifact fixes

</details>
