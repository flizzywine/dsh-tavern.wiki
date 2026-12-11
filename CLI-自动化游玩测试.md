# CLI 自动化游玩测试（`dsh-tavern play`）

[首页](Home) · [功能索引](功能索引) · [本机开发](本机开发与测试)

`dsh-tavern play` 面向自动化测试脚本、回归对比与外部 Agent，通过连接运行中的 DSH Tavern 服务，以隔离的测试会话（`test-<uuid>`）驱动完整的游玩闭环：选卡开局、配置前后台模型与思考强度、文风参考、精修与对比 diff、发送玩家输入、重新生成、回退轮次、读取正文、抓取前后台执行轨迹，以及通过 **YAML / JSON 配置文件一键运行自动化场景并生成独立 HTML 报告**。

> 终端内速查可运行 `dsh-tavern help play`、`dsh-tavern play --help` 或 `dsh-tavern help card`。

---

## 前置条件与连接方式

1. 确保本机酒馆服务处于运行状态：
   ```bash
   dsh-tavern start
   dsh-tavern status
   ```
2. 默认情况下，`dsh-tavern play` 与 `dsh-tavern card` 会自动读取 `~/.dsh-tavern/logs/tavern.pid.json` 和 `tavern.log`，发现服务地址与访问 `token` 并完成 Cookie 鉴权。
3. 如需连接非默认目录或指定地址，可使用通用连接选项或环境变量：
   - `--url <http://host:port>`（或环境变量 `DSH_TAVERN_URL`）
   - `--token <token>`（或环境变量 `DSH_TAVERN_TOKEN`）
   - `--dsh-home <dir>`（默认 `~/.dsh-tavern`）
   - `--json`：所有子命令均支持输出结构化 JSON，便于脚本解析。

---

## 隔离性与 MVU 卡片说明

- **会话级隔离**：`play new` / `play run` 创建的 `test-<uuid>` 会话拥有独立的前台模型、思考强度、预设、文风参考、精修模型与 `system 附加指令` 覆盖，**不会修改用户在酒馆界面中的全局默认设置**；每次 `send` 和 `regen` 都会自动重新应用该测试会话的配置。
- **MVU 卡片兼容**：纯服务端 API 无法运行浏览器端 MVU 脚本运行时。`play new` / `play run` 默认开启 `skipBrowserScripts`，会自动关闭该测试会话的 MVU 开关，使 MVU 卡可以正常开局、续写和重生成正文且不报错（不输出 MVU 变量结算）。如需严格拦截 MVU 卡，可加 `--strict-mvu`（或在 YAML 顶层配置 `strictMvu: true`）。

---

## 一、通过 YAML / JSON 配置文件一键自动化测试（`dsh-tavern play run`）

`dsh-tavern play run` 支持直接传入 `.yaml` / `.yml` / `.json` 配置文件，或包含 `scenario.yaml` 的目录，按步骤顺序自动执行游玩流程与断言，默认自动产出一份可独立打开的 **HTML 报告**（含每步耗时、正文、断言结果、精修前后官方样式对比 diff 以及前后台轨迹）。

### 快速使用

```bash
# 1. 仅校验 YAML 语法、人物卡、预设、文风参考与本地文件路径（不调用模型）
dsh-tavern play run my-case.yaml --check

# 2. 执行完整自动化测试（默认在同目录生成带时间戳的 HTML 报告）
dsh-tavern play run my-case.yaml

# 3. 指定 HTML 报告输出路径，并额外导出结构化 JSON 报告
dsh-tavern play run my-case.yaml --html ./report.html --out ./report.json

# 4. 关闭 HTML 报告，仅输出 JSON 到标准输出
dsh-tavern play run my-case.yaml --no-html --json

# 5. 使用 CLI 参数临时覆盖配置（适合同一份 YAML 跑多模型/多文风/多精修对比）
dsh-tavern play run my-case.yaml \
  --model deepseek-official/deepseek-flash \
  --reasoning high \
  --preset "主预设.json" \
  --style-reference "母欲的衍生" \
  --style-reference-injection after \
  --polish \
  --polish-model deepseek-official/deepseek-flash \
  --polish-reasoning high \
  --system-append-file ./my-append.md
```

### 完整 YAML 配置文件示例

