# DSH 人物卡制作

<a id="dshcard-guide--section-1"></a>
<a id="dshcard-guide--section-2"></a>

`.dshcard` 是 ZIP 卡包，支持随卡交付素材、开局预设与卡内插件。需要支持该格式的 Tavern v3.0 或更新版本。

| 路径 | 内容 |
| --- | --- |
| `card.json` | 人物卡。新卡使用 Character Card V3 |
| `dsh.json` | 包清单，`format: "dshcard"`、`formatVersion: 1` |
| `assets/` | 可选的卡面、表情或舞台素材包 |
| `assets/x_dsh_text/` | 可选的剧本与专属文风小说，通过 `dsh.json.textAssets` 声明 |
| `presets/` | 可选的 SillyTavern JSON 预设 |
| `plugins/<名称>/` | 可选的随卡插件 |

<a id="dshcard-guide--section-3"></a>

## 从示例开始

在仓库运行 `node examples/dshcard-hello/build.mjs`，导入生成的「阿芙拉」并开一局。示例含卡片、素材和一个显示本幕氛围的卡内插件。完整舞台可以参考大肥鱼。

[阿芙拉示例源码](https://github.com/flizzywine/dsh-tavern/tree/main/examples/dshcard-hello) · [大肥鱼舞台示例](DSH-人物卡开发实例：大肥鱼) · [程序型人物卡开发指南（林微 v2.0）](程序型人物卡开发指南)

<a id="dshcard-guide--section-4"></a>
<a id="dshcard-guide--section-5"></a>
<a id="dshcard-guide--section-6"></a>
<a id="dshcard-guide--section-7"></a>

## 配置素材和开局

1. 在 `card.json` 的 `data.assets` 引用包内图片。封面使用 `type: "icon"`、`name: "main"`，URI 形如 `embeded://assets/icon/images/main.webp`。
2. 成套立绘、背景、音乐与音效用舞台素材包，在 `dsh.json` 的 `packs` 登记，并在卡片绑定对应包。保留素材的许可与署名。
3. 需要内置舞台时，在 `data.extensions.dsh_tavern.stage` 声明 `enabled: true`。需要推荐预设时，用 `defaults.preset` 指向 `presets/` 下的 JSON。
4. 在人物卡详情按需绑定剧本或专属文风小说，再从人物卡库导出完整包。大卡可勾选「压缩素材」。重新导入时检查封面、开局、素材、配音与随卡文本绑定。

[格式与舞台声明](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/create-dsh-card/references/format-and-stage.md) · [舞台素材与配音](舞台素材与配音) · [文风参考](文风参考) · [导出与密码保护](导入与导出人物卡)

<a id="dshcard-guide--section-8"></a>
<a id="dshcard-guide--section-9"></a>

## 随卡插件

在 `dsh.json` 的 `plugins` 声明包名、路径和用途。插件 `package.json` 要有唯一的 `name`、`version` 和入口，名称须和卡包清单一致。卡内插件是本机运行代码，随卡导入时检查来源。

随卡插件提供玩法（桌游、多人对局）时，可以在 `data.extensions.dsh_tavern.gameMode` 写上玩法的键（`插件名:玩法名`）：新开一局就直接开这个玩法，不先显示大厅，舞台开着时在舞台上开局。不写就和以前一样先看大厅。

[插件打包与更新](插件开发：人物卡打包与更新) · [新游戏直接开玩法](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/create-dsh-card/references/format-and-stage.md#新游戏直接开玩法) · [卡片页面接口](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/page-contract.md)

<a id="dshcard-guide--section-10"></a>
<a id="dshcard-guide--section-11"></a>

[素材包传输参考](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/references/asset-transfer.md) · [格式设计记录](设计：dsh-card-format)
