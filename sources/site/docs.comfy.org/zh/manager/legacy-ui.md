# Source: https://docs.comfy.org/zh/manager/legacy-ui

## 

[​](https://docs.comfy.org/zh/manager/legacy-ui#comfyui-%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9%E7%AE%A1%E7%90%86)

ComfyUI 自定义节点管理

了解如果通过 Manager 安装管理自定义节点

### 

[​](https://docs.comfy.org/zh/manager/legacy-ui#%E5%AE%89%E8%A3%85%E8%8A%82%E7%82%B9)

安装节点

1

点击 ComfyUI 界面的 Manager 按钮

点击主菜单（顶部栏）上的 **Manager** 按钮。![Manager 按钮](https://mintcdn.com/dripart/H4QqpI0-Odea2uWk/images/manager/manager_button.jpg?fit=max&auto=format&n=H4QqpI0-Odea2uWk&q=85&s=e93af1b2171591cc6713a5dabdb4ea6a)

2

选择安装节点

![管理器入口](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_entry.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=a278016fa7a36ed7ea6d2911c98fa0cc)

3

浏览或搜索您要安装的节点

![管理器入口](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_list.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=4dd474636f9f44bc951ee7acb69055d9)

4

点击 \*\*Install\*\* 进行节点安装

![节点安装对话框](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_install_node.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=b70fd2859daa7effb3f82dc29565c0cc)

1. 如果有 **latest(最新版)** 的情况下首选最新版
2. 点击 **Select** 进行节点安装

- 带有数字的版本号为作者发布到 [registry](https://registry.comfy.org/) 的版本，相当于稳定发布版
- nightly 为作者更新到 github 的最新版本，相当于开发版，通常未经安全扫描，存在不稳定因素

ComfyUI 默认的安全设置并不允许直接安装 **nightly** 版本，你可以参考 [安全策略](https://docs.comfy.org/zh/manager/troubleshooting#%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5) 了解

5

等待依赖安装完成后重启ComfyUI

点击安装后 Manager 会自动完成依赖的安装，并会在安装完成后提示你重启 ComfyUI![安装完成后重启ComfyUI并刷新浏览器](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-manager-7.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=0d0a41967984241d0cd9f91718142abc)![安装完成后重启ComfyUI并刷新浏览器](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-manager-8.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=4fabdae56e5d3dc110b9bc69a0dc78f8)

6

检查插件是否安装成功

重启后在 ComfyUI Manager 中检查对应的插件是否安装成功, 是否出现`import failed`的错误提示![安装完成后重启ComfyUI并刷新浏览器](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-manager-9.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=c1d9fa38bbfe862ae661177e2948599c)

### 

[​](https://docs.comfy.org/zh/manager/legacy-ui#%E5%AE%89%E8%A3%85%E7%BC%BA%E5%A4%B1%E8%8A%82%E7%82%B9)

安装缺失节点

当加载工作流时，节点缺失是常见的一种情况，通常节点缺失存在两种情况

1. 核心节点缺失： ComfyUI 版本不是最新版本，请参考 [更新ComfyUI](https://docs.comfy.org/zh/installation/update_comfyui) 更新ComfyUI
2. 自定义节点缺失： 第三方的自定义节点缺失，可以参考文本指南进行安装

当安装完成 ComfyUI-Manager 之后，对于导入的工作流如果存在自定义节点缺失，将会提醒对应缺失节点信息 ![节点缺失提示](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_missing_nodes-1.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=276f807577062ba0cd5017a20d2f1e69)

1. 点击 **打开管理器（Open Manager）** 激活对应选项

![节点缺失提示](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_missing_nodes-2.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=4913285ef58667257877dbc51f308334) 2\. 在 Manager 菜单点击 **Install Missing Custom Nodes** 进入缺失节点列表界面 ![节点缺失提示](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_missing_nodes-3.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=6b95d711cbbb211de0d9025b4fe75eba) 3\. 在对应节点列表查看对应的节点并安装

如果你发现缺失节点列表找不到对应的节点，通常有几种情况

1. 对应节点作者没有将自定义节点提交注册到 [registry](https://docs.comfy.org/zh/registry/overview)
2. 对应节点不是开源节点，可能是某些作者或者限定平台的限定节点
3. 原始作者版本变更删除了对应节点

### 

[​](https://docs.comfy.org/zh/manager/legacy-ui#%E6%9B%B4%E6%96%B0%E8%8A%82%E7%82%B9)

更新节点

![节点版本](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_node_version.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=cd663ba4db2aa4477a2784935317b8e8)

1. 切换筛选器（filter）到 **update** 筛选器，即可筛选出当前节点列表中可更新的节点
2. 点击 **Update** 按钮进行节点更新

### 

[​](https://docs.comfy.org/zh/manager/legacy-ui#%E5%88%A0%E9%99%A4%E8%8A%82%E7%82%B9)

删除节点

![删除节点](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_remove_nodes.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=5bbc0ba5314820111faa0d366cedeafc)

1. 在节点列表选择 “已安装（installed）” 筛选器，即可筛选出当前节点列表中已安装的节点
2. 点击对应节点右键选择 **Uninstall** 进行节点卸载

> 删除对应节点，并不会移除对应的依赖安装

其它安装 插件方法请参看下面的文章

## 安装自定义节点

了解如何手动安装自定义节点

## 

[​](https://docs.comfy.org/zh/manager/legacy-ui#%E5%BF%AB%E7%85%A7%E7%AE%A1%E7%90%86%E5%99%A8)

快照管理器

快照保存您当前的安装状态，允许您恢复到之前的状态。 ![快照管理器](https://raw.githubusercontent.com/ltdrdata/ComfyUI-extension-tutorials/Main/ComfyUI-Manager/images/snapshot.jpg) 当您按下 **Save snapshot** 或使用 **Update All** 时，快照会自动保存。快照文件存储在：`<USER_DIRECTORY>/default/ComfyUI-Manager/snapshots` 要恢复：打开快照管理器，选择一个快照，然后按 **Restore**。

恢复在下次 ComfyUI 启动时生效。对于不由 Git 管理的自定义节点，快照支持不完整。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/manager/legacy-ui.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/manager/legacy-ui)

[ComfyUI Manager 自定义节点（新版 UI）管理\\ \\ 上一页](https://docs.comfy.org/zh/manager/pack-management) [ComfyUI Manager 配置配置\\ \\ 下一页](https://docs.comfy.org/zh/manager/configuration)

⌘I