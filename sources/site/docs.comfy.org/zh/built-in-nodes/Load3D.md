# Source: https://docs.comfy.org/zh/built-in-nodes/Load3D

以下是您要求的 ComfyUI 节点文档的简体中文翻译： Load3D 节点是用于加载和处理 3D 模型文件的核心节点。加载节点时，它会自动从 `ComfyUI/input/3d/` 目录中检索可用的 3D 资源。您也可以使用上传功能上传支持的 3D 文件进行预览。 **支持的格式** 目前，此节点支持多种 3D 文件格式，包括 `.gltf`、`.glb`、`.obj`、`.fbx` 和 `.stl`。 **3D 节点偏好设置** 可以在 ComfyUI 的设置菜单中配置 3D 节点的一些相关偏好设置。请参考以下文档进行相应设置： [设置菜单](https://docs.comfy.org/interface/settings/3d) 除了常规的节点输出外，Load3D 在画布菜单中还有许多与 3D 视图相关的设置。

## 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#%E8%BE%93%E5%85%A5)

输入

| 参数名 | 描述 | 类型 | 默认值 | 范围 |
| --- | --- | --- | --- | --- |
| `模型文件` | 3D 模型文件路径，支持上传，默认从 `ComfyUI/input/3d/` 读取模型文件 | 文件选择 | \- | 支持的格式 |
| `宽度` | 画布渲染宽度 | INT | 1024 | 1-4096 |
| `高度` | 画布渲染高度 | INT | 1024 | 1-4096 |

## 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#%E8%BE%93%E5%87%BA)

输出

| 参数名 | 描述 | 数据类型 |
| --- | --- | --- |
| `图像` | 画布渲染图像 | IMAGE |
| `mask` | 包含当前模型位置的遮罩 | MASK |
| `网格路径` | 模型文件路径 | STRING |
| `法线` | 法线贴图 | IMAGE |
| `相机信息` | 线稿图像输出，对应的 `edge_threshold` 可在画布模型菜单中调整 | IMAGE |
| `录制视频` | 相机信息 | LOAD3D\_CAMERA |
| `model_3d` | 录制的视频（仅在存在录制时） | VIDEO |

所有输出预览： ![查看操作演示](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/load3d_outputs.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=9f5a50adc39a7614a8f83ee709f1fbda)

## 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#%E7%94%BB%E5%B8%83%E5%8C%BA%E5%9F%9F%E8%AF%B4%E6%98%8E)

画布区域说明

Load3D 节点的画布区域包含大量视图操作，包括：

- 预览视图设置（网格、背景颜色、预览视图）
- 相机控制：控制视野角度（FOV）、相机类型
- 全局光照强度：调整光照强度
- 视频录制：录制并导出视频
- 模型导出：支持 `GLB`、`OBJ`、`STL` 格式
- 以及更多

![Load 3D 节点界面](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/load3d_ui.jpg?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=ee504a68a45a19e68bf27635cf5d1436)

1. 包含 Load 3D 节点的多个菜单和隐藏菜单
2. `调整预览窗口大小` 和 `画布视频录制` 的菜单
3. 3D 视图操作轴
4. 预览缩略图
5. 预览大小设置，通过设置尺寸然后调整窗口大小来缩放预览视图显示

### 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#1-%E8%A7%86%E5%9B%BE%E6%93%8D%E4%BD%9C)

1\. 视图操作

您的浏览器不支持视频播放。 视图控制操作：

- 左键点击 + 拖动：旋转视图
- 右键点击 + 拖动：平移视图
- 中键滚轮滚动 或 中键点击 + 拖动：放大/缩小
- 坐标轴：切换视图

### 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#2-%E5%B7%A6%E4%BE%A7%E8%8F%9C%E5%8D%95%E5%8A%9F%E8%83%BD)

2\. 左侧菜单功能

![菜单](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=8d906a62632bc4a4eae4e76aada77862) 在画布中，一些设置隐藏在菜单中。点击菜单按钮可以展开不同的菜单

- 1. 场景：包含预览窗口网格、背景颜色、预览设置
- 2. 模型：模型渲染模式、纹理材质、向上方向设置
- 3. 相机：在正交视图和透视视图之间切换，并设置透视角度大小
- 4. 光照：场景全局光照强度
- 5. 导出：将模型导出为其他格式（GLB、OBJ、STL）

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#%E5%9C%BA%E6%99%AF)

场景

![场景菜单](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_scene.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=ecbfa96b458f8a1799d447557a49bd6e) 场景菜单提供了一些基本的场景设置功能

1. 显示/隐藏网格
2. 设置背景颜色
3. 点击上传背景图片
4. 隐藏预览

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#%E6%A8%A1%E5%9E%8B)

模型

![菜单_场景](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_model.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=755a3f4e1aec5042b9893b37c6d987e8) 模型菜单提供了一些与模型相关的功能

1. **向上方向**：确定模型的哪个轴是向上方向
2. **材质模式**：切换模型渲染模式 - 原始、法线、线框、线稿

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#%E7%9B%B8%E6%9C%BA)

相机

![菜单_模型_相机](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_camera.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=575bff41361272230d0928595da65d16) 此菜单提供正交视图和透视视图之间的切换，以及透视角度大小设置

1. **相机**：快速在正交视图和透视视图之间切换
2. **FOV**：调整视野角度

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#%E5%85%89%E7%85%A7)

光照

![菜单_模型_相机](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_light.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=d242f04c2061d2458ffc8a5906d7747b) 通过此菜单，您可以快速调整场景的全局光照强度

#### 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#%E5%AF%BC%E5%87%BA)

导出

![菜单_导出](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/Load3D/menu_export.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=a6df9da61ff0168f4d403ff20f087c7e) 此菜单提供快速转换和导出模型格式的功能

### 

[​](https://docs.comfy.org/zh/built-in-nodes/Load3D#3-%E5%8F%B3%E4%BE%A7%E8%8F%9C%E5%8D%95%E5%8A%9F%E8%83%BD)

3\. 右侧菜单功能

您的浏览器不支持视频播放。 右侧菜单有两个主要功能：

1. **重置视图比例**：点击按钮后，视图将根据设置的宽度和高度调整画布渲染区域的比例
2. **视频录制**：允许您将当前的 3D 视图操作录制为视频，允许导入，并可以作为 `recording_video` 输出到后续节点

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Load3D/zh.md)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/built-in-nodes/Load3D.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/built-in-nodes/Load3D)

[CreateCameraInfo - ComfyUI Built-in Node Documentation\\ \\ 上一页](https://docs.comfy.org/zh/built-in-nodes/CreateCameraInfo) [Load3DAdvanced - ComfyUI Built-in Node Documentation\\ \\ 下一页](https://docs.comfy.org/zh/built-in-nodes/Load3DAdvanced)

Ctrl+I