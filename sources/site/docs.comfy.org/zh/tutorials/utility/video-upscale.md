# Source: https://docs.comfy.org/zh/tutorials/utility/video-upscale

本指南介绍 ComfyUI 中的视频放大工作流，包括本地模型和合作伙伴节点选项，适用于各种使用场景。

## The Complete AI Upscaling Handbook

如需更全面的深入分析、基准测试和视觉对比，请参阅 ComfyUI 博客上的完整文章。

## 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#tldr)

TL;DR

- **质量模式**：SeedVR2 和 HitPaw 提供最准确和一致的真实感效果。
- **速度模式**：FlashVSR 和 HitPaw 是最快的选择。
- **AI 视频修复**：Topaz Astra Creative 在电影级润色和修复 AI 生成视频方面表现最强。
- **档案修复**：SeedVR2 在增强清晰度的同时保留原始结构。
- **CGI/3D 渲染**：Topaz、SeedVR2 和 HitPaw 都能产生干净、锐利的结果。

## 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E6%A0%B8%E5%BF%83%E6%A6%82%E5%BF%B5)

核心概念

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E6%94%BE%E5%A4%A7-vs-%E5%A2%9E%E5%BC%BA)

放大 vs. 增强

- **放大（Upscaling）**：在重建细节的同时提高分辨率。
- **增强（Enhancement）**：改善感知质量（降噪、锐化、修复、时间一致性等）。

视频放大增加了时间维度的考量——在提高分辨率的同时保持帧间一致性。

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E5%88%9B%E6%84%8F%E6%94%BE%E5%A4%A7-vs-%E4%BF%9D%E5%AE%88%E6%94%BE%E5%A4%A7)

创意放大 vs. 保守放大

| | 保守放大 | 创意放大 |
| --- | --- | --- |
| **方式** | 保留原始内容 | 重新想象并增强 |
| **优势** | 高精度、时间一致性、适合生产环境 | 细节丰富、更锐利、视觉效果更突出 |
| **局限** | 可能显得平淡，对低质量输入改善有限 | 可能产生幻觉、时间闪烁 |
| **模型** | Topaz Starlight Fast、FlashVSR、SeedVR2、HitPaw | Topaz Starlight Creative (Astra)、Wan 2.2、HitPaw |

## 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF)

使用场景

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E8%B4%A8%E9%87%8F%E6%A8%A1%E5%BC%8F)

质量模式

**SeedVR2** 和 **HitPaw** 提供最准确的结果，具有出色的图像质量和优秀的角色一致性。 **Topaz** 也能有效放大，但有时可能比预期更具创意性。这使其特别适合可以接受风格化外观的电影素材。

## SeedVR2 - 保守放大（WaveSpeed API）

在 Comfy Cloud 上试用或下载工作流

## SeedVR2 - 保守放大（开源）

在 Comfy Cloud 上试用或下载工作流

## HitPaw - 一体化方案

在 Comfy Cloud 上试用或下载工作流

## Topaz Astra - 创意放大

在 Comfy Cloud 上试用或下载工作流

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E9%80%9F%E5%BA%A6%E6%A8%A1%E5%BC%8F)

速度模式

**FlashVSR** 在速度优先时表现极佳。将 720p 放大到 1080p 大约需要 **41 秒处理 10 秒视频**，是目前最快的选项之一。 **HitPaw** 也相对较快。在 **Topaz** 中，Fast 和 Creative 模式的渲染速度相似，因此通常建议使用 **Creative** 模式以获得更好的视觉效果而不牺牲时间。

## FlashVSR - 保守放大（WaveSpeed API）

在 Comfy Cloud 上试用或下载工作流

## HitPaw - 一体化方案

在 Comfy Cloud 上试用或下载工作流

## Topaz Astra - 创意放大

在 Comfy Cloud 上试用或下载工作流

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#ai-%E8%A7%86%E9%A2%91%E4%BF%AE%E5%A4%8D)

AI 视频修复

**Topaz Astra Creative** 产生非常平滑和视觉一致的输出，是修复 AI 生成视频的强力选择。 一个有用的工作流技巧是先运行 **修复或清理步骤**，然后放大到 **1080p**，最后逐步放大到 **4K**。这种分步方法通常能带来更好的稳定性和细节。

## Topaz Astra - 创意放大

在 Comfy Cloud 上试用或下载工作流

## Wan 2.2 Upscale - 创意放大

在 Comfy Cloud 上试用或下载工作流

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E6%A1%A3%E6%A1%88%E4%BF%AE%E5%A4%8D)

档案修复

