# Skill 参考文档

这里按功能链接仓库中的原始参考文件，不复制正文。界面位置、参数、工具契约和限制以这些文件为准；Wiki 负责入门教程、任务导航和跨功能说明。部分参考包含供 Agent 使用的工具格式。

修改功能规则时，在仓库中修改对应参考文件；新增参考文件后运行 `node bin/sync-wiki-references.mjs --wiki-root <Wiki 仓库目录>` 刷新本页。普通教程仍可直接在 Wiki 编辑。

[安装与更新](https://github.com/flizzywine/dsh-tavern#快速开始) · [Wiki 首页](Home) · [功能索引](功能索引)

## 人物卡转 MVU

[对应 Skill](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/card-to-mvu/SKILL.md)

- [AI 检定规则（dsh-rules v2）](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/card-to-mvu/references/dice-rules.md)
- [MVU 卡格式约定](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/card-to-mvu/references/mvu-format.md)

## 将现有人物卡改写为程序主导型 AI 游戏卡

[对应 Skill](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/card-to-program-driven/SKILL.md)

- [原卡结构化审计与架构迁移指南](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/card-to-program-driven/references/audit-and-architecture.md)
- [权威宿主接口契约、抽象骨架与一键打包](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/card-to-program-driven/references/skeletons-and-checklist.md)

## 新建人物卡

[对应 Skill](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/create-card/SKILL.md)

- [世界书条目的写法](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/create-card/references/worldbook-entries.md)

## 创建 DSH 人物卡

[对应 Skill](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/create-dsh-card/SKILL.md)

- [DSH 人物卡格式与舞台声明](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/create-dsh-card/references/format-and-stage.md)

## 游玩调试

[对应 Skill](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/debug-card/SKILL.md)

- [Tavern 证据与文件位置](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/debug-card/references/evidence.md)
- [iframe 高度适配](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/debug-card/references/frame-sizing.md)
- [修改后在原存档继续玩](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/debug-card/references/live-update.md)

## 精修人物卡

[对应 Skill](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/polish-card/SKILL.md)

- [审稿标准](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/polish-card/references/review-standards.md)

## 舞台

[对应 Skill](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/SKILL.md)

- [背景与 CG](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-backgrounds-cg.md)
- [人物字段](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-figure-fields.md)
- [人物](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-figures.md)
- [生图目标](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-generation-targets.md)
- [应用内生图](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-generation.md)
- [灯态与触发词](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-lamps-recall.md)
- [Live2D 与 Spine](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-live2d-spine.md)
- [音乐、音效、环境音](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-music-sound.md)
- [包与绑定](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-packs.md)
- [皮肤条目](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-skins.md)
- [安装、更新与导出素材包](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-transfer.md)
- [素材库](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/assets.md)
- [把一张卡做成舞台卡](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/card-convert.md)
- [智能判断](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/directing-judge.md)
- [舞台导演](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/directing.md)
- [卡声明的引擎接口](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/mod-card-declared.md)
- [设置值与变量来源](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/mod-config.md)
- [AI检定（骰子）`dsh.dice`](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/mod-dice.md)
- [手机 `dsh.phone`](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/mod-phone.md)
- [数据删除 `dsh.redaction`](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/mod-redaction.md)
- [文字演出 `dsh.textcard`](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/mod-textcard.md)
- [计时器 `dsh.timer`](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/mod-timer.md)
- [舞台模组](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/mods.md)
- [页面合同](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/page-contract.md)
- [示例](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/page-example.md)
- [舞台卡页面](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/pages.md)
- [卡自带插件用舞台：演写死的小插曲、换场景、轮末按钮](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/plugin-stage.md)
- [本机显示与阅读](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/setup-local-ui.md)
- [开场画面](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/setup-openings.md)
- [开舞台](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/setup-quickstart.md)
- [开关与皮肤](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/setup-switches.md)
- [常见任务](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/setup-tasks.md)
- [分享人物卡](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/sharing.md)
- [配音后端](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/voice-backend.md)
- [声音克隆](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/voice-clone.md)
- [声音数据](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/voice-data.md)
- [给人物配声音](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/voice-figure.md)
- [读音词典](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/voice-readings.md)
- [从零开始配音](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/voice-start.md)
- [没有声音时按顺序检查](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/voice-troubleshooting.md)
- [声音变体](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/voice-variants.md)

## Tavern 插件

[对应 Skill](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/SKILL.md)

- [示例插件](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/example-plugin.md)
- [皮肤规范](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/interface-skin.md)
- [插件开发：人物卡、Skill 与演出](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-api-cards.md)
- [插件开发：媒体与数据](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-api-data.md)
- [插件开发：读取游戏](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-api-game.md)
- [插件开发：正文、结算与任务](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-api-prompt.md)
- [插件开发：浏览器侧 tavernUi](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-api-ui.md)
- [Tavern 插件接口总览](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-api.md)
- [插件开发：发布与一键安装](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-publishing.md)
- [Tavern 插件常见用法](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-recipes.md)
- [插件开发：后台任务与任务表](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-tasks.md)
- [程序型 MVU 与世界书闸门](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/programmatic-mvu-worldbook.md)
