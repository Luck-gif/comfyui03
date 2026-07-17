# Source: https://docs.comfy.org/zh/built-in-nodes/VoxelToMesh

VoxelToMeshBasic 节点通过提取指定阈值处的表面，将 3D 体素数据转换为网格几何体。它会处理输入中的每个体素网格，并生成构成 3D 网格表示的顶点和面。

## 

[​](https://docs.comfy.org/zh/built-in-nodes/VoxelToMesh#%E8%BE%93%E5%85%A5)

输入

| 参数 | 描述 | 数据类型 | 是否必填 | 范围 |
| --- | --- | --- | --- | --- |
| `体素` | 要转换为网格几何体的输入体素数据 | VOXEL | 是 | \- |
| `阈值` | 表面提取的阈值（默认值：0.6） | FLOAT | 是 | \-1.0 到 1.0 |

## 

[​](https://docs.comfy.org/zh/built-in-nodes/VoxelToMesh#%E8%BE%93%E5%87%BA)

输出

| 输出名称 | 描述 | 数据类型 |
| --- | --- | --- |
| `MESH` | 生成的 3D 网格，包含来自所有输入体素网格的堆叠顶点和面 | MESH |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VoxelToMesh/zh.md)

---

**Source fingerprint (SHA-256):** `36df962c84c99a83f243a59b6387874e42e7d05323bd84079dbab112d2f1b67c`

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/built-in-nodes/VoxelToMesh.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/built-in-nodes/VoxelToMesh)

[SaveGLB - ComfyUI Built-in Node Documentation\\ \\ 上一页](https://docs.comfy.org/zh/built-in-nodes/SaveGLB) [VoxelToMeshBasic - ComfyUI Built-in Node Documentation\\ \\ 下一页](https://docs.comfy.org/zh/built-in-nodes/VoxelToMeshBasic)

Ctrl+I