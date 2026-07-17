# Source: https://docs.comfy.org/zh/built-in-nodes/SaveGLB

SaveGLB 节点用于将 3D 网格数据或 3D 文件保存到输出目录。它接受网格数据或多种 3D 文件格式（GLB、GLTF、OBJ、FBX、STL、USDZ），并使用指定的文件名前缀进行导出。在保存网格数据时，它可以处理多个网格，并在启用元数据时自动将工作流元数据添加到文件中。

## 

[​](https://docs.comfy.org/zh/built-in-nodes/SaveGLB#%E8%BE%93%E5%85%A5)

输入

| 参数 | 描述 | 数据类型 | 是否必填 | 范围 |
| --- | --- | --- | --- | --- |
| `网格` | 要保存的网格或 3D 文件。接受网格数据或 3D 文件格式，包括 GLB、GLTF、OBJ、FBX、STL 和 USDZ | MESH 或 FILE3D | 是 | \- |
| `文件名前缀` | 输出文件名的前缀（默认值：“3d/ComfyUI”） | STRING | 否 | \- |

## 

[​](https://docs.comfy.org/zh/built-in-nodes/SaveGLB#%E8%BE%93%E5%87%BA)

输出

| 输出名称 | 描述 | 数据类型 |
| --- | --- | --- |
| `ui` | 在用户界面中显示已保存的 3D 文件，包含文件名、子文件夹和类型信息 | UI |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveGLB/zh.md)

---

**Source fingerprint (SHA-256):** `bd36600185aeb793cd4e9f37f3b4464267cb36f451fdcf71aff83077bb8c3f53`

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/built-in-nodes/SaveGLB.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/built-in-nodes/SaveGLB)

[PreviewPointCloud - ComfyUI Built-in Node Documentation\\ \\ 上一页](https://docs.comfy.org/zh/built-in-nodes/PreviewPointCloud) [VoxelToMesh - ComfyUI Built-in Node Documentation\\ \\ 下一页](https://docs.comfy.org/zh/built-in-nodes/VoxelToMesh)

Ctrl+I