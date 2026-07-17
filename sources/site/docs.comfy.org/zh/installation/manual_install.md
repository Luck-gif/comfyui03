# Source: https://docs.comfy.org/zh/installation/manual_install

对于 ComfyUI 的安装， 主要分为几个步骤

1. 创建一个虚拟环境(避免污染系统级 Python 环境)
2. 克隆 ComfyUI 代码仓库
3. 安装依赖
4. 启动 ComfyUI

你也可以参考 [ComfyUI CLI](https://docs.comfy.org/zh/comfy-cli/getting-started) 来安装 ComfyUI, 它是一个命令行工具，可以方便地安装 ComfyUI 并管理其依赖。

## 

[​](https://docs.comfy.org/zh/installation/manual_install#%EF%BC%88%E5%8F%AF%E9%80%89%EF%BC%89%E5%88%9B%E5%BB%BA%E8%99%9A%E6%8B%9F%E7%8E%AF%E5%A2%83)

（可选）创建虚拟环境

独立的虚拟环境是必要的，因为 ComfyUI 的依赖可能会与系统上的其他依赖冲突，也可以避免对系统级 Python 环境的污染。

[Install Miniconda](https://docs.anaconda.com/free/miniconda/index.html#latest-miniconda-installer-links). 这将帮助您安装 ComfyUI 所需的正确版本的 Python 和其他库。 使用 Conda 创建一个环境。

```
conda create -n comfyenv
conda activate comfyenv
```

## 

[​](https://docs.comfy.org/zh/installation/manual_install#%E5%85%8B%E9%9A%86%E4%BB%A3%E7%A0%81%E4%BB%93%E5%BA%93)

克隆代码仓库

你需要保证你的系统上已经安装了 [Git](https://git-scm.com/downloads), 首先你需要打开终端（命令行）,然后克隆代码仓库。

- Windows

- Linux

- MacOS

如果你还没有安装 Microsoft Visual C++ Redistributable，请在[这里安装](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

打开终端应用程序。

打开[终端应用程序](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac)。

```
git clone https://github.com/Comfy-Org/ComfyUI.git
```

## 

[​](https://docs.comfy.org/zh/installation/manual_install#%E5%AE%89%E8%A3%85gpu-%E5%8F%8A-comfyui-%E4%BE%9D%E8%B5%96)

安装GPU 及 ComfyUI 依赖

1

安装 GPU 依赖

安装 GPU 依赖Nvidia

```
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu130
```

或者，您可以安装 PyTorch 的 nightly 版本。安装 Nightly 版本

安装 Nightly 版本（可能存在一定风险）

```
pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu132
```
AMD

```
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm7.2
```

或者，您可以安装 PyTorch 的 nightly 版本（ROCm 7.2）。安装 Nightly 版本

安装 Nightly 版本（可能存在一定风险）

```
pip3 install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/rocm7.2
```
Mac ARM Silicon

```
conda install pytorch-nightly::pytorch torchvision torchaudio -c pytorch-nightly
```

2

安装 ComfyUI 依赖

```
cd ComfyUI
pip install -r requirements.txt
```

3

启动 ComfyUI

启动 ComfyUI

```
cd ComfyUI
python main.py
```

运行 `python main.py --help` 查看内置帮助，或参阅[启动参数参考](https://docs.comfy.org/zh/development/comfyui-server/startup-flags)获取完整命令行选项列表。

如需高级服务器配置（自定义端口、局域网访问、VRAM 模式等），请参阅[启动参数参考](https://docs.comfy.org/zh/development/comfyui-server/startup-flags)。

## 

[​](https://docs.comfy.org/zh/installation/manual_install#%E5%A6%82%E4%BD%95%E6%9B%B4%E6%96%B0-comfyui)

如何更新 ComfyUI

1

拉取最新代码

使用命令行进入 ComfyUI 的安装路径，然后拉取最新代码。

```
cd <安装路径>/ComfyUI
git pull
```

2

安装依赖

使用命令行进入 ComfyUI 的安装路径，然后安装依赖。

你需要确保当前的 Python 环境是 ComfyUI 的虚拟环境，否则依赖会安装到系统级 Python 环境，污染系统级 Python 环境。

```
    pip install -r requirements.txt
```

## 

[​](https://docs.comfy.org/zh/installation/manual_install#%E6%B7%BB%E5%8A%A0%E5%A4%96%E9%83%A8%E6%A8%A1%E5%9E%8B%E8%B7%AF%E5%BE%84)

添加外部模型路径

如果你想要在 `ComfyUI/models` 之外管理你的模型文件，可能出于以下原因:

- 你有多个 ComfyUI 实例，你想要让这些实例共享模型文件，从而减少磁盘占用
- 你有多个不同的类型的 GUI 程序，如：WebUI, 你想要他们共用模型文件
- 模型文件无法被识别或读取到

我们提供了通过 `extra_model_paths.yaml` 配置文件来添加额外模型搜索路径的方法。

### 

[​](https://docs.comfy.org/zh/installation/manual_install#%E4%B8%8D%E5%90%8C-comfyui-%E7%89%88%E6%9C%AC%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E4%BD%8D%E7%BD%AE)

不同 ComfyUI 版本配置文件位置

- Portable 及自部署

- Comfy Desktop

对于[便携版](https://docs.comfy.org/zh/installation/comfyui_portable_windows)和[手动安装](https://docs.comfy.org/zh/installation/manual_install)的 ComfyUI版本，你可以在 ComfyUI 的根目录下找到 `extra_model_paths.yaml.example` 的示例文件

```
ComfyUI/extra_model_paths.yaml.example
```

复制并重命名为 `extra_model_paths.yaml` 来使用, 并保持在 ComfyUI 的根目录下, 路径应该是 `ComfyUI/extra_model_paths.yaml`你也可以在 [这里](https://github.com/Comfy-Org/ComfyUI/blob/master/extra_model_paths.yaml.example) 找到配置示例文件

如果你使用的是 ComfyUI 桌面应用程序，你可以参考下图打开额外模型的配置文件：![Open Config File](https://mintcdn.com/dripart/-uf1LbfqYw9IrpmN/images/desktop/extra_model_paths.png?fit=max&auto=format&n=-uf1LbfqYw9IrpmN&q=85&s=ab6847ee991439be0c941a56ec9fe3bd)或者通过下面的位置打开：

- Windows

- macOS

```
C:\Users\YourUsername\AppData\Roaming\ComfyUI\extra_models_config.yaml
```

```
~/Library/Application Support/ComfyUI/extra_models_config.yaml
```

对应的配置文件不应该被改变

### 

[​](https://docs.comfy.org/zh/installation/manual_install#%E9%85%8D%E7%BD%AE%E7%A4%BA%E4%BE%8B)

配置示例

比如，你需要额外让 ComfyUI 识别的模型文件位于下面的文件夹:

```
📁 YOUR_PATH/
  ├── 📁models/
  |   ├── 📁 loras/
  |   │   └── xxxxx.safetensors
  |   ├── 📁 checkpoints/
  |   │   └── xxxxx.safetensors
  |   ├── 📁 vae/
  |   │   └── xxxxx.safetensors
  |   └── 📁 controlnet/
  |       └── xxxxx.safetensors
```

那么你可以进行如下的配置来让 ComfyUI 识别到你设备上的模型路径

```
my_custom_config:
    base_path: YOUR_PATH
    loras: models/loras/
    checkpoints: models/checkpoints/
    vae: models/vae/
    controlnet: models/controlnet/
```

或者使用

```
my_custom_config:
    base_path: YOUR_PATH/models/
    loras: loras
    checkpoints: checkpoints
    vae: vae
    controlnet: controlnet
```

对于桌面版，请在原有配置路径下新增配置，而不覆盖掉安装过程中自动生成的路径配置，请在修改前备份对应的文件，这样在你配置错误时可以及时恢复

或者你也可以参考默认的 [extra\_model\_paths.yaml.example](https://github.com/Comfy-Org/ComfyUI/blob/master/extra_model_paths.yaml.example) 来配置，保存之后， 需要 **重启 ComfyUI** 才能生效。 下面是完整的原始的配置配置示例:

```
#Rename this to extra_model_paths.yaml and ComfyUI will load it


#config for a1111 ui
#all you have to do is change the base_path to where yours is installed
a111:
    base_path: path/to/stable-diffusion-webui/

    checkpoints: models/Stable-diffusion
    configs: models/Stable-diffusion
    vae: models/VAE
    loras: |
         models/Lora
         models/LyCORIS
    upscale_models: |
                  models/ESRGAN
                  models/RealESRGAN
                  models/SwinIR
    embeddings: embeddings
    hypernetworks: models/hypernetworks
    controlnet: models/ControlNet

#config for comfyui
#your base path should be either an existing comfy install or a central folder where you store all of your models, loras, etc.

#comfyui:
#     base_path: path/to/comfyui/
#     # You can use is_default to mark that these folders should be listed first, and used as the default dirs for eg downloads
#     #is_default: true
#     checkpoints: models/checkpoints/
#     clip: models/clip/
#     clip_vision: models/clip_vision/
#     configs: models/configs/
#     controlnet: models/controlnet/
#     diffusion_models: |
#                  models/diffusion_models
#                  models/unet
#     embeddings: models/embeddings/
#     loras: models/loras/
#     upscale_models: models/upscale_models/
#     vae: models/vae/

#other_ui:
#    base_path: path/to/ui
#    checkpoints: models/checkpoints
#    gligen: models/gligen
#    custom_nodes: path/custom_nodes
```

### 

[​](https://docs.comfy.org/zh/installation/manual_install#%E6%B7%BB%E5%8A%A0%E9%A2%9D%E5%A4%96%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9%E8%B7%AF%E5%BE%84)

添加额外自定义节点路径

除了添加外部模型之外，你同样可以添加不在 ComfyUI 默认路径下的自定义节点路径

请注意，这并不会改变自定义节点的默认安装路径，只是在启动 ComfyUI 时会增加额外的路径搜索，你仍旧需要在对应的环境中完成自定义节点的依赖的安装，来保证其运行环境的完整性。

下面是一个简单的配置示例（Mac 系统），请根据你的实际情况进行修改，并新增到对应的配置文件中，保存后需要 **重启 ComfyUI** 才能生效:

```
my_custom_nodes:
  custom_nodes: /Users/your_username/Documents/extra_custom_nodes
```

## 

[​](https://docs.comfy.org/zh/installation/manual_install#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

常见问题

**Docker：** ComfyUI 不提供官方 Docker 镜像。若需在容器中运行，请自行在 [Docker Hub](https://hub.docker.com) 搜索社区维护的镜像，但**这些均非 ComfyUI 官方镜像**，也不受 ComfyUI 团队支持，请自行评估风险后使用。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/installation/manual_install.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/installation/manual_install)

[便携版(Windows)\\ \\ 上一页](https://docs.comfy.org/zh/installation/comfyui_portable_windows) [如何更新 ComfyUI\\ \\ 下一页](https://docs.comfy.org/zh/installation/update_comfyui)

⌘I