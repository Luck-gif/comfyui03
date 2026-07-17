# Source: https://docs.comfy.org/zh/account/login

您的 Comfy 账户可让您访问[合作节点](https://docs.comfy.org/zh/tutorials/partner-nodes/overview)和[云订阅](https://www.comfy.org/cloud)，使您能够在 ComfyUI 平台上使用高级功能和服务。

## 

[​](https://docs.comfy.org/zh/account/login#%E6%94%AF%E6%8C%81%E7%9A%84%E7%99%BB%E5%BD%95%E6%96%B9%E5%BC%8F)

支持的登录方式

ComfyUI 支持以下登录方式：

- **电子邮件**：使用您的电子邮件地址和密码登录
- **Google**：使用您的 Google 账户登录
- **GitHub**：使用您的 GitHub 账户登录

## 

[​](https://docs.comfy.org/zh/account/login#%E5%9C%A8-comfy-cloud-%E4%B8%8A%E7%99%BB%E5%BD%95)

在 Comfy Cloud 上登录

要在 Comfy Cloud 上访问您的 Comfy 账户以使用 ComfyUI：

1. 访问 [Comfy Cloud](https://www.comfy.org)
2. 点击**登录**或**登录**
3. 选择您的登录方式：
 - **电子邮件**：输入您的电子邮件地址和密码，然后点击**登录**
 - **Google**：点击 Google 登录按钮并进行身份验证
 - **GitHub**：点击 GitHub 登录按钮并进行身份验证

## 

[​](https://docs.comfy.org/zh/account/login#%E5%9C%A8%E6%9C%AC%E5%9C%B0%E7%99%BB%E5%BD%95)

在本地登录

如果您已在本地安装 ComfyUI：

1. 在本地计算机上打开 ComfyUI
2. 在界面中导航到**设置**
3. 进入**用户**部分（详见[用户设置](https://docs.comfy.org/zh/interface/user)）
4. 选择您的登录方式：
 - **电子邮件**：输入您的电子邮件地址和密码
 - **Google**：点击 Google 登录按钮并进行身份验证
 - **GitHub**：点击 GitHub 登录按钮并进行身份验证
 - **API 密钥**：用于非白名单部署的 API 密钥登录（见下文）

![用户设置界面](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/interface/setting/user.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=066170b38e0b9ead026029685e00fa65)

### 

[​](https://docs.comfy.org/zh/account/login#%E4%BD%BF%E7%94%A8-api-%E5%AF%86%E9%92%A5%E8%BF%9B%E8%A1%8C%E7%99%BB%E5%BD%95)

使用 API 密钥进行登录

由于目前并非所有 ComfyUI 的相关部署都是在我们的域名授权白名单中，所以在通过非白名单的网站登录时，在近期（2025-05-10）的更新中我们提供了 API 密钥登录，下面是使用 API 密钥登录的相关步骤：

- 已有 API 密钥

- 没有 API 密钥，先申请 API 密钥

1

在登录界面选择 Comfy API 密钥登录

在登录弹窗中选择 `Comfy API Key` 登录![选择 Comfy API 密钥登录](https://mintcdn.com/dripart/m_j0YaT73n4HzDG4/images/zh/interface/setting/user/user-login-api-1.jpg?fit=max&auto=format&n=m_j0YaT73n4HzDG4&q=85&s=5c9e09c007bb0a36d4c21970e4219460)

2

输入你的 API 密钥

![输入 API 密钥](https://mintcdn.com/dripart/m_j0YaT73n4HzDG4/images/zh/interface/setting/user/user-login-api-2.jpg?fit=max&auto=format&n=m_j0YaT73n4HzDG4&q=85&s=1dddae1715fe2618d963e6fd86ba5910)

1. 输入你的 API 密钥，并保存即可
2. 如果你没有 API 密钥，点击 `在这里获取` 链接跳转到 [https://platform.comfy.org/login](https://platform.comfy.org/login) 并登录获取。

3

登录成功

登录成功后你可以在设置菜单中看到对应的 API 密钥登录信息![已登录](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/interface/setting/user/user-api-logged.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=c5bac79e062f6b2225e2b10675559356)

请参考下列步骤进行 API 密钥的申请和获取：

1

访问 https://platform.comfy.org/login 并登录

请访问 [https://platform.comfy.org/login](https://platform.comfy.org/login) 并使用对应的账号进行登录![访问平台登录页面](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-1.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=c9516c73148a20ac2de9fcd5f56860c9)

2

在 API Keys 点击 \`+ New\` 创建 API Key

在 API Keys 点击 `+ New` 创建 API Key![创建 API Key](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-2.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=9e1f6dc2a5a28fbbe5074f4267dd8d14)

3

输入 API Key 名称

![输入 API Key 名称](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-3.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=112f28de30c52898bca15513706c70f2)

1. （必填）输入 API Key 名称，
2. 点击 `Generate` 创建

4

保存获取到的 API Key

![获取 API Key](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-4.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=223b5d1941d0d9a2f2644807b08a676f)

由于 API Key 仅在第一次创建时可见，所以请在创建后立即保存，后续无法查看，请妥善保存，请注意不要公开分享你的 API Key,如果对应的 Key 已经泄露，请及时删除并创建新的 API Key。

1

API 密钥管理

![API 密钥管理](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-5.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=5a6a40f226903d03ddd3111eb2eb5d24)对于不使用的 API 密钥，或者存在泄露风险的 API 密钥，你可以点击 `Delete` 进行删除，以免造成不必要的损失。

2

（可选）退出登录

![退出登录](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-6.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=26fdf19fe5e8eaac528d923786c123ae)如果你已经获取到了 API 密钥，并且是在公共的设备上登录的，请及时退出账号登录。

## 

[​](https://docs.comfy.org/zh/account/login#%E5%BF%98%E8%AE%B0%E5%AF%86%E7%A0%81)

忘记密码

如果您忘记了密码（针对电子邮件登录）：

1. 点击登录页面上的\*\*忘记密码？\*\*链接
2. 输入您注册的电子邮件地址
3. 检查您的电子邮件以获取密码重置说明
4. 点击邮件中的重置链接
5. 创建新密码
6. 使用新密码登录

## 

[​](https://docs.comfy.org/zh/account/login#%E7%99%BB%E5%BD%95%E9%97%AE%E9%A2%98%E6%95%85%E9%9A%9C%E6%8E%92%E9%99%A4)

登录问题故障排除

如果您在登录时遇到问题：

- 验证您的电子邮件地址是否正确
- 检查输入密码时是否启用了大写锁定
- 清除浏览器 Cookie 和缓存
- 尝试使用其他浏览器或无痕模式
- 确保您的账户电子邮件已验证
- 如果问题仍然存在，请联系[支持](https://docs.comfy.org/zh/support/contact-support)

## 

[​](https://docs.comfy.org/zh/account/login#%E5%AE%89%E5%85%A8%E6%8F%90%E7%A4%BA)

安全提示

为了保护您的账户安全：

- 使用强大且唯一的密码
- 不要分享您的登录凭据
- 使用共享设备时请注销
- 定期更新您的密码

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/account/login.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/account/login)

[创建 Comfy 账户\\ \\ 上一页](https://docs.comfy.org/zh/account/create-account) [删除您的 Comfy 账户\\ \\ 下一页](https://docs.comfy.org/zh/account/delete-account)

⌘I