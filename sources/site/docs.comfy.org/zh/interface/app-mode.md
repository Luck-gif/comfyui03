# Source: https://docs.comfy.org/zh/interface/app-mode

APP 模式通过允许您定义自定义输入/输出界面来简化工作流交互，使分享和使用工作流更加便捷，无需编辑节点。

APP 模式从 ComfyUI 前端版本 1.41.13 开始正式支持，早期版本为测试阶段。

## 

[​](https://docs.comfy.org/zh/interface/app-mode#%E8%BF%9B%E5%85%A5-app-%E6%A8%A1%E5%BC%8F)

进入 APP 模式

进入 APP 模式有两种方式：点击左上角图标（**1**）并在下拉菜单中选择 **Enter app mode**，或使用界面顶部的面包屑导航下拉菜单（**2**）进入。 ![通过左上角菜单进入 APP 模式](https://mintcdn.com/dripart/_WFUGWLNNvzK-h-q/images/interface/app_mode/app_mode_1.png?fit=max&auto=format&n=_WFUGWLNNvzK-h-q&q=85&s=3c8daee576fd15e1a53a8abd44af7283)

1. 点击左上角图标（标注 **1** 处），在下拉菜单中选择 **Enter app mode**。
2. 也可通过顶部面包屑导航下拉菜单（标注 **2** 处）进入 APP 模式。

## 

[​](https://docs.comfy.org/zh/interface/app-mode#%E6%9E%84%E5%BB%BA-app-%E6%A8%A1%E5%BC%8F%E5%B7%A5%E4%BD%9C%E6%B5%81)

构建 APP 模式工作流

如果工作流从未配置过 APP 模式，进入 APP 模式后将自动打开 APP 模式构建器。 ![APP 模式构建器入口界面](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_2.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=9a454584b80a132f6270bd80de067120)

1. 若工作流尚未创建过 APP 模式配置，进入后会默认打开 APP 模式构建器。
2. 点击 **Build app** 进入 APP 构建器，开始进行配置。

### 

[​](https://docs.comfy.org/zh/interface/app-mode#%E7%AC%AC%E4%B8%80%E6%AD%A5%EF%BC%9A%E9%80%89%E6%8B%A9%E8%BE%93%E5%85%A5)

第一步：选择输入

构建器界面顶部显示四个引导步骤（标注 **1**、**2**、**3**、**4**），底部按钮可退出构建器或在步骤间切换。 ![APP 构建器界面总览](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_3.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=55d218dc7427a34d6e8fd29a24f75d88)

1. 顶部的 **1 2 3 4** 对应四个构建步骤：选择输入、选择输出、预览、设置默认视图。
2. 底部按钮可退出构建器或在步骤间切换。
3. 画布中标记的区域为可选择的输入/输出参数。
4. 右侧面板实时预览当前配置效果。

点击顶部的 **Inputs** 步骤。画布中会高亮显示可选择的输入节点，点击节点将其选为输入参数，可选项包括图像上传、文本提示词输入、模型选择等。已选参数将显示在右侧边栏中。

### 

[​](https://docs.comfy.org/zh/interface/app-mode#%E7%AC%AC%E4%BA%8C%E6%AD%A5%EF%BC%9A%E9%80%89%E6%8B%A9%E8%BE%93%E5%87%BA)

第二步：选择输出

点击顶部的 **Outputs** 步骤，选择在 APP 中展示的输出节点，如 Preview 节点或 Save Image 节点。 ![选择输出节点并在右侧面板预览](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_4.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=3da63ddf5f39682e821b05b13e0b391d)

1. 选择要在 APP 中展示的输出节点。
2. 与输入节点类似，右侧边栏会实时显示已选输出节点的预览效果。

### 

[​](https://docs.comfy.org/zh/interface/app-mode#%E7%AC%AC%E4%B8%89%E6%AD%A5%EF%BC%9A%E9%A2%84%E8%A7%88)

第三步：预览

点击 **Preview** 步骤，查看 APP 的最终布局。已选输入显示在右侧面板，输出区域呈现在画布中。 ![预览模式展示输入输出布局](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_5.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=457267923842de9c0896bb2293aa5e38)

1. 在预览模式中，检查所有输入和输出配置是否符合预期。
2. 如需调整，点击 **Back** 返回上一步进行修改。

### 

[​](https://docs.comfy.org/zh/interface/app-mode#%E7%AC%AC%E5%9B%9B%E6%AD%A5%EF%BC%9A%E8%AE%BE%E7%BD%AE%E9%BB%98%E8%AE%A4%E8%A7%86%E5%9B%BE)

第四步：设置默认视图

点击 **Set a default view** 步骤，选择工作流默认以 **App** 模式还是 **Node Graph** 模式打开，然后点击 **Apply** 确认。 ![设置默认视图步骤](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_6.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=ec36d6fd020ad0615d793250f4223d5f)

1. 选择工作流打开时的默认模式：**App** 模式或 **Node Graph** 模式。
2. 选择 **App** 并点击 **Apply** 确认，工作流将默认以 APP 模式打开。

应用设置后，界面会出现确认提示。 ![确认提示，包含 View app 按钮](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_7.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=ac6ce14aa972d805f57d1c0cd37752f1) 点击 **View app** 进入 APP 模式，开始使用工作流。

## 

[​](https://docs.comfy.org/zh/interface/app-mode#%E4%BD%BF%E7%94%A8-app-%E6%A8%A1%E5%BC%8F)

使用 APP 模式

进入 APP 模式后，右侧面板显示所有已配置的输入选项。调整好输入参数后，点击 **Run** 执行工作流。 ![APP 模式界面，包含输入面板和 Run 按钮](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_8.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=758765a3cfeaccdc8b2460332c15d318)

1. 右侧 **Input** 面板可在运行前调整输入参数。
2. 点击 **Run** 执行工作流。
3. 左侧边栏提供其他功能，如重新构建 APP、查看资产或打开工作流面板。

APP 模式同样针对移动端及窄屏布局进行了适配。界面会切换为标签页形式，可在输入面板、输出视图和 Media Assets 面板之间自由切换。 ![APP 模式移动端布局，包含输入、输出和资产标签页](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_15.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=6812f8d01533cbf935c7f66fe68e638e) 运行过程中，顶部会出现 **Cancel this run** 按钮，可随时停止当前执行。 ![运行状态，包含取消按钮和结果面板](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_9.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=ed115b64ed6c910f26ed801af6b37493)

1. 点击顶部的 **Cancel this run** 可取消当前运行。
2. 在底部面板中切换查看队列或运行结果。
3. 点击相关区域可打开资产面板（assets panel）。

## 

[​](https://docs.comfy.org/zh/interface/app-mode#%E4%BF%9D%E5%AD%98%E5%92%8C%E5%88%86%E4%BA%AB%E5%B7%A5%E4%BD%9C%E6%B5%81)

保存和分享工作流

### 

[​](https://docs.comfy.org/zh/interface/app-mode#%E4%BF%9D%E5%AD%98%E5%B7%A5%E4%BD%9C%E6%B5%81)

保存工作流

使用 `Ctrl + S`（Mac 上为 `Cmd + S`）保存工作流以供将来使用。 点击左侧边栏按钮可打开已保存的工作流面板。 ![左侧边栏展示已保存的 APP 工作流](https://mintcdn.com/dripart/_WFUGWLNNvzK-h-q/images/interface/app_mode/app_mode_11.png?fit=max&auto=format&n=_WFUGWLNNvzK-h-q&q=85&s=6433652fefd4a49791e6dc22985821d1)

1. 点击左侧边栏按钮打开面板，展示所有已保存的 APP 工作流。
2. 可在这些已保存的 APP 工作流间进行切换操作。

### 

[​](https://docs.comfy.org/zh/interface/app-mode#%E5%88%86%E4%BA%AB%E5%B7%A5%E4%BD%9C%E6%B5%81)

分享工作流

在 APP 模式中，点击左侧边栏的 **Share** 按钮。若工作流尚未保存，系统会弹出对话框，提示先保存工作流才能生成链接。 ![分享对话框，提示先保存工作流](https://mintcdn.com/dripart/_WFUGWLNNvzK-h-q/images/interface/app_mode/app_mode_12.png?fit=max&auto=format&n=_WFUGWLNNvzK-h-q&q=85&s=c1181a5a379c95a1e7f7bfaeea838d07)

1. 点击左侧边栏的 Share 按钮，打开分享对话框。
2. 若工作流未保存，输入工作流名称后点击 **Save workflow** 继续。

保存完成后，分享对话框中将显示生成链接的选项。 ![分享对话框，显示 Create a link 按钮](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_13.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=4bc962ef36b0edd6941468de3d8ffa9b) 点击 **Create a link** 生成可分享的工作流链接。 ![分享对话框，显示已生成的链接和 Copy 按钮](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_14.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=32360bed156ac214b248a392e9630dfe) 点击 **Copy** 复制链接。接收者可直接通过链接打开并运行工作流，工作流的完整配置已包含在链接中。

分享链接仅在 Comfy Cloud 上支持。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/interface/app-mode.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/interface/app-mode)

[ComfyUI 界面概览\\ \\ 上一页](https://docs.comfy.org/zh/interface/overview) [Nodes 2.0\\ \\ 下一页](https://docs.comfy.org/zh/interface/nodes-2)

⌘I