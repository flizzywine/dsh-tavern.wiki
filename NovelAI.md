# NovelAI

<a id="g07--section-1"></a>

## 连接

选择「NovelAI / 同协议第三方」，官方根地址 `https://image.novelai.net`，填令牌，默认模型 `nai-diffusion-4-5-full`。可选列表中的版本或手填准确 ID。此适配按文生图工作，人物特征可通过提示词和人物资料提供。

<a id="g07--section-2"></a>

## 接口格式与尺寸

`protocol=native` 默认按官方格式发到 `/ai/generate-image`。`chat` 供使用对话格式的中转，路径随根地址版本前缀选择 `/v1/chat/completions` 或 `/chat/completions`。生成路径可覆盖。聊天模式只提供其支持的参数。宽、高 `sizeWidth / sizeHeight` 成对填写，例如 832 与 1216。`aspectRatio` 可指定比例，如 `2:3`。留空按本次画幅。

<a id="g07--section-3"></a>

## 采样和强度

| 项 | 默认 | 作用 |
| --- | --- | --- |
| 采样器 `sampler` | `k_euler_ancestral` | 可选 Euler、Euler Ancestral、DPM++ 系列、DDIM 等。LMS、Heun、DPM2 等旧选项按模型版本使用。 |
| 噪点表 `noiseSchedule` | `karras` | 可选 `native / karras / exponential / polyexponential`，影响不同阶段的去噪分配。 |
| 步数 `steps` | 28 | 1–100，步数增多通常要更多计算。 |
| `cfg` | 5 | 0–30，改变模型对提示词的引导强度。 |
| `cfgRescale` | 0 | 0–1，0 关闭。用于校正强引导下的对比与颜色。 |
| `uncondScale` | 0 | 0–10，调整无条件分支的强度，0 沿用默认行为。 |
| `skipCfgAboveSigma` | 0 | 0–1000，设置高噪声阶段跳过引导的阈值，0 不改动。 |

<a id="g07--section-4"></a>

## 官方选项

`ucPreset` 默认 3。0 为强，1 为弱，2 偏 Furry，3 偏 Human，4 不指定。关闭全局负面时采用 4。`qualityToggle` 默认开，控制官方质量词。`varietyBoost` 默认关，另可选开或 `omit`，中转不识别该参数时可省略。多人物请求可带各自的角色提示词、位置和负面。

<a id="g07--section-5"></a>

## 排错

改了渠道数值却看不出变化时，先看选中画风自带的生成参数。要比较采样器，固定提示词、尺寸和可用种子，一次只改一项。

[各渠道地址、默认模型和参考上限](配图渠道参数表) · [检测连接](检查连接与选择模型) · [配图手册](开启并配置配图)
