# Source: https://docs.comfy.org/zh/cloud/import-models

这是 **Comfy Cloud** 云端功能，仅在云端版本中可用，本地版本不支持此功能。了解更多关于 Comfy Cloud 的信息，请参阅 [Comfy Cloud](https://docs.comfy.org/zh/get_started/cloud)。

## 

[​](https://docs.comfy.org/zh/cloud/import-models#%E6%A6%82%E8%BF%B0)

概述

Comfy Cloud 允许你直接从 Civitai 和 Hugging Face 导入模型。此功能仅对 **Creator** 及以上订阅用户开放。

## 

[​](https://docs.comfy.org/zh/cloud/import-models#%E8%A6%81%E6%B1%82)

要求

- **订阅等级**: Creator 或更高
- **支持来源**: Civitai 和 Hugging Face

## 

[​](https://docs.comfy.org/zh/cloud/import-models#%E5%A6%82%E4%BD%95%E5%AF%BC%E5%85%A5%E6%A8%A1%E5%9E%8B)

如何导入模型

### 

[​](https://docs.comfy.org/zh/cloud/import-models#1-%E5%AF%BC%E5%85%A5%E5%8A%9F%E8%83%BD%E5%85%A5%E5%8F%A3)

1\. 导入功能入口

![Import](https://mintcdn.com/dripart/-QDp41xfxDglkAeZ/images/cloud/import_model/import_model.png?fit=max&auto=format&n=-QDp41xfxDglkAeZ&q=85&s=0621b50c1cc510ddcdd5bb69f96625b7)

1. 点击左侧边栏的 **Models** 按钮打开模型库。
2. 在模型库弹窗中，点击 **Import** 按钮。

### 

[​](https://docs.comfy.org/zh/cloud/import-models#2-%E7%B2%98%E8%B4%B4%E9%93%BE%E6%8E%A5)

2\. 粘贴链接

1. 粘贴你从 huggingface 或者 civitai 上获取的模型链接 ![Import Modal](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-1.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=077d3bf113f8139db1ce9f94e3c42202)
2. 如果链接有效，则你可以看到对应的通过标识，并可以点击 `Continue` 按钮进行下一步 ![Import Modal](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-2.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=3b35abf880dc14c6d0186e1e6a104f92)
3. 选择导入的模型类型和对应的文件夹 ![Import Modal](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-3.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=10c28ec6293b6d2658d2899ebbae072f)
4. 等待模型下载完成 ![Import Modal](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/import_model_modal-4.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=d80d9bb488937b1b2493dfc4929b7a17)
5. 下载完成后即可在模型库中找到对应的模型

## 

[​](https://docs.comfy.org/zh/cloud/import-models#%E5%A6%82%E4%BD%95%E6%9F%A5%E7%9C%8B%E5%B7%B2%E5%AF%BC%E5%85%A5%E7%9A%84%E6%A8%A1%E5%9E%8B)

如何查看已导入的模型

在模型库中，在下拉筛选中，选择 “My Models” 即可筛选出你导入的模型 ![Imported Models](https://mintcdn.com/dripart/506FEUHoNW04mqdV/images/cloud/import_model/imported_model.png?fit=max&auto=format&n=506FEUHoNW04mqdV&q=85&s=9e0b5c5f1a200c7337f94aa67d7ffd36)

## 

[​](https://docs.comfy.org/zh/cloud/import-models#%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E5%AF%BC%E5%85%A5%E6%A8%A1%E5%9E%8B%E9%93%BE%E6%8E%A5)

如何获取导入模型链接

### 

[​](https://docs.comfy.org/zh/cloud/import-models#1-%E4%BB%8E-civitai-%E8%8E%B7%E5%8F%96%E9%93%BE%E6%8E%A5)

1\. 从 Civitai 获取链接

1. 前往 [Civitai](https://civitai.com/) 找到你想导入的模型。
2. 使用鼠标右键点击下载按钮，选择”复制链接地址”，即可获取对应的模型下载链接

![Copy Civitai Link](https://mintcdn.com/dripart/-QDp41xfxDglkAeZ/images/cloud/import_model/copy_civitai_link.png?fit=max&auto=format&n=-QDp41xfxDglkAeZ&q=85&s=48e3791d2dda7a9df235b1b4e73b0942)

### 

[​](https://docs.comfy.org/zh/cloud/import-models#2-%E4%BB%8E-hugging-face-%E8%8E%B7%E5%8F%96%E9%93%BE%E6%8E%A5)

2\. 从 Hugging Face 获取链接

1. 前往 [Hugging Face](https://huggingface.co/) 找到你想导入的模型仓库。
2. 进入模型文件页面通常受支持的格式是 “.safetensor”, “.sft” 的模型，你可以节点具体的模型名称进入对应详情页面

![Copy Huggingface model link](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/copy_huggingface_link-1.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=786214df669fd53613b295e6bd6e8cef)

3. 在详情页面点击 `Copy Download Link` 按钮即可获取到模型下载链接

![Copy Huggingface model link](https://mintcdn.com/dripart/04-EVgSb3UFO1T4M/images/cloud/import_model/copy_huggingface_link-2.png?fit=max&auto=format&n=04-EVgSb3UFO1T4M&q=85&s=4681f3e56576eb36ad4e26287bebc65b)

## 

[​](https://docs.comfy.org/zh/cloud/import-models#%E5%AF%BC%E5%85%A5%E7%A7%81%E6%9C%89%E6%A8%A1%E5%9E%8B)

导入私有模型

如果你想从 Hugging Face 或 Civitai 导入私有模型，需要先配置你的 API 密钥。

### 

[​](https://docs.comfy.org/zh/cloud/import-models#1-%E7%94%9F%E6%88%90-api-%E5%AF%86%E9%92%A5)

1\. 生成 API 密钥

首先，你需要从对应平台生成 API 密钥：

- Civitai

- Hugging Face

1. 登录 Civitai 后访问 [https://civitai.com/user/account](https://civitai.com/user/account)。
2. 在账户设置中生成 API 密钥。 ![Civitai API Key](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/civitai_key-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=50e93b8937fe90a70f7aec140db65d30)

1. 访问 [https://huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)。
2. 生成你的 API token。 ![Hugging Face API Key](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/huggingface_key-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=32729b7a20a9ebe16d546c4836b92b49)
3. 确保你的 token 具有对应私有模型仓库的读取权限。 ![Hugging Face Token 权限](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/huggingface_key-2.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=2ae808aa8052e3cc98e8d91b5fde551c)

### 

[​](https://docs.comfy.org/zh/cloud/import-models#2-%E4%BF%9D%E5%AD%98-api-%E5%AF%86%E9%92%A5)

2\. 保存 API 密钥

1. 前往 [Comfy Cloud 设置](https://cloud.comfy.org)，进入 **Secrets** 部分。

![Settings Secrets](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=15ea8a8aeeb50da9bedc00429c9c05b1)

2. 点击添加你的 API 密钥（密钥名称可以自由命名）：

![添加 Secret Key](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-2.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=b87a3c87203a4e3929ae41295281a823)

3. 确保你的 API 密钥具有访问你想导入的私有模型的权限。

### 

[​](https://docs.comfy.org/zh/cloud/import-models#3-%E5%AF%BC%E5%85%A5%E7%A7%81%E6%9C%89%E6%A8%A1%E5%9E%8B)

3\. 导入私有模型

配置好 API 密钥后，你可以使用与公开模型相同的流程导入私有模型：

1. 从 Hugging Face 或 Civitai 获取模型链接。
2. 在导入弹窗中粘贴链接。
3. 系统会自动使用你保存的 API 密钥来访问私有模型。

请确保你的 API 密钥具有访问特定私有模型所需的权限。

## 

[​](https://docs.comfy.org/zh/cloud/import-models#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

常见问题

上传的模型有什么限制？

有。仅支持 **safetensor** 文件格式。文件大小基本没有限制（最大 100GB）。

我上传的模型是私有的还是公开的？

你导入的模型是**私有的**。只有你自己可以在模型库中看到这些模型。

我可以从本地硬盘上传自定义模型吗？

目前，你需要先将模型上传到**公开的 Hugging Face 或 Civitai 仓库**，然后再从这些平台导入。

我可以上传分块的模型文件吗？

不可以。你需要先将分块的模型文件合并成一个文件后再导入。

这个功能包含在我当前的云订阅中吗？

此功能仅适用于 **Creator** 和 **Pro** 订阅计划。

这个功能在桌面版或便携版 Comfy 上可用吗？

不可以。这是**仅限云端**的功能。

我可以删除已上传的模型吗？

可以。你可以删除自己导入的模型。请注意，Comfy 内部团队上传的模型无法删除。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/cloud/import-models.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/cloud/import-models)

[分享工作流\\ \\ 上一页](https://docs.comfy.org/zh/cloud/share-workflow) [ComfyUI 文生图工作流\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/basic/text-to-image)

Ctrl+I