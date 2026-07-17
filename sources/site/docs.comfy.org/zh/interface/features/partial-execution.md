# Source: https://docs.comfy.org/zh/interface/features/partial-execution

![部分执行功能](https://mintcdn.com/dripart/TKAcLTByYOWti7x2/images/interface/features/partial-execution/partial-execution-icon.jpg?fit=max&auto=format&n=TKAcLTByYOWti7x2&q=85&s=db3858609dd08ed7e0eb044f4cc52506) **部分执行** 功能是位于 ComfyUI 节点选择工具箱上的一个功能，它能够让你 **只运行工作流的一部分** ，而不是完整运行工作流中的所有节点，它仅在所选节点是一个 **输出节点** 时才可用，可用时会显示为绿色的三角形图标

## 

[​](https://docs.comfy.org/zh/interface/features/partial-execution#%E4%BB%80%E4%B9%88%E6%98%AF%E9%83%A8%E5%88%86%E6%89%A7%E8%A1%8C%EF%BC%9F)

什么是部分执行？

部分执行（Partial Execution），就像它字面上的意思一样，只运行工作流的一部分，而不是完整运行工作流中的所有节点 ![部分执行](https://mintcdn.com/dripart/TKAcLTByYOWti7x2/images/interface/features/partial-execution/partial-execution-vs-run-workflow.jpg?fit=max&auto=format&n=TKAcLTByYOWti7x2&q=85&s=ff5bc603635a642425b52527bce9b2a0) 在上面的示意图中，是部分执行与运行工作流功能的对比

1. 部分执行（左侧）：只运行从起始节点到输出节点分支的工作流
2. 运行工作流（右侧）：运行工作流中的所有节点

这个功能能够运行你更灵活地运行工作流的特定部分，而不是每次都运行整个工作流。

## 

[​](https://docs.comfy.org/zh/interface/features/partial-execution#%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E9%83%A8%E5%88%86%E6%89%A7%E8%A1%8C%E5%8A%9F%E8%83%BD%EF%BC%9F)

如何使用部分执行功能？

![部分执行功能的使用条件](https://mintcdn.com/dripart/TKAcLTByYOWti7x2/images/interface/features/partial-execution/requirement.jpg?fit=max&auto=format&n=TKAcLTByYOWti7x2&q=85&s=3f92c45fa7c03f44af25c6b876e83069) 要使用部分执行功能，需要满足，当前选中的节点是一个输出节点，如保存或者预览节点，当对应的节点符合条件时，选中节点后选择工作箱上的按钮会显示为蓝色三角形图标，点击该图标即可运行部分工作流

## 

[​](https://docs.comfy.org/zh/interface/features/partial-execution#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

常见问题

Q: 为什么在使用这个功能的时候，所有节点都运行了？ A: 前确保你的 ComfyUI 前端版本是在 v1.23.4 版本之后，甚至可能需要 v1.24.x 的版本，对应的缺陷是在 1.24.x 左右版本的才修复，所以请更新你的 ComfyUI 到最新版本，确保前端版本符合要求

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/interface/features/partial-execution.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/interface/features/partial-execution)

[子图功能 - ComfyUI 中的工作流组织工具\\ \\ 上一页](https://docs.comfy.org/zh/interface/features/subgraph) [节点文档 - 查看任何节点的文档\\ \\ 下一页](https://docs.comfy.org/zh/interface/features/node-docs)

⌘I