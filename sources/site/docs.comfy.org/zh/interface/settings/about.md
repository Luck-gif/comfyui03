# Source: https://docs.comfy.org/zh/interface/settings/about

本页面中描述的设置项位于 **ComfyUI 软件内的设置菜单**中。你可以通过点击 **设置**（齿轮图标）或使用 `Ctrl + ,` 快捷键打开设置面板，然后选择对应的分类来查看和配置这些选项。

About 页面是 ComfyUI 设置系统中的一个信息展示面板，用于显示应用程序版本信息、相关链接和系统统计数据，这些设置在向我们提交反馈问题时，可以提供给我们一些非常关键的信息。 ![about](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/interface/setting/settings-about.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=6fdb66bb60546e4a894ea10c7d46340e)

### 

[​](https://docs.comfy.org/zh/interface/settings/about#%E7%89%88%E6%9C%AC%E4%BF%A1%E6%81%AF%E5%BE%BD%E7%AB%A0)

版本信息徽章

About 页面显示以下核心版本信息：

- **ComfyUI 版本**：显示后端 ComfyUI 的版本号，链接到官方 GitHub 仓库
- **ComfyUI\_frontend 版本**：显示前端界面的版本号，链接到前端 GitHub 仓库
- **Discord 社区**：提供 ComfyOrg Discord 服务器的链接
- **官方网站**：链接到 ComfyOrg 官方网站

由于这里的版本信息主要是对应稳定版本的信息，如果你正在使用的是 nightly 版本，那么这里并不会显示对应的 commit hash 等，如果你正在使用 nightly 版本，可以在对应的 ComfyUI 主目录中使用 `git log` 命令来查看对应的 commit hash 等信息。 另外一个常见的问题是，不同的依赖包会在更新中失败回滚

### 

[​](https://docs.comfy.org/zh/interface/settings/about#%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9%E5%BE%BD%E7%AB%A0)

自定义节点徽章

如果安装了自定义节点，About 页面还会显示自定义节点提供的额外徽章信息。这些徽章由各个自定义节点通过 `aboutPageBadges` 属性注册。

### 

[​](https://docs.comfy.org/zh/interface/settings/about#%E7%B3%BB%E7%BB%9F%E7%BB%9F%E8%AE%A1%E4%BF%A1%E6%81%AF)

系统统计信息

页面底部显示详细的系统统计信息，包括：

- 硬件配置信息
- 软件环境信息
- 系统性能数据

## 

[​](https://docs.comfy.org/zh/interface/settings/about#%E6%89%A9%E5%B1%95%E5%BC%80%E5%8F%91%E8%80%85%E6%8C%87%E5%8D%97)

扩展开发者指南

扩展开发者可以通过在扩展配置中添加 `aboutPageBadges` 属性来向 About 页面添加自定义徽章：

```
app.registerExtension({
  name: 'MyExtension',
  aboutPageBadges: [
    {
      label: 'My Extension v1.0.0',
      url: 'https://github.com/myuser/myextension',
      icon: 'pi pi-github'
    }
  ]
})
```

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/interface/settings/about.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/interface/settings/about)

[扩展设置\\ \\ 上一页](https://docs.comfy.org/zh/interface/settings/extension) [分享工作流\\ \\ 下一页](https://docs.comfy.org/zh/cloud/share-workflow)

Ctrl+I