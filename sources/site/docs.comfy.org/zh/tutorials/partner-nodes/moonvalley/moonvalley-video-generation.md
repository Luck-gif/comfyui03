# Source: https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation

**服务不可用**：Moonvalley API 服务已不再提供，相关节点已弃用，可能无法正常使用。

Moonvalley Marey Realism v1.5 是专为影视级创作打造的 AI 视频生成模型，该模型 **完全使用商业授权内容训练**，确保 **版权无忧，商用安全**。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#%E4%BA%A7%E5%93%81%E4%BA%AE%E7%82%B9)

产品亮点

- 极强的提示词理解力: 精准还原复杂提示词指令;
- 原生 1080p 高清画质: 训练数据集基于 **1080P** 视频训练，输出画面细腻。
- 真实物理与动态表现: 对物理运动模型、自然动态进行精准模拟，带来专业级别的真实感。
- 复杂场景分层与高级光影效果: 支持复杂场景的前中后景分层，智能理解空间关系
- 动作迁移和姿态迁移等生产级控制功能: 自动生成复合场景的真实光照。

目前 Moonvalley 相关 合作伙伴节点，已在 ComfyUI 中原生支持，你可以在 ComfyUI 中使用 对应的 文生视频、图生视频、视频转绘等能力。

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

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#moonvalley-%E6%96%87%E7%94%9F%E8%A7%86%E9%A2%91%E5%B7%A5%E4%BD%9C%E6%B5%81)

Moonvalley 文生视频工作流

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#1-%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%96%87%E4%BB%B6%E4%B8%8B%E8%BD%BD)

1\. 工作流文件下载

[下载 Json 格式工作流文件](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/moonvalley/api_moonvalley_text_to_video.json)

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#2-%E6%8C%89%E6%AD%A5%E9%AA%A4%E5%AE%8C%E6%88%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9A%84%E8%BF%90%E8%A1%8C)

2\. 按步骤完成工作流的运行

![文本生视频作流](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/moonvalley/api_moonvalley_text_to_video.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=75dc005efbab705ab95cea22b36f7a24)

1. 输入正向提示词（想要出现在画面中的内容）
2. 输入负向提示词（不想要出现在画面中的内容）
3. 修改视频输出分辨率
4. 点击 `Run` 按钮，或者使用快捷键 `Ctrl(cmd) + Enter(回车)` 来执行视频的生成
5. 等待 API 返回结果后，你可在 `Save Video` 节点中查看生成的视频，对应的视频也会被保存至 `ComfyUI/output/` 目录下

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#moonvalley-%E5%9B%BE%E7%94%9F%E8%A7%86%E9%A2%91%E5%B7%A5%E4%BD%9C%E6%B5%81)

Moonvalley 图生视频工作流

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#1-%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%96%87%E4%BB%B6%E4%B8%8B%E8%BD%BD-2)

1\. 工作流文件下载

[下载 Json 格式工作流文件](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/moonvalley/api_moonvalley_image_to_video.json)下载下面的图片作为输入图片 ![输入图片](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/moonvalley/api_moonvalley_image_to_video_input.webp)

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#2-%E6%8C%89%E6%AD%A5%E9%AA%A4%E5%AE%8C%E6%88%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9A%84%E8%BF%90%E8%A1%8C-2)

2\. 按步骤完成工作流的运行

![图生视频工作流](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/moonvalley/api_moonvalley_image_to_video.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=9467e0f19d709f9b77cc4778a97f04a8)

1. 在 `Load Image` 节点中加载输入图像
2. 输入正向提示词（想要出现在画面中的内容）
3. 输入负向提示词（不想要出现在画面中的内容）
4. 修改视频输出分辨率
5. 点击 `Run` 按钮，或者使用快捷键 `Ctrl(cmd) + Enter(回车)` 来执行视频的生成
6. 等待 API 返回结果后，你可在 `Save Video` 节点中查看生成的视频，对应的视频也会被保存至 `ComfyUI/output/` 目录下

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#moonvalley-%E8%A7%86%E9%A2%91%E8%BD%AC%E8%A7%86%E9%A2%91%E5%B7%A5%E4%BD%9C%E6%B5%81)

Moonvalley 视频转视频工作流

`Moonvalley Marey Video to Video` 节点将允许你输入一段参考视频来进行视频的重绘，你可以参考视频画面动态或者角色姿态动作来进行视频的绘制生成。

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#1-%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%96%87%E4%BB%B6%E4%B8%8B%E8%BD%BD-3)

1\. 工作流文件下载

[下载 Json 格式工作流文件](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/moonvalley/api_moonvalley_video_to_video.json)下载下面的视频作为输入视频：

### 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation#2-%E6%8C%89%E6%AD%A5%E9%AA%A4%E5%AE%8C%E6%88%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%9A%84%E8%BF%90%E8%A1%8C-3)

2\. 按步骤完成工作流的运行

![视频转绘工作流](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/moonvalley/api_moonvalley_video_to_video.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=ee9e202bdc9a3b39c8dc6ba5b10577b5)

1. 在 `Load Video` 节点中加载参考视频，或者你自己的素材
 - 如最终视频时长为5s, 则输入视频要大于 5s
 - 如最终视频时长为 10s, 则输入视频要大于 10s
2. 输入正向提示词（想要出现在画面中的内容）
3. 输入负向提示词（不想要出现在画面中的内容）
4. 设置 `control_type` 参数，选择视频转绘的参考类型
 - `Motion Transfer` : 参考视频的画面动态进行生成
 - `Pose Transfer` : 参考视频中的角色姿态进行生成
5. 点击 `Run` 按钮，或者使用快捷键 `Ctrl(cmd) + Enter(回车)` 来执行视频的生成
6. 等待 API 返回结果后，你可在 `Save Video` 节点中查看生成的视频，对应的视频也会被保存至 `ComfyUI/output/` 目录下

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/partner-nodes/moonvalley/moonvalley-video-generation)

[Luma Image to Video Partner Nodes ComfyUI Official Example\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/partner-nodes/luma/luma-image-to-video) [OpenAI GPT-Image-2 节点\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/partner-nodes/openai/gpt-image-2)

⌘I