```yaml
name: 林微多轮回归与精修测试
model:
  provider: deepseek-official
  model: deepseek-flash
  reasoningEffort: low            # off / low / medium / high（也可简写为 "deepseek-official/deepseek-flash"）
backgroundModel:                  # 可选：覆盖本局后台模型；写 null 跟随全局默认
  provider: deepseek-official
  model: deepseek-flash
  reasoningEffort: low

preset: 第一人称预设.json          # 可选：按文件名 / 预设名 / 完整路径匹配，沿用用户已有条目开关；写 none 禁用

# 文风参考（styleReference 与 styleReferenceFile 同层互斥，二选一）：
styleReference: 母欲的衍生         # 可选：库内资源（完整路径 / 文件名 / 无扩展名书名），按轮召回选段；写 none 禁用
# styleReferenceFile: style.txt   # 可选：本地文风样本文件，整段注入；写 none 禁用
styleReferenceInjection: after    # 可选：注入位置 after（默认，与正式功能一致）/ before / last

# 精修配置（可选：none | auto | true | false | 对象）
polish:
  mode: auto                      # auto（每轮 say 自动精修）/ none
  model:
    provider: deepseek-official
    model: deepseek-flash
    reasoningEffort: high
  guidance: ""                    # 可选：精修附加指导（与 guidanceFile 互斥）
  # guidanceFile: polish-guide.md # 可选：从本地文件读取精修指导
  timeoutMs: 120000               # 可选：单次精修超时（毫秒），超时自动放行原文

systemAppendFile: ./append.md     # 可选：会话级 system 附加指令文件（或写 systemAppend 内联文本；写 none 禁用）
userName: 旅人                     # 可选：玩家名（省略时沿用默认玩家名）
timeoutMs: 180000                 # 可选：单步等待超时（毫秒，默认 180000）
waitBg: true                      # 可选：每轮是否等待后台结算完成（默认 true）
strictMvu: false                  # 可选：是否严格拦截需要浏览器脚本的 MVU 卡（默认 false）
continueOnFailure: false          # 可选：某步失败后是否继续执行后续步骤（默认 false）

steps:
  # 1. 开局（action: play 或 new）
  - action: play
    sourceCard: 一间屋子-林微.json   # 也支持 cardName / card
    openingId: ""                 # 可选：指定开场白 ID
    expect:
      state:
        - path: mode
          equals: story

  # 2. 发送玩家输入（action: say 或 send）
  - action: say
    input: 我走过去看看你的草稿，夸一句线条很灵动。
    expect:
      minChars: 20
      notContains: ['<%']
      hasForegroundError: false
      state:
        - path: settleStatus
          equals: done

  # 3. 局中切换配置（action: config）
  - action: config
    model:
      reasoningEffort: high
    # 也可在 config 步骤动态切换 preset / styleReference / styleReferenceFile / styleReferenceInjection / polishModel / systemAppendFile / userName

  # 4. 重新生成最新一轮（action: regen）
  - action: regen
    guidance: 简短轻松一点，三句话以内
    fresh: false
    expect:
      minChars: 10
      hasForegroundError: false

  # 5. 显式触发单步精修（action: polish）
  - action: polish
    guidance: 润色对白语气，删去重复修饰语
    expect:
      minChars: 10

  # 6. 回退轮次（action: rollback）
  - action: rollback
    # turn: 1                     # 可选：省略时回退最新一轮

  # 7. 抓取前后台轨迹（action: trace）
  - action: trace
    scope: all                    # fg / bg / all
    includeRequests: false
```

### 文风参考规则（`styleReference` / `styleReferenceFile` / `styleReferenceInjection`）

- **`styleReference`（库内资源按轮召回）**：与酒馆界面选书完全等价，按轮召回相关段落而非整本注入。
  - 支持三种写法：完整路径（`materials/母欲的衍生.txt`）、文件名（`母欲的衍生.txt`）、无扩展名书名（`母欲的衍生`）。
  - 查找优先级：含 `/` 时按路径精确匹配；否则优先在 `materials/` 中匹配，未命中再查 `scripts/`。
  - 缺项或存在同名歧义（例如同时存在 `.txt` 和 `.md`）时，会在 `--check` 阶段直接报错并列出候选列表。
  - 传 `none` / `off` 可显式禁用文风参考。
- **`styleReferenceFile`（本地短样本整段注入）**：读取本地文本文件并整段注入，适合临时自备短样本测试。
  - 相对路径按顺序查找：**YAML 所在目录 → 当前工作目录 → `testsets/`**。
  - 传 `none` / `off` 可禁用。
