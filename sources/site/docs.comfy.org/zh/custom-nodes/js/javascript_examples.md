# Source: https://docs.comfy.org/zh/custom-nodes/js/javascript_examples

不断增长的示例代码片段集合……

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples#%E5%8F%B3%E9%94%AE%E8%8F%9C%E5%8D%95)

右键菜单

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples#%E8%83%8C%E6%99%AF%E8%8F%9C%E5%8D%95)

背景菜单

主背景菜单（在画布上右键）是通过调用 `LGraphCanvas.getCanvasMenuOptions` 生成的。标准的编辑方式是在扩展上实现 `getCanvasMenuItems` 方法：

```
app.registerExtension({
  name: "MyExtension",
  getCanvasMenuItems(canvas) {
    const items = []
    items.push(null) // 插入分隔线
    items.push({
      content: "菜单的文本",
      callback: async () => {
        // 执行任意操作
      }
    })
    return items
  }
});
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples#%E8%8A%82%E7%82%B9%E8%8F%9C%E5%8D%95)

节点菜单

当你在节点上右键时，菜单同样是通过 `node.getExtraMenuOptions` 生成的。 标准的方式是在扩展上实现 `getNodeMenuItems` 方法：

```
app.registerExtension({
  name: "MyExtension",
  getNodeMenuItems(node) {
    const items = []

    // 如果需要，你可以按节点类型过滤
    if (node.comfyClass === "MyNodeClass") {
      items.push({
        content: "做点有趣的事",
        callback: async () => {
          // 有趣的操作
        }
      })
    }

    return items
  }
});
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples#%E5%AD%90%E8%8F%9C%E5%8D%95)

子菜单

如果你想要子菜单，使用带有 `options` 数组的 `submenu` 属性：

```
app.registerExtension({
  name: "MyExtension",
  getCanvasMenuItems(canvas) {
    const items = []
    items.push({
      content: "带选项的菜单",
      submenu: {
        options: [
          {
            content: "选项 1",
            callback: (v) => {
              // 用 v 做点什么
            }
          },
          {
            content: "选项 2",
            callback: (v) => {
              // 用 v 做点什么
            }
          },
          {
            content: "选项 3",
            callback: (v) => {
              // 用 v 做点什么
            }
          }
        ]
      }
    })
    return items
  }
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples#%E6%8D%95%E8%8E%B7-ui-%E4%BA%8B%E4%BB%B6)

捕获 UI 事件

这和你预期的一样——在 DOM 中找到 UI 元素并添加 eventListener。`setup()` 是做这件事的好地方，因为此时页面已完全加载。例如，检测”队列”按钮的点击：

```
function queue_button_pressed() { console.log("队列按钮被按下！") }
document.getElementById("queue-button").addEventListener("click", queue_button_pressed);
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples#%E6%A3%80%E6%B5%8B%E5%B7%A5%E4%BD%9C%E6%B5%81%E5%BC%80%E5%A7%8B)

检测工作流开始

这是众多 `api` 事件之一：

```
import { api } from "../../scripts/api.js";
/* 在 setup() 中 */
    function on_execution_start() { 
        /* 执行任意操作 */
    }
    api.addEventListener("execution_start", on_execution_start);
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples#%E6%A3%80%E6%B5%8B%E5%B7%A5%E4%BD%9C%E6%B5%81%E8%A2%AB%E4%B8%AD%E6%96%AD)

检测工作流被中断

**已弃用：** 下面展示的 API 劫持模式已被弃用，可能在不久的将来随时更改。请尽可能使用官方的 [扩展钩子](https://docs.comfy.org/zh/custom-nodes/js/javascript_hooks) 和 API 事件监听器。

这是一个劫持 api 的简单例子：

```
import { api } from "../../scripts/api.js";
/* 在 setup() 中 */
    const original_api_interrupt = api.interrupt;
    api.interrupt = function () {
        /* 在调用原方法前做点什么 */
        original_api_interrupt.apply(this, arguments);
        /* 或者在之后 */
    }
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_examples#%E6%8D%95%E8%8E%B7%E8%8A%82%E7%82%B9%E7%82%B9%E5%87%BB)

捕获节点点击

**已弃用：** 下面展示的节点方法劫持模式已被弃用，可能在不久的将来随时更改。请尽可能使用官方的 [扩展钩子](https://docs.comfy.org/zh/custom-nodes/js/javascript_hooks)。

`node` 有一个 mouseDown 方法可以被劫持。 这次我们注意传递任何返回值。

```
async nodeCreated(node) {
    if (node?.comfyClass === "My Node Name") {
        const original_onMouseDown = node.onMouseDown;
        node.onMouseDown = function( e, pos, canvas ) {
            alert("哎呦！");
            return original_onMouseDown?.apply(this, arguments);
        }        
    }
}
```

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/js/javascript_examples.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/js/javascript_examples)

[子图\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/js/subgraphs) [多语言支持\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/i18n)

⌘I