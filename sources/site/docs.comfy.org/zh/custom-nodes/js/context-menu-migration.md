# Source: https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration

本指南帮助您从已弃用的猴子补丁(monkey-patching)方法迁移到新的上下文菜单扩展 API。 旧的猴子补丁方法修改 `LGraphCanvas.prototype.getCanvasMenuOptions` 和 `nodeType.prototype.getExtraMenuOptions` 已被弃用:

如果您在浏览器控制台中看到弃用警告,说明您的扩展正在使用旧 API,应该进行迁移。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E8%BF%81%E7%A7%BB%E7%94%BB%E5%B8%83%E8%8F%9C%E5%8D%95)

迁移画布菜单

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E6%97%A7%E6%96%B9%E6%B3%95-%E5%B7%B2%E5%BC%83%E7%94%A8)

旧方法(已弃用)

旧方法在扩展设置期间修改原型:

```
import { app } from "../../scripts/app.js"

app.registerExtension({
  name: "MyExtension",
  async setup() {
    // ❌ 旧方法: 猴子补丁原型
    const original = LGraphCanvas.prototype.getCanvasMenuOptions
    LGraphCanvas.prototype.getCanvasMenuOptions = function() {
      const options = original.apply(this, arguments)

      options.push(null) // 分隔符
      options.push({
        content: "我的自定义操作",
        callback: () => {
          console.log("操作已触发")
        }
      })

      return options
    }
  }
})
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E6%96%B0%E6%96%B9%E6%B3%95-%E6%8E%A8%E8%8D%90)

新方法(推荐)

新方法使用专用的扩展钩子:

```
import { app } from "../../scripts/app.js"

app.registerExtension({
  name: "MyExtension",
  // ✅ 新方法: 使用 getCanvasMenuItems 钩子
  getCanvasMenuItems(canvas) {
    return [
      null, // 分隔符
      {
        content: "我的自定义操作",
        callback: () => {
          console.log("操作已触发")
        }
      }
    ]
  }
})
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E4%B8%BB%E8%A6%81%E5%8C%BA%E5%88%AB)

主要区别

| 旧方法 | 新方法 |
| --- | --- |
| 在 `setup()` 中修改 | 使用 `getCanvasMenuItems()` 钩子 |
| 包装现有函数 | 直接返回菜单项 |
| 修改 `options` 数组 | 返回新数组 |
| 通过 `this` 访问画布 | 画布作为参数传递 |

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E8%BF%81%E7%A7%BB%E8%8A%82%E7%82%B9%E8%8F%9C%E5%8D%95)

迁移节点菜单

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E6%97%A7%E6%96%B9%E6%B3%95-%E5%B7%B2%E5%BC%83%E7%94%A8-2)

旧方法(已弃用)

旧方法修改节点类型原型:

```
import { app } from "../../scripts/app.js"

app.registerExtension({
  name: "MyExtension",
  async beforeRegisterNodeDef(nodeType, nodeData, app) {
    if (nodeType.comfyClass === "KSampler") {
      // ❌ 旧方法: 猴子补丁节点原型
      const original = nodeType.prototype.getExtraMenuOptions
      nodeType.prototype.getExtraMenuOptions = function(canvas, options) {
        original?.apply(this, arguments)

        options.push({
          content: "随机化种子",
          callback: () => {
            const seedWidget = this.widgets.find(w => w.name === "seed")
            if (seedWidget) {
              seedWidget.value = Math.floor(Math.random() * 1000000)
            }
          }
        })
      }
    }
  }
})
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E6%96%B0%E6%96%B9%E6%B3%95-%E6%8E%A8%E8%8D%90-2)

新方法(推荐)

新方法使用专用的扩展钩子:

```
import { app } from "../../scripts/app.js"

app.registerExtension({
  name: "MyExtension",
  // ✅ 新方法: 使用 getNodeMenuItems 钩子
  getNodeMenuItems(node) {
    const items = []

    // 仅为特定节点类型添加项目
    if (node.comfyClass === "KSampler") {
      items.push({
        content: "随机化种子",
        callback: () => {
          const seedWidget = node.widgets.find(w => w.name === "seed")
          if (seedWidget) {
            seedWidget.value = Math.floor(Math.random() * 1000000)
          }
        }
      })
    }

    return items
  }
})
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E4%B8%BB%E8%A6%81%E5%8C%BA%E5%88%AB-2)

主要区别

| 旧方法 | 新方法 |
| --- | --- |
| 在 `beforeRegisterNodeDef()` 中修改 | 使用 `getNodeMenuItems()` 钩子 |
| 通过 `if` 检查指定类型 | 在钩子中通过 `if` 检查指定类型 |
| 修改 `options` 数组 | 返回新数组 |
| 通过 `this` 访问节点 | 节点作为参数传递 |

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E5%B8%B8%E8%A7%81%E6%A8%A1%E5%BC%8F)

常见模式

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E6%9D%A1%E4%BB%B6%E8%8F%9C%E5%8D%95%E9%A1%B9)

条件菜单项

两种方法都支持条件项,但新 API 更简洁:

