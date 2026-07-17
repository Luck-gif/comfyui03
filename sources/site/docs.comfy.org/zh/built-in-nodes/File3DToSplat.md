# Source: https://docs.comfy.org/zh/built-in-nodes/File3DToSplat

此节点将包含高斯泼溅数据的 3D 文件转换为可在节点图中使用的高斯泼溅格式。它支持 PLY、SPLAT、KSPLAT 和 SPZ 文件格式，文件格式会根据文件内容自动检测。

## 

[​](https://docs.comfy.org/zh/built-in-nodes/File3DToSplat###-%E8%BE%93%E5%85%A5)

\## 输入

| 参数 | 描述 | 数据类型 | 是否必需 | 范围 |
| --- | --- | --- | --- | --- |
| `3D模型` | 高斯泼溅 3D 文件 | FILE3D | 是 | \- |

输入文件必须为支持的格式之一：PLY、SPLAT、KSPLAT 或 SPZ。PLY 文件包含完整的球谐函数数据，而其他格式仅包含基础颜色信息。文件格式会根据文件内容自动检测。

## 

[​](https://docs.comfy.org/zh/built-in-nodes/File3DToSplat###-%E8%BE%93%E5%87%BA)

\## 输出

| 输出名称 | 描述 | 数据类型 |
| --- | --- | --- |
| `splat` | 包含位置、缩放、旋转、不透明度和球谐函数数据的高斯泼溅 | SPLAT |

> 本文档由 AI 生成。如果您发现任何错误或有改进建议，欢迎贡献！ [在 GitHub 上编辑](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/File3DToSplat/zh.md)

---

**Source fingerprint (SHA-256):** `9f45210a1366e57a91de6e1251f0e2e09f39e6498dbec1db7bf9826ebedd167b`

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/built-in-nodes/File3DToSplat.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/built-in-nodes/File3DToSplat)

[ComfyUI 内置节点\\ \\ 上一页](https://docs.comfy.org/zh/built-in-nodes/overview) [GetSplatCount - ComfyUI Built-in Node Documentation\\ \\ 下一页](https://docs.comfy.org/zh/built-in-nodes/GetSplatCount)

⌘I