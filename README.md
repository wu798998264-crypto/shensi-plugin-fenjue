# 焚决 v2.1.8

全包共 **27 项**高内聚创作与素材技能，神思笔记 0.0.20 及更新版使用扩展插件包，Codex 使用技能压缩包（内置 Windows 独立触手执行器）。

## 本次核心升级（v2.1.8 · 全视频导演单条上限升级 45 秒 × 触手画布默认优选 `wan` 视频模型）

- **全系视频导演单条最长时长统一升级至 45 秒（适配 `wan` 45 秒长视频模型）**：
  - **超创导演（`super-video-director`）**：单条提示词上限由 `30.0 秒` 升级至 **`45.0 秒`**，防碎片化优先合卡区间拓展至 **`25.0–45.0 秒`**（适配 `wan` 45 秒长视频能力，兼容 Seedance 等主流视频模型，用户指定 15s/30s 短时长模型时按需收束）；完整保留弹性台词语速律（常规 3 字/秒、紧急 3.5–4.5 字/秒、硬顶 5.0 字/秒）与同源轻量武戏模块；
  - **动作导演 v6.0（`action-director`）**：高密度快打按自然回合优先落在 **15–30 秒精段**防动作糊乱，中低密度连续叙事动作与大场面单条上限统一支持至 **45 秒**（多段长打戏同步支持 15–30 秒精段或最长 45 秒连续长段）；
  - **音乐视频导演 v2.3（`music-video-director`）**：常规单段推荐拓展至 **15–45 秒**按完整主歌/副歌乐段与整数小节自然落界，单条最长上限升级至 **45.0 秒**，原有 MV / 演唱 / 多成员轮唱 / 歌词集中前置 / 观众非同步防克隆与负面词铁律 100% 保持；
  - 同步对齐 `super-asset-director`、`short-video-script`、`absurd-documentary`、`video-observation.md`、`fenjue-router` 与 `fenjue-routing.md` 中的下游交接时长口径。
- **触手（`chushou`）分段上限 45 秒 × 神思画布/白板默认优先选用 `wan` 视频模型**：
  - 视频分镜与画布分段单条上限同步升级至 **45 秒**（复刻原片仍忠于原始时长与说话节奏，不为凑满 45 秒注水）；
  - 新增**神思画布/白板执行默认视频模型硬规则**（覆盖 `board_import_plan`、`board_edit`、`board_prepare_segments`、视频节点草稿 `coreGenerationDrafts` 与任务配置）：落板前先调用 `video_profiles` / `models_list` 扫描已启用视频配置，自动优先匹配并选中 `wan` 系列配置（`wan` / `wanx` / `万相`，不区分大小写；多配置优先默认或最高版本/支持 45 秒的配置）；仅用户显式指定其他模型时遵从用户指定；若环境尚未配置 `wan`，则回退至系统默认视频模型并在交付/执行前明确提醒用户。
- **四端完全对齐与资产无损保留**：
  - 同步对齐 Antigravity 本地全局、焚决源包（`pkg/`）、神思笔记扩展插件、Codex 技能包（保留完整 Windows 触手运行库并更新触手规则文档）及 GitHub Release；
  - `super-asset-director v1.4`、`script-format.md`、`blocking-sketch.md` 及麒麟 11 技能原样完好保留。

## 核心架构特性（继承自 v2.1.0 – v2.1.7）

- **全链路创作矩阵与独立拆解**：
  - 短剧（`short-drama-script` 含小说改短剧黄金五步引擎）与长篇小说（`novel-long-writing`）共用一本记忆（`references/shared/story-memory-protocol.md`），审核统一只挑错不改稿，全局坚持只管体验不数数、去 AI 味防矫枉过正；
  - 自媒体/短视频 4 技能独立隔离：`wechat-article`（公众号文章创作）、`wechat-illustration`（公众号配图）、`short-video-script`（剧情类短视频）、`absurd-documentary`（荒诞纪录片解说）；
  - 完整保留 **超创资产skill（`super-asset-director` v1.4，五大核心板块 + V5 融合版人物高定定妆照）**、**三大视频导演**（`super-video-director`、`action-director v6.0`、`music-video-director v2.3`，全系支持最长 45 秒、同源 7/8 栏骨架、影视对标双写与视频轻量化 1 句材质点睛）、**视觉高燃点重构（`visual-impact-director`）**、**触手（`chushou`，45 秒上限 + 神思画布默认优先 `wan`）**及 **麒麟 11 技能（`qilin-01` ~ `qilin-11`）**。
- **全包纯净度校验**：
  - 全包共 **27 项**技能、**109 份**包内文件、**119 条**总挂载项，通过 **0 孤儿、0 断链、0 问题**完整性校验。

## SHA-256

- `thirdparty.fenjue-2.1.8.plugin.json`　`b79eb70a203e44dd47cae8ac7a971e50bdd3f5ba5d466896717f8c8e18e8370f`
- `fenjue-codex-skill-2.1.8.zip`　`57b73136fe08ca355d3c460bbab9aeffb7f09b3ac628f570e4f018b62feef1cc`
