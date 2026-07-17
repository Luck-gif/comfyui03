# Source: https://docs.comfy.org/zh/interface/settings/lite-graph

本页面中描述的设置项位于 **ComfyUI 软件内的设置菜单**中。你可以通过点击 **设置**（齿轮图标）或使用 `Ctrl + ,` 快捷键打开设置面板，然后选择对应的分类来查看和配置这些选项。

LiteGraph 是 ComfyUI 的底层图形渲染引擎，这个分类下的设置主要控制画布、节点、链接等图形界面的行为和外观。

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E7%94%BB%E5%B8%83%E7%9B%B8%E5%85%B3%E8%AE%BE%E7%BD%AE)

画布相关设置

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E6%98%BE%E7%A4%BA%E9%80%89%E6%8B%A9%E5%B7%A5%E5%85%B7%E7%AE%B1)

显示选择工具箱

- **默认值**：启用
- **功能**：选择工具箱是选中节点后在节点上浮动显示的快捷操作工具栏，提供了常用的快捷操作如部分运行、固定、删除、颜色修改等等

![显示选择工具箱](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/selection-toolbox.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=58f8da6ea3f276272d9be4c4e1e5ebb1)

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E4%BD%8E%E8%B4%A8%E9%87%8F%E6%B8%B2%E6%9F%93%E7%BC%A9%E6%94%BE%E9%98%88%E5%80%BC)

低质量渲染缩放阈值

- **默认值**：0.6
- **范围**：0.1 - 1.0
- **功能**： 在渲染界面时，特别是当工作流特别复杂及整个画布特别大时，对应元素的前端渲染会消耗特别多的内存而造成卡顿，通过调低此阈值，可以控制元素在缩放到特定百分比时进入低质量渲染模式，从而降低内存消耗，对应不同渲染模式如下图

![低质量渲染](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/render-mode.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=e6481f3430f77f8312d78b853d307774)

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E6%9C%80%E5%A4%A7fps)

最大FPS

- **默认值**：0（使用屏幕刷新率）
- **范围**：0 - 120
- **功能**：限制画布的渲染帧率，0表示使用屏幕刷新率，越高的 FPS 会让画面（Canvas） 渲染越流畅，但同时也会消耗更多性能，但过小时则会有越明显的卡顿感。

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%A7%8B%E7%BB%88%E5%90%B8%E9%99%84%E5%88%B0%E7%BD%91%E6%A0%BC)

始终吸附到网格

- **默认值**：禁用
- **功能**：在此选项没有启用时，你可以按住 `Shift` 键来使节点边缘和网格对齐，在启用后则无需按住 `Shift` 键即可自动对齐网格

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%90%B8%E9%99%84%E7%BD%91%E6%A0%BC%E5%A4%A7%E5%B0%8F)

吸附网格大小

- **范围**：1 - 500
- **功能**：在启用自动吸附或者按住 `Shift` 键进行节点的移动时，这个参数会决定吸附的网格大小，默认值为 10，你可以根据你的需求进行调整。

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%90%AF%E7%94%A8%E5%BF%AB%E9%80%9F%E7%BC%A9%E6%94%BE%E5%BF%AB%E6%8D%B7%E9%94%AE)

启用快速缩放快捷键

- **默认值**：启用
- **功能**：启用 `Ctrl + Shift + 鼠标左键拖拽` 的快速缩放功能，提供更快速的缩放操作方式

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E6%98%BE%E7%A4%BA%E5%9B%BE%E5%BD%A2%E7%94%BB%E5%B8%83%E8%8F%9C%E5%8D%95)

显示图形画布菜单

- **默认值**：启用
- **功能**：控制是否显示右下角的画布菜单

画布菜单位于整个 ComfyUI 界面的右下角，包含了画布的缩放、临时隐藏所有连线、快速缩放工作流到适应画布等操作，如下图所示 ![显示图形画布菜单](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/canvas_menu.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=23c8c2f94f2befbfc9cd3a484140af5b)

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E7%94%BB%E5%B8%83%E7%BC%A9%E6%94%BE%E9%80%9F%E5%BA%A6)

画布缩放速度

- **默认值**：1.1
- **范围**：1.01 - 2.5
- **功能**：控制画布缩放的速度，调整鼠标滚轮缩放的敏感度

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%9C%A8%E5%B7%A6%E4%B8%8B%E8%A7%92%E6%98%BE%E7%A4%BA%E7%94%BB%E5%B8%83%E4%BF%A1%E6%81%AF%EF%BC%88fps%E7%AD%89%EF%BC%89)

