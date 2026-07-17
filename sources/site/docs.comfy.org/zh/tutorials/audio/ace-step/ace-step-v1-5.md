# Source: https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5

## 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#%E5%85%B3%E4%BA%8E-comfyui-%E4%B8%AD%E7%9A%84-ace-step-1-5)

关于 ComfyUI 中的 ACE-Step 1.5

ACE-Step 1.5 是开源音乐生成模型的重大更新，现已在 ComfyUI 中原生支持。它将商业级质量带到你的本地机器上，采用新颖的混合架构，其中语言模型作为全能规划器，将简单的用户查询转换为完整的歌曲蓝图。 **ACE-Step 1.5 模型亮点：**

- **商业级质量**：在音乐连贯性方面达到 4.72 分，超越大多数商业音乐模型
- **极速生成**：使用 ComfyUI 在 RTX 5090 上约 1 秒生成完整的 4 分钟歌曲，在 RTX 3090 上不到 10 秒
- **50+ 语言支持**：对英语、中文、日语、韩语、西班牙语、德语、法语、葡萄牙语、意大利语和俄语有强大支持
- **LoRA 微调**：支持在 ComfyUI 中通过 LoRA 训练进行轻量级个性化定制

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

## 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#%E9%80%89%E9%A1%B9-1%EF%BC%9A%E4%B8%80%E4%BD%93%E5%8C%96-checkpoint%EF%BC%88%E6%8E%A8%E8%8D%90%EF%BC%89)

选项 1：一体化 Checkpoint（推荐）

AIO 版本将所有模型打包成单个 checkpoint 文件，更易于下载和管理。

### 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#aio-%E5%B7%A5%E4%BD%9C%E6%B5%81)

AIO 工作流

## 在 Comfy Cloud 运行

直接在 Comfy Cloud 上运行 AIO 工作流。

## 下载工作流

下载一体化 checkpoint 工作流用于本地使用。

### 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#aio-%E6%A8%A1%E5%9E%8B%E4%B8%8B%E8%BD%BD)

AIO 模型下载

## ace\_step\_1.5\_turbo\_aio.safetensors

一体化 checkpoint 文件（推荐大多数用户使用）。

**AIO 模型存储位置**

```
📂 ComfyUI/
├── 📂 models/
│   └── 📂 checkpoints/
│       └── ace_step_1.5_turbo_aio.safetensors
```

## 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#%E9%80%89%E9%A1%B9-2%EF%BC%9A%E5%88%86%E7%A6%BB%E6%A8%A1%E5%9E%8B%E6%96%87%E4%BB%B6)

选项 2：分离模型文件

分离版本允许你单独下载各个模型组件。

### 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#%E5%88%86%E7%A6%BB%E6%A8%A1%E5%9E%8B%E5%B7%A5%E4%BD%9C%E6%B5%81)

分离模型工作流

## 在 Comfy Cloud 运行

直接在 Comfy Cloud 上运行分离模型工作流。

## 下载工作流

下载分离模型工作流用于本地使用。

### 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#%E5%88%86%E7%A6%BB%E6%A8%A1%E5%9E%8B%E4%B8%8B%E8%BD%BD)

分离模型下载

## acestep\_v1.5\_turbo.safetensors

扩散模型。

## qwen\_0.6b\_ace15.safetensors

文本编码器 (0.6B)。

## qwen\_1.7b\_ace15.safetensors

文本编码器 (1.7B)。

## ace\_1.5\_vae.safetensors

VAE 模型。

**分离模型存储位置**

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 diffusion_models/
│   │   └── acestep_v1.5_turbo.safetensors
│   ├── 📂 text_encoders/
│   │   ├── qwen_0.6b_ace15.safetensors
│   │   └── qwen_1.7b_ace15.safetensors
│   └── 📂 vae/
│       └── ace_1.5_vae.safetensors
```

## 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#ace-step-1-5-%E5%9C%A8-comfyui-%E4%B8%AD%E7%9A%84%E4%B8%BB%E8%A6%81%E7%89%B9%E6%80%A7)

ACE-Step 1.5 在 ComfyUI 中的主要特性

### 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#%E6%80%9D%E7%BB%B4%E9%93%BE%E8%A7%84%E5%88%92)

思维链规划

ACE-Step 1.5 模型通过思维链推理综合元数据、歌词和描述来指导扩散过程，从而产生更连贯的长篇作品。

### 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#%E6%B7%B7%E5%90%88-lm-+-dit-%E6%9E%B6%E6%9E%84)

混合 LM + DiT 架构

ACE-Step 1.5 结合了规划歌曲结构的语言模型和处理音频合成的扩散 Transformer (DiT)，全部在 ComfyUI 中原生运行。

## 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#%E5%8D%B3%E5%B0%86%E5%9C%A8-comfyui-%E4%B8%AD%E6%8E%A8%E5%87%BA)

即将在 ComfyUI 中推出

这些功能在 ACE-Step 1.5 中可用，但尚未在 ComfyUI 中支持：

- **翻唱 (Cover)**：将任何歌曲作为输入，配合新的提示词和歌词，模型将以完全不同的风格重新演绎曲目
- **重绘 (Repaint)**：选择一个片段，仅重新生成该部分，模型会将其拼接回去，同时保持其他部分不变

## 

[​](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1-5#ace-step-1-5-comfyui-%E7%9B%B8%E5%85%B3%E8%B5%84%E6%BA%90)

ACE-Step 1.5 ComfyUI 相关资源

- [项目主页](https://ace-step.github.io/)
- [Hugging Face 模型](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files)
- [GitHub 仓库](https://github.com/ace-step/ACE-Step)
- [博客文章](https://blog.comfy.org/p/ace-step-15-is-now-available-in-comfyui)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/audio/ace-step/ace-step-v1-5.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/audio/ace-step/ace-step-v1-5)

[ComfyUI ACE-Step 原生示例\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/audio/ace-step/ace-step-v1) [ComfyUI 预处理器工作流\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/utility/preprocessors)

⌘I