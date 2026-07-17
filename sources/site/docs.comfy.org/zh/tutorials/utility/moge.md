# Source: https://docs.comfy.org/zh/tutorials/utility/moge

# 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#comfyui-moge-%E4%BB%8B%E7%BB%8D)

ComfyUI MoGe 介绍

[MoGe](https://github.com/microsoft/MoGe)（CVPR 2025，来自微软研究院）是一个强大的单目 3D 几何恢复模型，可以从开放领域的单张图像中恢复 3D 几何信息。它在一个前向推理中同时输出公尺度点云、公尺度深度图、法线图和相机 FOV。 核心能力：

- **精确的 3D 几何估计**：单张图像同时输出点云、深度图和法线图——一个模型，一次推理
- **公尺度**（MoGe-2）：点云和深度图使用真实世界尺度
- **灵活的分辨率支持**：支持多种分辨率和宽高比（2:1 到 1:2）
- **快速推理**：A100 / RTX 3090 上约 60ms/张（FP16，ViT-L）
- **从透视和全景图生成网格**

MoGe 提供两个版本：

| 文件 | 版本 | 公尺度 | 法线图 | 参数量 |
| --- | --- | --- | --- | --- |
| `moge_1_vitl_fp16` | **MoGe-1** | \- | \- | 314M |
| `moge_2_vitl_normal_fp16` | **MoGe-2** | ✅ | ✅ | 331M |

> MoGe-2 新增了公尺度支持和高质量法线图估计，视觉细节更清晰，推理延迟更低。**推荐使用 MoGe-2 with normal（`moge_2_vitl_normal_fp16`）。**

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

ComfyUI 现已原生支持 MoGe 节点。开始前请确保已更新到最新版本的 [ComfyUI](https://github.com/Comfy-Org/ComfyUI)。生成的 `.glb` 模型将输出到 `ComfyUI/output/mesh` 文件夹。

## 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#%E6%A8%A1%E5%9E%8B%E5%AE%89%E8%A3%85)

模型安装

下载 MoGe 检查点并保存到相应的 ComfyUI 文件夹：

- **MoGe-2（推荐）**：[moge\_2\_vitl\_normal\_fp16.safetensors](https://huggingface.co/Comfy-Org/MoGe/resolve/main/moge_2_vitl_normal_fp16.safetensors)
- **MoGe-1（基线版本）**：[moge\_1\_vitl\_fp16.safetensors](https://huggingface.co/Comfy-Org/MoGe/resolve/main/moge_1_vitl_fp16.safetensors)

```
ComfyUI/
├── models/
│   ├── geometry_estimation/
│   │   ├── moge_2_vitl_normal_fp16.safetensors
│   │   └── moge_1_vitl_fp16.safetensors
```

## 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A4%BA%E4%BE%8B)

工作流示例

---

## 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#1-%E6%B7%B1%E5%BA%A6%E4%BC%B0%E8%AE%A1)

1\. 深度估计

**功能：** 输入一张图片，输出公尺度深度图、彩色深度预览和遮罩——即 MoGe 一次推理得到的公尺度深度结果。适合作为场景深度参考用于合成、深度特效，或作为生成网格的前置步骤。 MoGe 还会自动估计图片的相机 FOV，也可以手动输入真实 FOV 以获得更精确的结果。

[**下载工作流**\\ \\ 下载 JSON 或在模板库中搜索 “MoGe Depth Estimation”](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/utility_moge_depth_estimation.json)

[**下载示例素材**\\ \\ 获取本工作流所用的示例输入图片](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/alien_world.png)

### 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#1-1-%E8%BF%90%E8%A1%8C%E6%AD%A5%E9%AA%A4)

1.1 运行步骤

1. 确保 `LoadMoGeModel` 节点已加载 MoGe 检查点
2. 在 `Load Image` 节点中加载一张图片
3. 点击 `Queue` 按钮，或使用快捷键 `Ctrl(cmd) + Enter` 运行
4. 工作流将输出彩色深度预览、原始深度图和遮罩

---

## 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#2-%E9%80%8F%E8%A7%86%E7%85%A7%E7%89%87%E8%BD%AC-3d-%E7%BD%91%E6%A0%BC)

2\. 透视照片转 3D 网格

**功能：** 将单张透视照片转换为带纹理的 GLB 网格，同时生成法线和深度预览。MoGe 从可见场景中估计点云、深度和法线，再转换为网格。这是**单目几何估计**——遮挡区域和物体背面会缺失或出现碎片。适合场景快速原型、参考几何体，或将深度/法线可视化展示为网格，不能替代多视角 3D 重建。

[**下载工作流**\\ \\ 下载 JSON 或在模板库中搜索 “3D MoGe Perspective to Mesh”](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/3d_moge_perspective_to_mesh.json)

[**下载示例素材**\\ \\ 获取本工作流所用的示例输入图片](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/modern_living_room.png)

### 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#2-1-%E8%BF%90%E8%A1%8C%E6%AD%A5%E9%AA%A4)

2.1 运行步骤

1. 确保 `LoadMoGeModel` 节点已加载 MoGe 检查点
2. 在 `Load Image` 节点中加载一张透视照片
3. （可选）查看 OpenGL 和 DirectX 法线预览
4. 点击 `Queue` 或使用 `Ctrl(cmd) + Enter` 运行

---

## 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#3-%E5%85%A8%E6%99%AF%E5%9B%BE%E8%BD%AC-3d-%E7%BD%91%E6%A0%BC)

3\. 全景图转 3D 网格

**功能：** 将 360° 等距柱状全景图转换为带纹理的 GLB 网格。该工作流使用 `MoGePanoramaInference` 将全景图分割为 12 个透视视角，分别独立进行单目几何估计后合并为单个网格。每个分段仍然是单视图估计，因此结果是粗略的场景重建——适合获得 360° 场景的空间概览，但遮挡区域和表面后的几何结构会缺失或碎片化。

[**下载工作流**\\ \\ 下载 JSON 或在模板库中搜索 “3D MoGe Panorama to Mesh”](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/3d_moge_panorama_to_mesh.json)

[**下载示例素材**\\ \\ 获取本工作流所用的示例输入图片](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/lego_street_panorama.png)

### 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#3-1-%E8%BF%90%E8%A1%8C%E6%AD%A5%E9%AA%A4)

3.1 运行步骤

1. 确保 `LoadMoGeModel` 节点已加载 MoGe 检查点
2. 在 `Load Image` 节点中加载一张等距柱状投影全景图
3. 点击 `Queue` 按钮，或使用快捷键 `Ctrl(cmd) + Enter` 运行

---

## 

[​](https://docs.comfy.org/zh/tutorials/utility/moge#%E7%A4%BE%E5%8C%BA%E8%B5%84%E6%BA%90)

社区资源

- [MoGe GitHub (microsoft/MoGe)](https://github.com/microsoft/MoGe) — 研究论文和代码
- [Comfy-Org/MoGe](https://huggingface.co/Comfy-Org/MoGe) — 官方 ComfyUI 模型权重

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/utility/moge.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/utility/moge)

[SDPose：ComfyUI 中的姿态检测\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/utility/pose-detection-sdpose) [ComfyUI Depth Anything 3 官方示例\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/utility/depth-anything-3)

Ctrl+I