# Source: https://docs.comfy.org/zh/development/api-development/getting-an-api-key

API Key 是访问 Comfy Platform 服务的凭证，可用于：

- [Cloud API](https://docs.comfy.org/zh/development/cloud/overview) — 以编程方式调用 Comfy Cloud 端点
- [Partner Node API 集成](https://docs.comfy.org/zh/development/comfyui-server/api-key-integration) — 在本地工作流中使用付费 API 节点
- [MCP 连接](https://docs.comfy.org/zh/agent-tools) — 通过 MCP 连接 Comfy
- [本地登录 ComfyUI](https://docs.comfy.org/zh/interface/user#logging-in-with-an-api-key) — 使用 API Key 替代邮箱登录

## 

[​](https://docs.comfy.org/zh/development/api-development/getting-an-api-key#%E5%88%9B%E5%BB%BA-api-key)

创建 API Key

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

## 

[​](https://docs.comfy.org/zh/development/api-development/getting-an-api-key#%E7%AE%A1%E7%90%86%E4%BD%A0%E7%9A%84-api-key)

管理你的 API Key

登录后你可以在 [platform.comfy.org](https://platform.comfy.org) 查看和管理所有 API Key。

- **查看已有 Key**：查看每个 Key 的名称和创建日期
- **删除 Key**：如果 Key 泄露或不再需要，立即删除
- **创建多个 Key**：可以为不同应用创建多个 API Key

API Key 仅在创建时显示一次，请立即保存到安全位置。如果丢失了 Key，请删除并重新创建。

## 

[​](https://docs.comfy.org/zh/development/api-development/getting-an-api-key#%E4%BD%BF%E7%94%A8%E4%BD%A0%E7%9A%84-api-key)

使用你的 API Key

获取 API Key 后，你可以：

1. **本地登录 ComfyUI** — 进入 **设置 → 用户**，选择 “Comfy API Key” 登录
2. **调用 Partner Node API** — 在发送工作流时，在 `extra_data.api_key_comfy_org` 中包含 Key
3. **使用 Cloud API** — 在 Cloud API 请求头中包含 Key

出于安全考虑，请勿分享你的 API Key 或将其提交到版本控制。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/development/api-development/getting-an-api-key.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/development/api-development/getting-an-api-key)

[工作流 API 格式\\ \\ 上一页](https://docs.comfy.org/zh/development/api-development/workflow-api-format) [入门\\ \\ 下一页](https://docs.comfy.org/zh/comfy-cli/getting-started)

⌘I