- **冲突与跨层覆盖**：
  - **同层互斥**：在 CLI 参数、YAML 顶层或同一个步骤中同时指定 `styleReference` 与 `styleReferenceFile` 会直接报错。
  - **跨层覆盖**：CLI 参数覆盖 YAML 顶层配置；步骤级配置覆盖顶层配置（例如 YAML 顶层写了 `styleReferenceFile`，运行时加 `--style-reference "母欲的衍生"` 会干净切换为库内召回，不会报错）。
- **`styleReferenceInjection`**：控制会话级文风参考注入位置，支持 `after`（默认，与正式功能一致）、`before`、`last`。

### 精修配置与 HTML 对比报告（`polish`）

- 支持在 YAML 顶层、`say` 步骤或显式 `polish` 步骤配置：
  - 简写：`polish: auto` / `polish: none` / `polish: true` / `polish: false`
  - 对象：`{ mode, enabled, model, guidance, guidanceFile, timeoutMs }`（`guidance` 与 `guidanceFile` 不能同时填写；`guidanceFile` 按 YAML 目录 → 当前目录 → `testsets/` 查找）。
- **降级放行策略**：开启自动精修时，如果精修超时、上游报错或模型未返回结构化修改，不会中断整局测试，而是**自动放行原文**并在步骤摘要与 HTML 报告中注明原因。
- **HTML 报告**：复用官方精修对比样式，支持查看每轮原始正文 / 精修后正文、逐处删改高亮与修改理由；当后续轮次推进、重生成或回退后，报告也会如实标注该轮精修的可撤销状态。

### 步骤 `expect` 断言字段一览

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `minChars` | `number` | 产出正文最少字数 |
| `maxChars` | `number` | 产出正文最多字数 |
| `contains` | `string[]` | 正文必须包含的子串列表 |
| `notContains` | `string[]` | 正文不得包含的子串列表（如 `['<%']`） |
| `hasForegroundError` | `boolean` | 校验是否存在前台错误（如 `false`） |
| `state` | `{ path, equals }[]` | 按点分路径断言会话状态字段（如 `mode`、`settleStatus`） |
| `backgroundRunsMin` | `number` | 至少完成的后台任务数量（自动抓取轨迹断言） |
| `toolCallsContains` | `string[]` | 前后台轨迹中必须出现过的工具名称列表 |

### `play run` CLI 覆盖参数一览

| 选项 | 说明 |
| --- | --- |
| `--check` | 仅校验配置与资源引用，不发起模型请求 |
| `--provider <p> --model <m>` / `--model <p/m>` | 覆盖前台模型 |
| `--reasoning <lvl>` | 覆盖前台思考强度（`off`/`low`/`medium`/`high`） |
| `--bg-provider <p> --bg-model <m>` / `--bg-reasoning <lvl>` | 覆盖后台模型与思考强度 |
| `--preset <path\|name\|none>` | 覆盖预设 |
| `--style-reference <path\|file\|name\|none>` | 覆盖库内文风参考 |
| `--style-reference-file <file\|none>` | 覆盖本地文风样本文件 |
| `--style-reference-injection <after\|before\|last>` | 覆盖文风参考注入位置 |
| `--polish` / `--no-polish` | 开启或关闭每轮自动精修 |
| `--polish-model <p/m>` / `--polish-reasoning <lvl>` | 覆盖精修模型与思考强度 |
| `--polish-guidance <text>` / `--polish-guidance-file <file\|none>` | 覆盖精修指导文本或文件 |
| `--system-append-file <file>` | 覆盖 `system 附加指令` 文件 |
| `--strict-mvu` | 严格拦截需要浏览器脚本的 MVU 卡 |
| `--include-requests` | 报告轨迹中包含完整模型请求/响应体 |
| `--out <report.json>` | 导出结构化 JSON 报告 |
| `--html <report.html>` / `--no-html` | 指定 HTML 报告路径或禁用 HTML 报告 |
| `--json` | 标准输出打印 JSON 报告 |

---

## 二、交互式单步 CLI 子命令（`dsh-tavern play`）

除了 `play run` 一键跑配置外，也可以分步调用子命令（适合 Shell 脚本或外部 Agent 逐步交互调试）。

### 1. 查询资源：人物卡、开场白、预设、剧本与模型

```bash
# 列出可用人物卡（文件名 / 角色名 / 路径）
dsh-tavern play cards --json

# 查看某张人物卡的可选开场白（支持文件名、cards/... 路径或角色名）
dsh-tavern play openings "旅店.json" --json

# 列出可用运行时预设
dsh-tavern play presets --json

# 列出可用剧本/素材（用于 --style-reference 文风参考）
dsh-tavern play scripts --json

# 列出可用模型；指定具体模型或加 --reasoning 可查看支持的思考强度档位
dsh-tavern play models --json
dsh-tavern play models --provider deepseek-official --model deepseek-flash --json
```

