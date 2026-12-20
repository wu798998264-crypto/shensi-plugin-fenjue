# 焚决 v2.1.1

大道至简重构版（v2.1.1 去 AI 味防矫枉过正热更新）：全包精简为 **25 项**高内聚创作与素材技能，神思笔记 0.0.20 及更新版使用扩展插件包，Codex 使用技能压缩包（内置 Windows 独立触手执行器）。

## 本次热更新（v2.1.1 · 去 AI 味防矫枉过正）

- **不禁用正常汉语，只防高频复读**：明确任何正常词句（含“不是……而是……”、破折号、比喻）贴合语境均可自然使用、不设单次黑名单；仅避免同一句式或空洞情绪套话在同章/集内密集复读，优先用具体动作和画面写情绪。
- **拆掉开篇翻译腔起手壳，保留时间开头**：避免用“当……的时候 / 当……以后 / 随着……落下”作万能起手式；依然鼓励正常用时间开头（交代时刻、期限、跨度或时间异常），去掉外框直接让时间、动作或事件作主句切入。
- **旧禁用词表正式转为写后“复读体检表”**：在 `references/research/banned-words.md` 与 `references/research/deslop-guide.md` 置顶加入最高优先级声明框，覆写历史“零容忍 / 出现即删 / 全面禁止”旧口径，单次自然成立一律保留、仅标出密集复读或空洞套话段落供改写，并同步精简写入全局路由与长篇/短剧/短篇三大主笔技能。

## 核心架构升级（继承自 v2.1.0 · 大道至简重构）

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

- `thirdparty.fenjue-2.1.1.plugin.json`　`ffbc325f1ee3b78d15129db0faa6f93f7a4766596be44a9e168fca9684743458`
- `fenjue-codex-skill-2.1.1.zip`　`74bcca604edc968b322ff294a2d2fd91773bb5a1e8141d8f13e4e804d5b6075f`
