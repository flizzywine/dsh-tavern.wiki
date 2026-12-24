# 接口：浏览器侧 tavernUi

浏览器侧 `tavernUi` 提供媒体、按钮、面板、大厅和独立页面等扩展接口。API 14 新增卡片工作台起始任务首页扩展。插件可先检查 `ctx.tavernUi.capabilities?.workbenchTaskRenderer === 1`，再注册首页组件。

插件可选用 `registerWorkbenchTaskRenderer` 替换首页内容。进入宿主的选卡或资源页时，`view` 为 `child`，首页组件保持挂载，容器内的内容随之隐藏，容器外的浮层由插件收起。关闭弹窗后卸载组件，插件卸载时自动撤销注册。

[卡片工作台起始任务首页接口](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-api-ui.md#registerworkbenchtaskrenderer-id-render-)

**[阅读最新接口参考](https://github.com/flizzywine/dsh-tavern/blob/main/presets/tavern/skills/tavern-plugin/references/plugin-api-ui.md)**

接口定义统一维护在仓库中，本页保留原 Wiki 入口，避免继续引用旧版本快照。

第一次开发请从[插件开发指南](插件开发指南)开始；按目标查找接口见[接口与示例索引](插件开发：接口与示例索引)。
