<div align="center">
  <img src="assets/banner.jpg" alt="Pygmalion Brush — Mousai Atelier 07" width="100%">
</div>

<h1 align="center">Pygmalion Brush · Character & Style Pipeline</h1>

<p align="center"><b>Stop re-inventing the same character on every generation — and stop feeding failed images back as references.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/pygmalion-brush"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-pygmalion--brush-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Pygmalion Brush is a standalone Agent Skill for AI image production. It turns a brief, a reference image, or a story into reusable character sheets, style cards, batch generation plans, and QC records.

- Character sheets: extract the cast from text or a group image, then define front/back head, front/back body, outfit, and state variants.
- Style distillation: classify the medium, extract visual grammar and material anchors, and converge through a multi-round test matrix.
- Generation plans: ordered tasks with output paths, reference roles, and acceptance sentences. The default is to plan, not submit.
- Seven-dimension QC for every image, with three verdicts: usable, atmosphere-only, or reject.
- Failed images are removed from the reference chain so the next batch does not inherit the defect.

## Who it is for

**Good fit:** Illustrators, comic artists, character designers, game-art pre-production teams, and small teams that need identity consistency across batches.

**Not a fit:** One-off images that need no continuity, licensing negotiation, or compliance decisions about real people's likeness.

## What you get

- A one-page brief covering purpose, characters, banned elements, delivery count, and acceptance.
- A style card plus test images or a test matrix.
- Character sheets with identity anchors and clean, separate views.
- A batch plan where every row has a path, a reference role, and an acceptance sentence.
- Per-image QC verdicts and a registry of usable assets.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/pygmalion-brush.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/pygmalion-brush/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/pygmalion-brush?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/pygmalion-brush/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R pygmalion-brush ~/.claude/skills/pygmalion-brush

# Codex
mkdir -p ~/.codex/skills
cp -R pygmalion-brush ~/.codex/skills/pygmalion-brush

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R pygmalion-brush .opencode/skills/pygmalion-brush
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Design a character turnaround and batch plan. Give me the sheet and plan first; do not generate yet.
- Distill a reusable style from this reference. Run two test rounds if you have an image tool; otherwise give me the test matrix and prompts.
- Check this batch for identity consistency and hand artifacts, and tell me which images are atmosphere-only.

The skill separates planning from generation so identity anchors exist before any pixels are spent. When no image tool is available, it still produces sheets, prompts, and a QC matrix.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Pygmalion Brush · Character & Style Pipeline 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 960×540, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Pygmalion Brush skill to ...”. Then confirm that the installed folder is named `pygmalion-brush`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Read the brief | One-page brief | Purpose, characters, banned elements, count, acceptance |
| 2. Set style anchors | Style card plus tests or matrix | Two rounds of four test classes, or marked unrendered |
| 3. Build character sheets | Identity anchors and separate views | Clean background, no mixed views, named and registered |
| 4. Write the plan | Task table | Every row has path, reference role, acceptance sentence |
| 5. Generate in order | Images and parameter log | Only approved references; failed images not linked |
| 6. QC | Per-image verdict | Seven dimensions; reject verdict includes instructions |
| 7. Redo or register | Registry | Usable images have a purpose; rejects leave the reference folder |
| 8. Batch consistency | Side-by-side conclusion | Deviations handled; counts reconcile |

## Quality gates

- No generation without a plan and an acceptance sentence.
- Identity references come only from approved character sheets.
- Rejected images never re-enter the reference chain.
- Batch output is compared side by side, not judged one image at a time.

## Common failure modes

- A different face on every image because no identity anchor exists.
- Style words that drift because the medium was never classified.
- A batch with no order, so later images inherit earlier mistakes.
- Hand artifacts that were visible in the reference and copied forward.

## Repository layout

```text
pygmalion-brush/
├── SKILL.md                        # Auto-trigger entry and core workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg                  # 1600×500 series banner
│   ├── demo.png                    # 1792×1024 key visual
│   ├── demo.mp4                    # 15-second, 720p demo (with audio)
│   └── demo.webp                    # 15-second autoplay WebP (20 fps)
├── references/
│   ├── style-distillation.md       # Medium, visual grammar, four test classes, style card
│   ├── character-sheets.md         # Cast extraction, required views, identity anchors, naming
│   └── plan-and-qc.md              # Generation plan, seven-dimension QC, redo loop
└── examples/
    ├── prompts.md                  # Six prompts that route here
    └── character-sheet.md          # Copyable character-sheet template
```

## Independence

This repository is one self-contained folder. It does not require another Mousai Atelier project or a built-in image tool. Without an image tool it degrades to plans, prompts, and checklists; it never claims an image was rendered when it was not.

## Customization

You can change:

- Edit trigger words in `description` to match your team's vocabulary.
- Change style-card fields and material lists.
- Adjust naming rules, directory levels, and registry columns.
- Tighten QC thresholds, for example by rejecting any visible hand defect.

Keep these invariants:

- Keep the rule that generation requires a plan and acceptance sentence.
- Keep identity references limited to approved sheets.
- Keep rejected images out of the reference chain.
- Keep the default of planning rather than submitting generation.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [**Pygmalion Brush** (this project)](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/pygmalion-brush/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/pygmalion-brush&max=100&columns=14" alt="Pygmalion Brush contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/pygmalion-brush/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/pygmalion-brush/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=pygmalion-brush) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/pygmalion-brush&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/pygmalion-brush&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/pygmalion-brush&type=Date" alt="Star history of pygmalion-brush" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：圖像資產 Agent Skill · 角色設定 · 畫風蒸餾 · 批量生成（點開展開）</summary>

**繁中**：圖像資產技能、繪圖 Agent Skill、角色設定、角色三視圖、角色立繪、畫風蒸餾、批量生成、生圖提示詞、漫畫分頁、品質檢查、身份一致性、手部偽影

**English**: character sheet agent skill · character turnaround · style distillation · batch image generation · image prompts · manga pages · art QC · identity consistency · artifact fixes

</details>
