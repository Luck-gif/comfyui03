# Source: https://docs.comfy.org/zh/interface/features/subgraph

子图功能需要至少 ComfyUI 前端版本 1.24.3 版本的支持，如果你未在你的 ComfyUI 中发现此功能，请参考这篇文档进行更新： [如何更新ComfyUI](https://docs.comfy.org/zh/installation/update_comfyui)

- 本文示例图片使用nightly 版本前端制作，界面请以实际为准

有关以编程方式使用子图的开发者文档，请参阅[子图开发者指南](https://docs.comfy.org/zh/custom-nodes/js/subgraphs)。

子图是 ComfyUI 中的一个高级功能，它允许你将复杂的工作流打包成一个新的节点，使得它更易管理和复用。 ![子图](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=83b3c5bf6e698d015bc63c608f88376e) 简单来说，子图就像是工作流程中的”文件夹”，你可以将相关的节点组织在一起像使用单个节点一样使用整个子图。 你可以使用子图达到：

- 简化复杂工作流
- 轻松复用一些常见的节点组合
- 创建可快速复用的节点组合来提高搭建工作流的效率

## 

[​](https://docs.comfy.org/zh/interface/features/subgraph#%E5%A6%82%E4%BD%95%E5%88%9B%E5%BB%BA%E5%AD%90%E5%9B%BE%EF%BC%9F)

如何创建子图？

1

选中任意节点

在 ComfyUI 中选中任意节点

2

点击选择工具项中的子图对应功能的图标

![子图icon](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_icon.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=3b0cf3b8160ef5408ef02a339685f460)

3

完成子图创建

![使用子图的工作流](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/workflow_using_subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=ceab1312d0e599aa036d91e9adbb7335)ComfyUI 会根据选中节点的输入输出，自动创建一个子图，并将其添加到画布中。

4

编辑子图

![使用子图的工作流](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/features/subgraph/subgraph_after_edited.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=091d4223d6fb2cd2d44009cfee191bab)经过编辑和整理，你可以将子图调整成一个具备完善功能的节点。

## 

[​](https://docs.comfy.org/zh/interface/features/subgraph#%E7%BC%96%E8%BE%91%E5%AD%90%E5%9B%BE)

编辑子图

### 

[​](https://docs.comfy.org/zh/interface/features/subgraph#1-%E5%AD%90%E5%9B%BE%E6%9C%89%E5%92%8C%E6%99%AE%E9%80%9A%E8%8A%82%E7%82%B9%E4%B8%80%E6%A0%B7%E7%9A%84%E7%BC%96%E8%BE%91%E5%8A%9F%E8%83%BD)

1\. 子图有和普通节点一样的编辑功能

你可以像一般节点一样使用子图：

1. 修改外观节点颜色
2. 修改节点名称
3. 使用绕过（Bypass）来禁用
4. 等等

### 

[​](https://docs.comfy.org/zh/interface/features/subgraph#2-%E5%AD%90%E5%9B%BE%E7%9A%84%E7%BC%96%E8%BE%91)

2\. 子图的编辑

- 在子图非组件（widget） 空白处双击以进入子图编辑状态，
- 点击子图编辑按钮

下面为进入子图的编辑状态 ![子图编辑状态](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/editing_subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=da969844db24259fc6af4e58abe047df)

1. 子图导航，你可以通过这里退出当前子图，并返回上级
2. 输入插槽（slot）: 会显示在子图外部的内部节点输入
 - 你可以像链接正常节点一样将输出连接到插槽中
 - 通过在连接点上**点击鼠标右键**，你可以重命名/删除 暴露在子图外部的插槽
3. 输出插槽（slot）: 暴露在子图外部的输出,和输入插槽功能类似

![子图插槽](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/features/subgraph/subgraph_slot.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=5f4cdd87ea46007d9bf35921576f12cb)

1. 图中数字为 1 的插槽为**默认插槽**： 用于新增 输出 / 输出 连接以暴露给上级的子图视图
2. 在已有插槽上**点击鼠标右键**，可以重命名、删除、取消已原有的节点的连接

> 插槽连接同样遵循数据类型验证

### 

[​](https://docs.comfy.org/zh/interface/features/subgraph#3-%E5%AD%90%E5%9B%BE%E7%9A%84%E5%B5%8C%E5%A5%97)

3\. 子图的嵌套

在子图中你可以进一步嵌套的子图，来创建更复杂的工作流 ![子图嵌套](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/features/subgraph/subgraph_nested.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=7e92ac585c91b067ab2527da1b5c521c) 同时在编辑嵌套的子图时也提供了多级的导航来方便你返回到上一级 ![嵌套子图导航](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_navigation.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=bad6ce874c9e68e4f537f657fd44d564)

### 

[​](https://docs.comfy.org/zh/interface/features/subgraph#4-%E5%8F%82%E6%95%B0%E9%9D%A2%E6%9D%BF)

4\. 参数面板

从 ComfyUI v0.3.66 版本开始，你可以直接在新增的参数面板中编辑子图参数，无需进入子图内部进行编辑。 你可以选中任何子图，点击”编辑子图控件（Edit Subgraph Widgets）“按钮来打开参数面板。 ![打开参数面板](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/parameters_panel_open.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=30157b83417245ba715cb58e8b68717a) 打开后，可以直接在参数面板中调整子图控件的顺序和可见性。 ![编辑参数面板](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/parameters_panel_edit.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=710bcf6bced65bab02112c3ac699c086)

1. 调整顺序：按住右键拖动控件，即可更改其排列位置
2. 控件可见性：点击眼睛图标可以设置控件是否显示

### 

[​](https://docs.comfy.org/zh/interface/features/subgraph#5-%E9%80%80%E5%87%BA%E5%AD%90%E5%9B%BE)

5\. 退出子图

要退出子图并返回上一级：

- 使用画布顶部的**导航栏**(图中标记为 1)，或
- 按 **Esc** 键

![子图编辑状态](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/editing_subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=da969844db24259fc6af4e58abe047df) 点击导航栏或按 Esc 键即可退出当前子图，返回到父级工作流。

## 

[​](https://docs.comfy.org/zh/interface/features/subgraph#%E5%B0%86%E5%AD%90%E5%9B%BE%E8%BD%AC%E5%9B%9E%E6%99%AE%E9%80%9A%E8%8A%82%E7%82%B9)

将子图转回普通节点

当子图编辑完成后，你可以将子图转回为普通节点，只需要选中子图后，再在选择工具箱上选择同样的按钮即可完成子图转回节点的操作，在右键菜单上也有对应的选项 ![子图转回普通节点](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_to_nodes.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=fa9b87c2b097d3131d065829b0c09864)

## 

[​](https://docs.comfy.org/zh/interface/features/subgraph#%E5%8F%91%E5%B8%83%E5%AD%90%E5%9B%BE)

发布子图

从 ComfyUI 前端版本 1.27.7 开始，你可以将子图发布到节点库中。 此功能允许你将子图转换为 `子图蓝图(Blueprint)`，也就是可复用的子图节点。

### 

[​](https://docs.comfy.org/zh/interface/features/subgraph#%E5%8F%91%E5%B8%83%E5%AD%90%E5%9B%BE%E5%88%B0%E8%8A%82%E7%82%B9%E5%BA%93)

发布子图到节点库

![发布子图](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_publishing.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=8a94ff214584859eb09e7149fa313f4a) 目前有两种方式可以将子图发布到节点库，这两种方式都在选择工具箱中：

1. 点击选择工具箱上的 `书本（发布）` 图标
2. 打开选择工具箱菜单，选择 `添加子图到库(Add Subgraph to Library)` 菜单项来发布子图

点击 `书本（发布）` 图标或 `添加子图到库(Add Subgraph to Library)` 菜单后，你会看到如下对话框： ![子图命名](https://mintcdn.com/dripart/fLKXN8EDUY0BDXQk/images/interface/features/subgraph/subgraph_naming.jpg?fit=max&auto=format&n=fLKXN8EDUY0BDXQk&q=85&s=0b20fc138a6e4e8ac826176067b5848e) 默认情况下，子图蓝图会使用子图节点的名称作为子图蓝图的名称，你可以在这一步进行修改 发布后，你将在节点库中看到子图蓝图节点。 ![子图蓝图节点](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_blueprints.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=e5c08a91ace167af1d100833c04f5768) 现在，你可以像普通节点一样拖拽或搜索该子图。通过子图蓝图添加的新子图节点是相互独立的，也就是说，添加到工作流后可以单独编辑并不相互影响

### 

[​](https://docs.comfy.org/zh/interface/features/subgraph#%E7%BC%96%E8%BE%91%E5%AD%90%E5%9B%BE%E8%93%9D%E5%9B%BE)

编辑子图蓝图

如果你想编辑子图蓝图，可以点击下图所示的编辑按钮，也可以删除它。 ![编辑子图蓝图](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/edit_subgraph_blueprints.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=e89a0e1bbf452688543d960bbef02288) 这将进入子图编辑模式 ![子图编辑模式](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_editing_mode.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=5d7ef14271c50660175ea05d33392458) 编辑完子图蓝图后，你可以返回上一级预览子图。 ![更新子图蓝图](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/save_updated_subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=5b7d2d527099a7b065acd7e16cde9a7f) 如果你想保存更新后的子图蓝图，可以点击保存按钮， 或者使用 Ctrl + S 进行保存, 即可更新子图

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/interface/features/subgraph.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/interface/features/subgraph)

[工作流模板 - ComfyUI 内置工作流模板\\ \\ 上一页](https://docs.comfy.org/zh/interface/features/template) [部分执行 - 允许你只运行 ComfyUI 中的部分节点\\ \\ 下一页](https://docs.comfy.org/zh/interface/features/partial-execution)

⌘I