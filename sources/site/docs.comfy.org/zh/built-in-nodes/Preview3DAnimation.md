# Source: https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation

Preview3DAnimation 节点主要用于预览 3D 模型输出。此节点接受两个输入：一个来自 Load3D 节点的 `camera_info`，另一个是 3D 模型文件的路径。模型文件路径必须位于 `ComfyUI/output` 文件夹中。 **支持的格式** 目前，此节点支持多种 3D 文件格式，包括 `.gltf`、`.glb`、`.obj`、`.fbx` 和 `.stl`。 **3D 节点偏好设置** 3D 节点的相关偏好设置可以在 ComfyUI 的设置菜单中进行配置。请参考以下文档进行相应设置： [设置菜单](https://docs.comfy.org/interface/settings/3d)

## 

[​](https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation#%E8%BE%93%E5%85%A5)

输入

| 参数名 | 描述 | 类型 |
| --- | --- | --- |
| camera\_info | 相机信息 | LOAD3D\_CAMERA |
| model\_file | `ComfyUI/output/` 下的模型文件路径 | STRING |

## 

[​](https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation#%E7%94%BB%E5%B8%83%E5%8C%BA%E5%9F%9F%E6%8F%8F%E8%BF%B0)

画布区域描述

目前，ComfyUI 前端中与 3D 相关的节点共享同一个画布组件，因此它们的基本操作除了一些功能差异外，大部分是一致的。

> 以下内容和界面主要基于 Load3D 节点，具体功能请以实际节点界面为准。

画布区域包含多种视图操作，例如：

- 预览视图设置（网格、背景颜色、预览视图）
- 相机控制：FOV、相机类型
- 全局光照强度：调整光照
- 模型导出：支持 `GLB`、`OBJ`、`STL` 格式
- 等。

![Load 3D 节点 UI](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Preview3DAnimation/preview3d_canvas.jpg?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=c01b0e8f88db6a63825e2c04eb26146e)

1. 包含 Load 3D 节点的多个菜单和隐藏菜单
2. 3D 视图操作轴

### 

[​](https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation#1-%E8%A7%86%E5%9B%BE%E6%93%8D%E4%BD%9C)

1\. 视图操作

您的浏览器不支持视频播放。 视图控制操作：

- 左键点击 + 拖动：旋转视图
- 右键点击 + 拖动：平移视图
- 中键滚轮滚动或中键点击 + 拖动：放大/缩小
- 坐标轴：切换视图

### 

[​](https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation#2-%E5%B7%A6%E4%BE%A7%E8%8F%9C%E5%8D%95%E5%8A%9F%E8%83%BD)

2\. 左侧菜单功能

![菜单](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu.webp) 在预览区域中，一些视图操作菜单隐藏在菜单中。点击菜单按钮可展开不同的菜单。

- 1. 场景：包含预览窗口网格、背景颜色、缩略图设置
- 2. 模型：模型渲染模式、纹理材质、向上方向设置
- 3. 相机：在正交视图和透视视图之间切换，设置透视角度
- 4. 光照：场景全局光照强度
- 5. 导出：将模型导出为其他格式（GLB、OBJ、STL）

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation#%E5%9C%BA%E6%99%AF)

场景

![场景菜单](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_scene.webp) 场景菜单提供了一些基本的场景设置功能：

1. 显示/隐藏网格
2. 设置背景颜色
3. 点击上传背景图片
4. 隐藏预览缩略图

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation#%E6%A8%A1%E5%9E%8B)

模型

![菜单_场景](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_model.webp) 模型菜单提供了一些与模型相关的功能：

1. **向上方向**：确定模型的哪个轴是向上方向
2. **材质模式**：切换模型渲染模式 - 原始、法线、线框、线条艺术

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation#%E7%9B%B8%E6%9C%BA)

相机

![菜单_模型_菜单_相机](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_camera.webp) 此菜单提供正交视图和透视视图之间的切换，以及透视角度大小设置：

1. **相机**：在正交视图和透视视图之间快速切换
2. **FOV**：调整 FOV 角度

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation#%E5%85%89%E7%85%A7)

光照

![菜单_模型_菜单_相机](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_light.webp) 通过此菜单，您可以快速调整场景的全局光照强度

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Preview3DAnimation#%E5%AF%BC%E5%87%BA)

导出

![菜单_导出](https://raw.githubusercontent.com/Comfy-Org/embedded-docs/refs/heads/main/comfyui_embedded_docs/docs/Load3d/asset/menu_export.webp) 此菜单提供快速转换和导出模型格式的功能

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Preview3DAnimation/zh.md)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/built-in-nodes/Preview3DAnimation.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/built-in-nodes/Preview3DAnimation)

[Preview3DAdvanced - ComfyUI Built-in Node Documentation\\ \\ 上一页](https://docs.comfy.org/zh/built-in-nodes/Preview3DAdvanced) [PreviewGaussianSplat - ComfyUI Built-in Node Documentation\\ \\ 下一页](https://docs.comfy.org/zh/built-in-nodes/PreviewGaussianSplat)

⌘I