### 2. 选卡开局（`new`）

```bash
dsh-tavern play new \
  --card "旅店.json" \
  --model deepseek-official/deepseek-flash \
  --reasoning medium \
  --bg-model deepseek-official/deepseek-flash \
  --bg-reasoning low \
  --opening <openingId> \
  --preset "主预设.json" \
  --style-reference "母欲的衍生" \
  --polish-model deepseek-official/deepseek-flash \
  --polish-reasoning high \
  --system-append-file ./append.md \
  --user "旅人" \
  --json
```

常用选项：
- `--card <file|path|name>`：人物卡文件名、路径或名称（必填，除非 `--mode card`）。
- `--provider <p> --model <m>` 或 `--model <provider>/<model>`：前台模型（省略时自动选取默认可用模型）。
- `--reasoning <lvl>`：前台思考强度（`off`、`low`、`medium`、`high`，视模型支持而定）。
- `--bg-provider <p> --bg-model <m>` / `--bg-model <provider>/<model>` / `--bg-reasoning <lvl>`：单独配置本局后台模型与思考强度；`--bg-default` 跟随全局默认。
- `--opening <id>`：指定开场白 ID。
- `--preset <path|name|none>`：指定运行时预设（支持按名称/文件名/路径匹配）；传 `none` 禁用。
- `--style-reference <path|file|name|none>` / `--style-reference-file <file|none>` / `--style-reference-injection <after|before|last>`：配置本局文风参考与注入位置。
- `--polish-model <p/m>` / `--polish-reasoning <lvl>`：配置本局精修模型。
- `--system-append-file <file>`：从本地文件加载本局 `system 附加指令`。
- `--user <name>`：指定玩家名（省略时沿用默认玩家名）。
- `--strict-mvu`：禁用默认的 MVU 跳过行为，遇到需要浏览器脚本的卡时报错拦截。

### 3. 运行中调整配置（`config`）

```bash
# 查看当前会话配置
dsh-tavern play config <sessionId> --json

# 仅调整思考强度（自动保留当前前台 provider/model）
dsh-tavern play config <sessionId> --reasoning high --json

# 切换模型、预设、文风参考或精修模型
dsh-tavern play config <sessionId> \
  --model anthropic/claude-haiku-4-5 \
  --reasoning off \
  --bg-default \
  --preset none \
  --style-reference "母欲的衍生" \
  --json
```

### 4. 发送用户输入（`send`）、重生成（`regen`）与精修（`polish`）

```bash
# 发送用户输入，默认等待前台生成完成并输出正文
dsh-tavern play send <sessionId> "推开酒馆的木门，环顾四周" --json

# 同时等待后台结算完成后返回（适合紧接着查后台轨迹）
dsh-tavern play send <sessionId> "点一杯麦酒" --wait-bg --timeout 240 --json

# 多行输入可通过 --stdin 传入
cat prompt.txt | dsh-tavern play send <sessionId> --stdin --wait-bg --json

# 重新生成最新一轮正文（可选改写指引 --guidance 与全新采样 --fresh）
dsh-tavern play regen <sessionId> --guidance "放慢节奏，增加环境细节" --fresh --wait-bg --json

# 对最新一轮正文执行精修并输出逐处修改对比 diff
dsh-tavern play polish <sessionId> \
  --guidance "收紧节奏，减少形容词堆砌" \
  --polish-model deepseek-official/deepseek-flash \
  --polish-reasoning high \
  --json
```

等待控制选项（`send` 与 `regen` 共用）：
- `--wait`（默认）/ `--no-wait`：是否阻塞等待本轮前台完成。
- `--wait-bg`：前台完成后继续等待后台任务（世界书过滤、状态结算等）全部空闲。
- `--timeout <sec>`：超时秒数（默认 `180`）。
- `--poll-ms <ms>`：轮询间隔毫秒数（默认 `500`）。

### 5. 读取正文（`body`）、回退（`rollback`）、会话列表（`sessions`）、状态（`status`）与中断（`cancel`）

