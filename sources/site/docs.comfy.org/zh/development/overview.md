# Source: https://docs.comfy.org/zh/development/overview

ComfyUI 是一个模块化的 GenAI 推理引擎，可以部署为 API 服务器、通过接口调用、用自定义节点扩展，也能用命令行管理。根据你的需求选择下面的路径。

## 

[​](https://docs.comfy.org/zh/development/overview#%E9%83%A8%E7%BD%B2-comfyui-%E4%BD%9C%E4%B8%BA-api-%E6%9C%8D%E5%8A%A1)

部署 ComfyUI 作为 API 服务

在自有环境中运行 ComfyUI 并将其暴露为 API 端点。了解 WebSocket 消息协议、可用路由和执行模式。

## ComfyUI Server API

在自有机器上将 ComfyUI 作为 API 服务运行。启动、配置、并通过 REST 和 WebSocket API 调用。

另见：[API 示例](https://docs.comfy.org/zh/development/comfyui-server/api-examples) · [合作节点 API 集成](https://docs.comfy.org/zh/development/comfyui-server/api-key-integration)

## 

[​](https://docs.comfy.org/zh/development/overview#cloud-api)

Cloud API

在 Comfy Cloud 上以编程方式运行工作流，无需管理硬件。使用 REST API、查看 OpenAPI 规范，并通过 API Key 集成 Partner Node。

## Cloud API 概览

了解如何认证、提交任务、查询状态以及从 Comfy Cloud 下载结果。

另见：[API 参考](https://docs.comfy.org/zh/development/cloud/api-reference) · [OpenAPI 规范](https://docs.comfy.org/zh/development/cloud/openapi) · [获取 API Key](https://docs.comfy.org/zh/development/api-development/getting-an-api-key) · [API 概览](https://docs.comfy.org/zh/development/api-development/overview)

## 

[​](https://docs.comfy.org/zh/development/overview#agent-tools-/-mcp)

Agent Tools / MCP

通过模型上下文协议（MCP）将 AI 代理连接到 ComfyUI。可从托管的 Cloud MCP 开始，或使用 Local MCP 与 Comfy CLI 完成其他场景。

## MCP 概览

比较 Cloud MCP、Local MCP 和 Comfy CLI，找到适合你 AI 代理集成的方式。

另见：[Comfy Cloud MCP](https://docs.comfy.org/zh/agent-tools/mcp) · [Comfy Local MCP](https://docs.comfy.org/zh/agent-tools/local)

## 

[​](https://docs.comfy.org/zh/development/overview#comfy-cli)

Comfy CLI

通过命令行管理 ComfyUI 的安装、自定义节点和工作流。轻松完成安装、更新、配置和自动化。

## CLI 快速上手

了解如何从终端安装、更新和管理 ComfyUI。

另见：[CLI 参考](https://docs.comfy.org/zh/comfy-cli/reference) · [故障排除](https://docs.comfy.org/zh/comfy-cli/troubleshooting)

## 

[​](https://docs.comfy.org/zh/development/overview#%E5%BC%80%E5%8F%91%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9)

开发自定义节点

自定义节点让你可以通过 Python 后端、JavaScript UI 组件和外部集成来扩展 ComfyUI。这是为 ComfyUI 生态做贡献最强大的方式之一。

## 快速入门

自定义节点新手？了解节点结构、发布方法和最佳实践。 

关键页面：[教程](https://docs.comfy.org/zh/custom-nodes/walkthrough) · [v3 迁移指南](https://docs.comfy.org/zh/custom-nodes/v3_migration)

## 后端（Python）

构建自定义节点的服务端。涵盖数据类型、图像与遮罩处理、惰性求值、张量操作等。 

关键页面：[数据类型](https://docs.comfy.org/zh/custom-nodes/backend/datatypes) · [图像与遮罩](https://docs.comfy.org/zh/custom-nodes/backend/images_and_masks) · [惰性求值](https://docs.comfy.org/zh/custom-nodes/backend/lazy_evaluation) · [节点扩展示例](https://docs.comfy.org/zh/custom-nodes/backend/expansion)

## 前端（JavaScript）

为节点添加自定义 UI 组件、侧边栏标签页、快捷键和对话框，完全掌控 ComfyUI 的前端。 

关键页面：[钩子（Hooks）](https://docs.comfy.org/zh/custom-nodes/js/javascript_hooks) · [侧边栏标签页](https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs) · [命令与快捷键](https://docs.comfy.org/zh/custom-nodes/js/javascript_commands_keybindings) · [示例代码](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples)

另见：[国际化（i18n）](https://docs.comfy.org/zh/custom-nodes/i18n)

## 

[​](https://docs.comfy.org/zh/development/overview#%E6%B3%A8%E5%86%8C%E8%A1%A8%EF%BC%88registry%EF%BC%89)

注册表（Registry）

通过 Comfy 注册表发布和管理你的自定义节点。注册表为社区提供版本控制、安全扫描和节点发现能力。

## 发布概览

注册为发布者、发布你的第一个节点、认领已有节点，并配置 CI/CD 实现自动化发布。

另见：[发布教程](https://docs.comfy.org/zh/registry/publishing) · [标准](https://docs.comfy.org/zh/registry/standards) · [CI/CD](https://docs.comfy.org/zh/registry/cicd) · [规范](https://docs.comfy.org/zh/registry/specifications)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/development/overview.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/development/overview)

[API 总览\\ \\ 下一页](https://docs.comfy.org/zh/development/api-development/overview)

⌘I