```
// ✅ 新方法: 简洁的条件逻辑
getCanvasMenuItems(canvas) {
  const items = []

  if (canvas.selectedItems.size > 0) {
    items.push({
      content: `处理 ${canvas.selectedItems.size} 个选中的节点`,
      callback: () => {
        // 处理节点
      }
    })
  }

  return items
}
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E6%B7%BB%E5%8A%A0%E5%88%86%E9%9A%94%E7%AC%A6)

添加分隔符

两种方法中添加分隔符的方式相同:

```
getCanvasMenuItems(canvas) {
  return [
    null, // 分隔符(水平线)
    {
      content: "我的操作",
      callback: () => {}
    }
  ]
}
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E5%88%9B%E5%BB%BA%E5%AD%90%E8%8F%9C%E5%8D%95)

创建子菜单

创建子菜单的推荐方式是使用声明式的 `submenu` 属性:

```
getNodeMenuItems(node) {
  return [
    {
      content: "高级选项",
      submenu: {
        options: [
          { content: "选项 1", callback: () => {} },
          { content: "选项 2", callback: () => {} }
        ]
      }
    }
  ]
}
```

这种声明式方法更简洁,并且与 ComfyUI 代码库中使用的模式一致。

虽然也支持使用 `has_submenu: true` 和 `new LiteGraph.ContextMenu()` 的基于回调的方法,但为了更好的可维护性,推荐使用声明式的 `submenu` 属性。

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E8%AE%BF%E9%97%AE%E7%8A%B6%E6%80%81)

访问状态

```
// ✅ 新方法: 状态访问更清晰
getCanvasMenuItems(canvas) {
  // 访问画布属性
  const selectedCount = canvas.selectedItems.size
  const graphMousePos = canvas.graph_mouse

  return [/* 菜单项 */]
}

getNodeMenuItems(node) {
  // 访问节点属性
  const nodeType = node.comfyClass
  const isDisabled = node.mode === 2
  const widgets = node.widgets

  return [/* 菜单项 */]
}
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E6%95%85%E9%9A%9C%E6%8E%92%E9%99%A4)

故障排除

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E5%A6%82%E4%BD%95%E8%AF%86%E5%88%AB%E6%97%A7-api-%E7%9A%84%E4%BD%BF%E7%94%A8)

如何识别旧 API 的使用

在您的代码中查找这些模式:

```
// ❌ 旧 API 的标志:
LGraphCanvas.prototype.getCanvasMenuOptions = function() { /* ... */ }
nodeType.prototype.getExtraMenuOptions = function() { /* ... */ }
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E7%90%86%E8%A7%A3%E5%BC%83%E7%94%A8%E8%AD%A6%E5%91%8A)

理解弃用警告

如果您在控制台中看到此警告:

```
[DEPRECATED] Monkey-patching getCanvasMenuOptions is deprecated. (Extension: "MyExtension")
Please use the new context menu API instead.
See: https://docs.comfy.org/custom-nodes/js/context-menu-migration
```

说明您的扩展正在使用旧方法,应该进行迁移。

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E9%AA%8C%E8%AF%81%E8%BF%81%E7%A7%BB%E6%88%90%E5%8A%9F)

验证迁移成功

迁移后:

1. 从 `setup()` 和 `beforeRegisterNodeDef()` 中删除所有原型修改
2. 添加 `getCanvasMenuItems()` 和/或 `getNodeMenuItems()` 钩子
3. 测试您的菜单项是否仍然正确显示
4. 验证控制台中没有出现弃用警告

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E5%AE%8C%E6%95%B4%E8%BF%81%E7%A7%BB%E7%A4%BA%E4%BE%8B)

完整迁移示例

**迁移前:**

```
app.registerExtension({
  name: "MyExtension",
  async setup() {
    const original = LGraphCanvas.prototype.getCanvasMenuOptions
    LGraphCanvas.prototype.getCanvasMenuOptions = function() {
      const options = original.apply(this, arguments)
      options.push({ content: "操作", callback: () => {} })
      return options
    }
  },
  async beforeRegisterNodeDef(nodeType) {
    if (nodeType.comfyClass === "KSampler") {
      const original = nodeType.prototype.getExtraMenuOptions
      nodeType.prototype.getExtraMenuOptions = function(_, options) {
        original?.apply(this, arguments)
        options.push({ content: "节点操作", callback: () => {} })
      }
    }
  }
})
```

**迁移后:**

```
app.registerExtension({
  name: "MyExtension",
  getCanvasMenuItems(canvas) {
    return [
      { content: "操作", callback: () => {} }
    ]
  },
  getNodeMenuItems(node) {
    if (node.comfyClass === "KSampler") {
      return [
        { content: "节点操作", callback: () => {} }
      ]
    }
    return []
  }
})
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration#%E5%85%B6%E4%BB%96%E8%B5%84%E6%BA%90)

其他资源

- [注释示例](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples) - 更多使用新 API 的示例
- [扩展钩子](https://docs.comfy.org/zh/custom-nodes/js/javascript_hooks) - 可用扩展钩子的完整列表
- [命令和快捷键](https://docs.comfy.org/zh/custom-nodes/js/javascript_commands_keybindings) - 为您的菜单操作添加键盘快捷键

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/js/context-menu-migration.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/js/context-menu-migration)

[顶部菜单栏\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_topbar_menu) [子图\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/js/subgraphs)

⌘I