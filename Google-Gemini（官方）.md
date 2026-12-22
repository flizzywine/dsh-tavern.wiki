# Google Gemini（官方）

<a id="g02--section-1"></a>

## 连接

新增渠道时，选择「Google Gemini 原生」使用 `https://generativelanguage.googleapis.com/v1`，选择「Google Gemini · Interactions」使用 `https://generativelanguage.googleapis.com/v1beta`。两者都默认填入 `gemini-nano-banana-3`（Nano Banana 3）。填写渠道 API Key 后，插件通过 `x-goog-api-key` 鉴权。

已有渠道继续使用保存的模型 ID。要切换到 Nano Banana 3，请将「模型」改为 `gemini-nano-banana-3`，再点「保存并测试连接」。[Google 官方图片生成指南](https://ai.google.dev/gemini-api/docs/image-generation)

<a id="g02--section-2"></a>

## 接口

`googleApiMode` 默认 `generateContent`，请求由模型 ID 拼接，按图片输出模式读取返回的图片部分。`interactions` 使用另一套输入和响应结构，默认路径 `/interactions`，可在显示的生成接口路径中覆盖。按账号实际支持的端点选择。

<a id="g02--section-3"></a>

## 尺寸

`imageSize` 是分辨率档位，如 `1K`、`2K`、`4K`。`aspectRatio` 是画面宽高比，如 `2:3`。两者可独立填写。留空时按请求计算，精确尺寸任务取兼容规格。

<a id="g02--section-4"></a>

## 参考图

最多 4 张输入。按顺序添加角色、服装、场景，写清分别需要保留什么。检查结果时留意模型是否把参考构图也照搬进了新场景。

<a id="g02--section-5"></a>

## 排错

原生请求遇到 404，先核对基础版本和模型 ID 是否支持所选接口。中转只提供 `/chat/completions` 时选 Banana / Gemini 聊天兼容。

[各渠道地址、默认模型和参考上限](配图渠道参数表) · [检测连接](检查连接与选择模型) · [配图手册](开启并配置配图)
