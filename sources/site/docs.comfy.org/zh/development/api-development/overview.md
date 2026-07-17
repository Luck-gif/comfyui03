# Source: https://docs.comfy.org/zh/development/api-development/overview

ComfyUI 提供多种 API 选项，取决于你希望在哪里运行工作流以及你想管理多少基础设施。本页帮助你选择合适的方式。

---

## 

[​](https://docs.comfy.org/zh/development/api-development/overview#%E6%88%91%E5%BA%94%E8%AF%A5%E7%94%A8%E5%93%AA%E7%A7%8D-api%EF%BC%9F)

我应该用哪种 API？

| | Cloud API | ComfyUI Server API |
| --- | --- | --- |
| **在哪运行** | Comfy Cloud（托管 GPU） | 你自己的机器 |
| **GPU 管理** | 无需操心 | 自己管理硬件 |
| **模型** | 云端预装并由 Comfy 管理 | 自行下载和管理模型 |
| **认证** | `X-API-Key` 请求头 | 无（本地）或 API Key（Partner Nodes） |
| **基础地址** | `https://cloud.comfy.org` | 你自己的服务器地址（例如 `http://localhost:8188`） |
| **协议** | REST + WebSocket | REST + WebSocket |
| **价格** | 订阅制（Creator/Pro 等级） | 免费（用你自己的算力） |
| **适合场景** | 快速集成，无需管理基础设施 | 完全控制、自定义硬件和模型 |

两种 API 使用相同的 [API 格式](https://docs.comfy.org/zh/development/api-development/workflow-api-format) 工作流，你可以在本地开发和测试工作流，然后直接迁移到云端。

---

## 

[​](https://docs.comfy.org/zh/development/api-development/overview#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)

快速开始

## Cloud API

在 Comfy 托管的基础设施上运行工作流。无需 GPU 设置。

## ComfyUI Server API

将 ComfyUI 作为服务器在本地运行，通过 API 调用。

## Partner Node API 集成

在无界面或 API 驱动的工作流中使用付费 Partner Nodes。

---

## 

[​](https://docs.comfy.org/zh/development/api-development/overview#%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6)

前提条件

- 一个 API Key（参见[获取 API Key](https://docs.comfy.org/zh/development/api-development/getting-an-api-key)）

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/development/api-development/overview.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/development/api-development/overview)

[概述\\ \\ 上一页](https://docs.comfy.org/zh/development/overview) [Cloud API 概述\\ \\ 下一页](https://docs.comfy.org/zh/development/cloud/overview)

⌘I