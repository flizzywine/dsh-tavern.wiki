# MVU 变量与常驻状态栏

> 格式、字段与限制以 [Skill 参考原文](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/card-to-mvu/references/mvu-format.md) 为准。本页侧重使用流程。

MVU 卡将变量更新放在后台，状态栏可以常驻右侧展示。

[![左侧游玩历史，中间玩家行动与本地模拟正文，右侧酒馆状态中的灯塔镇 MVU 状态栏](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/play.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/play.jpg)

**游玩界面** · 左侧继续游戏，中间阅读正文和输入行动，右侧查看状态。正文由本地模拟服务提供，状态栏是人物卡自带的只读面板，不代表模型质量。

原创公开样例 · 灯塔小镇（CC0） · 2026-10-10 · DSH 0.1.5-rc.2 / DSH Tavern 2.5.0 · 49ff11b

[![变量变更前后值：展开正文下方回执，可以比较“当前位置”和“当前线索”的旧值与新值。由独立本地模拟服务提供预写内容，工具与界面由实际应用执行；不代表真实模型质量。](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/variable-receipt.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/variable-receipt.jpg)

**变量变更前后值** · 展开正文下方回执，可以比较“当前位置”和“当前线索”的旧值与新值。由独立本地模拟服务提供预写内容，工具与界面由实际应用执行；不代表真实模型质量。

原创公开样例 · 灯塔小镇（CC0） · 2026-10-10 · DSH 0.1.5-rc.2 / DSH Tavern 2.5.0 · 49ff11b

<a id="d02--section-1"></a>

## 在哪里

界面 / 自动

<a id="d02--section-2"></a>

## 如何使用

1. 导入具有相应 MVU 结构和展示资源的人物卡。
2. 正常游玩，等待本轮后台变量结算。
3. 在右侧查看状态栏，在正文下方查看更新回执。

<a id="d02--section-3"></a>

## 结果与生效范围

正文负责讲故事，状态栏依据变量展示当前结果。

<a id="d02--section-4"></a>

## 注意事项

需要卡片自身具备相应资源，不能让任意普通卡自动拥有完整 MVU 功能。

<a id="d02--section-5"></a>

## 相关说明

- [阅读本轮变量结算回执](https://github.com/flizzywine/dsh-tavern/wiki/%E9%98%85%E8%AF%BB%E6%9C%AC%E8%BD%AE%E5%8F%98%E9%87%8F%E7%BB%93%E7%AE%97%E5%9B%9E%E6%89%A7)
- [重试后台结算](https://github.com/flizzywine/dsh-tavern/wiki/%E9%87%8D%E8%AF%95%E5%90%8E%E5%8F%B0%E7%BB%93%E7%AE%97)
- [状态栏掉格式时，转换为 MVU 版](https://github.com/flizzywine/dsh-tavern/wiki/%E7%8A%B6%E6%80%81%E6%A0%8F%E6%8E%89%E6%A0%BC%E5%BC%8F%E6%97%B6%EF%BC%8C%E8%BD%AC%E6%8D%A2%E4%B8%BA-MVU-%E7%89%88)
