# Source: https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext

FLUX.1 Kontext 是由 Black Forest Labs 开发的一款专业的图像到图像编辑模型，专注于智能理解图像上下文并执行精确编辑。 能够在无需复杂描述的情况下实现多种编辑任务，包括对象修改、风格转换、背景替换、角色一致性编辑和文本编辑等。 Kontext 的核心优势在于其出色的上下文理解能力和角色一致性保持，即使经过多次迭代编辑，也能确保人物特征、构图布局等关键元素保持稳定。 目前，ComfyUI 中支持了 Flux.1 Kontext 的两个模型：

- **Kontext Pro** 适合编辑、合成和混音。
- **Kontext Max** 在排版、提示词精确度和速度方面突破极限。

本篇指南，我们将通过对应的工作流来简单介绍如何使用 Flux.1 Kontext 的相关 合作伙伴节点来完成图像编辑。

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

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#flux-1-kontext-%E5%A4%9A%E5%9B%BE%E8%BE%93%E5%85%A5%E5%B7%A5%E4%BD%9C%E6%B5%81)

Flux.1 Kontext 多图输入工作流

我们最近更新支持了多图输入工作流，使用新增的 `Image Stitch` 节点，将允许你将多张图像拼接成一张图像，并使用 Flux.1 Kontext 进行编辑。

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#1-%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%96%87%E4%BB%B6%E4%B8%8B%E8%BD%BD)

1\. 工作流文件下载

下面的图片的`metadata`中已经包含工作流信息，请下载并拖入 ComfyUI 中加载对应工作流。 ![ComfyUI Flux.1 Kontext Pro Image 合作伙伴节点 工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/multiple_image_input.png) 下载下面的图片用于输入或者使用你自己的图片： ![ComfyUI Flux.1 Kontext Pro Image 合作伙伴节点 工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/girl.jpg) ![ComfyUI Flux.1 Kontext Pro Image 合作伙伴节点 工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/dog.jpg) ![ComfyUI Flux.1 Kontext Pro Image 合作伙伴节点 工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/multiple_image_input/sofa.jpg)

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#2-%E6%8C%89%E6%AD%A5%E9%AA%A4%E5%AE%8C%E6%88%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9A%84%E8%BF%90%E8%A1%8C)

2\. 按步骤完成工作流的运行

![ComfyUI Flux.1 Kontext Pro Image 合作伙伴节点 工作流步骤](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_kontext_multiple_image_input_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=bf6e2ac1877f37556b354699f1960129) 你可参考图片中的序号来完成图工作流的运行：

1. 在 `Load image` 节点中请分别上传提供的图片
2. 在 `Flux.1 Kontext Pro Image` 修改必要的参数：
 - `prompt` 输入你想要编辑的图像的提示词
 - `aspect_ratio` 设置原图的高宽比，比例必须在 1:4 到 4:1 之间
 - `prompt_upsampling` 设置是否使用提示词上采样，如果开启，会自动修改提示词以获得更丰富的结果，但结果是不可重复的
3. 点击 `Run` 按钮，或者使用快捷键 `Ctrl(cmd) + Enter(回车)` 来执行图像的编辑。
4. 等待 API 返回结果后，你可在 `Save Image` 节点中查看编辑后的图像，对应的图像也会被保存至 `ComfyUI/output/` 目录下。

后续的两个工作流只是使用的 合作伙伴节点不同，实际上你只需要基于多图输入工作流修改即可，没有太大的差别

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#flux-1-kontext-pro-image-%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4%E8%8A%82%E7%82%B9-%E5%B7%A5%E4%BD%9C%E6%B5%81)

Flux.1 Kontext Pro Image 合作伙伴节点 工作流

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#1-%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%96%87%E4%BB%B6%E4%B8%8B%E8%BD%BD-2)

1\. 工作流文件下载

下面的图片的`metadata`中已经包含工作流信息，请下载并拖入 ComfyUI 中加载对应工作流。 ![ComfyUI Flux.1 Kontext Pro Image 合作伙伴节点 工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_pro_image.png) 下载下面的图片用于输入或者使用你自己的图片： ![ComfyUI Flux.1 Kontext Pro Image 合作伙伴节点 工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_pro_image_input.png)

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#2-%E6%8C%89%E6%AD%A5%E9%AA%A4%E5%AE%8C%E6%88%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9A%84%E8%BF%90%E8%A1%8C-2)

2\. 按步骤完成工作流的运行

![ComfyUI Flux.1 Kontext Pro Image 合作伙伴节点 工作流步骤](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_kontext_pro_image_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=ff2c42a34894ae54e32a24058ad12755) 你可参考图片中的序号来完成图工作流的运行：

1. 在 `Load Image` 节点中加载需要编辑的图像
2. 在 `Flux.1 Kontext Pro Image` 修改必要的参数
3. 点击 `Run` 按钮，或者使用快捷键 `Ctrl(cmd) + Enter(回车)` 来执行图像的编辑。
4. 等待 API 返回结果后，你可在 `Save Image` 节点中查看编辑后的图像，对应的图像也会被保存至 `ComfyUI/output/` 目录下。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#flux-1-kontext-max-image-%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4%E8%8A%82%E7%82%B9-%E5%B7%A5%E4%BD%9C%E6%B5%81)

