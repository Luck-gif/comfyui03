# Source: https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2

OpenAI GPT-Image-2 (`gpt-image-2`) 是 OpenAI 最新的图像模型,现已通过合作伙伴节点 (Partner Nodes) 在 ComfyUI 中可用。它是 OpenAI 第一个在生成前会进行_推理_的图像模型:模型不会一次性采样,而是先规划画面构图,检查结果,并进行迭代。 该节点支持:

- 文生图,能够稳定处理密集文字、小尺寸 UI 元素、图标、信息图、地图、幻灯片以及漫画分镜
- 图像编辑,在最高 2K 分辨率下保持结构一致性
- 单次提示词最多生成 8 张保持角色和物体连续性的图像

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E8%8A%82%E7%82%B9%E6%A6%82%E8%BF%B0)

节点概述

GPT-Image-2 在节点库中通过 **OpenAI GPT Image 1.5** 节点的 `model` 选项进行选择。该节点会同步调用 OpenAI 的图像生成 API,并返回与描述匹配的图像。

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

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)

快速开始

1. 将 ComfyUI 更新到最新版本(v0.19.4 或更高),或使用 [Comfy Cloud](https://links.comfy.org/4u4o7Pv)。
2. 在节点库中搜索 **OpenAI GPT Image 1.5** 并添加节点。
3. 将 `model` 字段设置为 `gpt-image-2`。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E5%8F%AF%E7%94%A8%E5%B7%A5%E4%BD%9C%E6%B5%81)

可用工作流

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E6%96%87%E7%94%9F%E5%9B%BE-t2i)

文生图 (T2I)

通过文本提示词生成图像,利用 GPT-Image-2 基于推理的构图能力。

[**在 Comfy Cloud 运行文生图**\\ \\ 在 Comfy Cloud 上一键体验文生图工作流。](https://cloud.comfy.org/?template=api_openai_gpt_image_2_t2i&utm_source=docs)

[**下载文生图工作流**\\ \\ 下载工作流 JSON 文件。](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_openai_gpt_image_2_t2i.json)

![GPT-Image-2 文生图示例](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_t2i_1.jpg)

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E5%9B%BE%E5%83%8F%E7%BC%96%E8%BE%91)

图像编辑

对输入图像进行编辑,在最高 2K 分辨率下保持结构一致性。

[**在 Comfy Cloud 运行图像编辑**\\ \\ 在 Comfy Cloud 上一键体验图像编辑工作流。](https://cloud.comfy.org/?template=api_openai_gpt_image_2_image_edit&utm_source=docs)

[**下载图像编辑工作流**\\ \\ 下载工作流 JSON 文件。](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_openai_gpt_image_2_image_edit.json)

![GPT-Image-2 图生图示例](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_i2i_1.jpg) ![GPT-Image-2 图像编辑示例 1](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_image_edit_1.jpg) ![GPT-Image-2 图像编辑示例 2](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_image_edit_2.jpg)

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E4%B8%BB%E8%A6%81%E8%83%BD%E5%8A%9B)

主要能力

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E5%9F%BA%E4%BA%8E%E6%8E%A8%E7%90%86%E7%9A%84%E7%94%9F%E6%88%90)

基于推理的生成

GPT-Image-2 会在渲染前先规划画面构图,因此非常适合那些以往容易让图像模型翻车的提示词 —— 比如”一张海报,包含 11pt Helvetica 字体居中排版的 7 项要点列表”—— 在密集文字、小尺寸 UI 元素、图标、信息图、地图和幻灯片等场景下都能输出干净可用的结果。

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E4%B8%8D%E6%8D%9F%E5%9D%8F%E5%85%B6%E4%BB%96%E7%BB%86%E8%8A%82%E7%9A%84%E5%9B%BE%E5%83%8F%E7%BC%96%E8%BE%91)

不损坏其他细节的图像编辑

GPT-Image-2 在执行局部编辑时保持结构一致性,在编辑区域之外的像素保持稳定,同时在最高 2K 分辨率下完成所请求的修改。可用于黑白照片上色、把白天场景改为黄昏等任务,而不会让面部、几何结构或细节遭到破坏。

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E5%8D%95%E6%AC%A1%E6%8F%90%E7%A4%BA%E6%9C%80%E5%A4%9A-8-%E5%BC%A0%E4%B8%80%E8%87%B4%E6%80%A7%E5%9B%BE%E5%83%8F)

单次提示最多 8 张一致性图像

模型可在单次提示中返回最多 **8 张不同的图像**,并在整组图像中保持角色和物体的连续性。这非常适合分镜、角色三视图、产品变体等场景,无需再依赖固定随机种子或复杂的提示词技巧。可以直接把这一批图像送入 `Save Image` 节点,或继续接入下游的视频工作流。 ![GPT-Image-2 一致性图像示例](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/consistent_example.jpg)

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2#%E6%B7%B7%E5%90%88%E5%B7%A5%E4%BD%9C%E6%B5%81)

混合工作流

GPT-Image-2 可以自然嵌入到混合工作流中:用它生成包含大量文字的关键画面,然后交给本地模型进行放大、风格化或视频生成 —— 在同一个工作流中,每个步骤都用最合适的模型。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/partner-nodes/openai/gpt-image-2.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/partner-nodes/openai/gpt-image-2)

[Moonvalley 合作伙伴节点 ComfyUI 官方示例\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation) [OpenAI GPT-Image-1 节点\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-1)

Ctrl+I