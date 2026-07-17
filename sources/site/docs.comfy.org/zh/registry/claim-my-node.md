# Source: https://docs.comfy.org/zh/registry/claim-my-node

## 

[​](https://docs.comfy.org/zh/registry/claim-my-node#%E6%A6%82%E8%A7%88)

概览

**认领我的节点**功能允许开发者在 Comfy Registry 中认领自定义节点的所有权。该系统确保只有合法的作者才能管理和更新其发布的节点，为社区提供安全性和问责制。

## 

[​](https://docs.comfy.org/zh/registry/claim-my-node#%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%AA%E8%AE%A4%E9%A2%86%E7%9A%84%E8%8A%82%E7%82%B9%EF%BC%9F)

什么是未认领的节点？

随着我们从 ComfyUI Manager 迁移到具有新标准的 Comfy Registry，许多之前在 ComfyUI Manager 传统系统中列出的自定义节点现在在 Registry 中显示为”未认领”。这些节点包括：

- 最初在 ComfyUI Manager 传统系统中发布的节点
- 已迁移到 Comfy Registry 以符合最新标准的节点
- 等待其原始作者认领所有权的节点

我们为开发者提供了一种简单的方式来认领这些迁移的节点，确保从传统系统平滑过渡到新的 Registry 标准，同时保持适当的所有权和控制。

## 

[​](https://docs.comfy.org/zh/registry/claim-my-node#%E5%85%A5%E9%97%A8%E6%8C%87%E5%8D%97)

入门指南

要认领您的节点：

1. **导航到您的未认领节点页面**：访问您的未认领节点页面，点击”认领我的节点！“按钮。
2. **创建发布者（如果您还没有的话）**：
 - 如果您还没有创建发布者，系统会提示您创建一个。认领节点和有效管理节点需要发布者身份。
3. **选择发布者**：选择您想要用来认领节点的发布者。此步骤将重定向您到在选定发布者下的认领页面。

![选择发布者 - 浅色模式](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/registry/claim-my-node/choose-a-publisher.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=d39535c83d234287192d81e822a3e57b) ![选择发布者 - 深色模式](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/registry/claim-my-node/choose-a-publisher.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=d39535c83d234287192d81e822a3e57b) 要在选定的发布者下认领节点，请按照以下步骤操作：

1. **查看节点信息：**
 - 检查节点详细信息，包括屏幕上显示的名称、仓库链接和发布者状态。

![认领节点流程第一步 - 浅色模式](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/registry/claim-my-node/claim-a-sample-custom-node-under-my-publisher-stage-1.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=fe25ebbfe7db2c36b1166841e64adddb) ![认领节点流程第一步 - 深色模式](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/registry/claim-my-node/claim-a-sample-custom-node-under-my-publisher-stage-1.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=fe25ebbfe7db2c36b1166841e64adddb)

2. **GitHub 身份验证：**
 - 点击”使用 GitHub 继续”按钮开始身份验证过程。确保您已登录到对该仓库具有管理员权限的正确 GitHub 账户。
3. **验证管理员访问权限：**
 - 登录后，系统将验证您是否对指定的 GitHub 仓库具有管理员权限。此步骤对于确保您具有必要的权限至关重要。
4. **认领节点：**
 - 如果验证成功，点击”认领”来认领节点。发布者状态将发生变化，表示所有权。
5. **完成！：**
 - 成功认领节点后，您可以作为合法所有者继续进行[发布](https://docs.comfy.org/zh/registry/publishing)和管理您的节点。

## 

[​](https://docs.comfy.org/zh/registry/claim-my-node#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

常见问题

谁可以认领节点？

任何 GitHub 用户都可以提交认领请求，但认领会根据原始节点仓库和作者信息进行验证。

认领过程需要多长时间？

一旦验证了对仓库的 GitHub 管理员权限，认领就会自动批准。这在提交认领时立即发生。

我的认领被批准后会发生什么？

一旦获得批准，您将完全控制节点的管理，包括发布版本、更新元数据、弃用和策略设置。

我可以认领不是我创建的节点吗？

不可以，认领会根据 GitHub 仓库管理员权限自动验证。只有对原始仓库具有管理员访问权限的用户才能成功认领节点。

如果我的认领被拒绝怎么办？

认领基于 GitHub 管理员权限自动处理。如果您对仓库没有管理员访问权限，认领将自动被拒绝。如果您认为自己应该拥有所有权权利，请联系仓库所有者请求管理员访问权限。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/registry/claim-my-node.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/registry/claim-my-node)

[发布节点\\ \\ 上一页](https://docs.comfy.org/zh/registry/publishing) [标准\\ \\ 下一页](https://docs.comfy.org/zh/registry/standards)

Ctrl+I