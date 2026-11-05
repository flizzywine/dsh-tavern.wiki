# 状态栏掉格式时，转换为 MVU 版

> 格式、字段与限制以 [Skill 参考原文](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/card-to-mvu/references/mvu-format.md) 为准。本页侧重使用流程。

正文内状态栏反复掉格式，或希望把变量更新交给后台时，可以把人物卡转成 MVU 版。

[![把人物卡转成 MVU 版：选择“把人物卡转成 MVU 版”和目标卡后，系统填入转换要求：先复制一份副本再转换，原卡保持不变，候选项改用内置功能。示例请求尚未发送；展示怎样表达目标与确认范围，不代表 Agent 已完成修改。](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/convert-mvu-draft.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/convert-mvu-draft.jpg)

**把人物卡转成 MVU 版** · 选择“把人物卡转成 MVU 版”和目标卡后，系统填入转换要求：先复制一份副本再转换，原卡保持不变，候选项改用内置功能。示例请求尚未发送；展示怎样表达目标与确认范围，不代表 Agent 已完成修改。

原创公开样例 · 灯塔小镇（CC0） · 2026-10-10 · DSH 0.1.5-rc.2 / DSH Tavern 2.5.0 · 49ff11b

<a id="h07--section-1"></a>

## 在哪里

界面：把人物卡转成 MVU 版 / Agent

<a id="h07--section-2"></a>

## 如何使用

1. 在卡片工作台选择“把人物卡转成 MVU 版”，选择目标人物卡；默认直接改这张卡，想保留原卡时先说明，Agent 会先复制一份。
2. 说明需要保留哪些状态字段、初始值和变化规则；检查 Agent 的转换方案。
3. Agent 按 card-to-mvu 流程拆分变量初值、后台更新规则与只读状态栏，并保留图片和人物设定。
4. 用转换后的卡新开一局，检查初始状态栏。
5. 进行一轮会改变状态的行动，等待后台结算，对照变量回执和右侧状态是否更新。

<a id="h07--section-3"></a>

## 结果与生效范围

剧情生成与变量更新分开，状态栏依据变量展示；转换结果需要实际游玩验证。

<a id="h07--section-4"></a>

## 注意事项

正常工作的卡无需转换。不是任意第三方脚本都能自动适配，也不能只凭文件保存成功就认定转换完成。

<a id="h07--section-5"></a>

## 相关说明

- [MVU 变量与常驻状态栏](https://github.com/flizzywine/dsh-tavern/wiki/MVU-%E5%8F%98%E9%87%8F%E4%B8%8E%E5%B8%B8%E9%A9%BB%E7%8A%B6%E6%80%81%E6%A0%8F)
- [阅读本轮变量结算回执](https://github.com/flizzywine/dsh-tavern/wiki/%E9%98%85%E8%AF%BB%E6%9C%AC%E8%BD%AE%E5%8F%98%E9%87%8F%E7%BB%93%E7%AE%97%E5%9B%9E%E6%89%A7)
- [把游玩问题交给 Agent 调试](https://github.com/flizzywine/dsh-tavern/wiki/%E6%8A%8A%E6%B8%B8%E7%8E%A9%E9%97%AE%E9%A2%98%E4%BA%A4%E7%BB%99-Agent-%E8%B0%83%E8%AF%95)
