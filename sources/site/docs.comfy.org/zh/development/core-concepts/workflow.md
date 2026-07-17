# Source: https://docs.comfy.org/zh/development/core-concepts/workflow

## 

[​](https://docs.comfy.org/zh/development/core-concepts/workflow#%E8%8A%82%E7%82%B9%E5%9B%BE)

节点图

ComfyUI 是一个用于构建和运行生成内容的 _**工作流**_ 的环境。在这个上下文中，工作流被定义为一组称为 _**节点**_ 的程序对象，它们相互连接，形成一个网络。这个网络也被称为 _**图**_。 ComfyUI 工作流可以生成任何类型的媒体：图像、视频、音频、AI 模型、AI 代理等。

## 

[​](https://docs.comfy.org/zh/development/core-concepts/workflow#%E7%A4%BA%E4%BE%8B%E5%B7%A5%E4%BD%9C%E6%B5%81)

示例工作流

要开始，请使用内置的[工作流模板](https://docs.comfy.org/zh/interface/features/template)。通过菜单 `Workflow` → `Browse Workflow Templates` 打开。这些模板仅使用 ComfyUI 安装中包含的核心节点，并会自动提示您下载所需的模型。一个蓬勃发展的开发者社区创建了丰富的 [生态系统](https://registry.comfy.org) 的自定义节点，以扩展 ComfyUI 的功能。

### 

[​](https://docs.comfy.org/zh/development/core-concepts/workflow#%E7%AE%80%E5%8D%95%E7%A4%BA%E4%BE%8B)

简单示例

![简单工作流](https://mintcdn.com/dripart/7m9lukFrTCZs7Mhj/images/simple_workflow.jpg?fit=max&auto=format&n=7m9lukFrTCZs7Mhj&q=85&s=b3f3e488389463fbddef9a9e45c50eac)

## 

[​](https://docs.comfy.org/zh/development/core-concepts/workflow#%E5%8F%AF%E8%A7%86%E5%8C%96%E7%BC%96%E7%A8%8B)

可视化编程

像 ComfyUI 这样的基于节点的计算机程序提供了一种传统菜单和按钮驱动应用程序无法实现的强大灵活性。ComfyUI 节点图不受传统计算机应用程序提供的工具的限制。它是一个高级的 _**可视化编程环境**_，允许用户设计复杂的系统，而无需编写程序代码或理解高级数学。 许多其他计算机应用程序也使用相同的节点图范式。示例包括合成应用程序 Nuke、3D 程序 Maya 和 Blender、实时图形引擎 Unreal，以及交互媒体创作程序 Max。

### 

[​](https://docs.comfy.org/zh/development/core-concepts/workflow#%E6%9B%B4%E5%A4%8D%E6%9D%82%E7%9A%84%E7%A4%BA%E4%BE%8B)

更复杂的示例

![复杂工作流](https://mintcdn.com/dripart/7m9lukFrTCZs7Mhj/images/complex_workflow.jpg?fit=max&auto=format&n=7m9lukFrTCZs7Mhj&q=85&s=7666d4819e885d7e60427079ef1ba402)

## 

[​](https://docs.comfy.org/zh/development/core-concepts/workflow#%E8%BF%87%E7%A8%8B%E6%A1%86%E6%9E%B6)

过程框架

另一个用于描述基于节点的应用程序的术语是 _**过程框架**_。过程意味着生成：某种过程或算法被用来生成内容，例如 3D 模型或音乐作品。 ComfyUI 是所有这些东西：一个节点图、一个可视化编程环境和一个过程框架。使 ComfyUI 不同（并且令人惊叹！）的是，它的开放结构允许我们生成任何类型的媒体资产，例如图片、电影、声音、3D 模型、AI 模型等。 在 ComfyUI 的上下文中，_**工作流**_ 这个术语是节点网络或图的同义词。它对应于 3D 或多媒体程序中的 _**场景图**_：特定磁盘文件中所有节点的网络。3D 程序称之为 _**场景文件**_。视频编辑、合成和多媒体程序通常称之为 _**项目文件**_。

## 

[​](https://docs.comfy.org/zh/development/core-concepts/workflow#%E4%BF%9D%E5%AD%98%E5%B7%A5%E4%BD%9C%E6%B5%81)

保存工作流

ComfyUI 工作流会自动保存在任何生成图像的元数据中，允许用户打开并使用生成图像的图形。工作流也可以存储在遵循 JSON 数据格式的人类可读文本文件中。这对于不支持元数据的媒体格式是必要的。以 JSON 文件格式存储的 ComfyUI 工作流非常小，便于版本控制、归档和共享图形，而不依赖于任何生成的媒体。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/development/core-concepts/workflow.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/development/core-concepts/workflow)

[Comfy CLI\\ \\ 上一页](https://docs.comfy.org/zh/agent-tools/cli) [节点\\ \\ 下一页](https://docs.comfy.org/zh/development/core-concepts/nodes)

⌘I