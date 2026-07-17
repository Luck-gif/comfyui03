# Source: https://docs.comfy.org/zh/custom-nodes/js/javascript_bottom_panel_tabs

底部面板标签页 API 允许扩展为 ComfyUI 界面的底部面板添加自定义标签页。这对于添加日志、调试工具或自定义面板等功能非常有用。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_bottom_panel_tabs#%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95)

基本用法

```
app.registerExtension({
  name: "MyExtension",
  bottomPanelTabs: [
    {
      id: "customTab",
      title: "Custom Tab",
      type: "custom",
      render: (el) => {
        el.innerHTML = '<div>这是我的自定义标签页内容</div>';
      }
    }
  ]
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_bottom_panel_tabs#%E6%A0%87%E7%AD%BE%E9%A1%B5%E9%85%8D%E7%BD%AE)

标签页配置

每个标签页都需要 `id`、`title` 和 `type`，以及一个渲染函数：

```
{
  id: string,              // 标签页的唯一标识符
  title: string,           // 标签页上显示的标题
  type: string,            // 标签页类型（通常为 "custom"）
  icon?: string,           // 图标类名（可选）
  render: (element) => void // 用于填充标签页内容的函数
}
```

`render` 函数会接收一个 DOM 元素，你应在其中插入标签页的内容。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_bottom_panel_tabs#%E4%BA%A4%E4%BA%92%E5%85%83%E7%B4%A0)

交互元素

你可以添加如按钮等交互元素：

```
app.registerExtension({
  name: "InteractiveTabExample",
  bottomPanelTabs: [
    {
      id: "controlsTab",
      title: "Controls",
      type: "custom",
      render: (el) => {
        el.innerHTML = `
          <div style="padding: 10px;">
            <button id="runBtn">运行工作流</button>
          </div>
        `;
        
        // 添加事件监听器
        el.querySelector('#runBtn').addEventListener('click', () => {
          app.queuePrompt();
        });
      }
    }
  ]
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_bottom_panel_tabs#%E4%BD%BF%E7%94%A8-react-%E7%BB%84%E4%BB%B6)

使用 React 组件

你可以在底部面板标签页中挂载 React 组件：

```
// 在你的扩展中引入 React 依赖
import React from "react";
import ReactDOM from "react-dom/client";

// 简单的 React 组件
function TabContent() {
  const [count, setCount] = React.useState(0);
  
  return (
    <div style={{ padding: "10px" }}>
      <h3>React 组件</h3>
      <p>计数：{count}</p>
      <button onClick={() => setCount(count + 1)}>递增</button>
    </div>
  );
}

// 注册带有 React 内容的扩展
app.registerExtension({
  name: "ReactTabExample",
  bottomPanelTabs: [
    {
      id: "reactTab",
      title: "React Tab",
      type: "custom",
      render: (el) => {
        const container = document.createElement("div");
        container.id = "react-tab-container";
        el.appendChild(container);
        
        // 挂载 React 组件
        ReactDOM.createRoot(container).render(
          <React.StrictMode>
            <TabContent />
          </React.StrictMode>
        );
      }
    }
  ]
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_bottom_panel_tabs#%E7%8B%AC%E7%AB%8B%E6%B3%A8%E5%86%8C)

独立注册

你也可以在 `registerExtension` 之外注册标签页：

```
app.extensionManager.registerBottomPanelTab({
  id: "standAloneTab",
  title: "Stand-Alone Tab",
  type: "custom",
  render: (el) => {
    el.innerHTML = '<div>此标签页是独立注册的</div>';
  }
});
```

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/js/javascript_bottom_panel_tabs.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/js/javascript_bottom_panel_tabs)

[关于面板徽章\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_about_panel_badges) [侧边栏标签页\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs)

Ctrl+I