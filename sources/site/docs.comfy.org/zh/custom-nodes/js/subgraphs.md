# Source: https://docs.comfy.org/zh/custom-nodes/js/subgraphs

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E6%A6%82%E8%BF%B0)

概述

子图让用户可以将节点分组为可复用、可嵌套的组件。每个子图都是一个独立的 `LGraph`，带有 UUID。面向用户的指南请参阅[子图](https://docs.comfy.org/zh/interface/features/subgraph)。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E8%8A%82%E7%82%B9%E6%A0%87%E8%AF%86%E7%AC%A6)

节点标识符

ComfyUI 使用三种不同的节点标识符类型。使用了错误的类型会导致静默失败。

| 类型 | 格式 | 用途 |
| --- | --- | --- |
| `node.id` | `42`（数字） | 仅限于当前直接图层级。`graph.getNodeById(id)` |
| 执行 ID | `"1:2:3"`（冒号分隔的字符串） | 后端进度消息、`UNIQUE_ID` |
| 定位器 ID | `"<uuid>:<localId>"` 或 `"<localId>"` | UI 状态：徽章、错误、图像 |

从扩展内部构造节点的定位器 ID：

```
function getLocatorId(node) {
  const graphId = node.graph?.id
  return graphId ? `${graphId}:${node.id}` : String(node.id)
}
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E9%81%8D%E5%8E%86%E8%8A%82%E7%82%B9)

遍历节点

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E4%BB%85%E5%BD%93%E5%89%8D%E5%B1%82%E7%BA%A7)

仅当前层级

```
for (const node of app.graph.nodes) {
  console.log(node.id, node.type)
}
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E9%80%92%E5%BD%92%E9%81%8D%E5%8E%86%E6%89%80%E6%9C%89%E8%8A%82%E7%82%B9)

递归遍历所有节点

要进入嵌套子图，使用递归辅助函数，对每个节点调用回调：

```
function walkGraph(graph, callback) {
  for (const node of graph.nodes ?? []) {
    callback(node, graph)
    if (node.subgraph) walkGraph(node.subgraph, callback)
  }
}
```

完整示例：

```
import { app } from "../../scripts/app.js"

function walkGraph(graph, callback) {
  for (const node of graph.nodes ?? []) {
    callback(node, graph)
    if (node.subgraph) walkGraph(node.subgraph, callback)
  }
}

app.registerExtension({
  name: "MyExtension.SubgraphWalker",
  async afterConfigureGraph() {
    walkGraph(app.graph, (node, graph) => {
      console.log(`[${graph.id ?? "root"}] node ${node.id}: ${node.type}`)
    })
  }
})
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E6%A0%B9%E5%9B%BE%E4%B8%8E%E5%BD%93%E5%89%8D%E6%B4%BB%E5%8A%A8%E5%9B%BE)

根图与当前活动图

| 需求 | 使用 |
| --- | --- |
| 对工作流中所有节点进行操作 | `app.graph`（根图） |
| 仅对当前可见层级进行操作 | `app.canvas?.graph` |
| 访问特定子图 | `someNode.subgraph` |

```
// 所有节点（包括嵌套子图）
walkGraph(app.graph, (node) => { /* ... */ })

// 仅用户当前可见的节点
for (const node of app.canvas?.graph?.nodes ?? []) { /* ... */ }
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E4%BA%8B%E4%BB%B6)

事件

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E5%AD%90%E5%9B%BE%E5%B1%82%E7%BA%A7%E4%BA%8B%E4%BB%B6)

子图层级事件

通过 `subgraph.events` 分发：

| 事件 | 载荷 | 触发时机 |
| --- | --- | --- |
| `widget-promoted` | `{ widget, subgraphNode }` | 控件提升到父节点 |
| `widget-demoted` | `{ widget, subgraphNode }` | 控件从父节点移除 |
| `input-added` | `{ input }` | 输入槽添加 |
| `removing-input` | `{ input, index }` | 输入槽正在被移除 |
| `output-added` | `{ output }` | 输出槽添加 |
| `removing-output` | `{ output, index }` | 输出槽正在被移除 |
| `renaming-input` | `{ input, index, oldName, newName }` | 输入槽重命名 |
| `renaming-output` | `{ output, index, oldName, newName }` | 输出槽重命名 |

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E7%94%BB%E5%B8%83%E5%B1%82%E7%BA%A7%E4%BA%8B%E4%BB%B6)

