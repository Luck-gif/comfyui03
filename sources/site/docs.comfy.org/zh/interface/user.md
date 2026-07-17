# Source: https://docs.comfy.org/zh/interface/user

本页面中描述的设置项位于 **ComfyUI 软件内的设置菜单**中。你可以通过点击 **设置**（齿轮图标）或使用 `Ctrl + ,` 快捷键打开设置面板，然后选择对应的分类来查看和配置这些选项。

使用 `Partner Nodes` 节点需要消耗积分，所以我们的账号系统提供了积分管理和认证支持，让用户能够便捷地访问前沿闭源模型的 API。 当前我们支持以下几种登录方式：

- 邮箱登录
- Google 登录
- Github 登录
- API Key 登录(非白名单网站授权使用)

登录要求相关及说明，我们在本篇文档中会进行对应说明

## 

[​](https://docs.comfy.org/zh/interface/user#comfyui-%E7%89%88%E6%9C%AC%E8%A6%81%E6%B1%82)

ComfyUI 版本要求

你可能至少需要使用 [ComfyUI v0.3.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.3.30) 版本才能使用账号系统,确保对应前端版本至少为`1.17.11`,有时候前端可能会安装失败而导致回滚到旧版本，所以请在`设置` -> `关于` 查看前端版本是否大于`1.17.11` 在部分地区可能会因为网络限制无法正常访问登录 API 导致登录超时或者失败， 在登录前请**确保你的网络环境不会被限制对应 API 的访问**，保证能够正常访问 Google 或者 Github 等网站。

由于我们仍在快速迭代更新，所以相关功能可能会有变动，如果没有特殊情况，请尽量更新到最新版本以获取相关功能支持。

## 

[​](https://docs.comfy.org/zh/interface/user#%E7%BD%91%E7%BB%9C%E8%A6%81%E6%B1%82)

网络要求

要使用API，你必须处于安全的网络环境中：

- 允许从`127.0.0.1`或`localhost`访问。
- 不支持使用`--listen`参数通过局域网访问API节点。
- 在未启用 SSL 证书即非 `https` 开头的站点你可能无法成功登录
- 你可能无法在不在我们白名单的站点中登录（可以通过 API Key 登录）
- 确保你能够正常连接我们的服务（在某些地区可能需要代理来访问）。

## 

[​](https://docs.comfy.org/zh/interface/user#%E5%A6%82%E4%BD%95%E8%BF%9B%E8%A1%8C%E7%99%BB%E5%BD%95)

如何进行登录

在 `设置` -> `用户` 中进行登录： ![ComfyUI 用户界面](https://mintcdn.com/dripart/m_j0YaT73n4HzDG4/images/zh/interface/setting/user.jpg?fit=max&auto=format&n=m_j0YaT73n4HzDG4&q=85&s=156baae110c5223431a8692840481c27)

## 

[​](https://docs.comfy.org/zh/interface/user#%E7%99%BB%E5%BD%95%E6%96%B9%E5%BC%8F)

登录方式

![user-login](https://mintcdn.com/dripart/m_j0YaT73n4HzDG4/images/zh/interface/setting/user-login.jpg?fit=max&auto=format&n=m_j0YaT73n4HzDG4&q=85&s=488ac4c4d44ec739af66f07f08033bb7) 如果是首次登录，请首先创建一个账户。

[**使用 API Key 进行登录**\\ \\ 对于非白名单网站或局域网环境，你可以使用 API Key 登录。请查看账户登录文档中的详细指南。](https://docs.comfy.org/zh/account/login#%E4%BD%BF%E7%94%A8-api-key-%E8%BF%9B%E8%A1%8C%E7%99%BB%E5%BD%95)

## 

[​](https://docs.comfy.org/zh/interface/user#%E7%99%BB%E5%BD%95%E5%90%8E%E7%8A%B6%E6%80%81)

登录后状态

登录后在 CofmyUI 界面顶部菜单栏显示登录按钮，并可以通过该按钮打开对应的登录界面，并可以在设置菜单中退出对应的账号 ![user-logged](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/interface/setting/user-logged.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=b23d8df619e6a9bf132ebb2184a8f96c) ![menu-user-logged](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/zh/interface/setting/menu-user-logged.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=f1355762418eddba66d524ceee7dc234)

## 

[​](https://docs.comfy.org/zh/interface/user#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

常见问题

是否存在登录设备限制？

我们不会对登录设备进行限制，你可以在任何设备上登录你的账号，但是请注意，你的账号信息可能会被其他设备访问，所以请不要在公共设备上登录你的账号。

局域网内要如何登录？

目前局域网内仅支持通过 API Key 登录，如果你是通过局域网访问 ComfyUI 相关服务，请使用 API Key 来进行登录。

在一些网站为什么没法登录？

由于我们的登录服务设置了白名单，所以你可能在一些服务端上部署的 ComfyUI 无法正常登录，对于此类情况，你可以使用 API Key 登录来解决。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/interface/user.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/interface/user)

[ComfyUI 设置概览\\ \\ 上一页](https://docs.comfy.org/zh/interface/settings/overview) [积分管理\\ \\ 下一页](https://docs.comfy.org/zh/interface/credits)

Ctrl+I