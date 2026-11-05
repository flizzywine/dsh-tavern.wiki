# 把游玩问题交给 Agent 调试

> 格式、字段与限制以 [Skill 参考原文](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/debug-card/references/evidence.md) 为准。本页侧重使用流程。

正则、前端美化、状态更新或生成效果异常时，可以让卡片 Agent 结合实际游玩证据排查。

[![将游玩问题交给卡片 Agent：在酒馆状态展开“遇到显示或生成问题？”点“交给卡片 Agent 调试”，工作台自动填入目标人物卡与游玩记录引用；涉及修改仍需确认。图中尚未发送。](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/debug-workbench.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/debug-workbench.jpg)

**将游玩问题交给卡片 Agent** · 在酒馆状态展开“遇到显示或生成问题？”点“交给卡片 Agent 调试”，工作台自动填入目标人物卡与游玩记录引用；涉及修改仍需确认。图中尚未发送。

原创公开样例 · 灯塔小镇（CC0） · 2026-10-10 · DSH 0.1.5-rc.2 / DSH Tavern 2.5.0 · 49ff11b

<a id="h08--section-1"></a>

## 在哪里

界面：酒馆状态 → 遇到显示或生成问题？ → 交给卡片 Agent 调试

<a id="h08--section-2"></a>

## 如何使用

1. 在出问题的游戏右侧酒馆状态中，展开“遇到显示或生成问题？”，点击“交给卡片 Agent 调试”。
2. 进入工作台后，检查任务中的目标人物卡和“已关联游玩记录”引用。
3. 补充发生轮次、实际现象和预期效果，例如：“第 8 轮正文正常，但状态栏仍是上一轮，请检查。”再发送任务。
4. Agent 可使用 tavern_read_play_chat 先读 overview，再按需检查日志、状态和相关资源。
5. 查看原因与修改内容，按需要应用修改，再用原来的操作验证是否恢复。

<a id="h08--section-3"></a>

## 结果与生效范围

调试与问题游戏关联，Agent 可以依据记录分析，而不只是根据一句报错猜测。

<a id="h08--section-4"></a>

## 注意事项

点击入口只是准备调试任务，不等于修复完成。资源修改也不代表旧游戏已经自动更新。持续失败时保留诊断包；验证正常后再继续长局。

<a id="h08--section-5"></a>

## 相关说明

- [导出排错日志](https://github.com/flizzywine/dsh-tavern/wiki/%E5%AF%BC%E5%87%BA%E6%8E%92%E9%94%99%E6%97%A5%E5%BF%97)
- [重试后台结算](https://github.com/flizzywine/dsh-tavern/wiki/%E9%87%8D%E8%AF%95%E5%90%8E%E5%8F%B0%E7%BB%93%E7%AE%97)
- [状态栏掉格式时，转换为 MVU 版](https://github.com/flizzywine/dsh-tavern/wiki/%E7%8A%B6%E6%80%81%E6%A0%8F%E6%8E%89%E6%A0%BC%E5%BC%8F%E6%97%B6%EF%BC%8C%E8%BD%AC%E6%8D%A2%E4%B8%BA-MVU-%E7%89%88)
