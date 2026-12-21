# MVU 变量与常驻状态栏

> 格式、字段与限制以 [Skill 参考原文](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/adapt-dsht/references/mvu-format.md) 为准。本页侧重使用流程。

MVU 卡将变量更新放在后台，状态栏可以常驻右侧展示。

[![变量变更前后值（旧版示例）](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/variable-receipt.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/variable-receipt.jpg)

<a id="d02--section-1"></a>
<a id="d02--section-2"></a>

1. 导入具有相应 MVU 结构和展示资源的人物卡。
2. 正常游玩，等待本轮后台变量结算。
3. 在右侧查看状态栏，在正文下方查看更新回执。

在右侧「酒馆状态」打开「MVU 变量」，可编辑当前楼层中卡片允许修改的值。卡片开启面板联算后，关联值随同一次保存更新。例如每箱有 6 件，把箱数改为 2 时，件数会同步变成 12。保存无需调用模型。作者配置见 [程序型人物卡开发指南](程序型人物卡开发指南#常用随卡插件接口)。

<a id="d02--section-3"></a>

正文负责讲故事，状态栏依据变量展示当前结果。

<a id="d02--section-4"></a>

需要卡片自身具备相应资源，不能让任意普通卡自动拥有完整 MVU 功能。

<a id="d02--section-5"></a>

[阅读本轮变量结算回执](阅读本轮变量结算回执) · [重试后台结算](重试后台结算) · [状态栏掉格式时，转换为 MVU 版](状态栏掉格式时，转换为-MVU-版) · [SillyTavern 人物卡兼容原理](SillyTavern人物卡兼容原理)
