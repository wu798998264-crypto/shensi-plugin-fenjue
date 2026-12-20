# 焚决 v2.1.0

大道至简重构版：全包精简为 **25 项**高内聚创作与素材技能，神思笔记 0.0.20 及更新版使用扩展插件包，Codex 使用技能压缩包（内置 Windows 独立触手执行器）。

## 本次核心升级（v2.1.0 · 大道至简重构）

- **一条全局原则 + 一本共用记忆 + 审核只挑错不改稿**：
  - 全局表达回归「**只管读者/观众体验，不数数**」——按剧情功能判断节奏、字数、钩子与时间描写，取消机械字数硬线与修辞配额，去 AI 味/禁用词表降级为写后可选诊断。
  - 新建全链路共用记忆协议 `references/shared/story-memory-protocol.md`（统一维护 `memory/story-memory.md`），用「三读一写」轻量解决长篇连载与 60–100 集短剧的跨集/跨章连续性。
  - 全包审核统一「**只挑错、不改稿**」：不打分、不一票否决、未经授权不自动重写，`novel-review` 同步精简并明确允许短篇闭合结局与长篇过渡章。
- **长篇小说二合一（`novel-long-writing` · 长篇小说全流程创作）**：
  - 将原 `novel-outline-setting` 合并入 `novel-long-writing`，打通立项设定、卷纲章纲、正文创作、共用一本记忆与写后只读自检；新建精炼工艺参考 `references/novel/long-novel-craft.md`，移除冗重碎片文档。
- **短剧与漫剧四合一（`short-drama-script` · 短剧与漫剧剧本全流程）**：
  - 将原 `short-drama-original`、`short-drama-novel-adapt`、`short-drama-benchmark-rewrite`、`short-drama-review` 四合一整合为 `short-drama-script`，按原创 / 小说改编 / 爆款对标三路分流；**完整保留既有剧本格式规范 `references/short-drama/script-format.md`**，新建工作流模板 `references/short-drama/drama-workflow.md`，内置 4 问只读诊断审核，并修复 `references/chushou/production-lines.md` 旧口径。
- **完整保留既有王牌资产与导演矩阵**：
  - 完整保留 **超创资产skill v1.0（`super-asset-director`）**（无风格上限五维动态质感引擎、五大资产板块、影视对标双写具象拆解与视觉重点材质通用强化）、**三大视频导演**（`super-video-director`、`action-director`、`music-video-director`）、**全篇视觉高燃点重构（`visual-impact-director`）**、**短篇/拆书/公众号/短视频/触手**及 **麒麟 11 技能（`qilin-01` ~ `qilin-11`）**。
- **全包纯净度与轻量化跃升**：
  - 技能数由 29 精简至 **25 项**，包内文件精简至 **107 份**，总挂载项精简至 **121 条**，全包通过 **0 孤儿、0 断链、0 问题**完整性校验。

## SHA-256

- `thirdparty.fenjue-2.1.0.plugin.json`　`e8e1f395e90df3319834cd2d13878cfc1560c4da0a4ce1d24576404fee11da1d`
- `fenjue-codex-skill-2.1.0.zip`　`c26cd79e08a78afc39f5652e9e145384a9fccfeaa86855830b903202e8bcc63f`