在左下角显示画布信息（fps等）

- **默认值**：启用
- **功能**：控制是否在左下角显示画布信息，显示性能指标如 FPS 等

![快速缩放](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/canvas-info.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=5ed9833f409780098accd32464b864fe)

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E4%B8%8A%E4%B8%8B%E6%96%87%E8%8F%9C%E5%8D%95)

上下文菜单

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E6%94%BE%E5%A4%A7%E6%97%B6%E7%BC%A9%E6%94%BE%E8%8A%82%E7%82%B9%E7%BB%84%E5%90%88%E9%83%A8%E4%BB%B6%E8%8F%9C%E5%8D%95%EF%BC%88%E5%88%97%E8%A1%A8%EF%BC%89)

放大时缩放节点组合部件菜单（列表）

- **默认值**：启用
- **功能**：控制是否在放大时显示节点组合部件菜单（列表），允许用户选择节点组合部件

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E7%94%BB%E9%9D%A2)

画面

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E8%BF%9E%E7%BA%BF%E6%B8%B2%E6%9F%93%E6%A8%A1%E5%BC%8F)

连线渲染模式

- **默认值**：2（Spline样条线）
- **选项**：直线、线性、样条线、隐藏
- **功能**：设置连线的渲染样式，控制节点间连线的视觉样式

![连线渲染模式](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/link-render-mode.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=b5ab460adf08e167a83fb640d5c5a4bb)

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E7%BB%84)

组

这部分的设置主要和节点组功能相关 ![节点组](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/node-group.png?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=02765d28e1720e5cc0bc2f6a1f70ab02)

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%8F%8C%E5%87%BB%E7%BB%84%E6%A0%87%E9%A2%98%E4%BB%A5%E7%BC%96%E8%BE%91)

双击组标题以编辑

- **默认值**：启用
- **功能**：控制是否可以双击节点标题进行编辑，允许用户重命名节点，图中标注为 `1` 的部分

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%88%86%E7%BB%84%E9%80%89%E4%B8%AD%E8%8A%82%E7%82%B9%E5%A1%AB%E5%85%85)

分组选中节点填充

- **默认值**：10
- **范围**：0 - 100
- **功能**：设置分组选中节点时的内边距，控制分组框与节点间的间距，图中标注为 `2` 箭头标注部分

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E8%BF%9E%E7%BA%BF)

连线

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E9%93%BE%E6%8E%A5%E4%B8%AD%E7%82%B9%E6%A0%87%E8%AE%B0)

链接中点标记

- **默认值**：Circle（圆形）
- **选项**：无、圆形、箭头
- **功能**：设置链接中点的标记样式，在链接中点显示方向指示

![连线渲染模式](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/link-midpoint.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=119b8c37616b50cda464333cbc87d2d6)

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E9%87%8A%E6%94%BE%E9%93%BE%E6%8E%A5)

释放链接

这部分的菜单目前主要控制当链接连线释放时的相关操作，目前两个相关操作为： **释放后会出现和当前输入 / 输出相关的节点推荐列表** **释放后会启动搜索框** 

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E9%93%BE%E6%8E%A5%E9%87%8A%E6%94%BE%E5%8A%A8%E4%BD%9C%EF%BC%88shift%E9%94%AE%EF%BC%89)

链接释放动作（Shift键）

- **默认值**： 搜索框
- **选项**： 上下文菜单、搜索框、无操作
- **功能**：设置按住Shift键释放链接时的动作，按住Shift释放链接时的特殊行为

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E9%93%BE%E6%8E%A5%E9%87%8A%E6%94%BE%E5%8A%A8%E4%BD%9C%EF%BC%88%E6%97%A0%E4%BF%AE%E9%A5%B0%E9%94%AE%EF%BC%89)

链接释放动作（无修饰键）

- **默认值**： 上下文菜单
- **选项**： 上下文菜单、搜索框、无操作
- **功能**：设置释放链接时的默认动作，控制拖拽链接后释放时的行为

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E8%8A%82%E7%82%B9)

节点

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%A7%8B%E7%BB%88%E6%94%B6%E7%BC%A9%E6%96%B0%E8%8A%82%E7%82%B9)

始终收缩新节点

- **默认值**：启用
- **功能**：控制是否在创建新节点时自动收缩，从而让节点能够始终显示最小的尺寸，但可能会导致添加时有些文本显示会被截断，需要手动调整节点大小

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%90%AF%E7%94%A8dom%E5%85%83%E7%B4%A0%E8%A3%81%E5%89%AA%EF%BC%88%E5%90%AF%E7%94%A8%E5%8F%AF%E8%83%BD%E4%BC%9A%E9%99%8D%E4%BD%8E%E6%80%A7%E8%83%BD%EF%BC%89)