```bash
# 获取最新一轮助手正文（纯文本模式直接打印正文，便于管道处理）
dsh-tavern play body <sessionId>

# 获取指定轮次 / 全部轮次 / 原始文本（未经展示投影）
dsh-tavern play body <sessionId> --turn 2 --json
dsh-tavern play body <sessionId> --all --json
dsh-tavern play body <sessionId> --raw --json

# 回退最新一轮，或回退到指定轮次
dsh-tavern play rollback <sessionId> [--turn <n>] --json

# 列出当前测试会话（加 --all 查看全部会话）
dsh-tavern play sessions [--all] --json

# 查看会话状态（轮次、模型、前台错误、后台活跃任务）
dsh-tavern play status <sessionId> --json

# 中断当前进行中的前台生成与后台任务
dsh-tavern play cancel <sessionId> --json
```

### 6. 读取前台轨迹与后台轨迹（`trace`）

```bash
# 同时获取前后台轨迹（结构化事件 + 请求摘要）
dsh-tavern play trace <sessionId> --scope all --json

# 仅获取前台轨迹，并包含完整模型请求/响应留证
dsh-tavern play trace <sessionId> --scope fg --include-requests --json

# 仅获取后台轨迹（含后台任务树、各后台 Agent 原生事件、世界书召回日志）
dsh-tavern play trace <sessionId> --scope bg --turn 2 --include-requests --json

# 直接查看某个后台 Agent 的原生事件流（含原始事件）
dsh-tavern play trace <sessionId> --agent <nativeSessionId> --raw-events --json
```

`trace --json` 关键字段说明：
- `foreground.trace.turns[]`：按轮次整理的原生轨迹，包含 `userInput`、`reasoning[]`（思考过程）、`toolCalls[]`（含 `name`、`arguments`、`result`、`isError`）、`outputs[]`、`completed`、`usage`。
- `foreground.requests[]`：前台模型请求记录（默认摘要，加 `--include-requests` 返回完整 `request`/`response`）。
- `background.runs[]` 与 `background.turns[]`：后台任务运行记录与按轮次组织的任务树，每条 `run` 包含 `task`、`status`、`member`、`agentSessionId`、`error`。
- `background.agents[]`：每个后台 Agent（`nativeSessionId`）对应的结构化原生轨迹。
- `background.requests[]`：后台模型请求记录。
- `background.worldBookRecall`：世界书召回日志。

---

## 三、人物卡检查与管理（`dsh-tavern card`）

与 `dsh-tavern play` 共用同一套自动鉴权与 `--json` / `--url` / `--token` 连接选项，适合在自动化测试前后检查、克隆、导入导出或清理测试人物卡：

```bash
# 列出所有人物卡
dsh-tavern card list --json

# 检查人物卡内容（默认摘要；--field 查单字段；--full 输出完整对象）
dsh-tavern card show "旅店.json" --json
dsh-tavern card show "旅店.json" --field description --json
dsh-tavern card show "旅店.json" --full --json

# 查看人物卡开场白与绑定世界书
dsh-tavern card openings "旅店.json" --json
dsh-tavern card worldbook "旅店.json" --json

# 导入、导出、复制、重命名与删除（删除必须带 --yes 确认）
dsh-tavern card import ./card.json [--replace "旅店.json"] --json
dsh-tavern card export "旅店.json" --out ./backup.json --json
dsh-tavern card duplicate "旅店.json" --name "旅店-测试副本" --json
dsh-tavern card rename "旅店-测试副本" "旅店-测试副本2" --json
dsh-tavern card delete "旅店-测试副本2" --yes --json
```

---

## 四、端到端 Shell 脚本示例

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. 开局（指定模型、思考强度与文风参考）
SID=$(dsh-tavern play new \
  --card "旅店.json" \
  --model deepseek-official/deepseek-flash \
  --reasoning medium \
  --style-reference "母欲的衍生" \
  --json | jq -r '.sessionId')

echo "Session: $SID"

# 2. 发送首轮输入并等待前后台全部完成
dsh-tavern play send "$SID" "我推开木门走进去，向老板打招呼。" --wait-bg --json > turn1.json
jq -r '.body' turn1.json

# 3. 执行一次精修并查看修改摘要
dsh-tavern play polish "$SID" --guidance "增加环境氛围描写" --json > turn1_polish.json

# 4. 调高思考强度后重新生成
dsh-tavern play config "$SID" --reasoning high --json >/dev/null
dsh-tavern play regen "$SID" --guidance "加入更多人物神态描写" --wait-bg --json > turn1_regen.json

# 5. 导出完整前后台轨迹供断言分析
dsh-tavern play trace "$SID" --scope all --include-requests --json > trace.json
```
