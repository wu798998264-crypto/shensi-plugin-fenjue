# 焚决（v2.0.2 · 含超创剧情与画面脱壳改编）

创作技能扩展插件（神思笔记插件包 + Codex 技能包同步分发）。神思笔记需 0.0.20 或更新版。

## 本次更新亮点（v2.0.2）

- 升级至 **26 项主入口技能 + 148 份完整参考文档**；
- 正式植入 **`super-adaptation-director`（超创剧情与画面脱壳改编 v2.0）**：含 4 行观众神经学情绪账单、原作四层剧情与构图双黑名单、八大外显维度强制反向锁定、六大独立视觉震撼引擎跨维置换、无台词结构卡连续三拍红牌检测、红队 5 项零硬伤门禁、**神思强制「有提行」零粘连可拍剧本格式铁律（含机械验收）**及红蓝军反抄袭盲审；
- 正式植入下游专项 **`visual-impact-director`（全篇视觉高燃点解剖与脱壳重构 v1.0）** 及配套 **`human-eye-calibration.md`（人眼视觉冲击校准样本库）**；
- 同步提供 **神思插件包**（`thirdparty.fenjue-2.0.2.plugin.json`）与 **Codex 技能包**（`fenjue-codex-skill-2.0.2.zip`）。

## 安装方式

### 一、神思笔记安装
下载本仓库 Release 中的 `thirdparty.fenjue-2.0.2.plugin.json`，在神思「设置 → 扩展插件 → 从文件安装插件」中选择安装（无需勾选本地代码权限）。启用后在对话 `@` 技能的“焚决”目录中按中文名选择，或由路由自动按需读取。

### 二、Codex 安装
下载本仓库 Release 中的 `fenjue-codex-skill-2.0.2.zip`，将压缩包内的 `fenjue` 文件夹完整解压到 Codex 技能目录：
- Windows：`%USERPROFILE%\.codex\skills\fenjue`
- macOS / Linux：`~/.codex/skills/fenjue`

重启 Codex 或开启新会话后，输入 `$fenjue` 加上具体任务即可调用。

## 说明与校验

- 本仓库公开；神思插件广场中焚决标记为 VIP 插件，仅向有效会员、管理员及获授权账号展示；公开仓库的外部下载链接不受应用内会员权限限制。
- 本包只含技能和参考文本，不含账号、密钥、普通笔记、视频或程序源码，不消耗内置生成额度，使用用户现有模型配置与宿主能力。
- `thirdparty.fenjue-2.0.2.plugin.json` SHA-256：`47abd9b369d8d2c592fd9a4201f56b60a25fdc4da77d87c7efa509a1319fbf9b`
- `fenjue-codex-skill-2.0.2.zip` SHA-256：`ef3cf2e4df52647a73948da908466a9e99368f0284325c0f3e916ede0709968f`
