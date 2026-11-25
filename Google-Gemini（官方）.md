# Google Gemini（官方）

Google Gemini（官方）是可选的生图渠道，只需配置自己实际使用的服务。

[![Google Gemini（官方） 配置：该渠道的真实设置界面；未填写真实密钥，也未向外部服务发送生成请求。请按自己使用的服务填写，不能仅凭界面存在就认定所有第三方服务都兼容。](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/image-gemini.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/image-gemini.jpg)

**Google Gemini（官方） 配置** · 该渠道的真实设置界面；未填写真实密钥，也未向外部服务发送生成请求。请按自己使用的服务填写，不能仅凭界面存在就认定所有第三方服务都兼容。

原创公开样例 · 灯塔小镇（CC0） · 2026-10-10 · DSH 0.1.5-rc.2 / DSH Tavern 2.5.0 · 49ff11b

<a id="g02--section-1"></a>

## 在哪里

界面：生图渠道

<a id="g02--section-2"></a>

## 如何使用

1. 打开场景生图设置，选择该渠道。
2. 选择「Google Gemini（官方）」，填写 Google 提供的 Key 和模型。
3. 检查连接；确认费用并打开「开启场景生图」后，手动生成一张图片，检查附件是否成功保存。

<a id="g02--section-3"></a>

## 结果与生效范围

配置完成后，可在支持范围内为剧情配图。

<a id="g02--section-4"></a>

## 注意事项

Google Gemini 原生渠道使用 Gemini 原生接口。采用 `chat/completions` 的生图中转服务时，在「生图后端 → 在线服务」选择「Banana / Gemini 聊天兼容中转」，或选择「自定义兼容渠道」并将 API 协议设为「Gemini Chat」。按服务商说明填写 API 根地址、模型与鉴权，再检查连接。

[内置配图插件的渠道说明](https://github.com/flizzywine/dsh-tavern/blob/main/tavern-plugin/packages/dsh-tavern-image-bundled/README.md)

<a id="g02--section-5"></a>

## 相关说明

- [开启并配置场景生图](https://github.com/flizzywine/dsh-tavern/wiki/%E5%BC%80%E5%90%AF%E5%B9%B6%E9%85%8D%E7%BD%AE%E5%9C%BA%E6%99%AF%E7%94%9F%E5%9B%BE)
- [选择画风与画面尺寸](https://github.com/flizzywine/dsh-tavern/wiki/%E9%80%89%E6%8B%A9%E7%94%BB%E9%A3%8E%E4%B8%8E%E7%94%BB%E9%9D%A2%E5%B0%BA%E5%AF%B8)
- [生成失败与保存失败恢复](https://github.com/flizzywine/dsh-tavern/wiki/%E7%94%9F%E6%88%90%E5%A4%B1%E8%B4%A5%E4%B8%8E%E4%BF%9D%E5%AD%98%E5%A4%B1%E8%B4%A5%E6%81%A2%E5%A4%8D)
- [检查连接与选择模型](https://github.com/flizzywine/dsh-tavern/wiki/%E6%A3%80%E6%9F%A5%E8%BF%9E%E6%8E%A5%E4%B8%8E%E9%80%89%E6%8B%A9%E6%A8%A1%E5%9E%8B)
