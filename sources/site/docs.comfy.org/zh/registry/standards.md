# Source: https://docs.comfy.org/zh/registry/standards

## 

[​](https://docs.comfy.org/zh/registry/standards#%E5%9F%BA%E6%9C%AC%E6%A0%87%E5%87%86)

基本标准

### 

[​](https://docs.comfy.org/zh/registry/standards#1-%E7%A4%BE%E5%8C%BA%E4%BB%B7%E5%80%BC)

1\. 社区价值

自定义节点必须为 ComfyUI 社区提供有价值的功能 避免：

- 过度自我宣传
- 冒充或误导行为
- 恶意行为
- 自我宣传仅允许在指定的设置菜单部分内
- 顶部和侧边菜单应仅包含实用功能

### 

[​](https://docs.comfy.org/zh/registry/standards#2-%E8%8A%82%E7%82%B9%E5%85%BC%E5%AE%B9%E6%80%A7)

2\. 节点兼容性

不要干扰其他自定义节点的操作（安装、更新、删除）

- 对于其他自定义节点的依赖：
 - 使用依赖功能时显示清晰的警告
 - 提供展示所需节点的示例工作流

### 

[​](https://docs.comfy.org/zh/registry/standards#3-%E6%B3%95%E5%BE%8B%E5%90%88%E8%A7%84%E6%80%A7)

3\. 法律合规性

必须遵守所有适用的法律和法规

### 

[​](https://docs.comfy.org/zh/registry/standards#5-%E8%B4%A8%E9%87%8F%E8%A6%81%E6%B1%82)

5\. 质量要求

节点必须功能完整、文档完善且积极维护。

### 

[​](https://docs.comfy.org/zh/registry/standards#6-%E5%88%86%E5%8F%89%E6%8C%87%E5%8D%97)

6\. 分叉指南

分叉的节点必须：

- 与原始节点名称有明显区别
- 在功能或代码上提供显著差异

以下是发布自定义节点到注册表必须满足的标准。

## 

[​](https://docs.comfy.org/zh/registry/standards#%E5%AE%89%E5%85%A8%E6%A0%87%E5%87%86)

安全标准

自定义节点应该是安全的。我们将开始与违反这些标准的自定义节点合作进行重写。如果有一些应该由核心暴露的主要功能，请在 [rfcs 仓库](https://github.com/comfy-org/rfcs) 中提出请求。

### 

[​](https://docs.comfy.org/zh/registry/standards#eval/exec-%E8%B0%83%E7%94%A8)

eval/exec 调用

#### 

[​](https://docs.comfy.org/zh/registry/standards#%E6%94%BF%E7%AD%96)

政策

由于安全考虑，禁止在自定义节点中使用 `eval` 和 `exec` 函数。

#### 

[​](https://docs.comfy.org/zh/registry/standards#%E5%8E%9F%E5%9B%A0)

原因

这些函数可以启用任意代码执行，在处理用户输入时创建潜在的远程代码执行（RCE）漏洞。包含将用户输入传递给 `eval` 或 `exec` 的节点的工作流可能被利用进行各种网络攻击，包括：

- 键盘记录
- 勒索软件
- 其他恶意代码执行

### 

[​](https://docs.comfy.org/zh/registry/standards#%E7%94%A8%E4%BA%8E-pip-install-%E7%9A%84-subprocess)

用于 pip install 的 subprocess

#### 

[​](https://docs.comfy.org/zh/registry/standards#%E6%94%BF%E7%AD%96-2)

政策

不允许通过 subprocess 调用进行运行时包安装。

#### 

[​](https://docs.comfy.org/zh/registry/standards#%E5%8E%9F%E5%9B%A0-2)

原因

- ComfyUI manager 将与 ComfyUI 一起发布，并允许用户安装依赖项
- 集中式依赖管理提高了安全性和用户体验
- 有助于防止潜在的供应链攻击
- 消除了多次重新加载 ComfyUI 的需要

### 

[​](https://docs.comfy.org/zh/registry/standards#%E4%BB%A3%E7%A0%81%E6%B7%B7%E6%B7%86)

代码混淆

#### 

[​](https://docs.comfy.org/zh/registry/standards#%E6%94%BF%E7%AD%96-3)

政策

禁止在自定义节点中进行代码混淆。

#### 

[​](https://docs.comfy.org/zh/registry/standards#%E5%8E%9F%E5%9B%A0-3)

原因

混淆的代码：

- 无法审查，很可能具有恶意性

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/registry/standards.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/registry/standards)

[认领我的节点\\ \\ 上一页](https://docs.comfy.org/zh/registry/claim-my-node) [自定义节点 CI/CD\\ \\ 下一页](https://docs.comfy.org/zh/registry/cicd)

⌘I