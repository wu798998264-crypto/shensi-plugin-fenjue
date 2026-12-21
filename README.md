# 焚决 v2.1.5

全包共 **27 项**高内聚创作与素材技能，神思笔记 0.0.20 及更新版使用扩展插件包，Codex 使用技能压缩包（内置 Windows 独立触手执行器）。

## 本次核心升级（v2.1.5 · 超创资产skill v1.4 新增板块五：人物高定定妆照 V5 融合版）

- **回归并全面升级「板块五：人物高定定妆照 · V5 融合版」（`super-asset-director` v1.4）**：
  - **双轨语言切换**：默认输出 **V5-A 中文实战融合版**（5 块结构化排版 + `[负面提示词]`，中文主体内嵌核心面料 / PBR 分离 / 光学英文锚点）；按需切换 **V5-B 纯英文高定融合版**（同架构 5 块纯英文，亦支持合并单段直投海外模型）；
  - **四大核心执行铁律**：① 主体不切碎（`【人物气质与高定造型】` 单块连续高密占约 60% 权重，核心手持道具胸腰正面清晰展示，避开易误染为脸颊划痕的微小妆容噪点词）；② 景别双档开关（默认 **【七分身大片档】**，按需显式切换 **【头到脚全身档】**并写明留白与鞋履地面倒影）；③ 强制跨材质分离锚点（`crisp PBR/tactile material separation between ...` 并排锁死 3～4 种焦点材质梯度）；④ 画风自适应光学（3D/CG 走引擎 PBR + SSS + 分组发丝，绝不乱塞 35mm 胶片颗粒，允许高亮反光点克制使用 `1/8 Black Pro-Mist localized highlight bloom`；真人实拍走 ARRI ALEXA + 胶卷色卡 + 35mm 有机颗粒）。
- **五大核心板块与双轨光学滤镜协同升级（`super-asset-engine.md` & `super-asset-templates.md`）**：
  - **轨道 A · 工业蓝图轨**：板块一（人物标准三视图）与板块二（核心道具多视图）严守 16:9 中性灰无缝底、无头中栏、全焦无畸变平光与精准 AO，绝不加黑柔、暗角与氛围偏色；
  - **轨道 B · 浓郁深邃电影负片轨**：覆盖板块三（纯环境场景设定图）、板块四（功能性概念图：剧情插画 / 关键帧 / 海报；分镜预演清晰读图优先）与 **板块五（人物高定定妆照 · V5 融合版）**，同步补强 3D 高光局部光晕豁免与 V5 跨材质分离锚点；按需兼容站位线稿（`blocking-sketch.md`）。

## 核心架构特性（继承自 v2.1.0 – v2.1.4）

- **全链路创作矩阵与独立拆解**：
  - 短剧（`short-drama-script` 含小说改短剧黄金五步引擎）与长篇小说（`novel-long-writing`）共用一本记忆（`references/shared/story-memory-protocol.md`），审核统一只挑错不改稿，全局坚持只管体验不数数、去 AI 味防矫枉过正；
  - 自媒体/短视频 4 技能独立隔离：`wechat-article`（公众号文章创作）、`wechat-illustration`（公众号配图）、`short-video-script`（剧情类短视频）、`absurd-documentary`（荒诞纪录片解说）；
  - 完整保留 **超创资产skill（`super-asset-director` v1.4）**、**三大视频导演**（`super-video-director`、`action-director`、`music-video-director`）、**视觉高燃点重构（`visual-impact-director`）**、**触手（`chushou`）**及 **麒麟 11 技能（`qilin-01` ~ `qilin-11`）**。
- **全包纯净度校验**：
  - 全包共 **27 项**技能、**111 份**包内文件、**123 条**总挂载项，通过 **0 孤儿、0 断链、0 问题**完整性校验。

## SHA-256

- `thirdparty.fenjue-2.1.5.plugin.json`　`ba8514f7942818794ffc4ee3a72233f40fb39d76afb58689c46272313d612a35`
- `fenjue-codex-skill-2.1.5.zip`　`0a3928d6812aa6720961153a6f56d59c89fe69cc3b3f403ea181aae76576921f`
