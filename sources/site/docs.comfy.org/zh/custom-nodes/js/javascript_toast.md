# Source: https://docs.comfy.org/zh/custom-nodes/js/javascript_toast

Toast API 提供了一种向用户显示非阻塞通知消息的方式。这对于在不打断工作流的情况下提供反馈非常有用。

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_toast#%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95)

基本用法

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_toast#%E7%AE%80%E5%8D%95-toast)

简单 Toast

```
// 显示一个简单的信息提示
app.extensionManager.toast.add({
  severity: "info",
  summary: "信息",
  detail: "操作已成功完成",
  life: 3000
});
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_toast#toast-%E7%B1%BB%E5%9E%8B)

Toast 类型

```
// 成功提示
app.extensionManager.toast.add({
  severity: "success",
  summary: "成功",
  detail: "数据保存成功",
  life: 3000
});

// 警告提示
app.extensionManager.toast.add({
  severity: "warn",
  summary: "警告",
  detail: "此操作可能导致问题",
  life: 5000
});

// 错误提示
app.extensionManager.toast.add({
  severity: "error",
  summary: "错误",
  detail: "请求处理失败",
  life: 5000
});
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_toast#alert-%E8%BE%85%E5%8A%A9%E6%96%B9%E6%B3%95)

Alert 辅助方法

```
// 快捷方式创建警告提示
app.extensionManager.toast.addAlert("这是一条重要消息");
```

## 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_toast#api-%E5%8F%82%E8%80%83)

API 参考

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_toast#toast-%E6%B6%88%E6%81%AF)

Toast 消息

```
app.extensionManager.toast.add({
  severity?: "success" | "info" | "warn" | "error" | "secondary" | "contrast", // 消息严重级别（默认："info"）
  summary?: string,         // Toast 的简短标题
  detail?: any,             // 详细消息内容
  closable?: boolean,       // 用户是否可以关闭该提示（默认：true）
  life?: number,            // 自动关闭前的持续时间（毫秒）
  group?: string,           // 用于管理相关 Toast 的分组标识
  styleClass?: any,         // 消息的样式类
  contentStyleClass?: any   // 内容的样式类
});
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_toast#alert-%E8%BE%85%E5%8A%A9%E6%96%B9%E6%B3%95-2)

Alert 辅助方法

```
app.extensionManager.toast.addAlert(message: string);
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/js/javascript_toast#%E5%85%B6%E4%BB%96%E6%96%B9%E6%B3%95)

其他方法

```
// 移除指定的 toast
app.extensionManager.toast.remove(toastMessage);

// 移除所有 toast
app.extensionManager.toast.removeAll();
```

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/js/javascript_toast.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/js/javascript_toast)

[对话框 API\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_dialog) [关于面板徽章\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/js/javascript_about_panel_badges)

⌘I