# 创建并保存可复用 Skill

Skill 保存可复用的工作方法；写作 Skill 可供前台按场景选择，通用 Skill 可用于其他工作台任务。

[![整理可复用 Skill：明确适用范围、先看草稿、确认后保存为技能文件。示例请求尚未发送；展示怎样表达目标与确认范围，不代表 Agent 已完成修改。](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/skill-draft.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/skill-draft.jpg)

**整理可复用 Skill** · 明确适用范围、先看草稿、确认后保存为技能文件。示例请求尚未发送；展示怎样表达目标与确认范围，不代表 Agent 已完成修改。

原创公开样例 · 灯塔小镇（CC0） · 2026-10-10 · DSH 0.1.5-rc.2 / DSH Tavern 2.5.0 · 49ff11b

[![Skill 库中按用途分组的内置 Skill、简介与调整用途入口](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/library-skills-20261010.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/library-skills-20261010.jpg)

**Skill 库** · 点击名称查看正文，展开“调整用途”或拖动分组；不需要的 Skill 可删除。图中仅展示内置方法。

原创公开样例 · 灯塔小镇（CC0） · 2026-10-10 · DSH 0.1.5-rc.2 / DSH Tavern 2.5.0 · 49ff11b

<a id="m05--section-1"></a>

## 在哪里

Agent：创建 Skill

<a id="m05--section-2"></a>

## 如何使用

1. 在 Skill 库查看已保存的名称、内容和用途。
2. 需要修改时，向卡片 Agent 说明要改进的方法和边界；可使用 create-skill 流程整理。
3. 按需要调整用途或删除；写作 Skill 的使用开关在本局设置中。
4. 开始匹配的任务，通过轨迹查看是否实际加载。

<a id="m05--section-3"></a>

## 结果与生效范围

用户 Skill 保存在持久数据目录，可供后续任务复用。

<a id="m05--section-4"></a>

## 注意事项

Skill 不是工具权限，也不保证模型必定执行所有要求；避免重复、冲突或过于宽泛的触发条件。

<a id="m05--section-5"></a>

## 相关说明

- [创建写作 Skill](https://github.com/flizzywine/dsh-tavern/wiki/%E5%88%9B%E5%BB%BA%E5%86%99%E4%BD%9C-Skill)