画布层级事件

通过 `app.canvas.canvas`（HTML canvas 元素）分发：

| 事件 | 载荷 | 触发时机 |
| --- | --- | --- |
| `subgraph-opened` | `{ subgraph, closingGraph, fromNode }` | 用户导航进入一个子图 |
| `subgraph-converted` | `{ subgraphNode }` | 选区被转换为子图 |

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E7%9B%91%E5%90%AC%E6%A8%A1%E5%BC%8F)

监听模式

```
import { app } from "../../scripts/app.js"

app.registerExtension({
  name: "MyExtension.SubgraphEvents",
  async setup() {
    app.canvas.canvas.addEventListener("subgraph-opened", (e) => {
      const { subgraph, fromNode } = e.detail
      console.log(`Opened subgraph from node ${fromNode.id}`)
    })
  }
})
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E6%8E%A7%E4%BB%B6%E6%8F%90%E5%8D%87)

控件提升

当 `SubgraphInput` 连接到子图内部的某个控件时，该控件的一个副本会出现在父级子图节点上。这会触发 `widget-promoted` 事件。断开连接则会触发 `widget-demoted`。

控件提升行为仍在演进中，未来版本可能会发生变化。

```
import { app } from "../../scripts/app.js"

function walkGraph(graph, callback) {
  for (const node of graph.nodes ?? []) {
    callback(node, graph)
    if (node.subgraph) walkGraph(node.subgraph, callback)
  }
}

app.registerExtension({
  name: "MyExtension.WidgetPromotion",
  async afterConfigureGraph() {
    walkGraph(app.graph, (node) => {
      if (!node.subgraph) return
      if (node._promCleanup) node._promCleanup.abort()
      const controller = new AbortController()
      node._promCleanup = controller
      const { signal } = controller

      node.subgraph.events.addEventListener("widget-promoted", (e) => {
        console.log(`Widget "${e.detail.widget.name}" promoted`)
      }, { signal })

      node.subgraph.events.addEventListener("widget-demoted", (e) => {
        console.log(`Widget "${e.detail.widget.name}" demoted`)
      }, { signal })

      const origRemoved = node.onRemoved
      node.onRemoved = function () {
        controller.abort()
        origRemoved?.apply(this, arguments)
      }
    })
  }
})
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E6%B8%85%E7%90%86)

清理

使用 `AbortController` 在节点被移除时清理所有事件监听器。

```
import { app } from "../../scripts/app.js"

app.registerExtension({
  name: "MyExtension.Cleanup",
  async nodeCreated(node) {
    if (!node.subgraph) return

    const controller = new AbortController()
    const { signal } = controller

    node.subgraph.events.addEventListener("input-added", (e) => {
      console.log(`Input added: ${e.detail.input.name}`)
    }, { signal })

    node.subgraph.events.addEventListener("removing-input", (e) => {
      console.log(`Input removing: ${e.detail.input.name}`)
    }, { signal })

    const origRemoved = node.onRemoved
    node.onRemoved = function () {
      controller.abort()
      origRemoved?.apply(this, arguments)
    }
  }
})
```

`onRemoved` 不仅会在删除时触发，也可能在子图转换时触发。如果需要在重构过程中保留状态，请对销毁逻辑进行防护。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/subgraphs#%E5%8F%82%E8%A7%81)

参见

- [子图（用户指南）](https://docs.comfy.org/zh/interface/features/subgraph)
- [扩展钩子](https://docs.comfy.org/zh/custom-nodes/js/javascript_hooks)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/js/subgraphs.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/js/subgraphs)

[上下文菜单迁移指南\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/js/context-menu-migration) [带注释的示例\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples)

Ctrl+I