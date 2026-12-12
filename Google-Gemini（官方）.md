# Google Gemini（官方）

Google Gemini（官方）是可选的生图渠道，只需配置自己实际使用的服务。

[![Google Gemini（官方） 配置（旧版示例）](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/image-gemini.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/image-gemini.jpg)

<a id="g02--section-1"></a>
<a id="g02--section-2"></a>

1. 打开「设置 → 配图」，选择该渠道。
2. 选择「Google Gemini（官方）」，填写 Google 提供的 Key 和模型。
3. 检查连接；确认费用并开启配图功能后，手动生成一张图片或开启「自动配图」，检查附件是否成功保存。

<a id="g02--section-3"></a>
<a id="g02--section-4"></a>

Google Gemini 原生渠道使用 Gemini 原生接口。采用 `chat/completions` 的生图中转服务时，在「生图后端 → 在线服务」选择「Banana / Gemini 聊天兼容中转」，或选择「自定义兼容渠道」并将 API 协议设为「Gemini Chat」。按服务商说明填写 API 根地址、模型与鉴权，再检查连接。

[内置配图插件的渠道说明](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/packages/dsh-tavern-image-bundled/README.md)

<a id="g02--section-5"></a>

[开启并配置配图](开启并配置配图) · [选择画风与画面尺寸](选择画风与画面尺寸) · [生成失败与保存失败恢复](生成失败与保存失败恢复) · [检查连接与选择模型](检查连接与选择模型)
