# Source: https://docs.comfy.org/zh/tutorials/partner-nodes/sonilo/video-to-music

Sonilo 是一项由 AI 驱动的视频转音乐服务，能够为你的视频素材生成同步的配乐。它会分析视觉内容、节奏和情感线索，逐帧生成与你的时间线完全同步的音乐。 你可以直接在 ComfyUI 节点图中驱动音乐生成，与现有工作流无缝集成。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/sonilo/video-to-music#%E4%BA%AE%E7%82%B9)

亮点

- **时长、节奏和情感对齐** - 生成的音乐与视频的精确时长、节奏和情感弧线匹配，让配乐听起来像是专门为内容量身定制的。
- **即时生成** - 在几秒钟内生成高质量的完整音乐，实现更快的迭代和流畅的创作工作流。
- **商业可用** - 所有生成的音乐都包含商业使用权，可直接用于专业、品牌和制作环境，无需额外的授权流程。

使用 API 节点需要保证你已经正常登录，并在受许可的网络环境下使用，请参考[API 节点总览](https://docs.comfy.org/zh/tutorials/partner-nodes/overview)部分文档来了解使用 API 节点的具体使用要求。

- 便携版或手动安装用户

- 桌面版或云端用户

请确保你的 ComfyUI 已经更新。

- [ComfyUI 下载](https://www.comfy.org/download)
- [ComfyUI 更新教程](https://docs.comfy.org/zh/installation/update_comfyui)

本指南里的工作流可以在 ComfyUI 的[工作流模板](https://docs.comfy.org/zh/interface/features/template)中找到。如果找不到，可能是 ComfyUI 没有更新。如果加载工作流时有节点缺失，可能原因有：

1. 你用的不是最新开发版（nightly）。
2. 你用的是稳定版或桌面版（没有包含最新的更新）。
3. 启动时有些节点导入失败。

- 桌面版是基于 ComfyUI 稳定版本构建的，它会在有新的桌面稳定版本发布时自动更新。
- [Cloud](https://cloud.comfy.org) 会在 ComfyUI 稳定版本发布后更新，我们会同步更新 Cloud。

所以，如果你发现本教程中有任何核心节点缺失，那是因为对应的节点支持还在开发中没有发布正式的稳定版，请等待下一个稳定版本发布。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/sonilo/video-to-music#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)

快速开始

1

更新 ComfyUI

将 ComfyUI 更新到最新版本，或使用 [Comfy Cloud](https://www.comfy.org/cloud)。

2

查找 Sonilo 工作流

打开**工作流库**，浏览**模板**，搜索 “Sonilo” 即可找到可直接使用的工作流。

3

运行工作流

连接你的视频源，更新提示词，点击 **Run** 按钮或使用 `Ctrl(Cmd) + Enter` 开始生成。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/sonilo/video-to-music#%E8%A7%86%E9%A2%91%E8%BD%AC%E9%9F%B3%E4%B9%90%E5%B7%A5%E4%BD%9C%E6%B5%81)

视频转音乐工作流

Sonilo 的视频转音乐工作流会分析你的视频的视觉内容、节奏和情感线索，生成同步的配乐。

[**Sonilo 视频转音乐工作流**\\ \\ 在 Comfy Cloud 上运行](https://cloud.comfy.org/?template=api_sonilo_v2m&utm_source=docs)

1. 在输入节点中加载你的视频。
2. （可选）添加文本提示来引导生成音乐的风格或情绪。
3. 点击 **Run** 按钮或使用快捷键 `Ctrl(Cmd) + Enter` 开始音乐生成。
4. 生成的音频将保存到 `ComfyUI/output/audio` 目录。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/sonilo/video-to-music#%E6%96%87%E6%9C%AC%E8%BD%AC%E9%9F%B3%E9%A2%91%E5%B7%A5%E4%BD%9C%E6%B5%81)

文本转音频工作流

你也可以纯粹通过文本提示来生成音乐，描述你想要的风格、情绪和乐器配置。

[**Sonilo 文本转音频工作流**\\ \\ 在 Comfy Cloud 上运行](https://cloud.comfy.org/?template=api_sonilo_t2m&utm_source=docs)

**示例提示词：**

- `Dreamy ambient electronic music, gentle rhythm, suitable for short videos`
- `Futuristic electronic instrumental, sci-fi sense, ethereal and deep`
- `Lazy jazz instrumental, saxophone, relaxing cafe atmosphere`

1. 输入描述你想要生成的音乐的文本提示。
2. 点击 **Run** 按钮或使用快捷键 `Ctrl(Cmd) + Enter` 开始音频生成。
3. 生成的音频将保存到 `ComfyUI/output/audio` 目录。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/sonilo/video-to-music#%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF)

使用场景

- **广告和创意工作室** - 为产品视频、品牌广告和社交广告生成与节奏匹配的音乐。
- **视频制作和后期公司** - 为大量视频素材自动生成配乐。
- **VFX 和动态图形艺术家** - 逐帧生成与视觉内容同步演变的音乐。
- **内容创作者和代理机构** - 为多种格式制作带有同步音乐的平台就绪视频。
- **开发者和流程工程师** - 通过 ComfyUI 将音乐生成直接集成到自动化工作流中。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/partner-nodes/sonilo/video-to-music.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/partner-nodes/sonilo/video-to-music)

[ComfyUI 中的 HappyHorse 1.0 视频生成\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/partner-nodes/happyhorse/happyhorse1-0) [Astra 2 - 创意扩散视频放大\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/partner-nodes/topaz/astra-2)

Ctrl+I