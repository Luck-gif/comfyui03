# Source: https://docs.comfy.org/zh/tutorials/partner-nodes/happyhorse/happyhorse1-0

HappyHorse 1.0 是阿里巴巴推出的电影级视频生成模型，现已通过合作伙伴节点在 ComfyUI 中可用。它专为高质量叙事视频和生产级创意工作流设计。 HappyHorse 1.0 聚焦于强美学、多镜头叙事和强大的编辑型工作流（生成 + 编辑），非常适合创作广告、电商视觉、短视频内容以及社交营销视频。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/happyhorse/happyhorse1-0#%E4%BA%AE%E7%82%B9)

亮点

- **多模态创作路径**：文生视频（T2V）、图生视频（I2V）和参考主体生视频（S2V）
- **电影级美学**：大光圈构图、浅景深、精致质感和氛围感
- **多镜头输出**：支持最高 **1080p**、**15 秒** 长度，强调跨镜头切换的多镜头一致性
- **编辑型工作流**：V2V 和 SV2V，可在保留运动与构图的同时改造素材或替换/插入主体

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

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/happyhorse/happyhorse1-0#happyhorse-1-0-%E5%9B%BE%E7%94%9F%E8%A7%86%E9%A2%91)

HappyHorse 1.0 图生视频

从单张图像生成电影级视频，具备强美学控制与多镜头一致性。

## HappyHorse 1.0 I2V 工作流

获取 HappyHorse 1.0 图生视频工作流文件。

## 在云端运行 HappyHorse 1.0 I2V

在 Comfy Cloud 上即刻体验图生视频工作流。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/happyhorse/happyhorse1-0#happyhorse-1-0-%E6%96%87%E7%94%9F%E8%A7%86%E9%A2%91)

HappyHorse 1.0 文生视频

仅通过文本提示词生成电影级视频，具备多镜头叙事与精致的视觉氛围。

## HappyHorse 1.0 T2V 工作流

获取 HappyHorse 1.0 文生视频工作流文件。

## 在云端运行 HappyHorse 1.0 T2V

在 Comfy Cloud 上即刻体验文生视频工作流。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/happyhorse/happyhorse1-0#happyhorse-1-0-%E5%8F%82%E8%80%83%E7%94%9F%E6%88%90%E8%A7%86%E9%A2%91)

HappyHorse 1.0 参考生成视频

使用参考主体驱动视频生成，在电影级多镜头序列中保持身份一致性。

## HappyHorse 1.0 R2V 工作流

获取 HappyHorse 1.0 参考生成视频工作流文件。

## 在云端运行 HappyHorse 1.0 R2V

在 Comfy Cloud 上即刻体验参考生成视频工作流。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/happyhorse/happyhorse1-0#happyhorse-1-0-%E8%A7%86%E9%A2%91%E7%BC%96%E8%BE%91)

HappyHorse 1.0 视频编辑

通过 V2V 和 SV2V 编辑工作流，在保留运动与构图的同时改造现有素材或替换/插入主体。

## HappyHorse 1.0 视频编辑工作流

获取 HappyHorse 1.0 视频编辑工作流文件。

## 在云端运行 HappyHorse 1.0 视频编辑

在 Comfy Cloud 上即刻体验视频编辑工作流。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/partner-nodes/happyhorse/happyhorse1-0.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/partner-nodes/happyhorse/happyhorse1-0)

[在 ComfyUI 中使用 HappyHorse 1.1 生成视频\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/partner-nodes/happyhorse/happyhorse1-1) [Sonilo 合作伙伴节点 ComfyUI 官方工作流示例\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/partner-nodes/sonilo/video-to-music)

⌘I