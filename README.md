![Viral Video Director Cover](cover.png)

# Viral Video Director · 爆款视频逆向导演 Skill

> **把任意百万播放商业短片反编译成可永久复用的 AI 导演 `SKILL.md`，告别文生视频盲抽废片与跨镜头换脸换壳。**

- **55 行开箱即用核心源码**：[`SKILL.md`](SKILL.md)（内置 **35 词同源物理定妆死锁** + **20 项反塑料封杀令** + **黄金 20 秒四镜节奏** + **≤50 词图生视频减法与双层原生拟音**）
- **两段通用逆向扒片指令**：[`prompts/01_reverse_video_anatomy.md`](prompts/01_reverse_video_anatomy.md) → [`prompts/02_compile_director_skill.md`](prompts/02_compile_director_skill.md)（10 分钟把任意爆款原片铸成你自己的专属导演 Skill）
- **真金白银实测验证**：按本 Skill 一次直出 20 秒四镜博朗风「雨夜金属旋钮麦克风」原生带声商业短片，全链路净成本仅 **`$2.30`**。

---

## 实测成片效果（`$2.30` 一次直出 20 秒四镜原生带声商业大片）

横跨远景、50mm 微距、人手旋钮交互与 45 度定格海报四个机位，哑光砂岩铝合金筒身、黄铜滚花旋钮与冷雨窗景色温 100% 严丝合缝，零跨镜换壳：

![20 秒四镜实测动态成片 2x2 同屏](assets/demo_20s_four_shots_reel.gif)

---

## 1 分钟快速上手（零代码小白到终端玩家三选一）

### 方式 1 · 一条命令安装（Claude Code / Codex / Cursor / Antigravity）

```bash
npx skills add ayi-ai/viral-video-director
```

或手动克隆到你的项目 `.agents/skills/` / `~/.claude/skills/` 目录：

```bash
git clone https://github.com/ayi-ai/viral-video-director.git
```

### 方式 2 · 纯小白零代码使用（Cherry Studio / 任意大模型网页对话框）

1. 打开 [`SKILL.md`](SKILL.md)，点击右上角 **Copy** 复制全部 55 行内容；
2. 粘贴到 Cherry Studio 助手的「系统提示词」栏（或直接发给任意对话窗口作为开场指令）；
3. 输入一句话产品/故事主题（例如：`雨夜胡桃木书桌上的哑光砂岩铝合金旋钮麦克风 20 秒首发短片`），即可一次性吐出 4 张 `16:9` 同源首帧生图词 + 4 段 `≤50` 词图生视频运镜拟音指令。

---

## 核心架构与四步流水线

![55 行导演 SKILL.md 架构解剖](assets/skill_anatomy.png)

| 阶段 | 核心任务 | 推荐工种组合 |
| :--- | :--- | :--- |
| **Step 01 · 逆向扒片** | 上传 15~30s 爆款原片，运行 [`Prompt 1`](prompts/01_reverse_video_anatomy.md) 拆解 5 维物理参数 | `Gemini 4 Carbon` / `Gemini 4 Argon`（原生音视频多模态） |
| **Step 02 · 铸造 Skill** | 运行 [`Prompt 2`](prompts/02_compile_director_skill.md) 脱敏编译为永久通用 `SKILL.md` | `GPT-6.3 Astra`（日常改本可切 `Qwen4 Max` / `GLM 5.3 Flash`） |
| **Step 03 · 同源锁帧** | 严格锁死前 35 个英文物理定妆词，先出 4 张 `16:9` 高清首帧确认零瑕疵 | `Nano Banana 3` / `GPT Image 2.6` |
| **Step 04 · 带声直出** | 首尾帧模式 + 开启原生声音，喂入 `≤50` 词减法指令输出 4×5s 原生带声成片 | `Wan3.0 Video`（空间运镜）/ `MiniMax H3`（手部微动拟音） |

---

## 目录结构

```text
viral-video-director/
├── SKILL.md                               # 55 行开源商业导演 Skill 源码（开箱即用）
├── prompts/
│   ├── 01_reverse_video_anatomy.md        # Prompt 1：五维视听基因逆向拉片指令
│   └── 02_compile_director_skill.md       # Prompt 2：脱敏编译通用导演 SKILL.md 指令
├── assets/
│   ├── demo_20s_four_shots_reel.gif       # $2.30 实测 20s 四镜同屏成片动图
│   └── skill_anatomy.png                  # 55 行 Skill 四大模块架构图
├── cover.png                              # 项目主视觉封面
└── LICENSE                                # MIT License
```

---

## 作者与交流

- **作者**：阿绎（[@AYi_AInotes](https://x.com/AYi_AInotes)）
- 如果这套导演 Skill 帮你省下了抽卡废片钱，欢迎顺手点一个 **Star ⭐** 支持持续更新！
