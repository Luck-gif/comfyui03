# Source: https://docs.comfy.org/zh/registry/cicd

## 

[​](https://docs.comfy.org/zh/registry/cicd#%E7%AE%80%E4%BB%8B)

简介

在对自定义节点进行更改时，在 Comfy 或其他自定义节点中出现问题并不罕见。在每种操作系统和不同的 Pytorch 配置上进行测试通常是不现实的。

### 

[​](https://docs.comfy.org/zh/registry/cicd#%E4%BD%BF%E7%94%A8-github-actions-%E8%BF%90%E8%A1%8C-comfy-%E5%B7%A5%E4%BD%9C%E6%B5%81)

使用 Github Actions 运行 Comfy 工作流

[Comfy-Action](https://github.com/Comfy-Org/comfy-action) 允许您在 Github Actions 上运行 Comfy workflow.json 文件。它支持下载模型、自定义节点，并可在 Linux/Mac/Windows 上运行。

### 

[​](https://docs.comfy.org/zh/registry/cicd#%E7%BB%93%E6%9E%9C)

结果

输出文件会上传到 [CI/CD 仪表板](https://ci.comfy.org/)，可以在提交新更改或发布自定义节点的新版本之前作为最后一步查看。 ![ComfyCI](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfyci.png?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=443608968123247168b89b026ed2ae0e)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/registry/cicd.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/registry/cicd)

[标准\\ \\ 上一页](https://docs.comfy.org/zh/registry/standards) [pyproject.toml\\ \\ 下一页](https://docs.comfy.org/zh/registry/specifications)

⌘I