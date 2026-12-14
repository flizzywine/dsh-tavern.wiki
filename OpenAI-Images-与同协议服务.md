# OpenAI Images 与同协议服务

<a id="g01--section-1"></a>

## 连接

选择「OpenAI / Images 兼容中转」。官方根地址 `https://api.openai.com/v1`，认证默认用 API Key。模型填有权限的图片模型。中转按其文档填写根地址和模型。使用聊天接口返回图的服务可选 Gemini 聊天兼容协议。

<a id="g01--section-2"></a>

## 生成选项

| 控件 | 配置与行为 |
| --- | --- |
| 生成接口路径 | `generatePath` 默认 `/images/generations`。 |
| 画质 | `quality` 跟随平台时省略。显式值可选 `auto / low / medium / high / xhigh / max`，以具体模型能接受的档位为准。 |
| 内容审核级别 | `moderation` 可跟随平台或设 `auto / low`。平台仍按实际服务规则处理。 |
| 尺寸覆盖 | `size` 例如 `1024x1536`，留空按任务方向。舞台等请求的精确尺寸有更高优先级。 |
| 图生图模型 | `editModel` 留空沿用生成模型。文生图、编辑使用不同模型时在这里分开。 |
| 编辑接口路径 | `editPath` 默认 `/images/edits`。专用适配按其协议提交。 |

<a id="g01--section-3"></a>

## 图生图接口格式

`editFormat` 自动时按服务地址识别硅基流动、魔搭，其他默认文件表单。自建代理若改变了域名或路径，手动指定格式。

| 类型 | 适用方式 |
| --- | --- |
| 文件表单 `multipart` | 标准编辑接口上传图片文件。 |
| JSON 图片数组 `jsonImageUrlArray` | 按图片数组提交。「图生图尺寸」`editSizeMode` 默认 `auto` 由平台决定，`selected` 传所选尺寸。显式正文分辨率也会生效。 |
| 表单 `formReferenceImages` | 使用服务要求的 `reference_images` 字段。 |
| 硅基流动 `siliconflowJson` | 走其专用 JSON 字段。`Qwen/Qwen-Image` 纯文本，`Qwen/Qwen-Image-Edit-2509` 最多 3 图，其他支持的型号按 1 图处理。 |
| 魔搭异步 `modelscopeAsync` | 提交后取得任务号查询。可恢复同一作业。 |

<a id="g01--section-4"></a>

## 检查一张

先以默认质量和尺寸生成一张。再用原图编辑测试「保留人物，只改背景」。标准适配最多 4 张输入。透明底请求需要服务和模型支持，保存透明图时保留 PNG。

<a id="g01--section-5"></a>

## 排错

能生成但不能改图时检查编辑模型、表单字段和路径。出现不支持参数时，先恢复画质、审核和尺寸为服务默认值，再逐个核对。

[各渠道地址、默认模型和参考上限](配图渠道参数表) · [检测连接](检查连接与选择模型) · [配图手册](开启并配置配图)
