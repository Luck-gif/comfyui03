# Source: https://docs.comfy.org/zh/custom-nodes/js/javascript_selection_toolbox

Selection Toolbox API 允许扩展在画布上选择节点时添加自定义操作按钮。这为所选项目（节点、组等）提供了对上下文敏感命令的快速访问。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_selection_toolbox#%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95)

基本用法

要向选择工具箱添加命令，您的扩展需要：

1. 使用标准[命令接口](https://docs.comfy.org/custom-nodes/js/javascript_commands_keybindings)定义命令
2. 实现 `getSelectionToolboxCommands` 方法来指定工具箱中显示哪些命令

注意：每当进行新选择时，`getSelectionToolboxCommands` 方法会为选择集中的每个项目调用。

```
app.registerExtension({
  name: "MyExtension",
  commands: [
    {
      id: "my-extension.duplicate-special",
      label: "特殊复制",
      icon: "pi pi-copy",
      function: (selectedItem) => {
        // 您的命令逻辑
        console.log("使用特殊行为复制选定的节点");
      }
    }
  ],
  getSelectionToolboxCommands: (selectedItem) => {
    // 返回要在工具箱中显示的命令 ID 数组
    return ["my-extension.duplicate-special"];
  }
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_selection_toolbox#%E5%91%BD%E4%BB%A4%E5%AE%9A%E4%B9%89)

命令定义

选择工具箱的命令使用标准的 ComfyUI 命令接口：

```
{
  id: string,          // 命令的唯一标识符
  label: string,       // 按钮工具提示的显示文本
  icon?: string,       // 按钮的图标类（可选）
  function: (selectedItem) => void  // 单击时执行的函数
}
```

`function` 接收选定的项作为参数，允许您对当前选择执行操作。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_selection_toolbox#%E5%9B%BE%E6%A0%87%E9%80%89%E9%A1%B9)

图标选项

选择工具箱按钮支持与其他 UI 元素相同的图标库：

- PrimeVue 图标：`pi pi-[icon-name]`（例如 `pi pi-star`）
- Material Design 图标：`mdi mdi-[icon-name]`（例如 `mdi mdi-content-copy`）

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_selection_toolbox#%E5%8A%A8%E6%80%81%E5%91%BD%E4%BB%A4%E5%8F%AF%E8%A7%81%E6%80%A7)

动态命令可见性

每次选择更改时都会调用 `getSelectionToolboxCommands` 方法，允许您根据选择的内容显示不同的命令：

```
app.registerExtension({
  name: "ContextualCommands",
  commands: [
    {
      id: "my-ext.align-nodes",
      label: "对齐节点",
      icon: "pi pi-align-left",
      function: () => {
        // 对齐多个节点
      }
    },
    {
      id: "my-ext.configure-single",
      label: "配置",
      icon: "pi pi-cog",
      function: () => {
        // 配置单个节点
      }
    }
  ],
  getSelectionToolboxCommands: (selectedItem) => {
    const selectedItems = app.canvas.selectedItems;
    const itemCount = selectedItems ? selectedItems.size : 0;
    
    if (itemCount > 1) {
      // 为多个项目显示对齐命令
      return ["my-ext.align-nodes"];
    } else if (itemCount === 1) {
      // 为单个项目显示配置
      return ["my-ext.configure-single"];
    }
    
    return [];
  }
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_selection_toolbox#%E4%BD%BF%E7%94%A8%E9%80%89%E5%AE%9A%E7%9A%84%E9%A1%B9%E7%9B%AE)

使用选定的项目

通过应用程序的画布对象访问有关选定项目的信息。`selectedItems` 属性是一个 Set，包含节点、组和其他画布元素：

```
app.registerExtension({
  name: "SelectionInfo",
  commands: [
    {
      id: "my-ext.show-info",
      label: "显示选择信息",
      icon: "pi pi-info-circle",
      function: () => {
        const selectedItems = app.canvas.selectedItems;
        
        if (selectedItems && selectedItems.size > 0) {
          console.log(`选择了 ${selectedItems.size} 个项目`);
          
          // 遍历选定的项目
          selectedItems.forEach(item => {
            if (item.type) {
              console.log(`项目：${item.type}（ID: ${item.id}）`);
            }
          });
        }
      }
    }
  ],
  getSelectionToolboxCommands: () => ["my-ext.show-info"]
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_selection_toolbox#%E5%AE%8C%E6%95%B4%E7%A4%BA%E4%BE%8B)

完整示例

这是一个展示各种选择工具箱功能的简单示例：

```
app.registerExtension({
  name: "SelectionTools",
  commands: [
    {
      id: "selection-tools.count",
      label: "计数选择",
      icon: "pi pi-hashtag",
      function: () => {
        const count = app.canvas.selectedItems?.size || 0;
        app.extensionManager.toast.add({
          severity: "info",
          summary: "选择计数",
          detail: `您选择了 ${count} 个项目`,
          life: 3000
        });
      }
    },
    {
      id: "selection-tools.copy-ids",
      label: "复制 ID",
      icon: "pi pi-copy",
      function: () => {
        const items = Array.from(app.canvas.selectedItems || []);
        const ids = items.map(item => item.id).filter(id => id !== undefined);
        
        if (ids.length > 0) {
          navigator.clipboard.writeText(ids.join(', '));
          app.extensionManager.toast.add({
            severity: "success",
            summary: "已复制",
            detail: `已复制 ${ids.length} 个 ID 到剪贴板`,
            life: 2000
          });
        }
      }
    },
    {
      id: "selection-tools.log-types",
      label: "记录类型",
      icon: "pi pi-info-circle",
      function: () => {
        const items = Array.from(app.canvas.selectedItems || []);
        const typeCount = {};
        
        items.forEach(item => {
          const type = item.type || 'unknown';
          typeCount[type] = (typeCount[type] || 0) + 1;
        });
        
        console.log("选择类型：", typeCount);
      }
    }
  ],
  
  getSelectionToolboxCommands: (selectedItem) => {
    const selectedItems = app.canvas.selectedItems;
    const itemCount = selectedItems ? selectedItems.size : 0;
    
    if (itemCount === 0) return [];
    
    const commands = ["selection-tools.count", "selection-tools.log-types"];
    
    // 仅在项目有 ID 时显示复制命令
    const hasIds = Array.from(selectedItems).some(item => item.id !== undefined);
    if (hasIds) {
      commands.push("selection-tools.copy-ids");
    }
    
    return commands;
  }
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_selection_toolbox#%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9)

注意事项

- 必须在设置中启用选择工具箱：`Comfy.Canvas.SelectionToolbox`
- 在 `getSelectionToolboxCommands` 中引用命令之前，必须在 `commands` 数组中定义命令
- 选择更改时工具箱会自动更新
- 每当进行新选择时，`getSelectionToolboxCommands` 方法会为选择集中的每个项目调用
- 使用 `app.canvas.selectedItems`（一个 Set）来访问所有选定的项目，包括节点、组和其他画布元素
- 为了向后兼容，`app.canvas.selected_nodes` 仍然存在，但只包含节点

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/js/javascript_selection_toolbox.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/js/javascript_selection_toolbox)

[侧边栏标签页\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs) [命令与快捷键绑定\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_commands_keybindings)

⌘I