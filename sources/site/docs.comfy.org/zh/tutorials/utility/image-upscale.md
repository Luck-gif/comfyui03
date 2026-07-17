# Source: https://docs.comfy.org/zh/tutorials/utility/image-upscale

本指南介绍 ComfyUI 中的图像放大工作流，包括本地模型和合作伙伴节点选项，适用于各种使用场景。

[**AI 放大完全手册**\\ \\ 如需更全面的深入分析、基准测试和视觉对比，请阅读 ComfyUI 博客上的完整文章。](https://blog.comfy.org/p/upscaling-in-comfyui)

## 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E4%B8%BA%E4%BB%80%E4%B9%88%E9%9C%80%E8%A6%81%E5%9B%BE%E5%83%8F%E6%94%BE%E5%A4%A7)

为什么需要图像放大

- **行业对分辨率的要求**：4K/8K 最终成品在影视特效、营销、电商、游戏和设计行业中被广泛要求，且标准还在不断提高。
- **重新构图**：当素材需要适配不同的宽高比和位置时，额外的分辨率余量可以防止裁剪或重新构图后的质量损失。
- **AI 内容的问题**：生成式 AI 大幅提升了视觉创作的速度，但目前大多数 AI 素材仍然以 480-720p 生成，在像素级别上还未达到生产标准：边缘、微纹理、面部/手部、压缩伪影等。这催生了新的工作流程：生成 → 修复/优化 → 放大 → 交付。
- **成本/时间优化**：先生成或渲染较小尺寸 → 最后再放大。这是预算/时间紧张的工作流程中的标准效率策略。

## 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E6%A0%B8%E5%BF%83%E6%A6%82%E5%BF%B5)

核心概念

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E6%94%BE%E5%A4%A7-vs-%E5%A2%9E%E5%BC%BA)

放大 vs. 增强

- **放大（Upscaling）**：在重建细节的同时提高分辨率。
- **增强（Enhancement）**：改善感知质量（降噪、锐化、修复、色彩、面部等）。

AI 工作流的最佳实践通常是将两个步骤结合使用。

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E5%88%9B%E6%84%8F%E6%94%BE%E5%A4%A7-vs-%E4%BF%9D%E5%AE%88%E6%94%BE%E5%A4%A7)

创意放大 vs. 保守放大

扩散模型和生成式 AI 改变了”放大”的含义。传统上，超分辨率旨在**保留原始信号**。如今，一些模型可以**重新想象从未存在过的细节**。不同的模型在两者之间取得不同的平衡。

| | 保守放大 | 创意放大 |
| --- | --- | --- |
| **方式** | 保留原始内容 | 重新想象并增强 |
| **优势** | 高精度、一致性、适合生产环境 | 细节丰富、更锐利、视觉效果更突出 |
| **局限** | 可能显得平淡，对低质量输入改善有限 | 可能产生幻觉或结构偏移 |
| **模型** | Magnific Precise、SeedVR2、FlashVSR、Topaz Fast、HitPaw | Wan 2.2、Magnific Creative、Topaz Astra、HitPaw Creative |

## 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF)

使用场景

**总结**

- **人像**：Magnific Skin Enhancer
- **产品摄影**：Magnific Precise、WaveSpeed SeedVR2 或 Nano Banana Pro
- **风景和插画**：模型选择取决于你的具体需求
- **AI 伪影**：不要依赖放大来修复常见的 AI 伪影
- **SeedVR2 技巧**：放大前先使用 `ImageScaleToTotalPixels` 节点将图像缩小到 0.35 百万像素，效果更好

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E4%BA%BA%E5%83%8F%E5%92%8C%E7%9A%AE%E8%82%A4%E5%A2%9E%E5%BC%BA)

人像和皮肤增强

在放大真实人物的肖像时，实现逼真的皮肤细节同时保持角色一致性是关键。最好的放大模型需要能够添加纹理、毛孔和自然的皮肤瑕疵来修复塑料感的皮肤。在这个领域，Magnific Image Skin Enhancer 远超其他模型。 **推荐**：Magnific Image Skin Enhancer

[**Magnific 皮肤增强**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/4cbvbE7)

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E4%BA%A7%E5%93%81%E6%91%84%E5%BD%B1)

产品摄影

在放大产品图像时，必须保持材质、产品标签边缘和小文字的忠实呈现。因此需要使用保守型放大模型。 **推荐**：HitPaw、Magnific Precise、WaveSpeed SeedVR2、Nano Banana Pro

[**HitPaw**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/4kkoula)

[**Nano Banana Pro 产品**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/4qUntD0)

[**SeedVR2（开源）**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/4ko2sOG)

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E9%A3%8E%E6%99%AF%E5%92%8C%E7%8E%AF%E5%A2%83)

风景和环境

对于这个使用场景，选择哪个放大模型取决于你的需求。想让环境照片细节丰富并营造氛围？使用创意型放大模型。有一个需要保持建筑一致性的场景？使用保守型放大模型。 值得注意的是，如果你的输入图像有伪影，创意型放大模型可能能够重新想象这些伪影，而保守型放大模型则不会。

