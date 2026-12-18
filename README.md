# Vibe 人物志

抖音人物志短片，用代码一帧一帧画出来。给一个人物，先看前 20 秒，确认对味再做全片。

我做了 31 集，最高一集《耕者有其田！》16.6 万播放、1 万赞。这个仓库是整套生产系统：skill、渲染引擎、方法论。

他拆爆款做通用讲解，我只做人物志：史料只信一手来源，网传鸡汤和假遗言一律不用。

<img src="assets/demo.gif" width="360" alt="宣传片开头：16.6万人看过这集，它没有一帧是拍的">

上面这段宣传片也是用这个 skill 本身做的。

**English:** Not a general explainer — a biographical-film system. 31 episodes published on Douyin, best 166K views, primary sources only. Every frame drawn by code (Canvas + Playwright + ffmpeg). Install: `npx skills add quill7777777/vibe-renwuzhi`

## What's new

- 2026-12-18 首屏演示 GIF、一条命令安装、SKILL 描述双语重写（只做人物志，通用讲解划界）

![数据](assets/stats-166k.jpg)

![封面](assets/cover-wall.jpg)

## 这片子长什么样

没有配音。底部一行字幕，画面把这句话演出来。全片是代码一帧一帧画的（Canvas + Playwright 截图 + ffmpeg 合成），1920×1080，30 帧。

一集大概这么做：先查史料，只信一手来源，网传的鸡汤和假遗言一律不用；然后找一条主线把人物串起来，不按年份念简历；画面分五层，防空；先做前 20 秒，我看过没问题才做全片。细节都写在 [docs/METHODOLOGY.md](docs/METHODOLOGY.md) 里，那是我返工几次之后总结的。

## 做过谁

邓小平《一分钟》、康珠扎西《一箱钱》、董存瑞、彭湃、桑卡拉、四行仓库、袁隆平、张桂梅、霍去病、切·格瓦拉、白求恩、李大钊、邱少云、小岗村、两弹一星……ep01 到 ep31，还有四川、成都的系列篇。

想看我做谁，开个 issue 说一声。

## 怎么用

这是个给 AI 编程助手用的 skill，Claude Code、Codex 都行。最懒的装法：把这个仓库链接发给你的 agent，让它自己装。或者一条命令：

```bash
npx skills add quill7777777/vibe-renwuzhi
```

装完再补渲染要用的东西（在装好的 skill 目录里跑）：

```bash
pip install -r requirements.txt
python -m playwright install
python engine/get_fonts.py
```

还要装 Chrome 和 ffmpeg。字体没放仓库里，跑上面那条命令自己下。

不想用 npx 的话，手动 clone 也一样：

```bash
git clone https://github.com/quill7777777/vibe-renwuzhi.git
# 放进 skills 目录：Claude Code 是 ~/.claude/skills/，Codex 是 ~/.codex/skills/
```

装好之后跟你的 AI 说一句「用 vibe 人物志做一条片子」，给它一个选题就行，它会按 [SKILL.md](SKILL.md) 的流程走。

想自己手动跑：

```bash
python scripts/new_film.py <工程目录> --world C
python engine/render.py <工程目录> --serve
python engine/render.py <工程目录> --jobs 4
python engine/audio.py <工程目录>
```

BGM 我不烤进片子里，发的时候自己在抖音叠。


## 你说什么，会发生什么

| 你说 | 它做 |
|---|---|
| 「用人物志给 XX 做一集」 | 查一手史料→找主线→分镜→先出前 20 秒给你审→全片 |
| 「照《耕者有其田！》那个感觉做 XX」 | 按那集的结构和画风套新人物 |
| 「只帮我写文案，先别画」 | 只出史料表和字幕文案 |
| 「第三镜太空了，改一下」 | 只重做那一镜，截图给你看 |

## 几个我踩过的坑

- 别画代码假人，画出来必翻车。人物要么用真照片做双色调，要么远景背影，要么干脆只拍他的东西，物在人在。
- 画面空是最常见的问题。五层视差缺一层就打回重做。
- 先写文案再想画面，十有八九画不出来。先找形象，画不出的句子就改句子。
- 前 20 秒定生死。先审开头，再铺全片，别一口气做完才发现不对。

## 目录

```
SKILL.md            给 AI 的执行流程
engine/             渲染引擎
references/         视觉、文案、外观的参考
scripts/            新建工程的脚本
docs/METHODOLOGY.md 方法论全文
assets/             演示 GIF、数据图和封面
```

---

AI生成视频 · AI短片 · 人物志 · 知识科普 · 抖音 · 短视频自动化 · AI导演 · vibe coding · Claude Code skill · Agent Skill

## English

I make biographical short films with AI and post them on Douyin. 30+ episodes so far; the best one hit 166K views and 10K likes. This repo is the whole setup: the agent skill, the rendering engine, and the methodology I wrote after a few rounds of rework.

No voiceover — one subtitle line at the bottom, and the screen acts it out. Every frame is drawn by code (Canvas + Playwright + ffmpeg), 1920×1080 @ 30fps.

To use it: `npx skills add quill7777777/vibe-renwuzhi`, then install the requirements and run `python engine/get_fonts.py` in the installed skill folder, and give your agent a topic. Needs Chrome and ffmpeg.

AI video generation · AI short film · AI documentary · automated video pipeline · programmatic video · code-driven animation · vibe coding · Claude Code skill · agent skills · storytelling · Douyin · TikTok

MIT license. Historical photos and music aren't in this repo — sort out your own rights for those.