**SeedVR2** 在档案修复方面表现尤为出色。它在增强清晰度的同时保留源素材的原始结构和细节，避免引入人工或夸张的特征。

## SeedVR2 - 保守放大（开源）

在 Comfy Cloud 上试用或下载工作流

## SeedVR2 - 保守放大（WaveSpeed API）

在 Comfy Cloud 上试用或下载工作流

## Fast GAN - 传统放大

在 Comfy Cloud 上试用或下载工作流

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#cgi-/-3d-%E6%B8%B2%E6%9F%93)

CGI / 3D 渲染

**Topaz、SeedVR2 和 HitPaw** 在 CGI 和 3D 渲染素材上都表现出色。它们产生干净、锐利的结果，并保持对合成图像至关重要的清晰边缘。

## Topaz Astra - 创意放大

在 Comfy Cloud 上试用或下载工作流

## SeedVR2 - 保守放大（WaveSpeed API）

在 Comfy Cloud 上试用或下载工作流

## HitPaw - 一体化方案

在 Comfy Cloud 上试用或下载工作流

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E5%8A%A8%E7%94%BB%E5%92%8C%E5%8A%A8%E6%80%81%E5%9B%BE%E5%BD%A2)

动画和动态图形

清晰的线条和一致的颜色至关重要。保守放大可以保留预期的风格。 **推荐**：Topaz Starlight Fast、Fast GAN

## Fast GAN - 传统放大

在 Comfy Cloud 上试用或下载工作流

## 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E6%94%BE%E5%A4%A7%E9%80%9F%E5%BA%A6%E5%AF%B9%E6%AF%94%EF%BC%8810-%E7%A7%92-720p-%E8%A7%86%E9%A2%91%EF%BC%89)

放大速度对比（10 秒 720p 视频）

| 模型 | 分辨率 | 时间 |
| --- | --- | --- |
| FlashVSR（本地） | 1080p | ~41s |
| FlashVSR（本地） | 4K | ~52s |
| HitPaw | 2K | ~80s |
| HitPaw | 4K | ~175s |
| SeedVR2（本地，5090） | 1080p | ~312s |
| Topaz Astra | 1080p | ~374s |
| Topaz Astra | 4K | ~560s |

## 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E5%8F%AF%E7%94%A8%E6%A8%A1%E5%9E%8B)

可用模型

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4%E8%8A%82%E7%82%B9)

合作伙伴节点

合作伙伴节点通过 API 提供高级视频放大模型访问。

| 模型 | 类型 | 最大分辨率 | 特性 |
| --- | --- | --- | --- |
| Topaz Starlight Fast | 保守 | 4K | 快速、精确放大 |
| Topaz Starlight Creative (Astra) | 创意 | 4K | 基于扩散的创意放大 |
| Topaz Apollo | \- | \- | 帧插值 |
| WaveSpeed SeedVR2 | 保守 | \- | 高保真度 |
| WaveSpeed FlashVSR | 保守 | \- | 快速视频超分辨率 |
| HitPaw | 两者 | \- | 一体化视频增强 |

### 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#topaz-video-enhance-%E5%8A%9F%E8%83%BD)

Topaz Video Enhance 功能

- **放大**：Starlight (Astra) 支持快速视频放大至 FullHD (1080p) 或 4K，同时保持清晰度。
- **插值**：Apollo 模型用于帧插值，支持慢动作设置和自定义帧率（如 60fps）。
- **动态压缩**：智能识别和处理视频中的压缩伪影，提高画面纯净度。

## 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8-topaz-video-enhance)

开始使用 Topaz Video Enhance

1. 将 ComfyUI 更新到最新版本。
2. 在节点列表中搜索 `Topaz Video Enhance` 节点。
3. 连接视频输入并配置设置。
4. 运行工作流。

## 

[​](https://docs.comfy.org/zh/tutorials/utility/video-upscale#%E6%8A%80%E5%B7%A7)

技巧

- 将放大与[帧插值](https://docs.comfy.org/zh/tutorials/utility/frame-interpolation)结合使用，获得更流畅、更高分辨率的输出。
- 对于 AI 生成的视频，考虑在放大之前修复伪影，而不是依赖创意放大来修复它们。
- 在处理完整视频之前，先在示例片段上测试不同的模型。
- 对于需要严格保持原始保真度的内容，使用保守放大。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/utility/video-upscale.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/utility/video-upscale)

[ComfyUI 图像放大\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/utility/image-upscale) [VOID：ComfyUI 视频物体移除工作流\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/utility/void-video-inpainting)

⌘I