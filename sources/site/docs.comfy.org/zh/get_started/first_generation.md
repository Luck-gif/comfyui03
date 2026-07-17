# Source: https://docs.comfy.org/zh/get_started/first_generation

本部分文档仅针对**本地用户**，即在自己设备上安装并运行 ComfyUI 的用户。如果你不想进行本地安装，可以直接使用我们的官方云服务。

## 试用 Comfy Cloud

无需安装，直接在云端运行 ComfyUI。使用 Google 账号登录，每位用户**每月可获得 400 积分**。

本篇的主要目的是带你初步了解 ComfyUI 熟悉 ComfyUI 的一些基础操作，并引导你首次的图片生成

1. 加载示例工作流
 - 从 ComfyUI 加载`Workflows template`中的`Text to Image`工作流
 - 使用带有`metadata` 的图片中加载工作流
2. 指导你完成模型
 - 自动安装模型
 - 手动安装模型
3. 进行一次文本到图片的生成

## 

[​](https://docs.comfy.org/zh/get_started/first_generation#%E5%85%B3%E4%BA%8E%E6%96%87%E7%94%9F%E5%9B%BE%E7%9A%84%E8%AF%B4%E6%98%8E)

关于文生图的说明

**文生图（Text to Image）**，是 AI 绘图的基础，通过输入文本描述来生成对应的图片，是 AI 绘图最常用的功能之一，你可以理解成你把你的**绘图要求(正向提示词、负向提示词)**告诉一个**画家(绘图模型)**，画家会根据你的要求，画出你想要的内容，由于本篇教程主要是为了引导你开始 ComfyUI 的使用，对于文生图的详细说明，我们将在[文生图](https://docs.comfy.org/zh/tutorials/basic/image-to-image)章节进行详细讲解

## 

[​](https://docs.comfy.org/zh/get_started/first_generation#comfyui-%E6%96%87%E7%94%9F%E5%9B%BE%E5%B7%A5%E4%BD%9C%E6%B5%81%E6%95%99%E7%A8%8B%E8%AE%B2%E8%A7%A3)

ComfyUI 文生图工作流教程讲解

### 

[​](https://docs.comfy.org/zh/get_started/first_generation#1-%E5%90%AF%E5%8A%A8-comfyui)

1\. 启动 ComfyUI

请确定你已经按照[安装指南](https://docs.comfy.org/zh/installation/system_requirements)完成了 ComfyUI 的启动，并可以成功打开 ComfyUI 的页面。或者，你也可以使用 [Comfy Cloud](https://docs.comfy.org/zh/get_started/cloud) 在云端使用 ComfyUI，无需安装。 ![ComfyUI界面](https://mintcdn.com/dripart/-uf1LbfqYw9IrpmN/images/desktop/comfyui-interface.jpg?fit=max&auto=format&n=-uf1LbfqYw9IrpmN&q=85&s=5fc5c0932897a4ab0076db79fec7b4ea) 如果你还未安装 ComfyUI 请根据你的设备情况选择一个合适的版本进行安装

Comfy 桌面版

Comfy 桌面版目前支持 **Windows 及 MacOS(Apple Silicon)** 的独立安装，目前仍在 Beta 版本

- 代码开源在 [Github](https://github.com/Comfy-Org/desktop)

由于 Desktop 总是基于稳定版本发布构建，所以我们最新的一些更新，对于 Desktop 来说可能需要等待一段时间才能体验到，如果你想要总是体验最新版本，请使用便携版或者手动安装

你可以从下面选择适合你的系统和硬件开始安装 ComfyUI

- Windows

- MacOS(Apple Silicon)

- Linux

## ComfyUI桌面版(Windows)安装指南

适合带有 **Nvdia** 显卡 **Windows** 版本的 Comfy 桌面版

## ComfyUI桌面版(MacOS)安装指南

适合带有 **Apple Silicon** 的 MacOS Comfy 桌面版

ComfyUI桌面版，**暂时没有 Linux 的预构建**，请访问[手动安装](https://docs.comfy.org/zh/installation/manual_install)部分进行 ComfyUI 的安装

ComfyUI 便携版(Windows)

便携版是一个集成了独立的嵌入式 Python 环境的 ComfyUI 版本，使用便携版你可以体验到最新的功能，目前仅支持 **Windows** 系统

## ComfyUI桌面版(Windows)安装指南

支持 **NVIDIA 显卡** 和在 **CPU** 运行的 **Windows** ComfyUI 版本，始终使用最新 commit 的代码

手动安装 ComfyUI

## ComfyUI 手动安装教程

支持所有的系统类型和 GPU 类型（Nvidia、AMD、Intel、Apple Silicon、Ascend NPU、寒武纪 MLU）的用户都可以尝试使用手动安装 ComfyUI

### 

[​](https://docs.comfy.org/zh/get_started/first_generation#2-%E5%8A%A0%E8%BD%BD%E9%BB%98%E8%AE%A4%E6%96%87%E7%94%9F%E5%9B%BE%E5%B7%A5%E4%BD%9C%E6%B5%81)

2\. 加载默认文生图工作流

正常情况下，打开 ComfyUI 后是会自动加载默认的文生图工作流的, 不过你仍旧可以尝试以下不同方式加载工作流来熟悉 ComfyUI 的一些基础操作

- 从 Workflow Template 加载

- 从带有 metadata 的图片中加载

- 从 workflow.json 文件中加载

![ComfyUI 界面](https://mintcdn.com/dripart/Y1vvksJIVhyGxEpl/images/tutorial/gettingstarted/sidebar_template.png?fit=max&auto=format&n=Y1vvksJIVhyGxEpl&q=85&s=21ba5bae078af1b47ecdb23319f4d788)请对照图片中序号所对应的顺序进行操作

1. 点击 ComfyUI 界面右下角的**Fit View**按钮，防止已加载工作流是在视图外导致不可见
2. 点击侧边栏的**文件夹图标（workflows）**
3. 点击 工作流（Workflows）面板顶部的**浏览工作流示例（Browse example workflows）** 按钮

下图继续![加载工作流](https://mintcdn.com/dripart/Y1vvksJIVhyGxEpl/images/tutorial/gettingstarted/template_library_default_workflow.png?fit=max&auto=format&n=Y1vvksJIVhyGxEpl&q=85&s=f58afb4ee18b0323fa8ba3fe87f365a9)

4. 选择默认的第一个工作流 **Image Generation** 以加载图标

所有用 ComfyUI 生成的图片，都会带有 metadata 信息，这些信息会包含图片的 workflow 信息，你可以通过这些信息来加载对应的 workflow。现在，让我们尝试一下，请保存下面的工作流图片，然后直接拖入 ComfyUI 的界面中，或者使用菜单 **工作流（Workflows）** -> **打开（Open）** 打开这个图片以加载对应的 workflow![ComfyUI-文生图工作流](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/text-to-image-workflow.png)

ComfyUI 工作流还可以 json 格式存储，当我们完成一个工作流后，可以使用菜单 **工作流（Workflows）** -> **导出（Export）** 导出，这样对应的工作流就可以被保存为 json 文件中加载现在，让我们尝试一下，点击下面的按钮，前往 Github 下载对应的 text-to-image.json 文件[前往下载 text-to-image.json 文件](https://github.com/Comfy-Org/docs/blob/main/public/text-to-image.json)下载完成后，请使用菜单 **工作流（Workflows）** -> **打开（Open）** 打开这个 json 文件以加载对应的 workflow

### 

[​](https://docs.comfy.org/zh/get_started/first_generation#3-%E5%AE%89%E8%A3%85%E7%BB%98%E5%9B%BE%E6%A8%A1%E5%9E%8B)

3\. 安装绘图模型

通常在 ComfyUI 的初始安装中，并不会包含任何的绘图模型，但是模型是我们运行图片生成必不可少的部分。 在你完成第二步，工作流的加载后，如果你的电脑上没有安装[v1-5-pruned-emaonly-fp16.safetensors](https://huggingface.co/Comfy-Org/stable-diffusion-v1-5-archive/blob/main/v1-5-pruned-emaonly-fp16.safetensors) 这个模型文件时，一般会出现下图的提示 首先，ComfyUI 会提示有模型缺失： ![模型缺失提示](https://mintcdn.com/dripart/Y1vvksJIVhyGxEpl/images/tutorial/gettingstarted/missing_model_warning_1.png?fit=max&auto=format&n=Y1vvksJIVhyGxEpl&q=85&s=0587d7f045f981756c232644569b3b59) 点击这个提示后，你可以看到具体缺失的模型以及对应的下载链接： ![缺失模型详情](https://mintcdn.com/dripart/Y1vvksJIVhyGxEpl/images/tutorial/gettingstarted/missing_model_warning_2.png?fit=max&auto=format&n=Y1vvksJIVhyGxEpl&q=85&s=bf61da1c5711d935b7d49dd7e236f275) 你可以直接选择点击 `Download` 按钮，让 ComfyUI 自动完成对应的模型的下载，但由于在有些地区不能够顺利访问对应模型的下载源，所以在这个步骤中，我将说明几种不同的模型安装方法。 无论使用哪种方法，模型都会被保存到 `<你的 ComfyUI 安装位置>/ComfyUI/models/` 文件夹下。你可以在电脑上找到这个文件夹位置，并留意以下几点：

- 你会看到很多子文件夹（按用途分类），例如：`checkpoints`、`embeddings`、`vae`、`lora`、`upscale_model` 等
- ComfyUI 会在启动时检测这些文件夹下的模型文件
- 如果你在 `extra_model_paths.yaml` 里配置了额外的模型路径，ComfyUI 也会在启动时一并检测

- Comfy 桌面版（如何找到模型文件夹）

- ComfyUI 便携版（如何找到模型文件夹）

![桌面版模型文件夹位置](https://mintcdn.com/dripart/Y1vvksJIVhyGxEpl/images/tutorial/gettingstarted/desktop_model_folder_path.png?fit=max&auto=format&n=Y1vvksJIVhyGxEpl&q=85&s=583ed638f72345a36464c7cfbb6f1eaa)**Comfy 桌面版**的模型安装位置可能与其它版本不同。按下面步骤打开模型文件夹：

1. 点击左上角 **应用图标（Logo）**
2. 打开 **帮助** → **打开文件夹**
3. 选择 **打开模型文件夹**

下面截图可能显示为英文菜单；如果你使用的是中文界面，请按上面的 **帮助** → **打开文件夹** → **打开模型文件夹** 操作即可。

便携版的模型文件夹一般在：`ComfyUI_windows_portable/ComfyUI/models/`

被检测到的不同的文件夹里的模型将可以在 ComfyUI 的不同 **模型加载节点** 里使用，下面让我们开始了解不同模型的安装方式：

- 自动下载模型

- 手动完成模型的安装

在你点击 **Download** 按钮后，ComfyUI 将会执行下载,根据你使用的版本不同，将会执行不同的行为

- Comfy 桌面版

- ComfyUI 便携版

桌面版将自动完成模型的下载并保存到 `<你的 ComfyUI 安装位置>/ComfyUI/models/checkpoints` 目录下 你可以等待安装完成或者在侧边栏的模型面板里查看安装进度![模型下载进度](https://mintcdn.com/dripart/Y1vvksJIVhyGxEpl/images/tutorial/gettingstarted/desktop_download_status.png?fit=max&auto=format&n=Y1vvksJIVhyGxEpl&q=85&s=a1573451803b46539fca14c1b1ef4dd2)

自动下载通常会从 **Hugging Face** 拉取模型，请确保你的网络可以正常访问 Hugging Face。如果出现**长时间没有开始下载**或**进度一直不动**的情况，请从缺失模型的详情里**复制下载链接**，或直接使用本文下方的 **手动安装模型** 流程完成安装。

浏览器将会执行文件下载，请在下载完成后，将文件保存到的 `<你的 ComfyUI 安装位置>/ComfyUI_windows_portable/ComfyUI/models/checkpoints` 目录下

请访问模型地址：[前往下载 v1-5-pruned-emaonly-fp16.safetensors](https://huggingface.co/Comfy-Org/stable-diffusion-v1-5-archive/blob/main/v1-5-pruned-emaonly-fp16.safetensors) 参考下面图片完成对应模型的下载![Hugging Face 模型下载](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/gettingstarted/first-image-generation-5-hugging-face.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=15c2560c44e7e4276b6a351809f7bf9f)下载完成后，请将对应的**v1-5-pruned-emaonly-fp16.safetensors** 文件保存到以下位置

- Comfy 桌面版

- ComfyUI便携版本

请找到你在安装过程中设置的 ComfyUI 安装位置，将对应模型文件保存到以下文件夹位置 `<你的 ComfyUI 安装位置>/ComfyUI/models/checkpoints`![Comfy 桌面版模型保存位置](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/gettingstarted/first-image-generation-6-2-desktop.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=275add7233b1f048455cff0f162847b9)

找到你解压后的便携版的文件夹，在**ComfyUI\_windows\_portable/ComfyUI/models/checkpoints** 文件夹下完成模型的保存![ComfyUI 便携版模型保存位置](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/gettingstarted/first-image-generation-6-1-portable.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=48976b87bcfdba962b119d901c43b286)

完成对应保存操作后，请刷新或者重启 ComfyUI 保证对应模型可以被 ComfyUI 检测

### 

[​](https://docs.comfy.org/zh/get_started/first_generation#4-%E5%8A%A0%E8%BD%BD%E6%A8%A1%E5%9E%8B%EF%BC%8C%E5%B9%B6%E8%BF%9B%E8%A1%8C%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%9B%BE%E7%89%87%E7%94%9F%E6%88%90)

4\. 加载模型，并进行第一次图片生成

在你完成模型的安装或更新后，可以按键盘上的 **`R`** 键刷新对象定义，从而更新节点里的模型列表（例如 **Load Checkpoint** 下拉框中的可选模型）。然后请对照下图完成加载模型并进行第一次生成： ![运行工作流](https://mintcdn.com/dripart/Y1vvksJIVhyGxEpl/images/tutorial/gettingstarted/run_workflow.png?fit=max&auto=format&n=Y1vvksJIVhyGxEpl&q=85&s=d8cb64b219e93cfd903723255d5e7d11) 请对应图片序号，完成下面操作

1. 请在 **Load Checkpoint** 节点使用箭头或者点击文本区域确保 **v1-5-pruned-emaonly-fp16.safetensors** 被选中，且左右切换箭头不会出现 **null** 的文本
2. 点击 `Run` 按钮，或者使用快捷键 `Ctrl + enter(回车)` 来执行图片生成

等待对应流程执行完成后，你应该可以在界面的 **保存图像(Save Image)** 节点中看到对应的图片结果，可以在上面右键保存到本地 ![ComfyUI 首次图片生成结果](https://mintcdn.com/dripart/Y1vvksJIVhyGxEpl/images/tutorial/gettingstarted/result.png?fit=max&auto=format&n=Y1vvksJIVhyGxEpl&q=85&s=dd253cd626d72716f52322245c5526cc) 对于文生图的详细说明，下面的指南中会有详细的说明和指导

## ComfyUI 文生图工作流示例说明

点击这里查看文生图工作流的详细说明

## 

[​](https://docs.comfy.org/zh/get_started/first_generation#%E6%95%85%E9%9A%9C%E6%8E%92%E9%99%A4)

故障排除

### 

[​](https://docs.comfy.org/zh/get_started/first_generation#%E6%A8%A1%E5%9E%8B%E5%8A%A0%E8%BD%BD%E9%97%AE%E9%A2%98)

模型加载问题

如果 `Load Checkpoint` 节点没有任何模型可以选择，或者显示为 **null**，请先确认你的模型安装位置正确，或者尝试 **刷新** 或者 **重启 ComfyUI** 使得对应文件夹下的模型可以被检测到

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/get_started/first_generation.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/get_started/first_generation)

[故障排除\\ \\ 上一页](https://docs.comfy.org/zh/manager/troubleshooting) [Agent Tools / MCP\\ \\ 下一页](https://docs.comfy.org/zh/agent-tools)

⌘I