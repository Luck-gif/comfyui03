# Source: https://docs.comfy.org/zh/installation/desktop/usage/manage

## 

[​](https://docs.comfy.org/zh/installation/desktop/usage/manage#%E7%AE%A1%E7%90%86%E9%9D%A2%E6%9D%BF)

管理面板

管理面板内容因实例类型而异。本页截图演示的是**本地独立安装**版本的界面。云端和远程连接实例的标签页和设置较少。 在实例卡片的 ⋮ 菜单中选择 **Manage** 打开设置面板。 ![进入管理面板](https://mintcdn.com/dripart/nieA_of_7hwqPqsM/images/desktop/usage/instance_settings_00.png?fit=max&auto=format&n=nieA_of_7hwqPqsM&q=85&s=7069079b3cd67b0601b336a0decdd6d8)

- 打开 **Chooser** 视图（显示所有实例的主界面）
- 点击实例卡片上的 ⋮ 图标
- 从菜单选择 **Manage**

面板包含六个标签页：

### 

[​](https://docs.comfy.org/zh/installation/desktop/usage/manage#%E6%9B%B4%E6%96%B0%EF%BC%88update%EF%BC%89)

更新（Update）

![更新](https://mintcdn.com/dripart/nieA_of_7hwqPqsM/images/desktop/usage/instance_settings_01_update.png?fit=max&auto=format&n=nieA_of_7hwqPqsM&q=85&s=748eff9f89b69d53f4f3b55432d38334) 查看当前版本、检查更新、配置更新频道。

- **版本**：显示当前已安装版本及是否为最新。
- **上次检查**：显示上次检查更新时间。
- **检查更新**：手动检查新版本。
- **更新频道**：从下拉菜单选择：
 - **Stable** — 经过测试的版本，推荐大多数用户使用。默认选项。
 - **Latest on GitHub** — GitHub master 分支的最新提交。

### 

[​](https://docs.comfy.org/zh/installation/desktop/usage/manage#%E5%90%AF%E5%8A%A8%E5%8F%82%E6%95%B0%EF%BC%88startup-args%EF%BC%89)

启动参数（Startup Args）

![启动参数](https://mintcdn.com/dripart/nieA_of_7hwqPqsM/images/desktop/usage/instance_settings_02_startup_args.png?fit=max&auto=format&n=nieA_of_7hwqPqsM&q=85&s=e24bdb16bce09e110d9e49360afda607) 配置启动 CLI 参数、启动模式、浏览器缓存共享方式、端口冲突行为和环境变量。

- **启动参数**：自定义 CLI 参数（如 `--enable-manager`）。点击齿轮图标查看选项。
- **启动模式**：选择 **应用窗口** 或 **浏览器标签页**。
- **浏览器缓存**：**此安装独有** 或 **跨实例共享**。
- **端口被占用时**：**询问如何处理**、**自动选择不同端口** 或 **启动失败**。
- **环境变量**：点击 **\+ 添加变量** 添加自定义环境变量。

## 启动参数参考

查看 ComfyUI 启动参数的完整列表。

### 

[​](https://docs.comfy.org/zh/installation/desktop/usage/manage#%E5%BF%AB%E7%85%A7%EF%BC%88snapshots%EF%BC%89)

快照（Snapshots）

![快照](https://mintcdn.com/dripart/nieA_of_7hwqPqsM/images/desktop/usage/instance_settings_03_snapshots.png?fit=max&auto=format&n=nieA_of_7hwqPqsM&q=85&s=079a173c4b066f97aa4cb88fb5bc0ac4) 查看、导入、导出和创建快照。每条记录显示版本变更和包统计。

- **时间线**：按时间顺序列出所有快照，显示版本变更和统计。
- **最新**：显示最近快照的创建时间。
- **导入**：从文件导入快照。
- **导出全部**：备份导出所有快照。
- **创建快照**：随时手动创建新快照。
- 每个快照条目显示：
 - 版本变更（如 `v0.20.1 → v0.24.1`）
 - 包变更数
 - 节点和包数量统计
 - **导出** 和 **删除** 按钮

## 完整快照管理

了解自动快照、快照对比和完整的快照管理功能。

### 

[​](https://docs.comfy.org/zh/installation/desktop/usage/manage#%E5%AD%98%E5%82%A8%EF%BC%88storage%EF%BC%89)

存储（Storage）

![存储](https://mintcdn.com/dripart/nieA_of_7hwqPqsM/images/desktop/usage/instance_settings_04_storage.png?fit=max&auto=format&n=nieA_of_7hwqPqsM&q=85&s=31435bc61e15b0da07cf8ec62515fcab) 配置共享模型和输入/输出目录的使用开关，查看共享模型列表及 Primary 目录。

- **使用共享模型**：切换此实例是否使用共享模型目录。
- **使用共享输入/输出文件夹**：切换此实例是否使用共享输入输出路径。
- **共享模型**：列出所有共享模型目录。**主要**目录为新模型默认保存位置。详见[设置存储](https://docs.comfy.org/zh/installation/desktop/usage/settings#storage)。
- **输入目录**：此实例查找输入文件的目录。
- **输出目录**：此实例保存生成结果的目录。

### 

[​](https://docs.comfy.org/zh/installation/desktop/usage/manage#%E6%8E%A7%E5%88%B6%E5%8F%B0%EF%BC%88console%EF%BC%89)

控制台（Console）

![控制台](https://mintcdn.com/dripart/nieA_of_7hwqPqsM/images/desktop/usage/instance_settings_05_console.png?fit=max&auto=format&n=nieA_of_7hwqPqsM&q=85&s=257924bc82578b4702213dcc31e69f8a) 实时查看 ComfyUI 后端进程输出，用于调试启动日志和错误。 实时终端，显示 ComfyUI 后端进程输出。

- 可用于调试，实时查看启动日志、错误和 Python 输出。

### 

[​](https://docs.comfy.org/zh/installation/desktop/usage/manage#%E5%85%B3%E4%BA%8E%EF%BC%88about%EF%BC%89)

关于（About）

![关于](https://mintcdn.com/dripart/nieA_of_7hwqPqsM/images/desktop/usage/instance_settings_05_about.png?fit=max&auto=format&n=nieA_of_7hwqPqsM&q=85&s=4e6ed3c2e81e310bf0330fe898341403) 查看安装详情：ComfyUI 版本、硬件、Python 和 PyTorch 版本、磁盘路径和用量。

- **当前版本**：已安装的 ComfyUI 版本。
- **硬件**：检测到的硬件（如 `Apple Silicon (MPS)`）。
- **Python**：捆绑的 Python 版本。
- **PyTorch**：包含的 PyTorch 版本。
- **位置**：磁盘上的完整安装路径。点击复制按钮复制。
- **磁盘使用量**：安装占用的磁盘空间。

## 

[​](https://docs.comfy.org/zh/installation/desktop/usage/manage#%E5%AE%89%E8%A3%85%E6%93%8D%E4%BD%9C)

安装操作

右键点击安装卡片（或点击 ⋮ 图标）访问操作。详见[实例管理](https://docs.comfy.org/zh/installation/desktop/usage/instance-management)页面。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/installation/desktop/usage/manage.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/installation/desktop/usage/manage)

[快照管理\\ \\ 上一页](https://docs.comfy.org/zh/installation/desktop/usage/snapshots) [设置\\ \\ 下一页](https://docs.comfy.org/zh/installation/desktop/usage/settings)

⌘I