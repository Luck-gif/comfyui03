# Source: https://docs.comfy.org/zh/tutorials/basic/lora

**LoRA 模型​（Low-Rank Adaptation）** 是一种用于微调大型生成模型（如 Stable Diffusion）的高效技术。 它通过在预训练模型的基础上引入可训练的低秩矩阵，仅调整部分参数，而非重新训练整个模型，从而以较低的计算成本实现特定任务的优化，相对于类似 SD1.5 这样的大模型，LoRA 模型更小，更容易训练。 ![LoRA 模型与基础模型对比](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/lora/compare.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=742213e2c13c5be487ea3e9827630e5a) 上面的图片对比了同样参数下 [dreamshaper\_8](https://civitai.com/models/4384?modelVersionId=128713) 直接生成和使用 [blindbox\_V1Mix](https://civitai.com/models/25995/blindbox) LoRA 模型生成的图片对比，我们可以看到通过使用 LoRA 模型，可以在不调整基础模型的情况下，生成更符合我们需求的图片。 我们将演示如何使用 LoRA 的示例。所有 LoRA 变体：Lycoris, loha, lokr, locon, 等… 都是以这种方式使用。 在本示例中，我们将完成以下内容来学习[ComfyUI](https://github.com/Comfy-Org/ComfyUI) 中加载并使用 LoRA 模型，将涉及以下内容：

1. 安装 LoRA 模型
2. 使用 LoRA 模型生成图片
3. `Load LoRA` 节点的简单介绍

## 

[​](https://docs.comfy.org/zh/tutorials/basic/lora#%E7%9B%B8%E5%85%B3%E6%A8%A1%E5%9E%8B%E5%AE%89%E8%A3%85)

相关模型安装

请下载 [dreamshaper\_8.safetensors](https://civitai.com/api/download/models/128713?type=Model&format=SafeTensor&size=pruned&fp=fp16) 并保存至 `ComfyUI/models/checkpoints` 目录 请下载 [blindbox\_V1Mix.safetensors](https://civitai.com/api/download/models/32988?type=Model&format=SafeTensor&size=full&fp=fp16) 并保存至 `ComfyUI/models/loras` 目录

## 

[​](https://docs.comfy.org/zh/tutorials/basic/lora#lora-%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%96%87%E4%BB%B6)

LoRA 工作流文件

请下载下面的工作流图片,并拖入 ComfyUI 以加载工作流 ![ComfyUI 工作流 - LoRA](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/lora.png) 

Metadata 中包含工作流 json 的图片可直接拖入 ComfyUI 或使用菜单 `Workflows` -> `Open（ctrl+o）` 来加载对应的工作流。

## 

[​](https://docs.comfy.org/zh/tutorials/basic/lora#%E6%8C%89%E6%AD%A5%E9%AA%A4%E5%AE%8C%E6%88%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9A%84%E8%BF%90%E8%A1%8C)

按步骤完成工作流的运行

请参照下图步骤，来确保对应的工作流可以正常运行 ![ComfyUI 工作流 - LoRA 流程图](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/lora/flow_diagram.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=ace6d0baf17bc022e55de4fedc631ceb)

1. 确保`Load Checkpoint` 加载了 `dreamshaper_8.safetensors`
2. 确保`Load LoRA` 加载了 `blindbox_V1Mix.safetensors`
3. 点击 `Queue` 按钮，或者使用快捷键 `Ctrl(cmd) + Enter(回车)` 来执行图片的生成

## 

[​](https://docs.comfy.org/zh/tutorials/basic/lora#load-lora-%E8%8A%82%E7%82%B9%E4%BB%8B%E7%BB%8D)

Load LoRA 节点介绍

![Load LoRA 节点](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfy_core/loaders/load_lora.jpg?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=86dd2ba28327b5c6c182a9fb4f4404bb) 位于`ComfyUI\models\loras` 的模型会被 ComfyUI 检测到，并在这个节点中加载

### 

[​](https://docs.comfy.org/zh/tutorials/basic/lora#%E8%BE%93%E5%85%A5%E7%B1%BB%E5%9E%8B)

输入类型

| 参数名称 | 作用 |
| --- | --- |
| `model` | 连接基础模型 |
| `clip` | 连接 CLIP 模型 |
| `lora_name` | 选择要加载使用的 LoRA 模型 |
| `strength_model` | 影响 LoRA 对 模型权重（model）的影响程度，数值越大 LoRA 风格越强 |
| `strength_clip` | 影响 LoRA 对 CLIP 词嵌入（clip）的影响程度 |

### 

[​](https://docs.comfy.org/zh/tutorials/basic/lora#%E8%BE%93%E5%87%BA%E7%B1%BB%E5%9E%8B)

输出类型

| 参数名称 | 作用 |
| --- | --- |
| `model` | 输出应用了 LoRA 调整的模型 |
| `clip` | 输出应用了 LoRA 调整的 CLIP 模型 |

该节点支持链式连接，可以将多个`Load LoRA` 节点串联来应用多个 LoRA 模型，具体请参考[ComfyUI 应用多个 LoRA 示例](https://docs.comfy.org/zh/tutorials/basic/multiple-loras) ![LoRA 节点链式连接](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/lora/chain_link.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=905ee3b2883bf67bd986989f57f62caf)

## 

[​](https://docs.comfy.org/zh/tutorials/basic/lora#%E5%BC%80%E5%A7%8B%E4%BD%A0%E7%9A%84%E5%B0%9D%E8%AF%95)

开始你的尝试

1. 试着修改提示词，或者调整 `Load LoRA` 节点的不同参数，比如 `strength_model` ，来观察生成图片的变化，熟悉对应节点。
2. 访问 [CivitAI](https://civitai.com/models) 网站，下载其它风格的 LoRA 模型，尝试使用。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/basic/lora.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/basic/lora)

[ComfyUI 图像放大工作流\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/basic/upscale) [ComfyUI 应用多个 LoRA 示例\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/basic/multiple-loras)

Ctrl+I