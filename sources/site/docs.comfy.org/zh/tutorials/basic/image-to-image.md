# Source: https://docs.comfy.org/zh/tutorials/basic/image-to-image

## 

[​](https://docs.comfy.org/zh/tutorials/basic/image-to-image#%E4%BB%80%E4%B9%88%E6%98%AF%E5%9B%BE%E7%94%9F%E5%9B%BE)

什么是图生图

图生图（Image to Image）是 ComfyUI 中的一种工作流，它允许用户将一张图像作为输入，并生成一张新的图像。 图生图可以使用在以下场景中：

- 原始图像风格的转换，如把写实照片转为艺术风格
- 将线稿图像转换为写实图像
- 图像的修复
- 老照片着色
- … 等其它场景

用一个比喻来讲解的话，大概是这样： 你需要画家根据你的参考图片，画出符合你要求特定效果的作品。 如果你仔细比对本篇教程和[文生图](https://docs.comfy.org/zh/tutorials/basic/text-to-image)教程，你会发现图生图的流程和文生图的流程非常相似，只是多了个输入的参考图片作为输入条件，也就是在文生图中，我们是让画家（绘图模型）根据我们的提示词生成自由发挥，而在图生图中，我们是让画家（绘图模型）根据我们的参考图片和提示词生成图片。

## 

[​](https://docs.comfy.org/zh/tutorials/basic/image-to-image#comfyui-%E5%9B%BE%E7%94%9F%E5%9B%BE%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A4%BA%E4%BE%8B%E8%AE%B2%E8%A7%A3)

ComfyUI 图生图工作流示例讲解

### 

[​](https://docs.comfy.org/zh/tutorials/basic/image-to-image#1-%E6%A8%A1%E5%9E%8B%E5%AE%89%E8%A3%85)

1\. 模型安装

请确保你已经在 `ComfyUI/models/checkpoints` 文件夹至少有一个 SD1.5 的模型文件，如果你还不了解如何安装模型，请参[开始 ComfyUI 的 AI 绘图之旅](https://docs.comfy.org/zh/get_started/first_generation#3-%E5%AE%89%E8%A3%85%E7%BB%98%E5%9B%BE%E6%A8%A1%E5%9E%8B)章节中关于模型安装的部分说明。 你可以使用下面的这些模型：

- [v1-5-pruned-emaonly-fp16.safetensors](https://huggingface.co/Comfy-Org/stable-diffusion-v1-5-archive/blob/main/v1-5-pruned-emaonly-fp16.safetensors)
- [Dreamshaper 8](https://civitai.com/models/4384?modelVersionId=128713)
- [Anything V5](https://civitai.com/models/9409?modelVersionId=30163)

### 

[​](https://docs.comfy.org/zh/tutorials/basic/image-to-image#2-%E5%9B%BE%E7%94%9F%E5%9B%BE%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9B%B8%E5%85%B3%E6%96%87%E4%BB%B6)

2\. 图生图工作流相关文件

保存并下载下面的图片到本地，然后 **拖拽或使用 ComfyUI 打开** 它，就会加载对应的工作流 ![图生图工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image_to_image/workflow.png) 或在 ComfyUI 的 **workflow template** 中加载 **image to image** 工作流 ![ComfyUI 工作流模板 - 图生图](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/image-to-image-01-template.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=a664948a124db94816228b64456459db) 下载下面的图片作为使用示例，我们会在后面的步骤中使用它 ![图片示例](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/img2img/input.jpeg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=f8d1c4f2afa4a80f07a6ad862506c832)

### 

[​](https://docs.comfy.org/zh/tutorials/basic/image-to-image#3-%E5%BC%80%E5%A7%8B%E5%9B%BE%E7%94%9F%E5%9B%BE%E5%B7%A5%E4%BD%9C%E6%B5%81)

3\. 开始图生图工作流

![ComfyUI 图生图工作流 - 步骤](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/img2img/image-to-image-02-guide.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=dd85418c3e8070eb5c3f491a89fd29b3) 在加载图生图工作流后，请对照图片，按照序号完成以下操作，完成示例工作流的生成

1. 在 **Load Checkpoint** 节点中加载好你本地的绘图模型
2. 在 **Load Image** 节点点击 `upload` 按钮，上传准备步骤中提供的图片
3. 点击 `Queue` 按钮，或者使用快捷键 `Ctrl + Enter(回车)` 来执行图片生成

## 

[​](https://docs.comfy.org/zh/tutorials/basic/image-to-image#%E5%BC%80%E5%A7%8B%E4%BD%A0%E8%87%AA%E5%B7%B1%E7%9A%84%E5%B0%9D%E8%AF%95)

开始你自己的尝试

1. 试着修改 **KSampler** 节点中的 `denoise` 参数，逐渐从 1 到 0 变化，观察生成图片的变化
2. 更换你自己的提示词和参考图片，生成属于你自己的图片效果

## 

[​](https://docs.comfy.org/zh/tutorials/basic/image-to-image#%E5%9B%BE%E7%94%9F%E5%9B%BE%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%A0%B8%E5%BF%83%E8%A6%81%E7%82%B9)

图生图工作流核心要点

图生图工作流的核心在于在于 `KSampler` 节点中的 `denoise` 参数要是 **小于 1** 如果你调整过 `denoise` 参数，进行生成后会发现：

- `denoise` 越小，生成图片和参考图片的差异就会越小，
- `denoise` 越大，生成图片和参考图片的差异就会越大。

因为 `denoise` 决定了对应图片转换为潜空间图像后，向潜在空间图像添加的噪声强度，如果 `denoise` 为 1，对应潜空间图像就会变成一个完全随机的噪声，那这样就和`empty latent image`节点生成的潜在空间一样了，就会丢失参考图片的所有特征。 对应原理可以参考[文生图](https://docs.comfy.org/zh/tutorials/basic/text-to-image)教程中的原理讲解。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/basic/image-to-image.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/basic/image-to-image)

[ComfyUI 文生图工作流\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/basic/text-to-image) [ComfyUI 局部重绘工作流\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/basic/inpaint)

⌘I