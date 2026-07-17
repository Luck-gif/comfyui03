# Source: https://docs.comfy.org/zh/tutorials/partner-nodes/concurrency-limits

并发限制控制您的账户在同一时间可以处理的请求数量。超出限制的请求会以 `429` 错误码被拒绝。您的并发上限由积分购买历史决定，并在您调用的所有端点的平台层面生效。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/concurrency-limits#%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86)

工作原理

当您提交请求时，平台会将其计入您的并发限制。若超出限制，额外请求会以 `429` 错误被拒绝，直至进行中的请求完成。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/concurrency-limits#%E9%BB%98%E8%AE%A4%E9%99%90%E5%88%B6)

默认限制

每个新账户的并发上限为 **5 个并发请求**。随着您购买积分，平台会根据过去四周已付发票总额自动提高上限。自助服务上限最高可提升至 **40 个并发请求**。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/concurrency-limits#%E5%9F%BA%E4%BA%8E%E6%A8%A1%E5%9E%8B%E7%9A%84%E9%99%90%E5%88%B6)

基于模型的限制

成本较高的模型允许的并发数较低。当您调用每次请求费用超过 **5 美元** 的模型时，该模型的并发上限为账户并发上限的 **四分之一**。针对低成本模型的请求继续使用完整的账户并发上限，并且这两个限制独立跟踪。

## 

[​](https://docs.comfy.org/zh/tutorials/partner-nodes/concurrency-limits#%E6%8F%90%E9%AB%98%E4%B8%8A%E9%99%90)

提高上限

如需 40 以上的并发，请联系我们的支持团队。

## 支持

获取提高并发上限方面的帮助

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/tutorials/partner-nodes/concurrency-limits.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/tutorials/partner-nodes/concurrency-limits)

[定价\\ \\ 上一页](https://docs.comfy.org/zh/tutorials/partner-nodes/pricing) [Flux 1.1 Pro Ultra Image 合作伙伴节点 ComfyUI 官方示例工作流\\ \\ 下一页](https://docs.comfy.org/zh/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image)

⌘I