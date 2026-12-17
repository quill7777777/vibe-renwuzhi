# Vibe 人物志 · vibe-renwuzhi

**用 AI 做电影感人物志短片的完整生产系统** —— 史料深挖、剧作结构、代码逐帧画面、Foley 音效、自动验收，一套跑通了 30+ 集的 AI 导演工作流。

> ⭐ 如果这个系统帮你做出了一集像样的片子，点个 Star——这是我继续更新下一集和方法论的动力。
> ⭐ Star this repo if it helps you ship a film worth watching — it's what keeps the next episode and methodology update coming.

![作品数据](assets/stats.svg)

| 指标 | 数据 |
|---|---|
| 已发布作品 | 30+ 集（ep01–ep31，另有系列篇与宣传片） |
| 最高单集播放 | **16.6 万**《耕者有其田！》 |
| 该集点赞 | 1 万 |
| 该集分享 / 收藏 | 1841 / 1407 |

![封面墙](assets/cover-wall.svg)

## 这是什么

抖音「Vibe 知识大赏」式的人物志 / 知识科普短片：没有人声口播，观众读底部一行字幕，同时看屏上把这句话**演出来**。全片由代码逐帧画出（Canvas + `seek(t)` + Playwright + ffmpeg），1920×1080、30fps。

这不是一个玩具 demo。每一集都走同一套流程：权威史料深挖 → 单一情感脊椎的剧本 → 对仗工整的标题 → 配乐踩点 → 5 层视差画面防空 → Gate 1 导演看图验收 → 自动质检。方法论全文在 [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md)，给 AI Agent 的执行流程在 [`SKILL.md`](SKILL.md)。

关键词：AI生成视频 · AI短片 · 人物志 · 知识科普 · 抖音爆款 · 短视频自动化 · AI导演 · vibe coding · Claude Code skill · Agent Skill · AI filmmaking · AI documentary · automated video pipeline · programmatic video · code-driven animation

## 作品列表（节选）

ep01–ep31 主要集数包括：

- 邓小平《一分钟》——距香港回归 132 天的遗憾
- 《耕者有其田！》——16.6 万播放，账号最高
- 康珠扎西《一箱钱》、张桂梅、袁隆平、董存瑞、彭湃
- 霍去病、切·格瓦拉、托马斯·桑卡拉、白求恩、李大钊
- 四行仓库《孤军》、邱少云、小岗村、两弹一星
- 《病隙》、混沌蝴蝶、星际穿越、All Tomorrows
- 另有四川 / 成都系列篇与学校宣传片

选题想看谁？开个 Issue 提名，下一集可能就是他。

## 怎么装

这是一个 **Agent Skill**，给 Claude Code、Codex 等 AI 编程助手用：

```bash
git clone https://github.com/quill7777777/vibe-renwuzhi.git
# 把仓库放进你的 Agent 的 skills 目录，文件夹名保持 vibe-knowledge-film 或 vibe-renwuzhi 均可
# Claude Code 常见位置：~/.claude/skills/vibe-renwuzhi
# Codex 常见位置：~/.codex/skills/vibe-renwuzhi

pip install -r requirements.txt
python -m playwright install
python engine/get_fonts.py   # 字体是开源字体，不放进仓库，跑一次自动下载
```

还需要本机装有 Google Chrome 和 ffmpeg（渲染脚本打开本机 Chrome 逐帧截图）。

## 怎么用

把一个选题或一份文案丢给你的 Agent，说一句「用 vibe 人物志做一条片子」。它会按 `SKILL.md` 的流程走：立题和事实表 → 给每个概念找形象 → 文案和分镜表一起写 → 选外观（夜曲 / 寓言两套）→ 先做最难的一镜 → 前 30 秒样片确认 → 铺全片 → 声音 → 终检。

手动建工程：

```bash
python scripts/new_film.py <工程目录> --world C    # C=夜曲，B=寓言
python engine/render.py <工程目录> --serve         # 浏览器预览
python engine/render.py <工程目录> --sheet 16      # 均匀 16 帧拼图自查
python engine/render.py <工程目录> --det           # 确定性自检
python engine/render.py <工程目录> --jobs 4        # 全片渲染
python engine/audio.py <工程目录>                   # 合成 Foley 音效出成片
```

工程建在你自己的项目目录里，不要建在这个 skill 目录里。BGM 不烤进正片，发布时自己叠加。

## 仓库结构

```
SKILL.md                  给 AI Agent 的完整执行流程（八条规矩 + 九步流程）
engine/                   VK 渲染引擎：render.py / vk.js / vk-kit.js / audio.py / get_fonts.py
references/               讲解设计、视觉语法、文案、外观、引擎 API 参考
scripts/new_film.py       新建一集工程骨架
docs/METHODOLOGY.md       人物志全链路导演与制作方法论（史料/剧作/标题/踩点/画面/验收）
assets/                   作品数据与封面墙
```

## 几条铁律（摘自方法论）

1. **先找形象，再写文案。** 画不出来的句子，改句子。配图不是讲解。
2. **人物零翻车：绝不画代码假人。** 真照双色调融合、远景背影剪影、或「物在人在」的第一人称静物，三选一。
3. **画面防空：5 层视差缺一层打回。** 每镜都要有大气底、远景阵列、中景静物簇、前景暗框、物理微动画。
4. **史料只采信一手权威信源**，网传鸡汤和伪遗言进禁用清单。
5. **先审前 20 秒再做全片**，导演亲自看图，不轻信文字自检。

## English

**vibe-renwuzhi** is a complete AI filmmaking system for cinematic biographical short films （人物志） and knowledge-explainer videos — the style behind 30+ published episodes on Douyin (TikTok China), with the best episode reaching **166K views, 10K likes, 1,841 shares and 1,407 saves**.

No voiceover: viewers read one subtitle line while the screen acts it out. Every frame is drawn by code (Canvas + deterministic `seek(t)` + Playwright + ffmpeg), 1920×1080 @ 30fps. The repo ships an Agent Skill (`SKILL.md`) for Claude Code / Codex, the VK rendering engine, visualization-design references, and a full director's methodology: primary-source fact-checking, single-spine screenwriting, music beat-mapping, 5-layer parallax anti-empty visuals, and gated visual QA.

Keywords: AI video generation, AI short film, AI documentary, automated video pipeline, programmatic video, code-driven animation, vibe coding, Claude Code skill, agent skills, AI director, storytelling, content creation, Douyin, TikTok, ffmpeg, canvas.

Install: clone the repo into your agent's skills directory (`~/.claude/skills/` or `~/.codex/skills/`), run `pip install -r requirements.txt`, `python -m playwright install`, and `python engine/get_fonts.py`. Requires local Chrome and ffmpeg. Then give your agent a topic and say "make a vibe biographical film".

## 许可

MIT，见 [`LICENSE`](LICENSE)。历史照片、BGM 等第三方素材不在本仓库内，使用时请自行确认版权；成片中的事实请以一手信源为准。

---

> ⭐ 30+ episodes shipped, 166K views on the best one. Star it if you want the next methodology update.
> ⭐ 30 多集已发布，最高 16.6 万播放。想看下一版方法论更新，就点个 Star 吧。
