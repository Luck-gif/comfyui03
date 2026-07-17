# Source: https://docs.comfy.org/zh/built-in-nodes/VoxelToMeshBasic

VoxelToMeshBasic 节点将 3D 体素数据转换为网格几何体。它通过应用阈值来处理体素体积，以确定体积的哪些部分会成为生成网格中的实体表面。该节点输出包含顶点和面的完整网格结构，可用于 3D 渲染和建模。

## 

[​](https://docs.comfy.org/zh/built-in-nodes/VoxelToMeshBasic#%E8%BE%93%E5%85%A5)

输入

| 参数 | 描述 | 数据类型 | 是否必填 | 范围 |
| --- | --- | --- | --- | --- |
| `体素` | 要转换为网格的 3D 体素数据 | VOXEL | 是 | \- |
| `阈值` | 用于确定哪些体素成为网格表面一部分的阈值（默认值：0.6） | FLOAT | 是 | \-1.0 到 1.0 |

## 

[​](https://docs.comfy.org/zh/built-in-nodes/VoxelToMeshBasic#%E8%BE%93%E5%87%BA)

输出

| 输出名称 | 描述 | 数据类型 |
| --- | --- | --- |
| `MESH` | 生成的包含顶点和面的 3D 网格 | MESH |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VoxelToMeshBasic/zh.md)

---

**Source fingerprint (SHA-256):** `36df962c84c99a83f243a59b6387874e42e7d05323bd84079dbab112d2f1b67c`

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/built-in-nodes/VoxelToMeshBasic.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/built-in-nodes/VoxelToMeshBasic)

[VoxelToMesh - ComfyUI Built-in Node Documentation\\ \\ 上一页](https://docs.comfy.org/zh/built-in-nodes/VoxelToMesh) [FluxProCannyNode - ComfyUI Built-in Node Documentation\\ \\ 下一页](https://docs.comfy.org/zh/built-in-nodes/FluxProCannyNode)

Ctrl+I