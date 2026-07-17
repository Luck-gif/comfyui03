# Source: https://docs.comfy.org/zh/development/core-concepts/links

## 

[​](https://docs.comfy.org/zh/development/core-concepts/links#%E8%BF%9E%E7%BA%BF%E8%BF%9E%E6%8E%A5%E8%8A%82%E7%82%B9)

连线连接节点

在 ComfyUI 中，节点之间绘制的线条或曲线称为 _**连线**_（有时也称为 _**连接**_ 或导线）。它们将数据从一个节点的输出传输到另一个节点的输入，从而定义工作流的流程。 连线可以以多种视觉样式显示：曲线、直角线、直线或完全隐藏。 ![连线样式](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/link/link_styles.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=f8d0e4e3831f8d6ff87f35f0c99ba9cf) 要更改连线样式，请转到 **设置菜单** → **显示（Lite Graph）** → **画面（Graph）** → **连线渲染模式（Link Render Mode）**。 ![渲染模式设置](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/link/render_mode.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=881d8628e7cd4fcfa39826136bf3d491) 你也可以从 **画布菜单（Canvas Menu）** 临时隐藏所有连线。 ![画布菜单](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/link/canvas_menu.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=85e33ad64f139785144b0e379c793045)

在学习、分享或调试工作流时，显示连线尤其有用——它们可以让你一目了然地看到数据流。对于不打算编辑的已完成工作流，隐藏连线可以减少视觉杂乱。

### 

[​](https://docs.comfy.org/zh/development/core-concepts/links#%E9%87%8D%E6%96%B0%E8%B7%AF%E7%94%B1%E8%8A%82%E7%82%B9)

重新路由节点

当工作流变得复杂时，连接线可能会重叠或被节点遮挡，导致难以阅读。**重新路由**节点允许你在二维图空间中手动重定向连线，从而保持布局的整洁和清晰。 ![ComfyUI 重新路由节点](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/link/reroute.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=473539e846d7bb6b4c3d61c5d78a2c91) ComfyUI 在图画布中还内置了原生的重新路由功能。对于新的工作流，我们建议使用此功能。 ![ComfyUI 原生重新路由](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/link/native_reroute.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=9f33c8c4d344a3cb2758e7f33ef65a0b)

## 

[​](https://docs.comfy.org/zh/development/core-concepts/links#%E9%A2%9C%E8%89%B2%E7%BC%96%E7%A0%81)

颜色编码

ComfyUI 中的每种数据类型都有独特的颜色。节点的输入和输出端口，以及连接它们的链接线，都遵循此配色方案。**只能连接相同颜色的端口**——这确保了工作流中的类型安全。 ![ComfyUI 节点数据类型](https://mintcdn.com/dripart/CGWmMjlFmU7msQ5S/images/concepts/node/data_type.jpg?fit=max&auto=format&n=CGWmMjlFmU7msQ5S&q=85&s=a2f5203bde87f24afff17ef3cf0bcaa5)

| 数据类型 | 颜色 |
| --- | --- |
| 扩散模型 | 薰衣草色 |
| CLIP 模型 | 黄色 |
| VAE 模型 | 玫瑰色 |
| 条件化 | 橙色 |
| 潜在图像 | 粉色 |
| 像素图像 | 蓝色 |
| 蒙版 | 绿色 |
| 数字（整数或浮点数） | 灰色 |
| 网格 | 亮绿色 |

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/development/core-concepts/links.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/development/core-concepts/links)

[属性\\ \\ 上一页](https://docs.comfy.org/zh/development/core-concepts/properties) [模型\\ \\ 下一页](https://docs.comfy.org/zh/development/core-concepts/models)

⌘I