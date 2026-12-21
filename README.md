# 焚决 v2.1.7

全包共 **27 项**高内聚创作与素材技能，神思笔记 0.0.20 及更新版使用扩展插件包，Codex 使用技能压缩包（内置 Windows 独立触手执行器）。

## 本次核心升级（v2.1.7 · 动作导演 v6.0 大道至简结构化单文件版 × 超创武戏模块瘦身解耦）

- **动作导演升级为 v6.0（大道至简结构化单文件版，`action-director`）**：
  - **与超创同源的 7/8 栏声画合一骨架**：废除冗余十栏与独立音轨/连戏套壳，与 `super-video-director` 统一顶部声明、`[摄像机型号]`、`[画面质感]`、`[光照效果]`、`[初始空间关系]`、`[画面内容]` 与 `[负面提示词]`（仅在有参考图/视频时顶部增列 `[参考源职责]`），关键撞击与声响就近写入分镜句尾实现声画合一；
  - **3 条高杠杆底层物理原则**：聚焦「一镜看清一件事（防错乱）」「关键重击必见发力→接触→后果+声响（防无力）」「变化单向延续不擅自加戏（防重置）」，保留影视对标双写与视频轻量化 1 句材质点睛，把 90% 自由度还给大模型原生电影镜头感与招式创意；
  - **单文件轻量化去冗余**：彻底移除冗长的 `skills/action-director/references/cinematic.md` 与 `game.md`，低频专项（多段长打戏、按需游戏实机、首帧图/精剪备注）按需触发、常规静默跳过。
- **超创导演（`super-video-director`）轻量武戏模块同步瘦身并解除跨文件耦合**：
  - 将原 6 条武戏规则精炼为 3 条（「纯文戏默认静默」「短冲突/文武交替就地消化，复用同源三条物理底盘」「整段重打戏直接交棒同源 7/8 栏动作导演」），彻底移除对已删除 `cinematic.md`/`game.md` 的跨文件依赖，文武切换零断层。
- **四端完全对齐与资产无损保留**：
  - 同步对齐 Antigravity 本地全局、焚决源包（`pkg/skills/`）、神思笔记扩展插件、Codex 技能包及 GitHub Release；
  - `super-asset-director v1.4`、`music-video-director v2.3`、`script-format.md`、`blocking-sketch.md` 及麒麟 11 技能原样完好保留。

## 核心架构特性（继承自 v2.1.0 – v2.1.6）

- **全链路创作矩阵与独立拆解**：
  - 短剧（`short-drama-script` 含小说改短剧黄金五步引擎）与长篇小说（`novel-long-writing`）共用一本记忆（`references/shared/story-memory-protocol.md`），审核统一只挑错不改稿，全局坚持只管体验不数数、去 AI 味防矫枉过正；
  - 自媒体/短视频 4 技能独立隔离：`wechat-article`（公众号文章创作）、`wechat-illustration`（公众号配图）、`short-video-script`（剧情类短视频）、`absurd-documentary`（荒诞纪录片解说）；
  - 完整保留 **超创资产skill（`super-asset-director` v1.4，五大核心板块 + V5 融合版人物高定定妆照）**、**三大视频导演**（`super-video-director`、`action-director v6.0`、`music-video-director v2.3`，统一保留影视对标双写与视频专属轻量化 1 句材质点睛）、**视觉高燃点重构（`visual-impact-director`）**、**触手（`chushou`）**及 **麒麟 11 技能（`qilin-01` ~ `qilin-11`）**。
- **全包纯净度校验**：
  - 全包共 **27 项**技能、**109 份**包内文件、**119 条**总挂载项，通过 **0 孤儿、0 断链、0 问题**完整性校验。

## SHA-256

- `thirdparty.fenjue-2.1.7.plugin.json`　`e4cafb0ad3bfc2ff7362a5bdde25b7b481e42cb17b7b36a0eb1daaede48bcfc9`
- `fenjue-codex-skill-2.1.7.zip`　`9646594c8e74ca7b3d144682ecaa3df5d7bc5fc8ef69fe268e477fda19686546`
