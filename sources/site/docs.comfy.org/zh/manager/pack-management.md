# Source: https://docs.comfy.org/zh/manager/pack-management

如果你不是新版 UI 请参考 [切换新旧版UI](https://docs.comfy.org/zh/manager/install) 部分了解如何进行切换

你可以通过一下方式

## 

[​](https://docs.comfy.org/zh/manager/pack-management#%E6%96%B0%E7%89%88%E7%95%8C%E9%9D%A2%E8%AF%B4%E6%98%8E)

新版界面说明

![新版本 UI ](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_labeled.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=b169a5dbcb0607bf29e499278a901dc2)

1. **左侧筛选器**：筛选已安装、工作流中的节点、缺失节点、可更新节点等
2. **顶部搜索栏**：搜索节点包（Node Pack）或单个节点（Node），Filter 可切换搜索类型
3. **右侧详情面板**：点击节点后显示详情信息，包括介绍、启用状态、版本信息等。Description 标签页包含仓库信息，Nodes 标签页预览所有节点

## 

[​](https://docs.comfy.org/zh/manager/pack-management#%E8%8A%82%E7%82%B9%E7%AE%A1%E7%90%86)

节点管理

了解如何使用新版本 ComfyUI Manager 进行自定义节点的管理

### 

[​](https://docs.comfy.org/zh/manager/pack-management#%E6%90%9C%E7%B4%A2%E8%8A%82%E7%82%B9)

搜索节点

![筛选器](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_filter.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=39b734a9514bce3d14ec83ff053f2c99) 在 Manager 中支持单独搜索节点包和单个节点，如上图，通过切换筛选器（filter）可以切换搜索类型

- 节点包：一个完整的自定义节点包
- 单个节点： 搜索节点内的单个节点

### 

[​](https://docs.comfy.org/zh/manager/pack-management#%E5%AE%89%E8%A3%85%E8%8A%82%E7%82%B9)

安装节点

![安装节点](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_install_pack.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=7968ebd2eb538909882c4b2f2efdf83d)

1. 选中对应节点卡片
2. 在展开的节点信息点击 **安装（install）**
3. 或者在**版本（version）** 选择特定版本进行安装

### 

[​](https://docs.comfy.org/zh/manager/pack-management#%E6%9B%B4%E6%96%B0%E8%8A%82%E7%82%B9)

更新节点

在 **有可用更新** 筛选器下，可以筛选出当前节点列表中可更新的节点 ![更新节点](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_update_pack.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=439f256ae789bbfee69e81ff0a87dfb9)

1. 对应可更新节点会显示一个可更新的箭头标志
2. 在 **version** 选择特定版本
3. 选择版本后点击 **Update** 按钮进行更新

### 

[​](https://docs.comfy.org/zh/manager/pack-management#%E6%9F%A5%E6%89%BE%E7%BC%BA%E5%A4%B1%E8%8A%82%E7%82%B9)

查找缺失节点

![查找缺失节点](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_missing_packs_prompt.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=48daeed1ac09b0f725dc311be5c60871) 如果你的 ComfyUI Manager 正确安装，那么在加载工作流出现节点缺失的时候则会出现弹窗提示安装缺失节点信息

1. 你可选择 **安装全部（Install All）** 一次性安装全部节点
2. 也可以选择 **打开管理器（Open Manager）** 打开管理器后浏览详情后进行安装

![查找缺失节点](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_missing_pack.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=c800b0999e45d8f3f45ceead054a9dbc) 如果想要查找工作流缺失节点，则选中对应节点后，在预览界面点击\*\*查找缺失节点（Missing）\*\*按钮即可进行查找缺失节点

### 

[​](https://docs.comfy.org/zh/manager/pack-management#%E5%8D%B8%E8%BD%BD%E8%8A%82%E7%82%B9)

卸载节点

![卸载节点](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_uninstall_pack.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=f40ab0c5454f6646566c887db41d2559) 如果想要卸载已安装的节点，则选中对应节点后，在预览界面点击\*\*卸载（Uninstall）\*\*按钮即可进行卸载

## 

[​](https://docs.comfy.org/zh/manager/pack-management#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

常见问题

1. 为什搜索不到我需要的节点？ 目前新版 Manager 仅支持从 [registry](https://docs.comfy.org/zh/registry/overview) 上安装节点，如果你的节点未在 registry 注册请先在 Manager 进行注册
2. 为什么找不到通过 git 安装的选项了？ 考虑 ComfyUI 用户系统的安全性和稳定性，新版本 UI 不支持通过 git 安装节点，请参考 [手动安装自定义节点](https://docs.comfy.org/zh/installation/install_custom_node) 了解如何手动安装自定义节点

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/manager/pack-management.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/manager/pack-management)

[ComfyUI-Manager 安装\\ \\ 上一页](https://docs.comfy.org/zh/manager/install) [使用 ComfyUI-Manager 进行自定义节点管理（旧版 UI）\\ \\ 下一页](https://docs.comfy.org/zh/manager/legacy-ui)

⌘I