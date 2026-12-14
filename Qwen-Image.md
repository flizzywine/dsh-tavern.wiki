# Qwen-Image

<a id="g06--section-1"></a>

## 连接

选择「百炼 Qwen-Image」，初始根地址 `https://dashscope-intl.aliyuncs.com/api/v1`。根地址要匹配密钥所在区域。模型示例 `qwen-image-3.0`。

<a id="g06--section-2"></a>

## 同步接口

默认路径 `/services/aigc/multimodal-generation/generation`。提交包含文字和可选图片的消息，负面提示词单独传入。适合按自然语言描述构图和图中文字。

<a id="g06--section-3"></a>

## 尺寸和参考图

`size` 可写 `1024x1536`，`aspectRatio` 可写 `2:3`。留空沿用任务尺寸，协议会按要求使用宽星号高的表示。同步适配最多 4 张输入，具体模型需支持图像输入。

<a id="g06--section-4"></a>

## 旧异步任务

旧配置 `apiMode=async` 或恢复已有异步任务时，使用任务号查询，旧生成路径为 `/services/aigc/text2image/image-synthesis`。这条旧流程只支持文字。新建带参考图的任务请用同步多模态接口。

<a id="g06--section-5"></a>

## 排错

若返回消息格式不正确，检查接入的是百炼原生接口，还是另一家用 OpenAI 格式提供的 Qwen 模型。后者按实际中转协议配置。

[各渠道地址、默认模型和参考上限](配图渠道参数表) · [检测连接](检查连接与选择模型) · [配图手册](开启并配置配图)
