# 插件开发：多 Agent 与私密信息

> 进阶专题：独立玩法与角色代理。普通配图、记忆、界面和创作工具插件不需要采用这套玩法结构；请先阅读[全局指南](插件开发指南)。

[返回指南](插件开发指南)

每个 NPC 可以有独立子代理，但角色知道什么，应由插件根据当前存档明确组织。持久子会话负责稳定的角色身份和记录，不能替代游戏状态。

## 注册成员并调用

在插件 `apply` 中注册成员：

```js
ctx.tavern.member({ name: 'npc-a', title: '2号' })
```

在玩法 `advance` 回调中使用传入的 `agent`。以下是片段，`visibleEvents`、`allowedTargets` 应由插件依据当前角色和状态计算：

```js
const result = await agent({
  id: 'npc-a',
  member: 'npc-a',
  system: '你是2号玩家。只依据给定的信息发言，不虚构未获知的结果。',
  prompt: JSON.stringify({ visibleEvents, allowedTargets }),
})
const speech = result.text
```

指定已注册的 `member` 后，同一局、同一插件成员复用持久子代理。不指定 `member` 时不保证复用。代理按需要调用，因此界面显示的子代理数量不一定等于预先声明的所有角色数量。

## 组织三种视角

| 数据 | 保存位置 | 发送给谁 |
|---|---|---|
| 公开发言、公开结果 | 服务端玩法状态 | 玩家与有资格知道的 NPC |
| 身份、私聊、查验结果 | 服务端玩法状态 | 对应玩家或 NPC |
| 全局隐藏状态 | 服务端玩法状态 | 仅程序规则使用 |

给 NPC 的 prompt 和给玩家的 `project` 都应做权限过滤。只在 UI 隐藏字段不够：只要完整状态发到浏览器，秘密就已经暴露。

回退后，宿主会重建持久成员的请求上下文；插件每次仍需提供当前时间线上的有效记忆。不要把被撤销的记录放进进程全局变量、额外缓存或下一次 prompt。

## 程序主持与模型主持

固定规则的游戏可以由程序主持，NPC 使用模型。需要叙事主持人时也可以增加模型角色，但合法行动、资源变动和胜负仍应由程序采用与校验。模型输出格式错误时保留可重试的状态，并向玩家说明发生了什么。

调用玩法 `agent` 使用本局后台模型，可能产生费用。它不继承普通故事、世界书或工具；DSH 自身可能附带工作目录等运行信息。更多契约见[玩法 API](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-api-game.md)与[成员 API](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-tasks.md)。
