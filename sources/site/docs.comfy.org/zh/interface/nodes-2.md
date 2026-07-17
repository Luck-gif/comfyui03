# Source: https://docs.comfy.org/zh/interface/nodes-2

Nodes 2.0 现已在 Comfy Desktop、便携版和稳定版中提供。此更新将节点系统从 LiteGraph.js Canvas 渲染过渡到基于 Vue 的架构，实现更快的迭代和更丰富的交互。

## 

[​](https://docs.comfy.org/zh/interface/nodes-2#%E4%B8%BA%E4%BB%80%E4%B9%88%E8%A6%81%E5%81%9A%E8%BF%99%E4%B8%AA%E6%94%B9%E5%8F%98%EF%BC%9F)

为什么要做这个改变？

之前的 Canvas 渲染系统已成为开发瓶颈。即使是小的 UI 更改也常常需要深度修改，可能需要数天才能实现。这减慢了响应社区反馈的能力，也使开发者难以进行节点自定义。 新的基于 Vue 的系统带来：

- **更快的功能开发** - UI 更改可以更快地实现
- **更丰富的交互** - 动态小部件、可展开节点和更好的组件
- **更灵活的基础** - 更好地支持未来的工具和自定义

## 

[​](https://docs.comfy.org/zh/interface/nodes-2#%E5%BD%93%E5%89%8D%E7%8A%B6%E6%80%81%E5%92%8C%E5%B7%B2%E7%9F%A5%E9%97%AE%E9%A2%98)

当前状态和已知问题

我们正在积极改进，并希望对当前的限制保持透明：

| 领域 | 状态 |
| --- | --- |
| **性能** | 仍在优化以达到 Canvas 级别的性能。某些场景可能表现不同。 |
| **兼容性** | 一些自定义节点可能需要更新才能完全支持。 |
| **边缘情况** | 在极端缩放级别或非常大的工作流中，可能会出现轻微的视觉问题。 |

我们正在收集反馈以确定改进优先级。LiteGraph.js 渲染系统仍然可用，你可以随时在两个系统之间切换。

## 

[​](https://docs.comfy.org/zh/interface/nodes-2#%E5%A6%82%E4%BD%95%E8%AF%95%E7%94%A8)

如何试用

### 

[​](https://docs.comfy.org/zh/interface/nodes-2#%E5%90%AF%E7%94%A8-nodes-2-0)

启用 Nodes 2.0

1. 访问 [cloud.comfy.org](https://cloud.comfy.org) 或更新到最新版本的 Comfy Desktop、便携版或稳定版
2. 启动 ComfyUI 时点击顶部横幅上的 **Try it out**

### 

[​](https://docs.comfy.org/zh/interface/nodes-2#%E6%B5%8B%E8%AF%95%E5%86%85%E5%AE%B9)

测试内容

在日常工作流中使用 Nodes 2.0 并与我们分享反馈：

- **基本交互** - 拖动、调整大小、选择
- **日常工作流** - 执行、参数、自定义节点
- **性能** - 特别是复杂工作流

## 

[​](https://docs.comfy.org/zh/interface/nodes-2#%E5%A6%82%E4%BD%95%E6%8F%90%E4%BE%9B%E5%8F%8D%E9%A6%88)

如何提供反馈

遇到问题或有交互改进建议？

- **支持中心** - [ComfyUI 帮助中心](https://support.comfy.org)
- **GitHub Issues** - [在 ComfyUI\_frontend 创建 issue](https://github.com/Comfy-Org/ComfyUI_frontend/issues)

报告问题时，包含复现步骤、截图和系统信息会非常有帮助。

## 

[​](https://docs.comfy.org/zh/interface/nodes-2#%E5%88%87%E6%8D%A2%E5%9B%9E%E6%97%A7%E7%89%88)

切换回旧版

如果遇到问题：

1. 点击 **ComfyUI 图标** 打开菜单
2. 切换 **Nodes 2.0** 以返回之前的界面

![ComfyUI 菜单中 Nodes 2.0 切换位置](https://mintcdn.com/dripart/qbw4z6UfFGJ-L3Cc/images/interface/nodes_2.0.jpg?fit=max&auto=format&n=qbw4z6UfFGJ-L3Cc&q=85&s=859a3a5b4faefd96adb24044ced72f72) 你的反馈帮助我们确定改进优先级。在设置中启用 Nodes 2.0，开始探索新的节点设计！

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/interface/nodes-2.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/interface/nodes-2)

[ComfyUI APP 模式指南\\ \\ 上一页](https://docs.comfy.org/zh/interface/app-mode) [遮罩编辑器 - 在 ComfyUI 中创建和编辑遮罩\\ \\ 下一页](https://docs.comfy.org/zh/interface/maskeditor)

Ctrl+I