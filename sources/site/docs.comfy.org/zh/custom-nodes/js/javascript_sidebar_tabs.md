# Source: https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs

侧边栏标签页 API 允许扩展为 ComfyUI 界面的侧边栏添加自定义标签页。这对于添加需要持续可见性和快速访问的功能非常有用。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs#%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95)

基本用法

```
app.extensionManager.registerSidebarTab({
  id: "customSidebar",
  icon: "pi pi-compass",
  title: "自定义标签页",
  tooltip: "我的自定义侧边栏标签页",
  type: "custom",
  render: (el) => {
    el.innerHTML = '<div>这是我的自定义侧边栏内容</div>';
  }
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs#%E6%A0%87%E7%AD%BE%E9%A1%B5%E9%85%8D%E7%BD%AE)

标签页配置

每个标签页需要以下属性：

```
{
  id: string,              // 标签页的唯一标识符
  icon: string,            // 标签按钮的图标类名
  title: string,           // 标签页标题文本
  tooltip?: string,        // 悬停时的提示文本（可选）
  type: string,            // 标签页类型（通常为 "custom"）
  render: (element) => void // 用于填充标签页内容的函数
}
```

`render` 函数会接收一个 DOM 元素，你应在其中插入标签页的内容。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs#%E5%9B%BE%E6%A0%87%E9%80%89%E9%A1%B9)

图标选项

侧边栏标签页图标可使用多种图标集：

- PrimeVue 图标：`pi pi-[icon-name]`（如 `pi pi-home`）
- Material Design 图标：`mdi mdi-[icon-name]`（如 `mdi mdi-robot`）
- Font Awesome 图标：`fa-[style] fa-[icon-name]`（如 `fa-solid fa-star`）

使用这些图标前请确保已加载相应的图标库。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs#%E6%9C%89%E7%8A%B6%E6%80%81%E6%A0%87%E7%AD%BE%E9%A1%B5%E7%A4%BA%E4%BE%8B)

有状态标签页示例

你可以创建带有状态的标签页：

```
app.extensionManager.registerSidebarTab({
  id: "statefulTab",
  icon: "pi pi-list",
  title: "笔记",
  type: "custom",
  render: (el) => {
    // 创建元素
    const container = document.createElement('div');
    container.style.padding = '10px';
    
    const notepad = document.createElement('textarea');
    notepad.style.width = '100%';
    notepad.style.height = '200px';
    notepad.style.marginBottom = '10px';
    
    // 加载已保存内容（如有）
    const savedContent = localStorage.getItem('comfyui-notes');
    if (savedContent) {
      notepad.value = savedContent;
    }
    
    // 自动保存内容
    notepad.addEventListener('input', () => {
      localStorage.setItem('comfyui-notes', notepad.value);
    });
    
    // 组装 UI
    container.appendChild(notepad);
    el.appendChild(container);
  }
});
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs#%E4%BD%BF%E7%94%A8-react-%E7%BB%84%E4%BB%B6)

使用 React 组件

你可以在侧边栏标签页中挂载 React 组件：

```
// 在你的扩展中引入 React 依赖
import React from "react";
import ReactDOM from "react-dom/client";

// 注册带有 React 内容的侧边栏标签页
app.extensionManager.registerSidebarTab({
  id: "reactSidebar",
  icon: "mdi mdi-react",
  title: "React 标签页",
  type: "custom",
  render: (el) => {
    const container = document.createElement("div");
    container.id = "react-sidebar-container";
    el.appendChild(container);
    
    // 定义一个简单的 React 组件
    function SidebarContent() {
      const [count, setCount] = React.useState(0);
      
      return (
        <div style={{ padding: "10px" }}>
          <h3>React 侧边栏</h3>
          <p>计数：{count}</p>
          <button onClick={() => setCount(count + 1)}>
            递增
          </button>
        </div>
      );
    }
    
    // 挂载 React 组件
    ReactDOM.createRoot(container).render(
      <React.StrictMode>
        <SidebarContent />
      </React.StrictMode>
    );
  }
});
```

如需查看将 React 应用集成为侧边栏标签页的真实案例，请参考 [ComfyUI-Copilot 项目（GitHub）](https://github.com/AIDC-AI/ComfyUI-Copilot)。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_sidebar_tabs#%E5%8A%A8%E6%80%81%E5%86%85%E5%AE%B9%E6%9B%B4%E6%96%B0)

动态内容更新

你可以根据图变化动态更新侧边栏内容：

```
app.extensionManager.registerSidebarTab({
  id: "dynamicSidebar",
  icon: "pi pi-chart-line",
  title: "统计信息",
  type: "custom",
  render: (el) => {
    const container = document.createElement('div');
    container.style.padding = '10px';
    el.appendChild(container);
    
    // 更新统计信息的函数
    function updateStats() {
      const stats = {
        nodes: app.graph._nodes.length,
        connections: Object.keys(app.graph.links).length
      };
      
      container.innerHTML = `
        <h3>工作流统计</h3>
        <ul>
          <li>节点数：${stats.nodes}</li>
          <li>连接数：${stats.connections}</li>
        </ul>
      `;
    }
    
    // 初始更新
    updateStats();
    
    // 监听图变化
    const api = app.api;
    api.addEventListener("graphChanged", updateStats);
    
    // 标签页销毁时清理监听器
    return () => {
      api.removeEventListener("graphChanged", updateStats);
    };
  }
});
```

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/js/javascript_sidebar_tabs.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/js/javascript_sidebar_tabs)

[底部面板标签页\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_bottom_panel_tabs) [选择工具箱\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_selection_toolbox)

Ctrl+I