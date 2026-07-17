# Source: https://docs.comfy.org/zh/tutorials/partner-nodes/topaz/astra-2

针对 GenAI 视频的增强型创意放大，具有对细节和风格的先进控制能力。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/topaz/astra-2#%E4%BB%80%E4%B9%88%E6%98%AF-astra-2%EF%BC%9F)

什么是 Astra 2？

**如果你还不了解：** Astra 2 主要面向 **AI 生成和风格化视频**。传统的简单放大主要是放大和锐化现有像素；而 Astra 2 可以在源画面较柔和的地方 **添加合理的新细节和纹理**，使片段看起来更丰富——不仅仅是放大。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/topaz/astra-2#%E6%A8%A1%E5%9E%8B%E6%A6%82%E8%BF%B0)

模型概述

它在 Astra 1 的基础上增强了对于细节和风格化生成方式的控制（创意强度、锐化、可选的**描述性**提示词——不是步骤列表）。适用场景包括：风格化/GenAI 素材、广角和稀疏细节场景，以及在恢复纹理前显得过于平滑的画面。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/topaz/astra-2#%E4%B8%BB%E8%A6%81%E8%83%BD%E5%8A%9B)

主要能力

- **添加纹理和细节** — 不仅仅是锐化。
- **可调的观感** — 创意强度、锐化、可选的提示词引导。
- **风格化 & 广角** — 适用于需要推断补全信息的画面。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/topaz/astra-2#%E5%9C%A8-comfyui-%E9%87%8C)

在 ComfyUI 里

使用 **Topaz Video Enhance**。**Topaz Video Enhance (Legacy)** **没有** Astra 2。将放大模型设为 **Astra 2**，分辨率设为 **FullHD** 或 **4K**；输入须为 **MP4**。 可选 **Prompt**：最多 **450** 帧（30fps 约 15 秒）。留空最多 **9000** 帧。在高级选项中展开 **Sharp** 和 **Realism**。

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

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/topaz/astra-2#%E7%A4%BA%E4%BE%8B%E5%B7%A5%E4%BD%9C%E6%B5%81)

示例工作流

**加载视频** → **Topaz Video Enhance** → **保存视频**。打开模板后若默认不是本模型，把放大模型改成 **Astra 2**。

## 在 Comfy Cloud 上运行

在 Comfy Cloud 上立即打开该工作流。

## 下载工作流

下载可在本地 ComfyUI 使用的 workflow JSON。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/topaz/astra-2#%E7%9B%B8%E5%85%B3%E9%93%BE%E6%8E%A5)

相关链接

- [ComfyUI 视频放大](https://docs.comfy.org/zh/tutorials/utility/video-upscale) — 视频放大方案选择指南。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/partner-nodes/topaz/astra-2.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/partner-nodes/topaz/astra-2)

[Sonilo 合作伙伴节点 ComfyUI 官方工作流示例\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/partner-nodes/sonilo/video-to-music) [更新日志\\ \\ 下一页](https://docs.comfy.org/zh/changelog/index)

⌘I