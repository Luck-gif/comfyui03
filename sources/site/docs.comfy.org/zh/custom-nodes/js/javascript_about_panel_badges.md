# Source: https://docs.comfy.org/zh/custom-nodes/js/javascript_about_panel_badges

关于面板徽章 API 允许扩展为 ComfyUI 的关于页面添加自定义徽章。这些徽章可以显示有关你的扩展的信息，并包含指向文档、源代码或其他资源的链接。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_about_panel_badges#%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95)

基本用法

```
app.registerExtension({
  name: "MyExtension",
  aboutPageBadges: [
    {
      label: "Documentation",
      url: "https://example.com/docs",
      icon: "pi pi-file"
    },
    {
      label: "GitHub",
      url: "https://github.com/username/repo",
      icon: "pi pi-github"
    }
  ]
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_about_panel_badges#%E5%BE%BD%E7%AB%A0%E9%85%8D%E7%BD%AE)

徽章配置

每个徽章都需要以下所有属性：

```
{
  label: string,           // 徽章上显示的文本
  url: string,             // 点击徽章时打开的 URL
  icon: string             // 图标类名（例如 PrimeVue 图标）
}
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_about_panel_badges#%E5%9B%BE%E6%A0%87%E9%80%89%E9%A1%B9)

图标选项

徽章图标使用 PrimeVue 的图标集。以下是一些常用图标：

- 文档：`pi pi-file` 或 `pi pi-book`
- GitHub：`pi pi-github`
- 外部链接：`pi pi-external-link`
- 信息：`pi pi-info-circle`
- 下载：`pi pi-download`
- 网站：`pi pi-globe`
- Discord：`pi pi-discord`

完整的可用图标列表请参考 [PrimeVue 图标文档](https://primevue.org/icons/)。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_about_panel_badges#%E7%A4%BA%E4%BE%8B)

示例

```
app.registerExtension({
  name: "BadgeExample",
  aboutPageBadges: [
    {
      label: "Website",
      url: "https://example.com",
      icon: "pi pi-home"
    },
    {
      label: "Donate",
      url: "https://example.com/donate",
      icon: "pi pi-heart"
    },
    {
      label: "Documentation",
      url: "https://example.com/docs",
      icon: "pi pi-book"
    }
  ]
});
```

徽章会显示在设置对话框的关于面板中，可以通过 ComfyUI 界面右上角的齿轮图标进入。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/js/javascript_about_panel_badges.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/js/javascript_about_panel_badges)

[Toast API\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_toast) [底部面板标签页\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_bottom_panel_tabs)

⌘I