# DSH 人物卡开发实例：大肥鱼

「大肥鱼」演示如何把人物卡、舞台素材、推荐预设和开局设置一起交付。Tavern 根据卡片声明与绑定的素材包导演和绘制舞台。

## 导入试玩

1. 从发布页下载完整的「大肥鱼」卡包，在人物卡库导入。
2. 用这张卡开一局。需要手动调整时，打开「舞台设置 → 基础设置」检查「对话气泡」和「舞台模式」。
3. 点游戏顶部的「舞台」，查看场景背景、对白气泡、人物立绘和随情绪变化的表情。音量和配音在舞台设置中配置。

[样板卡发布页](https://github.com/flizzywine/dsh-tavern/releases/tag/dafeiyu-card-v1) · [舞台素材与配音](舞台素材与配音)

## 看卡包怎样组装

- `card.json` 保存人物卡内容；`dsh.json` 声明随卡的素材包和开局默认。样板通过 `defaults.stage: true` 声明使用舞台，新卡可直接用 `data.extensions.dsh_tavern.stage.enabled: true`。
- 四个素材包分别承载人物、背景、背景音乐和音效。人物可配置服装和表情。素材的来源与许可可见每个包的 `credits/`。
- `presets/dafeiyu-stage.json` 是卡的推荐预设。构建目录的 `build.mjs` 组装源卡，`compress.mjs` 压缩可分发素材。复做时按仓库 README 准备原始包、依赖和署名。
- 制作自己的卡时可以从舞台设置绑定素材，测试开局和台词，再从人物卡库导出带素材的完整包。需要增加状态或地图界面时，可使用卡片页面。

[大肥鱼样板源码与打包说明](https://github.com/flizzywine/dsh-tavern/tree/main/examples/dafeiyu-card) · [人物卡格式与舞台声明](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/create-dsh-card/references/format-and-stage.md) · [DSH 人物卡制作](DSH-人物卡制作)
