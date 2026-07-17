# Source: https://docs.comfy.org/zh/tutorials/basic/multiple-loras

在 [ComfyUI LoRA 使用示例](https://docs.comfy.org/zh/tutorials/basic/lora) 中，我们介绍了如何在 ComfyUI 中加载并使用 LoRA 模型，也提及了该节点支持链式连接。 ![LoRA 节点链式连接](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/lora/chain_link.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=905ee3b2883bf67bd986989f57f62caf) 在本篇中我们将使用链式连接`Load LoRA`节点的方式来同时使用多个 LoRA 模型，在本示例中，我们将使用 [blindbox\_V1Mix](https://civitai.com/models/25995?modelVersionId=32988) 和 [MoXinV1](https://civitai.com/models/12597?modelVersionId=14856) 两个 LoRA 模型。 下图是这两个 LoRA 模型在同样参数下单独使用的效果 ![ComfyUI 中 LoRA 模型单独使用效果](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/multiple_loras/compare.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=3f26ac1b06c82aa86bf13062a1409131) 但通过多个 LoRA 模型链式连接后，我们可以在最终的效果中看到两种风格融合在一起的效果 ![ComfyUI 中多 LoRA 模型应用示例结果](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/multiple_loras/multiple_loras.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=f96d5ad3564a7ce69c8acc643eab0776)

## 

[​](https://docs.comfy.org/zh/tutorials/basic/multiple-loras#%E7%9B%B8%E5%85%B3%E6%A8%A1%E5%9E%8B%E5%AE%89%E8%A3%85)

相关模型安装

请下载 [dreamshaper\_8.safetensors](https://civitai.com/api/download/models/128713?type=Model&format=SafeTensor&size=pruned&fp=fp16) 并保存至 `ComfyUI/models/checkpoints` 目录 请下载 [blindbox\_V1Mix.safetensors](https://civitai.com/api/download/models/32988?type=Model&format=SafeTensor&size=full&fp=fp16) 并保存至 `ComfyUI/models/loras` 目录 请下载 [MoXinV1.safetensors](https://civitai.com/api/download/models/14856?type=Model&format=SafeTensor&size=full&fp=fp16) 并保存至 `ComfyUI/models/loras` 目录

## 

[​](https://docs.comfy.org/zh/tutorials/basic/multiple-loras#%E5%A4%9A-lora-%E6%A8%A1%E5%9E%8B%E5%BA%94%E7%94%A8%E7%A4%BA%E4%BE%8B%E5%B7%A5%E4%BD%9C%E6%B5%81)

多 LoRA 模型应用示例工作流

请下载下面的工作流图片,并拖入 ComfyUI 以加载工作流 ![ComfyUI 工作流 - 多 LoRA 模型应用示例](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/multiple_loras.png) 

Metadata 中包含工作流 json 的图片可直接拖入 ComfyUI 或使用菜单 `Workflows` -> `Open（ctrl+o）` 来加载对应的工作流。

## 

[​](https://docs.comfy.org/zh/tutorials/basic/multiple-loras#%E6%8C%89%E6%AD%A5%E9%AA%A4%E5%AE%8C%E6%88%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9A%84%E8%BF%90%E8%A1%8C)

按步骤完成工作流的运行

请参照下图步骤完成，确保工作流能够正常运行 ![ComfyUI 工作流 - 多 LoRA 模型应用示例流程图](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/multiple_loras/flow_diagram.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=daa5ef546221542dfe0b2ec8b408f689)

1. 确保`Load Checkpoint`可以加载 **dreamshaper\_8.safetensors**
2. 确保`Load LoRA`可以加载 **blindbox\_V1Mix.safetensors**
3. 确保`Load LoRA`可以加载 **MoXinV1.safetensors**
4. 点击 `Queue` 按钮，或者使用快捷键 `Ctrl(cmd) + Enter(回车)` 来执行图片的生成

## 

[​](https://docs.comfy.org/zh/tutorials/basic/multiple-loras#%E5%BC%80%E5%A7%8B%E4%BD%A0%E7%9A%84%E5%B0%9D%E8%AF%95)

开始你的尝试

1. 试着调整两个 `Load LoRA` 的 `strength_model` 参数，来修改不同 LoRA 模型对最终生成图片的影响
2. 访问 [CivitAI](https://civitai.com/models) 网站，下载其它风格的 LoRA 模型，组合出你满意的效果

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/basic/multiple-loras.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/basic/multiple-loras)

[ComfyUI LoRA 使用示例\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/basic/lora) [ComfyUI ControlNet 使用示例\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/controlnet/controlnet)

Ctrl+I