Flux.1 Kontext Max Image 合作伙伴节点 工作流

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#1-%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%96%87%E4%BB%B6%E4%B8%8B%E8%BD%BD-3)

1\. 工作流文件下载

下面的图片的`metadata`中已经包含工作流信息，请下载并拖入 ComfyUI 中加载对应工作流。 ![ComfyUI Flux.1 Kontext Max Image 合作伙伴节点 工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_max_image.png) 下载下面的图片用于输入或者使用你自己的图片进行演示： ![ComfyUI Flux.1 Kontext Max Image 合作伙伴节点 工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/bfl/flux_1_kontext_max_image_input.png)

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#2-%E6%8C%89%E6%AD%A5%E9%AA%A4%E5%AE%8C%E6%88%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9A%84%E8%BF%90%E8%A1%8C-3)

2\. 按步骤完成工作流的运行

![ComfyUI Flux.1 Kontext Max Image 合作伙伴节点 工作流步骤](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/bfl/flux_1_kontext_max_image_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=3f91d4f54822bef88bca4e7024170950) 你可参考图片中的序号来完成图工作流的运行：

1. 在 `Load Image` 节点中加载需要编辑的图像
2. 在 `Flux.1 Kontext Max Image` 修改必要的参数
3. 点击 `Run` 按钮，或者使用快捷键 `Ctrl(cmd) + Enter(回车)` 来执行图像的编辑。
4. 等待 API 返回结果后，你可在 `Save Image` 节点中查看编辑后的图像，对应的图像也会被保存至 `ComfyUI/output/` 目录下。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#flux-kontext-%E6%8F%90%E7%A4%BA%E8%AF%8D%E6%8A%80%E5%B7%A7)

Flux Kontext 提示词技巧

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#1-%E5%9F%BA%E7%A1%80%E4%BF%AE%E6%94%B9)

1\. 基础修改

- 简单直接：`"Change the car color to red"`
- 保持风格：`"Change to daytime while maintaining the same style of the painting"`

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#2-%E9%A3%8E%E6%A0%BC%E8%BD%AC%E6%8D%A2)

2\. 风格转换

**原则：**

- 明确命名风格：`"Transform to Bauhaus art style"`
- 描述特征：`"Transform to oil painting with visible brushstrokes, thick paint texture"`
- 保留构图：`"Change to Bauhaus style while maintaining the original composition"`

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#3-%E8%A7%92%E8%89%B2%E4%B8%80%E8%87%B4%E6%80%A7)

3\. 角色一致性

**框架：**

- 具体描述：`"The woman with short black hair"`而非`"she"`
- 保留特征：`"while maintaining the same facial features, hairstyle, and expression"`
- 分步修改：先改背景，再改动作

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#4-%E6%96%87%E6%9C%AC%E7%BC%96%E8%BE%91)

4\. 文本编辑

- 使用引号：`"Replace 'joy' with 'BFL'"`
- 保持格式：`"Replace text while maintaining the same font style"`

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E5%86%B3)

常见问题解决

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#%E8%A7%92%E8%89%B2%E5%8F%98%E5%8C%96%E8%BF%87%E5%A4%A7)

角色变化过大

❌ 错误：`"Transform the person into a Viking"` ✅ 正确：`"Change the clothes to be a viking warrior while preserving facial features"`

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#%E6%9E%84%E5%9B%BE%E4%BD%8D%E7%BD%AE%E6%94%B9%E5%8F%98)

构图位置改变

❌ 错误：`"Put him on a beach"` ✅ 正确：`"Change the background to a beach while keeping the person in the exact same position, scale, and pose"`

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#%E9%A3%8E%E6%A0%BC%E5%BA%94%E7%94%A8%E4%B8%8D%E5%87%86%E7%A1%AE)

风格应用不准确

❌ 错误：`"Make it a sketch"` ✅ 正确：`"Convert to pencil sketch with natural graphite lines, cross-hatching, and visible paper texture"`

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#%E6%A0%B8%E5%BF%83%E5%8E%9F%E5%88%99)

核心原则

1. **具体明确** - 使用精确描述，避免模糊词汇
2. **分步编辑** - 复杂修改分为多个简单步骤
3. **明确保留** - 说明哪些要保持不变
4. **动词选择** - 用”change”、“replace”而非”transform”

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext#%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5%E6%A8%A1%E6%9D%BF)

最佳实践模板

**对象修改：** `"Change [object] to [new state], keep [content to preserve] unchanged"` **风格转换：** `"Transform to [specific style], while maintaining [composition/character/other] unchanged"` **背景替换：** `"Change the background to [new background], keep the subject in the exact same position and pose"` **文本编辑：** `"Replace '[original text]' with '[new text]', maintain the same font style"`

> **记住：** 越具体越好，Kontext 擅长理解详细指令并保持一致性。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/partner-nodes/black-forest-labs/flux-1-kontext)

[Flux 1.1 Pro Ultra Image 合作伙伴节点 ComfyUI 官方示例工作流\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image) [Beeble SwitchX Partner Nodes ComfyUI 官方示例\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/partner-nodes/beeble/beeble-switchx)

⌘I