启用DOM元素裁剪（启用可能会降低性能）

- **默认值**：启用
- **功能**：启用DOM元素裁剪（可能影响性能），优化渲染但可能降低性能

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E4%B8%AD%E9%94%AE%E5%8D%95%E5%87%BB%E5%88%9B%E5%BB%BA%E6%96%B0%E7%9A%84%E8%BD%AC%E6%8E%A5%E7%82%B9)

中键单击创建新的转接点

- **默认值**：启用
- **功能**：中键点击时创建新的重路由节点，快速创建用于整理连线的重路由节点

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%88%A0%E9%99%A4%E8%8A%82%E7%82%B9%E6%97%B6%E4%BF%9D%E7%95%99%E8%BF%9E%E7%BA%BF)

删除节点时保留连线

- **默认值**：启用
- **功能**：删除中间节点时自动绕过连接，删除节点时尝试重新连接其输入输出链接

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%90%B8%E9%99%84%E9%AB%98%E4%BA%AE%E8%8A%82%E7%82%B9)

吸附高亮节点

- **默认值**：启用
- **功能**：拖拽链接到节点时高亮显示节点，提供视觉反馈，显示可连接的节点,启用后效果如下图，对应链接的一侧会显示高亮的样式

![吸附高亮节点](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/highlights-node.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=242f3b88d95229d99744f720cf86c935)

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E8%BF%9E%E7%BA%BF%E8%87%AA%E5%8A%A8%E5%90%B8%E9%99%84%E5%88%B0%E8%8A%82%E7%82%B9%E6%8E%A5%E5%8F%A3)

连线自动吸附到节点接口

- **默认值**：启用
- **功能**：拖拽链接到节点上时自动吸附到可用插槽，简化连接操作，自动找到合适的输入插槽

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%90%AF%E7%94%A8%E5%B7%A5%E5%85%B7%E6%8F%90%E7%A4%BA)

启用工具提示

- **默认值**：启用
- **功能**：在部分节点信息中会包含一些工具提示，包含了一些参数说明等，当启用后会在鼠标悬停时显示这些工具提示，如下图

![工具提示](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/interface/setting/lite-graph/tooltips.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=df329458465d6f20efea955e638c9656)

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%B7%A5%E5%85%B7%E6%8F%90%E7%A4%BA%E5%BB%B6%E8%BF%9F)

工具提示延迟

- **默认值**：500
- **功能**：控制工具提示的延迟时间，单位为毫秒，设置为0表示立即显示工具提示

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E8%8A%82%E7%82%B9%E5%88%B6%E4%BD%9C%E5%91%A8%E6%9C%9F%E6%A0%87%E7%AD%BE)

节点制作周期标签

- **默认值**：ShowAll（显示全部）
- **功能**：控制节点生命周期标记的显示，显示节点的状态信息

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E8%8A%82%E7%82%B9id%E6%A0%87%E7%AD%BE)

节点ID标签

- **默认值**：None（不显示）
- **功能**：控制节点ID标记的显示，显示节点的唯一标识符

![节点ID标签](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/node-id-badge.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=ca8e1edfff6c7673f1432ba0ac2edde5)

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E8%8A%82%E7%82%B9%E6%BA%90%E6%A0%87%E7%AD%BE)

节点源标签

- **选项**：
 - None（不显示）
 - HideBuiltIn（隐藏内置）
 - ShowAll（显示全部）
- **功能**：控制节点源标记的显示模式，显示节点来源信息,对应的显示效果如下图，如果显示全部则会显示自定义节点和内置节点的标签，方便你判断对应的节点来源，对应小狐狸标志为 ComfyUI 内置节点

![节点源标签](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/node-source-badge.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=383afc337b63f52be2f8d3cb9e7c4ed7)

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%8F%8C%E5%87%BB%E8%8A%82%E7%82%B9%E6%A0%87%E9%A2%98%E4%BB%A5%E7%BC%96%E8%BE%91)

双击节点标题以编辑

- **默认值**：启用
- **功能**：控制是否可以双击节点标题进行编辑，允许用户重命名节点

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E8%8A%82%E7%82%B9%E7%BB%84%E4%BB%B6)

