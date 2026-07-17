# Source: https://docs.comfy.org/zh/tutorials/basic/outpaint

本篇将引导了解 AI 绘图中扩图的概念，并在 ComfyUI 中完成扩图工作流生成。我们将接触以下内容：

- 使用扩图工作流完成画面的扩展
- 了解并使用 ComfyUI 中的扩图相关节点
- 掌握扩图的基本操作流程

## 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#%E5%85%B3%E4%BA%8E%E6%89%A9%E5%9B%BE)

关于扩图

在 AI 图像生成过程中，我们经常会遇到这样的需求：已有的图片构图很好，但是画面范围太小，需要扩展画布来获得更大的场景，这时候就需要用到扩图功能。 这就像让 **画家(AI 绘图模型)** 在已有的画作基础上，向外延伸绘制更大的场景。我们需要告诉画家 **需要扩展的方向和范围**，画家会根据已有的画面内容，合理地延伸和扩展场景。 基本上它要求的内容与[局部重绘](https://docs.comfy.org/zh/tutorials/basic/inpaint)相似，只不过我们用来**构建遮罩（Mask）的节点不同** 扩图的应用场景包括：

- **场景扩展：** 扩大原有画面的场景范围，展现更完整的环境
- **构图调整：** 通过扩展画布来优化整体构图
- **内容补充：** 为原有画面添加更多相关的场景元素

## 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#comfyui-%E6%89%A9%E5%9B%BE%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A4%BA%E4%BE%8B%E8%AE%B2%E8%A7%A3)

ComfyUI 扩图工作流示例讲解

### 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)

准备工作

#### 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#1-%E6%A8%A1%E5%9E%8B%E5%AE%89%E8%A3%85)

1\. 模型安装

请确保你已经在 `ComfyUI/models/checkpoints` 文件夹至少有一个 SD1.5 的模型文件，如果你还不了解如何安装模型，请参[开始 ComfyUI 的 AI 绘图之旅](https://docs.comfy.org/zh/get_started/first_generation#3-%E5%AE%89%E8%A3%85%E7%BB%98%E5%9B%BE%E6%A8%A1%E5%9E%8B)章节中关于模型安装的部分说明。 你可以使用下面的这些模型：

- [v1-5-pruned-emaonly-fp16.safetensors](https://huggingface.co/Comfy-Org/stable-diffusion-v1-5-archive/blob/main/v1-5-pruned-emaonly-fp16.safetensors)
- [Dreamshaper 8](https://civitai.com/models/4384?modelVersionId=128713)
- [Anything V5](https://civitai.com/models/9409?modelVersionId=30163)

- [512-inpainting-ema.safetensors](https://huggingface.co/Comfy-Org/stable_diffusion_2.1_repackaged/resolve/main/512-inpainting-ema.safetensors)

#### 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#2-%E8%BE%93%E5%85%A5%E5%9B%BE%E7%89%87)

2\. 输入图片

请准备一张你想要进行扩展的图片。在本例中，我们将使用下面这张图片作为示例： ![ComfyUI扩图输入图片](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/outpaint/input.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=70f072d92be155e740f8763e0265240f)

#### 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#3-%E6%89%A9%E5%9B%BE%E5%B7%A5%E4%BD%9C%E6%B5%81)

3\. 扩图工作流

请下载下面的图片，并将其 **拖入** ComfyUI 界面或使用菜单 **工作流(Workflow)** —> **打开工作流(Open,快捷键 `Ctrl + O`)** 来加载这个扩图工作流 ![ComfyUI Outpainting Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/basic/outpaint.png)

### 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#%E6%89%A9%E5%9B%BE%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%BD%BF%E7%94%A8%E8%AE%B2%E8%A7%A3)

扩图工作流使用讲解

![ComfyUI 扩图工作流示意图](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/outpaint/outpainting_workflow.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=b56842f634fedc85c66bccd0ead52bb6) 扩图工作流的关键步骤如下：

1. 请在 `加载模型(Load Checkpoint)` 节点中加载你本地安装的模型文件
2. 请在 `加载图片(Load Image)` 节点中点击 `Upload` 按钮上传
3. 点击 `Queue` 按钮，或者使用快捷键 `Ctrl + Enter(回车)` 来执行图片生成

在这个工作流中主要是通过 `Pad Image for outpainting` 节点来控制图片的扩展方向和范围，其实这也是一个 [局部重绘(Inpaint)](https://docs.comfy.org/zh/tutorials/basic/inpaint) 工作流，只不过我们用来构建遮罩（Mask）的节点不同。

### 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#pad-image-for-outpainting-%E8%8A%82%E7%82%B9)

Pad Image for outpainting 节点

![Pad Image for outpainting 节点](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfy_core/image/pad_image_for_outpainting.jpg?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=9a9eaf8b01a18692b50a684cbff5d8e1) 这个节点接受一个输入图片，并输出一张扩展过的图像和对应的遮罩（Mask），其中遮罩由于对应的节点参数构建。

#### 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#%E8%BE%93%E5%85%A5%E5%8F%82%E6%95%B0)

输入参数

| 参数名称 | 作用 |
| --- | --- |
| `image` | 输入图片 |
| `left` | 左侧填充量 |
| `top` | 顶部填充量 |
| `right` | 右侧填充量 |
| `bottom` | 底部填充量 |
| `feathering` | 控制原始图像与添加的填充内容之间的过渡平滑度，越大越平滑 |

#### 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#%E8%BE%93%E5%87%BA%E5%8F%82%E6%95%B0)

输出参数

| 参数名称 | 作用 |
| --- | --- |
| `image` | 输出`image`代表已填充的图像 |
| `mask` | 输出`mask`指示原始图像和添加的填充区域 |

#### 

[​](https://docs.comfy.org/zh/tutorials/basic/outpaint#%E8%8A%82%E7%82%B9%E8%BE%93%E5%87%BA%E5%86%85%E5%AE%B9)

节点输出内容

经过 `Pad Image for outpainting` 节点处理后，输出的图片和蒙版预览如下： ![Pad Image for outpainting 节点结果](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/outpaint/pad_Image_for_outpainting_result.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=cc8fd3e8159dca0e8abf9def1bfe6d39) 你可以看到对应的输出结果

- `Image` 输出的是扩展后的图像
- `Mask` 输出的是标记了扩展区域的蒙版

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/basic/outpaint.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/basic/outpaint)

[ComfyUI 局部重绘工作流\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/basic/inpaint) [ComfyUI 图像放大工作流\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/basic/upscale)

⌘I