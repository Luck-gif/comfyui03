# Source: https://docs.comfy.org/zh/tutorials/basic/upscale

## 

[​](https://docs.comfy.org/zh/tutorials/basic/upscale#%E4%BB%80%E4%B9%88%E6%98%AF%E5%9B%BE%E5%83%8F%E6%94%BE%E5%A4%A7)

什么是图像放大

图像放大（Image Upscaling）是通过算法将低分辨率图像转换为高分辨率图像的过程。与传统插值放大不同，AI 放大模型（如 ESRGAN）能智能重建细节，保持图像质量。 比如默认通过 SD1.5 模型对于大尺寸的图片生成表现不佳，如果需要高分辨率，我们通常会先生成小尺寸的图像，然后使用图像放大来提升图片的分辨率。 当然本文介绍的只是诸多 ComfyUI 中图像放大方法中的一种，在这篇讲解中，我们将带你完成以下内容：

- 下载并安装放大模型
- 使用放大模型进行一次简单的放大
- 结合文生图工作流，完成图像的放大

想了解更多高级放大选项？请查看我们的综合[图像放大指南](https://docs.comfy.org/zh/tutorials/utility/image-upscale)，涵盖各种模型和使用场景，包括人像增强、产品摄影等。

## 

[​](https://docs.comfy.org/zh/tutorials/basic/upscale#%E4%B8%8B%E8%BD%BD%E5%B9%B6%E5%AE%89%E8%A3%85%E6%94%BE%E5%A4%A7%E6%A8%A1%E5%9E%8B)

下载并安装放大模型

额外需要下载 ESRGAN 等放大模型（必须）：

1

访问 OpenModelDB

访问 [OpenModelDB](https://openmodeldb.info/) 搜索下载需要的放大模型（如 RealESRGAN）![openmodeldb](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/upscale/upscale_OpenModelDB.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=e5a63a5efe9b72af78d7331179cef6ba)如图所示：

1. 你可以在筛选处根据你的图像类型选来过滤对应的模型类型
2. 对应模型右上角会有标注具体放大的倍数，比如在我们提供的截图里，对应的这个模型是将图像放大2倍的模型

本篇教程中我们将使用 [4x-ESRGAN](https://openmodeldb.info/models/4x-ESRGAN) 模型，点击进入详情页，点击 `Download` 下载模型![OpenModelDB_download](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/basic/upscale_workflow.png)

2

将模型文件放入指定目录

将模型文件（.pth）放入 `ComfyUI\models\upscale_models` 目录

## 

[​](https://docs.comfy.org/zh/tutorials/basic/upscale#%E7%AE%80%E5%8D%95%E6%94%BE%E5%A4%A7%E5%B7%A5%E4%BD%9C%E6%B5%81)

简单放大工作流

### 

[​](https://docs.comfy.org/zh/tutorials/basic/upscale#1-%E5%B7%A5%E4%BD%9C%E6%B5%81%E5%8F%8A%E7%B4%A0%E6%9D%90)

1\. 工作流及素材

请下载下面的图片，并拖入到 ComfyUI 中，加载简单版本放大工作流 ![放大工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/basic/upscale_workflow.png) 请下载下面这张小尺寸的图片作为输入 ![Upscale-input](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/upscale/upscale-input.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=ce8c5f3cd94c0cbde5ded50f09204d5b)

### 

[​](https://docs.comfy.org/zh/tutorials/basic/upscale#2-%E5%B7%A5%E4%BD%9C%E6%B5%81%E8%AE%B2%E8%A7%A3)

2\. 工作流讲解

![放大工作流](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/upscale/upscale_simple_workflow.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=632d1202982e8e7c59974a4152304967)

1. 在`加载放大模型(Load Upscale Model)`节点中选择我们之前下载的放大模型
2. 在`加载图片(Load Image)`节点中选择我们之前准备的输入图片
3. 点击 `Queue` 按钮，或者使用快捷键 `Ctrl + Enter(回车)` 来执行图片生成

通过以上步骤，我们就可以完成一个图片的放大，你可以看到在这个工作流中，核心主要在于 `Load Upscale Model` 和 `Upscale Image(Using Model)` 的组合，他们通过接收一个图像的输入，然后使用放大模型将图像放大。

## 

[​](https://docs.comfy.org/zh/tutorials/basic/upscale#%E7%BB%93%E5%90%88%E6%96%87%E7%94%9F%E5%9B%BE%E7%9A%84%E6%94%BE%E5%A4%A7%E5%B7%A5%E4%BD%9C%E6%B5%81)

结合文生图的放大工作流

在完成了简单的放大工作流后，我们就可以尝试结合[文生图](https://docs.comfy.org/zh/tutorials/basic/text-to-image)的工作流来完成一个完整放大工作的流程，关于文生图的基础部分及相关模型要求，请参考[文生图](https://docs.comfy.org/zh/tutorials/basic/text-to-image)的部分的说明完成。 请将下面的图片下载并保存后拖入到 ComfyUI 中，加载结合文生图的放大工作流 ![结合文生图的放大工作流](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/upscale/esrgan_example.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=98c8d536f0a76025092f8fec157002f8) 你可以看到在这个工作流里，就是在文生图工作流之后把对应的图片输入到放大工作流中完成了对应图片的放大。

## 

[​](https://docs.comfy.org/zh/tutorials/basic/upscale#%E5%85%B6%E5%AE%83%E7%9B%B8%E5%85%B3%E8%A1%A5%E5%85%85)

其它相关补充

不同放大模型特性：

- **RealESRGAN**: 通用型放大，适合大多数场景
- **BSRGAN**: 擅长处理文字和锐利边缘
- **SwinIR**: 保持自然纹理，适合风景照片

1. **链式放大**：对于需要超高倍率放大的情况，可以串联多个放大节点（如先2x再4x）
2. **混合放大**：在生成工作流后接放大节点，实现”生成+增强”一体化流程
3. **对比测试**：不同模型对特定类型图片效果差异较大，建议同时测试多个模型

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/basic/upscale.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/basic/upscale)

[ComfyUI 扩图（Outpaint）工作流示例\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/basic/outpaint) [ComfyUI LoRA 使用示例\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/basic/lora)

⌘I