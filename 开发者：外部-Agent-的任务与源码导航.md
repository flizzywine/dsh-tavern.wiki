# 开发者：外部 Agent 的任务与源码导航

本页供没有内置在 DSH Tavern 中的编码 Agent 查找任务入口，也方便第一次参与开发维护的人阅读。

任务对应关系来自仓库的 [`docs/agent-task-map.yml`](https://github.com/flizzywine/dsh-tavern/blob/main/docs/agent-task-map.yml)。源文件保存首选入口、边界、实现符号和验证；本页把它们整理成阅读路线，并链接现有说明。两者不同时，以源码、测试和当前领域契约为准。

先使用公开工具、CLI、Skill 或接口。需要诊断、判断能力缺口或修改核心时，再阅读实现源码；页面列出源码入口，不表示第三方可以绕过公开接口修改 Tavern。

## 先判断从哪里开始

| 当前任务 | 从这里开始 |
| --- | --- |
| 制作、修改、校验或打包人物卡 | [人物卡](#character-cards) |
| 编写世界书，或排查世界书重复注入 | [世界书](#worldbooks)，随后按需要进入[证据诊断](#play-diagnostics) |
| 每轮把素材送到浏览器面板、卡片页面或舞台 | 先看[插件与浏览器界面](#tavern-plugins)，再看[舞台与媒体](#stage-and-media) |
| 开发脚本、正则、提示词模板或自定义前端 | [脚本与模板](#scripts-and-templates) |
| 接入图像、音频、视频、配音或素材 | 先核对[公开接口边界](#plugin-api-request)，再进入[舞台与媒体](#stage-and-media) |
| 自动开局、发送、重生成、回退或检查后台 | [自动测试](#automated-play) |
| 查上下文、真实请求、轨迹、变量回执或日志 | [证据诊断](#play-diagnostics) |
| 理解或改进原生机制 | [原生机制](#native-mechanics)，再进入[核心贡献](#core-contribution) |
| 判断公开能力是否够用 | [接口需求](#plugin-api-request) |
| 修改核心代码并提交 | [核心贡献](#core-contribution) |

## 按任务查找入口

<a id="character-cards"></a>

### 1. 制作、修改、校验、转换或打包人物卡

**先用**：在专用目录初始化工作台，使用 `tavern_read_card`、`tavern_update_card`、`tavern_validate_card`；MVU / 程序化适配用 `adapt-dsht`，舞台与打包用 `create-dsh-card`。两者的入口文件分别是 [`adapt-dsht/SKILL.md`](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/adapt-dsht/SKILL.md) 和 [`create-dsh-card/SKILL.md`](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/create-dsh-card/SKILL.md)。

**边界**：可以修改卡内容、已知格式、MVU 和公开卡包。未知扩展先读原始字段并保留未修改数据。工作台只负责编辑与静态校验；浏览器脚本、正文和真实结算转到隔离对局。

**实现入口**：[`card-mcp.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/card-mcp.js) `createCardWorkbenchRuntime`；[`card-editing.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/tools/card-editing.js) `registerCardEditingTools`；[`card-migration.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/tools/card-migration.js) `registerCardMigrationTools`。

**确认**：工具列表、写入回执和重读字段一致；开场与 MVU 条目正确；卡包资产和外部依赖可以区分。

**继续阅读**：[卡片模式](卡片模式) · [DSH 人物卡制作](DSH-人物卡制作) · [在其他 Agent 中复用卡片工作台](在其他-Agent-中复用卡片工作台)

<a id="worldbooks"></a>

### 2. 编写、维护或排查世界书

**先用**：`tavern_lorebook` 读取和更新条目，并核对[世界书开发说明](https://github.com/flizzywine/dsh-tavern/blob/main/docs/worldbook-search.md)。插件提供条目或策略时，检查 `ctx.tavern.worldbookEntries`、`worldbookStrategy` 和公开接口参考。

**边界**：可以修改绑定、启用状态、触发词、条目和通道。查重复前先分清新选、历史沉淀、主动查询、常驻、动态和 MVU 通道；不要编辑派生资料或手工清冷却。若保存完整现场后，仍能证明同一 Frame、同一请求中的同一版本在没有契约依据时重复出现，应把它作为宿主行为问题报告，不能当作接口需求处理。

**实现入口**：[`tools/worldbook.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/tools/worldbook.js) `registerWorldbookTools`；[`host/worldbook.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/host/worldbook.js) `installWorldbookHost`；[`worldbook-auto-injection.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/worldbook-auto-injection.js) `createWorldbookAutoInjection`、`activeHistoryWorldbookEntries`。

**确认**：先按第 7 节保留现场，再对照实际前台 Frame、`worldbookEntries` 和查询回执，核对条目身份、版本和世界书版本。已在未压缩历史中的同版本条目继续作为历史可见，不算本轮新选；压缩、改版或回退后可以合法重入。

**继续阅读**：[世界书查询与召回机制](世界书查询与召回机制) · [世界书通道与注入落点](世界书通道与注入落点) · [管理世界书与人物卡的绑定](管理世界书与人物卡的绑定)

<a id="tavern-plugins"></a>

### 3. 编写、安装、排查插件与浏览器界面

**先用**：先确认目标“页面”是浏览器面板、卡片页面还是舞台页面，再读 [`dsh-tavern-plugin` Skill](https://github.com/flizzywine/dsh-tavern/blob/main/plugins/dsh-tavern/skills/dsh-tavern-plugin/SKILL.md)。宿主扩展使用 `ctx.tavern`，浏览器扩展使用 `ctx.tavernUi`。要在每轮把素材送到页面，可从 `onTurnSettled` 取得正文版本，再用 `attach`、`update` 绑定；最新面板状态可用 `publishState` 配合 `watchState`。

**边界**：只使用公开能力、目标宿主和本局作用域，卡内插件不能取得卡外权限。回退或重新生成后媒体随当前正文版本变化；缺少阶段、数据或视图时进入[接口需求](#plugin-api-request)，不依赖私有接口、页面元素或数据文件。

**实现入口**：示例 [`tavern-plugin-hello/index.mjs`](https://github.com/flizzywine/dsh-tavern/blob/main/examples/tavern-plugin-hello/index.mjs) `apply`；[`plugin-api.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/plugin-api.js) `createTavernPluginApi`；[`plugin-extensions.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/src/client/features/plugin-extensions.js) `createTavernUiExtensions`。

**确认**：用[第 6 节的隔离测试](#automated-play)观察结算后素材从等待变为可用，重新生成后旧素材退出当前版本；面板要检查作用域和卸载后停止订阅。

**继续阅读**：[插件开发指南](插件开发指南) · [插件开发：接口与示例索引](插件开发：接口与示例索引) · [插件开发：界面扩展与前后端通信](插件开发：界面扩展与前后端通信)

<a id="scripts-and-templates"></a>

### 4. 开发脚本、正则、提示词模板与自定义前端交互

**先用**：[脚本兼容范围](https://github.com/flizzywine/dsh-tavern/blob/main/docs/tavern-helper-api-coverage.md)与[命令兼容说明](https://github.com/flizzywine/dsh-tavern/blob/main/docs/slash-command-compatibility.md)分别核对共享脚本、消息页面和开场预览。卡页读取 `DshCardPage.capabilities`；插件界面使用 `ctx.tavernUi` 公开入口。程序规则和世界书联动可读 [`programmatic-mvu-worldbook.md`](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/programmatic-mvu-worldbook.md)。

**边界**：可以修改当前环境真正支持的脚本、正则、模板和自注册控件。缺少 API、事件或阶段时保留最小卡和预期差异，不把沙箱外对象当公开入口。

**实现入口**：[`tavern-script-dispatch.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/tavern-script-dispatch.js) `createTavernScriptDispatch`；[`tavern-regex-engine.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/tavern-regex-engine.js) `createTavernRegexEngine`；[`server-template-runtime.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/server-template-runtime.js) `createServerTemplateRuntime`。

**确认**：在对应环境检查事件领取与确认、输入和显示层正则、模板渲染及错误回执、面板关闭后的订阅状态。

**继续阅读**：[Tavern Helper 与卡内脚本支持范围](Tavern-Helper-与卡内脚本支持范围) · [正则美化与 HTML 面板](正则美化与-HTML-面板) · [程序型人物卡开发指南](程序型人物卡开发指南)

<a id="stage-and-media"></a>

### 5. 开发舞台、图像、音频、视频、配音和素材接入

**先用**：这里的“舞台”指立绘、背景、音乐等演出界面。已有图像、音频或视频要挂在某轮正文时，使用 `attach`、`update` 与 DSH 附件；生成图像检查 `generateImage` 和图像模型；自定义楼层媒体使用 `registerMediaRenderer`。独立页面音乐用 `playMusic`；玩法借舞台时用 `registerGameModeView` 和 `scene().music` 引用本卡素材包。配音使用 `speechProvider` 或浏览器 `speak`，舞台场景先读 [`stage` Skill](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/stage/SKILL.md)。

**边界**：已有媒体、自己的生成服务、可选配音渠道和卡页素材可经公开接口接入。这里“播放阶段”包括要求宿主在指定时刻自动开始、暂停、切歌或其他内建播放动作；具体是否支持先查[公开接口边界](#plugin-api-request)。需要新增播放阶段、内建编解码或未公开舞台权限时，要提交可复现的样本和目标动作。

**实现入口**：[`plugin-media.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/plugin-media.js) `createPluginMedia`、`pluginFileMediaType`、`pluginMediaRange`；[`plugin-api.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/plugin-api.js) `createTavernPluginApi`；[`plugin-extensions.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/src/client/features/plugin-extensions.js) `createTavernUiExtensions`、`TavernPluginMediaItem`。

**确认**：核对媒体版本、类型和读取范围；用小型自有音视频在目标浏览器检查显示、拖动、播放时间推进或结束以及重生成后的可见性，另核对配音渠道与错误回执。静态检查不能证明实际解码与播放正常。

**继续阅读**：[舞台素材与配音](舞台素材与配音) · [插件开发：媒体、素材与声音](插件开发：媒体、素材与声音) · [配图扩展接口](配图扩展接口)

<a id="automated-play"></a>

### 6. 自动测试内容、开局、重生成、回退和后台结算

**先用**：[`dsh-tavern-playtest` Skill](https://github.com/flizzywine/dsh-tavern/blob/main/plugins/dsh-tavern/skills/dsh-tavern-playtest/SKILL.md)。用 `dsh-tavern card` 管理测试卡，用 `dsh-tavern play` 的 `new`、`send`、`regen`、`rollback`、`status`、`trace`、`run` 测试。第一条卡片或游玩操作前显式指定专用测试服务的地址和令牌，并先列出该服务的卡片核对连接。地址和令牌由隔离测试环境提供；未指定地址时 `play` 可能发现本机正在使用的实例，不能依赖这个默认行为。

**边界**：使用隔离测试会话。纯服务端模式默认跳过浏览器脚本；`mvuSkipped` 为真时不能据此验证浏览器 MVU 或交互脚本，`--strict-mvu` 用于检查拦截。需要浏览器行为时，要在另外准备的隔离浏览器对局中验证；`dsh-tavern play` 的服务端结果不能替代它。

**实现入口**：[`bin/play-cli.mjs`](https://github.com/flizzywine/dsh-tavern/blob/main/bin/play-cli.mjs) `runPlayCommand`、`waitForTurnCompletion`；[`gameplay-api.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/gameplay-api.js) `createGameplayApi`；[`background-run-tree.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/background-run-tree.js) `buildRunTree`。

**确认**：对照正文、变量回执和真实请求，按新增请求编号、Frame、时间和范围定位本次执行。重生成可能产生新的原生轮，正文和变量仍按剧情轮核对。后台任务须按本次工作流段、任务、执行标识和时间确认完成且没有错误。等待命令返回、空队列或旧的 Agent 记录不足以证明完成。验收后按同一测试地址清理测试对局和专用卡。

**继续阅读**：[CLI 自动化游玩测试](CLI-自动化游玩测试) · [在其他 Agent 中复用卡片工作台](在其他-Agent-中复用卡片工作台)。完整命令和清理步骤以 `dsh-tavern-playtest` Skill 为准。

<a id="play-diagnostics"></a>

### 7. 读取上下文、真实请求、后台轨迹和变量回执来定位问题

**先用**：从游玩页交给卡片 Agent 调试时使用 `debug-card`，先读关联对局概览，再按目标轮次查看请求、世界书、后台、Tavern 或页面证据。命令行使用 `play trace --scope all --include-requests --json`。插件观察当前数据使用 `readModelRequests`、`getRequestContext` 和 `onTurnSettled` 变量。

**边界**：只读诊断从现有现场取证；需要重新生成一套过程时使用自动测试。必须区别模型原文、保存正文、当前显示和变量效果；不要用当前卡重新投影的结果代替历史，也不要直接修改存档或公开原始请求。

**实现入口**：[`tools/play-chat.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/tools/play-chat.js) `registerPlayChatTool`；[`model-request-log.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/model-request-log.js) `createModelRequestLog`；[`worldbook-recall-log.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/worldbook-recall-log.js) `createWorldbookRecallLog`。

**确认**：把请求、世界书输出、Frame、后台任务和剧情版本按标识与时间对应，最后核对变量回执。旧记录、窗口缺失或截断、无法对应本次执行的记录只能记为证据不足。

**继续阅读**：[把游玩问题交给 Agent 调试](把游玩问题交给-Agent-调试) · [查看上下文窗口](查看上下文窗口) · [查看后台 Agent 与候选任务轨迹](查看后台-Agent-与候选任务轨迹) · [导出排错日志](导出排错日志)

<a id="native-mechanics"></a>

### 8. 理解和改进原生正文、上下文、世界书、压缩、MVU 与剧情状态

**先用**：先读 [`CONTEXT.md`](https://github.com/flizzywine/dsh-tavern/blob/main/CONTEXT.md) 和[架构说明](https://github.com/flizzywine/dsh-tavern/blob/main/docs/architecture.md)。需要观察或扩展时使用 `getRequestContext`、`turnSection`、`settlementTool`；需要核对实际行为时使用隔离自动游玩。

**边界**：卡作者处理卡内规则，插件在公开阶段和作用域内贡献。时间线一致性、完整请求、压缩调度和宿主事务属于核心。改动要保持分支与旧存档可读。

**实现入口**：[`turn-orchestration.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/turn-orchestration.js) `createTurnOrchestrator`、`foregroundFrameInputs`；[`story-timeline.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/story-timeline.js) `createStoryTimeline`、`basedOnStillCurrent`；[`mvu-background-settlement.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/domain/mvu-background-settlement.js) `createMvuSettlementModule`、`projectMvuBackgroundRequest`。

**确认**：核对实际 Frame 的固定前缀和世界书位置、压缩覆盖与回退裁剪、变量与错误回执；区分正文已经提交和同一剧情版本的结算已经应用。

**继续阅读**：[生效机制](生效机制) · [提示层装配](提示层装配) · [记忆机制](记忆机制)

<a id="plugin-api-request"></a>

### 9. 判断公开能力是否够用并提交接口需求

**先用**：检查 `ctx.tavern.capabilities`、对应公开接口参考和浏览器或页面入口提供的能力。先尝试已有服务与公开接口组合；缺少能力时使用[插件接口需求模板](https://github.com/flizzywine/dsh-tavern/issues/new?template=plugin-api.yml)。

**边界**：公开入口能覆盖时，用小示例说明组合及失败回退。缺少钩子、数据、权限或版本契约时保留实际场景、阻塞步骤、试过的方法和最小复现。直接读写宿主数据、接管私有会话或修改核心不属于插件交付。

**实现入口**：[`plugin-api.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/plugin-api.js) `createTavernPluginApi`；[`plugin-api-bridge.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/lib/host/plugin-api-bridge.js) `createPluginApiBridge`；[`plugin-extensions.js`](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/src/client/features/plugin-extensions.js) `createTavernUiExtensions`。

**确认**：在复现环境记录宿主版本、命中的能力、调用位置和返回或拒绝，分清能力缺失、未授权、配置缺失与插件错误。

**继续阅读**：[插件开发：接口总览](插件开发：接口总览) · [插件开发：接口与示例索引](插件开发：接口与示例索引)

<a id="core-contribution"></a>

### 10. 修改核心、运行最小测试并同步本机

**先用**：[`dsh-tavern-contribute` Skill](https://github.com/flizzywine/dsh-tavern/blob/main/plugins/dsh-tavern/skills/dsh-tavern-contribute/SKILL.md)、[`AGENTS.md`](https://github.com/flizzywine/dsh-tavern/blob/main/AGENTS.md)和[测试说明](https://github.com/flizzywine/dsh-tavern/blob/main/tests/README.md)。用 `node bin/test-tavern.mjs` 运行相关测试；需要本机验证时再同步已安装 CLI。

**边界**：先判断公开扩展能否完成，再修改负责行为的核心。本机同步用于验证，发行与分发走发布流程。宿主特有行为放在对应适配层并做差分测试；公共契约变化需要维护者审查。

**实现入口**：[`bin/test-runtime.mjs`](https://github.com/flizzywine/dsh-tavern/blob/main/bin/test-runtime.mjs) `selectTestRuntime`、`probeTestRuntime`；[`bin/dev-sync-cli.mjs`](https://github.com/flizzywine/dsh-tavern/blob/main/bin/dev-sync-cli.mjs) `copyAtomically`。

**确认**：测试宿主版本和依赖符合预期；运行任务对应的最小回归。同步后检查 `status` 返回的进程与端口，重新走一次正常入口；全量回归留给发布。

**继续阅读**：[本机开发与测试](本机开发与测试) · [Skill 参考文档](Skill-参考文档)

## 什么时候继续，什么时候停止

| 情况 | 处理方式 |
| --- | --- |
| 现有工具或公开接口足够 | 完成实际内容检查、隔离对局或目标环境验证后结束 |
| 问题来自卡、世界书或脚本自身规则 | 修改内容，再重新开局、预览或运行检查 |
| 普通扩展可借公开接口实现 | 开发插件，只使用公开接口并检查能力 |
| 缺少新的宿主或浏览器能力 | 保留场景、已有尝试和最小复现，提交接口需求 |
| 公开能力正常，但行为违背当前契约 | 保存请求、剧情版本、后台记录和测试，判断应修实现还是改文档 |
| 需要改权威状态、跨模块事务或公共契约 | 先读领域契约、负责模块和测试，再进入核心贡献流程 |

源码导航帮助定位，不扩大插件权限，也不把内部实现变成公开接口。

## 验证结果怎样说明

格式检查或写入成功只说明数据已保存。涉及脚本、界面、播放、模型和后台结算时，要在真正支持它的环境检查。浏览器界面与真实媒体需要目标环境；自动游玩可核对真实请求、变量回执和工作流，但纯服务端模式默认不运行浏览器脚本。旧记录、空队列、等待命令返回或无法对应本次执行的记录只能说明证据不足。

## 资料怎样分工

| 资料 | 用途 |
| --- | --- |
| 源码与行为测试 | 说明现在实际怎样运行 |
| [`CONTEXT.md`](https://github.com/flizzywine/dsh-tavern/blob/main/CONTEXT.md) 与已接受决定 | 定义必须保持的领域含义 |
| Skill、插件接口和卡格式参考 | 定义公开扩展契约 |
| 当前机制 Wiki 与开发教程 | 解释使用方法、现象和排查步骤 |
| “设计：…”历史记录 | 解释来由和旧方案，不自动代表当前能力 |
| [`docs/agent-task-map.yml`](https://github.com/flizzywine/dsh-tavern/blob/main/docs/agent-task-map.yml) | 保存任务到入口、边界、源码和验证的对应 |

源文件的 `verified_against` 记录核对到的提交。任务入口、公开能力、扩展边界或主要源码位置变化后，先更新源文件，再检查本页是否需要同步。