[**Topaz 风景**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/4r1utxS)

[**Recraft 创意**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/4afKfOJ)

[**Recraft 清晰**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/3O0M4Yf)

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E9%A3%8E%E6%A0%BC%E5%8C%96%E8%89%BA%E6%9C%AF/%E6%8F%92%E7%94%BB)

风格化艺术/插画

这是另一个正确的放大模型取决于你需求的使用场景。经验法则是，如果你的输入有非常独特的风格，最好的模型是保守型的。创意型模型可能会添加过多细节，偏离所需的插画风格。然而，如果你的输入图像有细节提升的空间，创意型模型效果很好，甚至可以改善风格。 我们建议尝试调整 Magnific Creative 和 Topaz Image Enhance 的”创意度”参数来找到满足你需求的值！Nano Banana Pro 对于更常见的风格和添加细节也很有效（但可能依赖”种子运气”）。 **推荐**：Magnific Creative、Topaz Image Enhance、Nano Banana Pro

[**Topaz 插画**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/46zi8c1)

[**Topaz 创意**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/4kjT12P)

[**Nano Banana Pro 风格化艺术**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/3O0Maiz)

[**Nano Banana Pro 人像**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/3O9XtF7)

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#ai-%E7%94%9F%E6%88%90%E5%9B%BE%E5%83%8F)

AI 生成图像

当放大具有典型 AI 问题（如多余的手指、伪影、不正确的解剖结构和变形）的图像时，人们通常假设创意放大可以修复这些问题。有时确实如此，但很多时候并非如此。最佳做法是在放大之前使用图像编辑模型或传统工具解决这些问题（或重新生成图像）。

## 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E5%8F%AF%E7%94%A8%E6%A8%A1%E5%9E%8B)

可用模型

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E6%9C%AC%E5%9C%B0%E6%A8%A1%E5%9E%8B%EF%BC%88esrgan%EF%BC%89)

本地模型（ESRGAN）

有关使用 ESRGAN 模型进行基础本地放大，请参阅[基础放大教程](https://docs.comfy.org/zh/tutorials/basic/upscale)。

| 模型 | 最适合 |
| --- | --- |
| RealESRGAN | 通用放大 |
| BSRGAN | 文字和锐利边缘 |
| SwinIR | 自然纹理、风景 |

[**传统非 AI 放大**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/45Nu9um)

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E9%80%9A%E7%94%A8%E5%88%9B%E6%84%8F%E6%94%BE%E5%A4%A7)

通用创意放大

适用于各种使用场景的通用创意放大：

[**HitPaw 创意**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/4kkoula)

[**Recraft 创意**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/4afKfOJ)

[**Recraft 清晰**\\ \\ 在 Comfy Cloud 上试用或下载工作流](https://links.comfy.org/3O0M4Yf)

### 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4%E8%8A%82%E7%82%B9)

合作伙伴节点

合作伙伴节点通过 API 提供高级放大模型访问。

| 模型 | 类型 | 特性 |
| --- | --- | --- |
| Topaz Image Enhance (Bloom) | 创意 | 主体检测、面部增强、色彩保留，最高 8K |
| Magnific Precise | 保守 | 高精度、适合生产环境 |
| Magnific Creative | 创意 | 细节重新想象 |
| Magnific Skin Enhancer | 创意 | 人像专用，添加逼真皮肤纹理 |
| Nano Banana Pro | 保守 | 快速，适合产品摄影 |
| WaveSpeed SeedVR2 | 保守 | 高保真度 |
| HitPaw | 两者 | 保守和创意模式 |
| Recraft | 两者 | 创意和清晰模式 |

## 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E5%9F%BA%E5%87%86%E6%B5%8B%E8%AF%95%EF%BC%9A1k-%E5%88%B0-4k-%E6%94%BE%E5%A4%A7%E6%97%B6%E9%97%B4)

基准测试：1K 到 4K 放大时间

| 模型 | 时间 |
| --- | --- |
| Magnific Precise | ~40秒 |
| WaveSpeed SeedVR2 | ~40秒 |
| Magnific Creative | ~50秒 |
| Magnific Skin Enhancer | ~60秒 |
| HitPaw | ~60秒 |
| Nano Banana Pro | ~80秒 |
| Topaz Image Enhance | ~100秒 |

## 

[​](https://docs.comfy.org/zh/tutorials/utility/image-upscale#%E6%8A%80%E5%B7%A7)

技巧

- 对于 SeedVR2，在放大之前使用 `ImageScaleToTotalPixels` 节点将图像缩小到 0.35 百万像素可获得更好的效果。
- 链接多个放大节点（例如 2x → 4x）以实现超高倍率放大。
- 在生成后连接放大节点，实现”生成 + 增强”工作流。
- 在特定图像类型上测试多个模型以找到最佳匹配。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/utility/image-upscale.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/utility/image-upscale)

[ComfyUI 帧插值工作流\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/utility/frame-interpolation) [ComfyUI 视频放大\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/utility/video-upscale)

Ctrl+I