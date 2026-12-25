# 在其他 Agent 中复用卡片工作台

无需复制 Skill 或重写工具，只需维护 DSH Tavern 这一套卡片工作台能力，就能通过本地 stdio MCP 和目录级配置，在 AGY、Codex 等外部 Agent 中**按需挂载**人物卡 Skill 与卡片工作台 MCP 工具——只在指定的卡片目录生效，不污染其他代码仓库。

## 前置条件

确认本机已安装支持 `card` 子命令的 `dsh-tavern`：

```sh
dsh-tavern card --help
```

- 尚未安装时，先按 [安装与启动](安装与启动) 完成安装或运行 `dsh-tavern update` 更新到最新版本。
- 如果直接从源码仓库开发调试，把下文中的 `dsh-tavern` 换成 `node <仓库路径>/bin/dsh-tavern.mjs` 即可。

## 快速开始（按目录隔离挂载）

1. 建一个专门用来做人物卡或改卡的目录，运行一次初始化：

```sh
mkdir -p ~/tavern-cards
dsh-tavern card workspace init ~/tavern-cards
```

2. 用 **AGY** 或 **Codex** 打开 `~/tavern-cards` 并新开会话，卡片工作台 Skill 和下文列出的 MCP 工具会自动挂载。
3. 切回其他代码仓库时，这些 Skill 和 MCP 进程不会加载，不占上下文。

### 初始化会生成什么

| 路径 | 作用 |
| --- | --- |
| `.agents/plugins/dsh-card-workbench/plugin.json` | AGY 项目级插件声明 |
| `.agents/plugins/dsh-card-workbench/mcp_config.json` | AGY 本地 stdio MCP 配置（指向 `dsh-tavern card mcp`） |
| `.agents/skills` | 指向 DSH Tavern `presets/tavern/skills` 的软链接，AGY 与 Codex 共用同一份 Skill，零复制（无法建软链接时自动回退为 `.agents/skills.json`） |
| `.codex/config.toml` | Codex 项目级 `[mcp_servers.dsh-card-workbench]` 配置（已有文件时安全追加，不覆盖原有配置） |

> 默认不传 `--data-dir` 时，MCP 直接读写你本机的 DSH Tavern 数据目录：在 AGY / Codex 中新建或修改的人物卡，回到 DSH Tavern 游玩区立即可用。

## 一句话让 Agent 自动配置

`flizzywine/dsh-tavern` 插件内置了极轻量的 `dsh-card-workbench-setup` 引导 Skill（本身不启动全局 MCP，也不挂载人物卡工具）。装好插件后，就能在任意会话里一句话让 Agent 帮你初始化卡片工作区。

### 安装 `flizzywine/dsh-tavern` 插件（Agent skills / plugin marketplace）

仓库提供面向编码 Agent 的 skills 插件（涵盖 CLI、Tavern 插件与舞台模组、贡献流程，以及卡片工作台初始化），清单以通用的 [`.agents/plugins/marketplace.json`](https://github.com/flizzywine/dsh-tavern/blob/main/.agents/plugins/marketplace.json) 为准，插件本体位于 [`plugins/dsh-tavern/`](https://github.com/flizzywine/dsh-tavern/tree/main/plugins/dsh-tavern)。

- **AGY**：
  ```sh
  agy plugin install https://github.com/flizzywine/dsh-tavern
  ```
  或在 AGY 插件设置中添加 `flizzywine/dsh-tavern` 市场并启用 `dsh-tavern` 插件（也可以从本地克隆目录安装：`agy plugin install <仓库路径>/plugins/dsh-tavern`）。
- **Codex**：
  在 Codex 插件市场中添加 `flizzywine/dsh-tavern`（条目见 `.agents/plugins/marketplace.json`），然后启用 `dsh-tavern@dsh-tavern`。
- **Claude Code**：
  ```sh
  claude plugin marketplace add flizzywine/dsh-tavern
  claude plugin install dsh-tavern@dsh-tavern
  ```

### 一句话触发

启用插件后，在任意会话里直接对 Agent 说：

> “帮我在 `~/tavern-cards` 初始化 DSH 卡片工作台”

Agent 会自动运行 `dsh-tavern card workspace init` 完成配置，并提示你在目标目录新开会话即可生效。

## 常用选项与手动接入其他 MCP 客户端

- **使用独立数据目录**（做实验或隔离卡库，不动默认酒馆数据）：
  ```sh
  dsh-tavern card workspace init ~/card-sandbox --data-dir ~/card-sandbox/data
  ```
- **刷新配置**（重装或更换 `dsh-tavern` 安装路径后）：
  ```sh
  dsh-tavern card workspace init ~/tavern-cards --force
  ```
- **手动接入其他支持 stdio MCP 的客户端**：
  直接配置启动命令为：
  ```sh
  dsh-tavern card mcp [--data-dir <目录>] [--card <cards/...>]
  ```
  其中 `--card` 可选，用于启动时默认绑定某张人物卡。

## 可用工具概览

当前版本的 `dsh-tavern card mcp` 通过 stdio 提供以下 9 个工具，无需启动酒馆 Web 服务。酒馆内置卡片工作台还可使用宿主提供的工具。

| 工具 | 用途 |
| --- | --- |
| `tavern_list_resources` | 列出人物卡、独立世界书与预设，或用 `selectCard` 切换当前默认人物卡。 |
| `tavern_json` | 读写 `cards/`、`worldbooks/` 和 `presets/` 下的 JSON 资源。省略 `path` 时默认操作当前人物卡。 |
| `tavern_apply_mvu` | 为人物卡装配或调整 MVU 初值、更新规则和面板。 |
| `tavern_style_reference` | 检索和精读文风参考。 |
| `tavern_set_card_cover` | 设置人物卡封面。 |
| `tavern_memory` | 管理改卡长期偏好与可复用的排错经验。 |
| `tavern_read_skill_reference` | 读取 Skill 的参考文件。 |
| `tavern_read_skill` | 读取 Skill 正文。 |
| `tavern_save_skill` | 保存可复用的 Skill。 |

用 `tavern_json` 的 `outline` 看结构，`read` 按 JSON Pointer 读取字段，`search` 定位文本，`patch` 原子更新字段或局部改写文本，`validate` 校验资源。空白工作台可用 `patch` 加 `createName` 新建卡片。`copy` 复制人物卡及封面，`isolateWorldbook` 复制共享的独立世界书并把副本绑定到当前卡。

用 `tavern_style_reference` 的 `list` 查看人物卡绑定和剧本库列表，`search` 按待改段落或场景描述查找相似片段，`grep` 按关键词或正则查找，`read` 按段号精读。可用 `path` 指定剧本库材料或本地文本文件。检索时省略 `path`，会按绑定设置选择人物卡参考或已启用的全局参考。没有选中的参考或参考无法读取时，会搜索剧本库。

---

[卡片工作台](卡片模式) · [Skill 参考文档](Skill-参考文档) · [安装与启动](安装与启动) · [功能索引](功能索引#user-content-index--cards)
