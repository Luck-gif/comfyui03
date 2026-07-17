# Source: https://docs.comfy.org/zh/get_started/cloud

## 访问 Comfy Cloud

点击此处直接访问 ComfyUI Cloud

## 

[​](https://docs.comfy.org/zh/get_started/cloud#%E4%BB%80%E4%B9%88%E6%98%AF-comfy-cloud%EF%BC%9F)

什么是 Comfy Cloud？

ComfyUI Cloud 是 ComfyUI 的云端版本，具有与本地版本相同的功能。一切都已预装并可立即使用。

### 

[​](https://docs.comfy.org/zh/get_started/cloud#%E4%B8%BB%E8%A6%81%E7%89%B9%E6%80%A7)

主要特性

## 零配置

无需安装。所有模型和自定义节点都已预装并可立即使用

## 强大的 GPU

在我们强大的服务器 GPU 上快速运行工作流，无需自己的硬件

## 始终保持最新

自动保持最新的 ComfyUI 版本和功能

## 随处访问

从任何有互联网连接的设备使用 ComfyUI - 无需本地安装

## 

[​](https://docs.comfy.org/zh/get_started/cloud#%E4%BA%91%E7%AB%AF%E7%89%88%E6%9C%AC-vs-%E6%9C%AC%E5%9C%B0%E7%89%88%E6%9C%AC)

云端版本 vs 本地版本

目前 ComfyUI 有官方的云端版本 [Comfy Cloud](https://comfy.org/cloud)，同时也有开源的本地部署版本。如果你有足够强劲的 GPU，那么在本地部署并使用 ComfyUI 是一个不错的选择；而 Comfy Cloud 则是一个开箱即用的在线应用，无需部署，只要打开对应的 URL 即可开始使用。

| 类别 | Comfy Cloud | 自托管（本地 ComfyUI） |
| --- | --- | --- |
| **成本** | 月度订阅 | 免费 |
| **GPU** | 强大的 Blackwell RTX 6000 Pro | 使用你自己的 GPU |
| **技术知识** | 无需技术知识。 | 虽然桌面版和便携版为你提供了简单的入门方式，但你需要解决自定义节点安装和本地安装问题。 |
| **自定义节点** | 使用预装的自定义节点，永远不用担心兼容性问题。 | 安装任何你想要的自定义节点，但你需要自己管理。 |
| **模型** | 使用预装模型。支持从 Civitai 导入 LoRA 模型。支持从 Hugging Face 导入模型（即将推出）。 | 使用任何你想要的模型，但你需要先下载它们。 |
| **显著差异** | 易于入门 | 离线工作，无限可定制 |
| **开始使用** | [运行 ComfyUI Cloud](https://comfy.org/cloud) | [本地安装 ComfyUI](https://docs.comfy.org/zh/installation/system_requirements) |

## 

[​](https://docs.comfy.org/zh/get_started/cloud#%E5%AE%9A%E4%BB%B7%E4%B8%8E%E8%AE%A2%E9%98%85)

定价与订阅

## 查看定价

查看 Comfy Cloud 的定价和订阅选项

## 

[​](https://docs.comfy.org/zh/get_started/cloud#%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8-comfyui-cloud)

如何使用 ComfyUI Cloud

使用 ComfyUI Cloud 基本和你的本地 ComfyUI 使用方式相同，如果你是第一次使用 ComfyUI，这里有一些快速入门提示：

1

选择一个模板

点击左侧边栏的模板图标以浏览可用的工作流。![打开工作流模板](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/open_template.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=a32875bb4e6d1c92ea4f893831aff925)

2

选择你要运行的工作流

点击你想要运行的模板![选择工作流模板](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/template_library.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=b16043c4ad9372834eb7fe49c1180eee)

3

更新模板的输入

1. 在加载的工作流中，由于在云端版本中我们已经预置了所有的模型，所有模板都是加载后即可使用点击运行。
2. 如果需要更新，你只需要提供图像输入或文本提示词部分，检查 `Load Image` 节点或 `CLIP Text Encode` 节点。 ![检查输入](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/workflow_input_or_loader.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=56ca79d24c79e666146c927263c96e99)

4

运行你的工作流

如果一切正确，点击 “Run” 图标或使用快捷键 “Ctrl + Enter” 运行工作流。![运行工作流](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/workflow_run_workflow.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=546f1e0003941deba2006a36d8f9ed34)

5

查看输出

点击运行后，我们的服务会开始为你的工作流分配机器，你可以在队列面板中查看该工作流的执行状态。![查看队列](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/workflow_check_queue.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=4ac366407cf13fa84e55ef7948cff36e)

6

保存内容到本地

在工作流执行完成后，你可以将生成的内容保存到本地。根据不同的素材类型，保存方式如下：

- 保存图片

- 保存视频

- 保存音频

- 保存3D素材

在队列面板或者保存图像节点上使用右键点击生成的图片，选择”保存图片”即可将图片保存到本地。![保存图片素材](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/download_image_assets.jpg?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=a15e70a3649537fb8c6adc50689dfbe7)

在队列面板或者保存视频节点上：

1. 点击浏览器播放组件的三个点，点击打开菜单
2. 选择”下载”即可将视频保存到本地。 ![保存视频素材](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/download_video_assets.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=2c987025c1c25e954a3065775ef5223d)

在队列面板或者保存音频节点上：

1. 点击浏览器播放组件的三个点，点击打开菜单
2. 选择”下载”即可将音频保存到本地。\\ ![保存音频素材](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/download_audio_assets.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=8d876d9c3b89b2ae9f1e84ba8b3e9887)

在 3D 浏览器节点的菜单中选择 “Export” 选项，选择你想要保存的格式即可将3D文件保存到本地。![保存3D素材](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/download_3d_assets.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=5e121107826658a3e1725b8d9840d94b)

## 

[​](https://docs.comfy.org/zh/get_started/cloud#%E5%8F%8D%E9%A6%88)

反馈

如果你有任何想法、建议或遇到任何问题，只需点击”反馈”图标。这将直接将你的反馈发送到我们。 ![反馈](https://mintcdn.com/dripart/dExtXAUR2XogD5qH/images/cloud/feedback.webp?fit=max&auto=format&n=dExtXAUR2XogD5qH&q=85&s=f1306e3587e441fc9964ffc0f9e4cc73)

## 

[​](https://docs.comfy.org/zh/get_started/cloud#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

常见问题

## 查看常见问题

查看有关 Comfy Cloud 的常见问题和解答，包括定价、功能、限制等详细信息

## 

[​](https://docs.comfy.org/zh/get_started/cloud#%E4%B8%8B%E4%B8%80%E6%AD%A5)

下一步

## Cloud API

通过 Cloud API 以编程方式运行工作流

## 教程

探索教程以学习 ComfyUI 工作流

## 支持

加入我们的 Discord 社区获取帮助

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/get_started/cloud.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/get_started/cloud)

[如何更新 ComfyUI\\ \\ 上一页](https://docs.comfy.org/zh/installation/update_comfyui) [如何在 ComfyUI 中安装自定义节点\\ \\ 下一页](https://docs.comfy.org/zh/installation/install_custom_node)

⌘I