节点组件

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E6%B5%AE%E7%82%B9%E7%BB%84%E4%BB%B6%E5%9B%9B%E8%88%8D%E4%BA%94%E5%85%A5%E7%9A%84%E5%B0%8F%E6%95%B0%E4%BD%8D%E6%95%B0-0-=-%E8%87%AA%E5%8A%A8)

浮点组件四舍五入的小数位数 \[0 = 自动\]

- **默认值**：0（自动）
- **范围**：0 - 6
- **功能**：设置浮点小部件四舍五入的小数位数，0表示自动，需要页面重新加载

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E7%A6%81%E7%94%A8%E9%BB%98%E8%AE%A4%E6%B5%AE%E7%82%B9%E7%BB%84%E4%BB%B6%E5%9B%9B%E8%88%8D%E4%BA%94%E5%85%A5)

禁用默认浮点组件四舍五入

- **默认值**：禁用
- **功能**：控制是否禁用默认的浮点小部件四舍五入，需要页面重新加载，当节点后端设置了四舍五入时无法禁用

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E7%A6%81%E7%94%A8%E8%8A%82%E7%82%B9%E7%BB%84%E4%BB%B6%E6%BB%91%E5%9D%97)

禁用节点组件滑块

- **默认值**：禁用
- **功能**：控制是否禁用节点小部件中的滑块控件，强制使用文本输入而非滑块

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E9%A2%84%E8%A7%88%E5%9B%BE%E5%83%8F%E6%A0%BC%E5%BC%8F)

预览图像格式

- **默认值**：空字符串（使用原格式）
- **功能**：设置图像小部件中预览图像的格式，转换为轻量级格式如 webp、jpeg 等

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%9C%A8%E5%9B%BE%E5%83%8F%E9%A2%84%E8%A7%88%E4%B8%8B%E6%96%B9%E6%98%BE%E7%A4%BA%E5%AE%BD%E5%BA%A6%C3%97%E9%AB%98%E5%BA%A6)

在图像预览下方显示宽度×高度

- **默认值**：启用
- **功能**：在图像预览下方显示宽度×高度信息，显示图像的尺寸信息

![在图像预览下方显示宽度×高度](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/show-size.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=e7fdfd5227158a413b5b0051a6e171bf)

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E6%8C%87%E9%92%88)

指针

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%90%AF%E7%94%A8%E8%A7%A6%E6%8E%A7%E6%9D%BF%E6%89%8B%E5%8A%BF)

启用触控板手势

- **默认值**：启用
- **功能**：此设置为画布启用触控板模式，允许使用双指捏合缩放和拖动。

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E5%8F%8C%E5%87%BB%E9%97%B4%E9%9A%94%EF%BC%88%E6%9C%80%E5%A4%A7%EF%BC%89)

双击间隔（最大）

- **默认值**：300
- **功能**：双击的两次点击之间的最大时间(毫秒)。增加此值有助于解决双击有时未被识别的问题。

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E6%8C%87%E9%92%88%E7%82%B9%E5%87%BB%E6%BC%82%E7%A7%BB%E5%BB%B6%E8%BF%9F)

指针点击漂移延迟

- **默认值**：150
- **功能**：按下指针按钮后，忽略指针移动的最大时间(毫秒)。有助于防止在点击时意外移动鼠标。

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E6%8C%87%E9%92%88%E7%82%B9%E5%87%BB%E6%BC%82%E7%A7%BB%EF%BC%88%E8%B7%9D%E7%A6%BB%EF%BC%89)

指针点击漂移（距离）

- **默认值**：6
- **功能**：如果指针在按住按钮时移动超过此距离，则视为拖动(而不是点击)。有助于防止在点击时意外移动鼠标

## 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E9%87%8D%E6%96%B0%E8%B7%AF%E7%94%B1)

重新路由

### 

[​](https://docs.comfy.org/zh/interface/settings/lite-graph#%E9%87%8D%E6%96%B0%E8%B7%AF%E7%94%B1%E6%A0%B7%E6%9D%A1%E5%81%8F%E7%A7%BB)

重新路由样条偏移

- **默认值**：20
- **功能**：用于确定重路由节点两侧的曲线的平滑程度，值越大，曲线越平滑，值越小，曲线越尖锐

![重新路由样条偏移](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/reroute-spline-offset.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=a76bc935bc5e37fe1b3c99129c7b5fe3)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/interface/settings/lite-graph.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/interface/settings/lite-graph)

[Comfy 设置\\ \\ 上一页](https://docs.comfy.org/zh/interface/settings/comfy) [ComfyUI 外观设置\\ \\ 下一页](https://docs.comfy.org/zh/interface/appearance)

Ctrl+I