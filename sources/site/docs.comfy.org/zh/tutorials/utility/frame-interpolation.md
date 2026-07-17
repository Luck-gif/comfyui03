# Source: https://docs.comfy.org/zh/tutorials/utility/frame-interpolation

## 

[​](https://docs.comfy.org/zh/tutorials/utility/frame-interpolation#%E4%BB%80%E4%B9%88%E6%98%AF%E5%B8%A7%E6%8F%92%E5%80%BC%EF%BC%9F)

什么是帧插值？

此工作流包含自定义节点。在运行工作流之前，你需要使用 [ComfyUI 管理器](https://docs.comfy.org/zh/manager/overview) 安装这些自定义节点。

帧插值在现有帧之间生成中间帧，从而实现更平滑的运动和改进的时间一致性。这种技术对于视频后处理至关重要，可以显著提高生成视频的质量。

## 

[​](https://docs.comfy.org/zh/tutorials/utility/frame-interpolation#%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF)

使用场景

帧插值支持：

- **提高短片的帧率** - 将低帧率视频转换为更高帧率
- **平滑生成或编辑视频中的运动** - 减少卡顿和阶梯状伪影
- **为下游视频模型准备序列** - 标准化帧率以实现一致处理
- **修复低帧率生成** - 许多视频生成工作流默认为 16fps，这可能会引入明显的卡顿

## 

[​](https://docs.comfy.org/zh/tutorials/utility/frame-interpolation#%E4%B8%BA%E4%BB%80%E4%B9%88%E5%B8%A7%E6%8F%92%E5%80%BC%E5%BE%88%E9%87%8D%E8%A6%81)

为什么帧插值很重要

许多图像和视频生成工作流仍然默认为 16fps，这可能会引入明显的卡顿、阶梯效应和不均匀的运动——尤其是在相机移动和角色动画中。 帧插值是一种有效的方法，可以在不重新生成源帧的情况下平滑这些伪影，使运动感觉更自然，同时保留原始构图和时序。 帧插值不仅可以作为最终后处理步骤，还可以用作预处理步骤——允许你尽早标准化帧率，并将更干净的时间数据输入到更大的动画和视频管道中。

## 在 Comfy Cloud 中试用

在 Comfy Cloud 上运行

## 下载 JSON

下载工作流文件

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/utility/frame-interpolation.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/utility/frame-interpolation)

[ComfyUI 预处理器工作流\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/utility/preprocessors) [ComfyUI 图像放大\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/utility/image-upscale)

⌘I