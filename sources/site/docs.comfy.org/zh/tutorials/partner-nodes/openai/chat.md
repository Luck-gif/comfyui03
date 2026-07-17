# Source: https://docs.comfy.org/zh/tutorials/partner-nodes/openai/chat

OpenAI 是一家专注于生成式 AI 的科技公司，提供强大的对话功能。目前 ComfyUI 已集成 OpenAI API，你可以直接在 ComfyUI 中使用相关节点来完成对话功能。 本篇指南中，我们将引导你完成对应对话功能。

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

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/chat#openai-chat-%E5%B7%A5%E4%BD%9C%E6%B5%81)

OpenAI Chat 工作流

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/chat#1-%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%96%87%E4%BB%B6%E4%B8%8B%E8%BD%BD)

1\. 工作流文件下载

请下载下面的 Json 文件并拖入 ComfyUI 中加载对应工作流。[下载 Json 格式工作流文件](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/openai/api_openai_chat.json)

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/chat#2-%E6%8C%89%E6%AD%A5%E9%AA%A4%E5%AE%8C%E6%88%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9A%84%E8%BF%90%E8%A1%8C)

2\. 按步骤完成工作流的运行

![OpenAI Chat Step Guide](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/openai/openai_chat_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=a101638c18cc6656457c72f47bf0307c)

在对应模板中我们构建了一个用于分析提示词生成的角色设定，

你可参考图片中的序号来完成最基础的文生图工作流运行：

1. 在 `Load Image` 节点中加载你需要 AI 的解读图片
2. (可选) 如果需要你可以修改`OpenAI Chat Advanced Options` 中的设定，从而让 AI 来执行特定任务
3. 在 `OpenAI Chat` 节点你可以修改 `Prompt` 来设置对话的提示词,或者修改 `model` 来选择不同的模型
4. 点击 `Run` 按钮，或者使用快捷键 `Ctrl(cmd) + Enter(回车)` 来执行对话。
5. 等待 API 返回结果后，你可在 `Preview Any` 节点中查看对应 AI 返回的内容。

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/chat#3-%E8%A1%A5%E5%85%85%E8%AF%B4%E6%98%8E)

3\. 补充说明

- 目前文件输入节点 `OpenAI Chat Input Files` 需要先将文件上传至`ComfyUI/input/` 目录下， 此节点正在改进，我们会在更新后修改模板
- 工作流中提供了使用 `Batch Images` 来输入的示例，如果你有多张图片需要 AI 解读，可参考步骤图在使用右键来将对应的节点模式设置为 `总是（always）` 来启用

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/partner-nodes/openai/chat.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/partner-nodes/openai/chat)

[OpenAI DALL·E 3 节点\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/dall-e-3) [OpenRouter LLM 合作伙伴节点 ComfyUI 官方示例\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/partner-nodes/openrouter/llm)

Ctrl+I