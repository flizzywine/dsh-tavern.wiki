# 和 SillyTavern、TauriTavern 的差异是什么

SillyTavern 与 TauriTavern 属于 **Chatbot 架构**（TauriTavern 以 Rust + Tauri 重构了 SillyTavern 的客户端与后端，但上下文拼装范式一致）；**DSH Tavern** 采用**原生 Agent 架构**。

核心差异在于**上下文如何拼装**：

[![Agent 架构 vs Chatbot 架构](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/agent-vs-chatbot-architecture.png)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/agent-vs-chatbot-architecture.png)

---

## 按上下文拼装规则看四点区别

| 环节 | SillyTavern / TauriTavern（Chatbot） | DSH Tavern（原生 Agent） |
| --- | --- | --- |
| **前缀与历史** | 每轮重拼整份提示词，世界书/摘要动态插入前文，插入点后 **KV Cache 失效** | 静态设定与历史消息**逐字不变**，新信息统一**末端追加**，前缀缓存持续复用 |
| **信息供给** | 程序按规则与预算预先硬塞，超出即截断 | 世界书、历史记忆、变量由 **Agent 自主按需检索**（如单轮直注 ≤5 条世界书，其余给名称由 Agent 查，详见 [世界书查询与召回机制](世界书查询与召回机制)） |
| **工具与状态** | 纯文本协议 + 正则模拟，单次回复同时写正文和拼状态栏 | 上下文**原生内嵌工具调用**，结构化读写由确定性程序校验落盘 |
| **任务分工** | 单模型单次全包办，出错往往整轮重抽 | **前台专注正文，后台独立会话**处理变量结算、候选项、配图与导演，单步可独立重试 |

---

## 资产兼容

DSH Tavern 直接兼容 SillyTavern 主流人物卡（PNG / JSON / CHARX）、世界书与预设，底层切换为 Agent 上下文与工具协作架构。
