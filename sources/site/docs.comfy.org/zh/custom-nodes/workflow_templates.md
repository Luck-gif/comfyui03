# Source: https://docs.comfy.org/zh/custom-nodes/workflow_templates

---

## 

[​](https://docs.comfy.org/zh/custom-nodes/workflow_templates#title-%E2%80%9C%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%A8%A1%E6%9D%BF%E2%80%9D)

title: “工作流模板”

如果你的自定义节点包含示例工作流文件，ComfyUI 可以在模板浏览器（`工作流`/`浏览模板`菜单）中向用户展示这些文件。工作流模板是帮助用户快速上手你的节点的好方法。 作为节点开发者，你只需要创建一个 `example_workflows` 文件夹并在其中放置 `json` 文件即可。你还可以选择性地放置同名的 `jpg` 文件作为模板缩略图。 在底层，ComfyUI 会静态提供这些文件，并通过一个端点（`/api/workflow_templates`）返回工作流模板集合。

目前以下文件夹名称也可以被接受，但我们仍旧建议使用`example_workflows`

- workflow
- workflows
- example
- examples

## 

[​](https://docs.comfy.org/zh/custom-nodes/workflow_templates#%E7%A4%BA%E4%BE%8B)

示例

在 `ComfyUI-MyCustomNodeModule/example_workflows/` 目录下：

- `My_example_workflow_1.json`
- `My_example_workflow_1.jpg`
- `My_example_workflow_2.json`

在这个例子中，ComfyUI 的模板浏览器会显示一个名为 `ComfyUI-MyCustomNodeModule` 的类别，其中包含两个项目，其中一个带有缩略图。 如需参考实际案例，请查看 [ComfyUI-Impact-Pack 的 example\_workflows 文件夹](https://github.com/ltdrdata/ComfyUI-Impact-Pack/tree/Main/example_workflows)。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/workflow_templates.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/workflow_templates)

[为你的 ComfyUI 自定义节点添加节点文档\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/help_page) [子图蓝图\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/subgraph_blueprints)

Ctrl+I