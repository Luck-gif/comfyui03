# Source: https://docs.comfy.org/zh/troubleshooting/custom-node-issues

关于自定义节点问题排查，本篇文档的总体思路如下：

## 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E5%A6%82%E4%BD%95%E7%A6%81%E7%94%A8%E6%89%80%E6%9C%89%E7%9A%84%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9%EF%BC%9F)

如何禁用所有的自定义节点？

- 桌面版

- 手动安装

- 便携版

从设置菜单中启动禁用自定义节点的 Comfy 桌面版![设置菜单-禁用自定义节点](https://mintcdn.com/dripart/m_j0YaT73n4HzDG4/images/zh/troubleshooting/desktop-diable-custom-node.jpg?fit=max&auto=format&n=m_j0YaT73n4HzDG4&q=85&s=a797a26c3413a3880b0ffeb748d969cd)或手动运行服务器：

```
cd path/to/your/comfyui
python main.py --disable-all-custom-nodes
```

```
cd ComfyUI
python main.py --disable-all-custom-nodes
```

- 修改 \`.bat\` 文件（推荐）

- 通过命令行

打开便携版所在的文件夹，找到 `run_nvidia_gpu.bat` 或者 `run_cpu.bat` 文件![修改 .bat 文件](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/Portable-disable-custom-nodes.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=e5e98abac0f8b4525791042bc4727f3b)

1. 复制 `run_nvidia_gpu.bat` 或者 `run_cpu.bat` 文件并重命名为 `run_nvidia_gpu_disable_custom_nodes.bat`
2. 使用记事本打开复制后的文件
3. 在文件中添加 `--disable-all-custom-nodes` 参数，或者复制下面的参数保存到 txt 文件中后将文件后缀名改为 `.bat`

```
.\python_embeded\python.exe -s ComfyUI\main.py --disable-all-custom-nodes  --windows-standalone-build
pause
```

4. 保存文件并关闭
5. 双击运行文件，如果一切正常，你应该会看到 ComfyUI 启动，并且自定义节点被禁用

![ComfyUI troubleshooting](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/portable-disable-custom-nodes-cml-1.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=168ab7a2fa8c72a324b13e7aa0605721)

1. 进入便携版所在的文件夹
2. 通过右键菜单 → 打开终端 来打开命令行

![ComfyUI troubleshooting](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/portable-disable-custom-nodes-cml-2.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=e94076e9febdd73b763aa4ad31eff68b)3\. 确保在命令行中文件夹名称是当前便携版所在的文件目录 4. 输入以下命令,来通过便携版的 python 来启动 ComfyUI 并禁用自定义节点

```
.\python_embeded\python.exe -s ComfyUI\main.py --disable-all-custom-nodes
```

**结果：**

- ✅ **问题消失**：自定义节点导致问题 → 继续步骤 2
- ❌ **问题仍然存在**：不是自定义节点问题 → [报告问题](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E6%8A%A5%E5%91%8A%E9%97%AE%E9%A2%98)

## 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E4%BA%8C%E5%88%86%E6%B3%95)

二分法

在本篇中我们将会介绍使用二分搜索来进行自定义节点问题排查的思路，也就是一次排查一半的自定义节点，直到定位到导致问题的自定义节点 具体思路清参考下面的流程图，即每次启用所有未启用节点的一半，看看对应的问题是否出现，直到定位到对应的自定义节点是哪个

## 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E4%B8%A4%E7%A7%8D%E6%8E%92%E6%9F%A5%E6%96%B9%E6%B3%95)

两种排查方法

在本篇文档中，我们将排查的自定义节点分为两类 ![自定义节点类型](https://mintcdn.com/dripart/m_j0YaT73n4HzDG4/images/zh/troubleshooting/custom_node_type.jpg?fit=max&auto=format&n=m_j0YaT73n4HzDG4&q=85&s=a0eb4ae12771315e793fde2d0d2618ee)

- A:包含前端扩展的自定义节点
- B: 常规节点

首先让我们先了解不同类型的自定义节点可能导致的问题和原因

- 自定义节点前端扩展导致的问题

- 普通自定节点问题

对于自定义节点我们又特别需要对包含前端扩展的自定义节点进行优先排查，这类节点导致的问题是最多的, 他们主要的冲突是与 ComfyUI 前端版本更新产生的冲突。常见的一些问题有:

- 工作流无法执行
- 节点预览图丢失
- UI元素错位
- 无法进入 ComfyUI 前端
- UI 完全损坏或显示空白屏幕
- 无法和 ComfyUI 后端正常通信
- 节点之间的连线无法正常工作
- 等等

常见这类节点导致的原因是因为：

- 我们在对前端进行更新过程中进行了一些修改调整，这些自定义节点没有及时更新
- 用户常常在更新过程中只是更新了 ComfyUI 并没有对自定义节点进行同步升级，虽然作者进行了更新，但是用户并没有在使用最新的兼容版本
- 作者停止了维护，导致对应的自定义节点扩展无法和前端相互兼容

如果问题不是由于自定义节点的前端扩展导致，那么更多会出现在依赖问题上，这类常见的问题会有：

- 控制台/日志中出现”Failed to import”（导入失败）错误
- 安装工作流缺失的节点后重启后任然显示丢失
- ComfyUI 崩溃或无法启动
- 等

常见的这类错误导致的原因有：

- 自定义节点还需要安装额外的 wheel 比如 ComfyUI-Nunchaku
- 自定义使用了严格的依赖版本比如 `torch==2.4.1` 但是其它插件使用的是 `torch>=2.4.2` 在安装对应自定义节点以后后另外一个节点的依赖就冲突了
- 网络问题导致的对应依赖没有安装成功

如果问题发生在 python 环境的相互依赖上，版本等，这类问题处理起来需要一定的 python 环境知识，需要懂得如何在 python 环境中进行依赖的安装和卸载，这类问题处理起来会相对复杂一些

## 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E4%BD%BF%E7%94%A8%E4%BA%8C%E5%88%86%E6%B3%95%E8%BF%9B%E8%A1%8C%E6%8E%92%E6%9F%A5)

使用二分法进行排查

这两种上面两种不同的自定义节点问题里，自定义节点前端扩展和 ComfyUI 的冲突较为常见，我们会优先排查这类节点，后续的整体的问题排查思路如下

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#1-%E6%8E%92%E6%9F%A5%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9%E7%9A%84%E5%89%8D%E7%AB%AF%E6%89%A9%E5%B1%95)

1.排查自定义节点的前端扩展

1

禁用所有插件的前端扩展

![禁用所有插件的前端扩展](https://mintcdn.com/dripart/m_j0YaT73n4HzDG4/images/zh/troubleshooting/disable_3rd_party.jpg?fit=max&auto=format&n=m_j0YaT73n4HzDG4&q=85&s=609f8e3b1b56aa827c77f1f4802da648)在启动 ComfyUI 后，在设置菜单中找到 `扩展` 菜单，并参考上图步骤禁用所有第三方扩展

2

重启一次 ComfyUI

在首次禁用前端扩展后，建议重启一次 ComfyUI 来保证能够顺利地禁用所有的前端扩展加载

- 如果问题消失，那么问题就是由自定义节点的前端扩展引起的，我们可以继续进行下一步进行二分法进行排查
- 如果问题仍然存在，那么问题就不是由自定义节点的前端扩展引起的，请参考本文另外一部分自定义节点扩展问题排查的思路

3

使用二分搜索定位问题节点

使用本文开头提到的方法来进行问题排查，一次启用一半的自定义节点，直到找到导致问题的自定义节点![启用前端扩展](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/enable_extensions.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=9ba859462bdd883cdecd0ab8df40ad62)参考图片，对一半的前端扩展进行启用，另外如果对应的扩展名称都相似，那么说明他们是来自同一个自定义节点的前端扩展

4

后续处理

如果找到问题自定义节点请参考本文的问题修复部分来进行自定义节点的问题修复

使用这种方法，你不用多次重启 ComfyUI 仅需要在每次启用 / 禁用自定义节点的前端扩展后重载 ComfyUI 即可, 而且你的排查范围也只是在有前端扩展的节点里，会大大缩小节点排查范围

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#2-%E9%80%9A%E7%94%A8%E7%9A%84%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9%E6%8E%92%E6%9F%A5%E6%96%B9%E6%B3%95)

2\. 通用的自定义节点排查方法

1

使用二分搜索定位自定义节点

对于二分搜索定位的方法，除了手动之外我们也有使用 comfy-cli 来进行自动化的二分搜索，具体方法如下：

- 使用 Comfy CLI（推荐）

- 手动二分搜索

使用 Comfy CLI 需要你具有一定的命令行使用经验，如果你对此不擅长，请使用手动二分搜索如果你已安装 [Comfy CLI](https://docs.comfy.org/zh/comfy-cli/getting-started)，那么 Comfy CLI 可以允许你使用自动化的二分工具来找到有问题的节点：

```
# 开始二分会话
comfy-cli node bisect start

# 按照提示操作：
# - 使用当前启用的节点集测试 ComfyUI
# - 如果问题消失，标记为 'good'：comfy-cli node bisect good
# - 如果问题仍然存在，标记为 'bad'：comfy-cli node bisect bad
# - 重复直到识别出有问题的节点

# 完成后重置
comfy-cli node bisect reset
```

二分工具将自动启用/禁用节点并引导你完成整个过程。

开始之前，请**创建备份**你的 custom\_nodes 文件夹，以防出现问题。

如果你更喜欢手动操作或没有安装 Comfy CLI，请按照以下步骤操作：

1

创建临时文件夹

在开始前先进入 `<你的安装位置>\ComfyUI\` 文件夹

- Windows

- macOS/Linux

- 云端/Colab

- **备份所有自定义节点**: 将 `custom_nodes` 复制并重命名为 `custom_nodes_backup`
- **创建临时文件夹**: 创建一个名为 `custom_nodes_temp` 的文件夹

或者使用下面的命令行来进行备份

```
# 创建备份和临时文件夹
mkdir "%USERPROFILE%\custom_nodes_backup"
mkdir "%USERPROFILE%\custom_nodes_temp"

# 首先备份所有内容
xcopy "custom_nodes\*" "%USERPROFILE%\custom_nodes_backup\" /E /H /Y
```

手动备份 custom\_nodes 文件夹 或使用下面的命令行来进行备份

```
# 创建备份和临时文件夹
mkdir ~/custom_nodes_backup
mkdir ~/custom_nodes_temp

# 备份所有内容
cp -r custom_nodes/* ~/custom_nodes_backup/
```

```
# 创建备份和临时文件夹
mkdir /content/custom_nodes_backup
mkdir /content/custom_nodes_temp

# 首先备份所有内容
cp -r /content/ComfyUI/custom_nodes/* /content/custom_nodes_backup/
```

2

列出所有自定义节点

- Windows

- macOS/Linux

- 云端/Colab

由于 Windows 有可视化界面你可以忽略这一步，除非你只是使用命令行

```
dir custom_nodes
```

```
ls custom_nodes/
```

```
ls /content/ComfyUI/custom_nodes/
```

3

将节点分成两半

假设你有 8 个自定义节点。将前一半移动到临时存储：

- Windows

- macOS/Linux

- 云端/Colab

```
# 将前一半（节点 1-4）移动到临时文件夹
move "custom_nodes\node1" "%USERPROFILE%\custom_nodes_temp\"
move "custom_nodes\node2" "%USERPROFILE%\custom_nodes_temp\"
move "custom_nodes\node3" "%USERPROFILE%\custom_nodes_temp\"
move "custom_nodes\node4" "%USERPROFILE%\custom_nodes_temp\"
```

```
# 将前一半（节点 1-4）移动到临时文件夹
mv custom_nodes/node1 ~/custom_nodes_temp/
mv custom_nodes/node2 ~/custom_nodes_temp/
mv custom_nodes/node3 ~/custom_nodes_temp/
mv custom_nodes/node4 ~/custom_nodes_temp/
```

```
# 将前一半（节点 1-4）移动到临时文件夹
mv /content/ComfyUI/custom_nodes/node1 /content/custom_nodes_temp/
mv /content/ComfyUI/custom_nodes/node2 /content/custom_nodes_temp/
mv /content/ComfyUI/custom_nodes/node3 /content/custom_nodes_temp/
mv /content/ComfyUI/custom_nodes/node4 /content/custom_nodes_temp/
```

4

测试 ComfyUI

正常启动 ComfyUI

```
python main.py
```

5

解释结果

- **问题仍然存在**：问题在剩余节点（5-8）中
- **问题消失**：问题在移动的节点（1-4）中

6

缩小范围

- 如果问题仍然存在：将剩余节点的一半（例如节点 7-8）移动到临时文件夹
- 如果问题消失：将临时节点的一半（例如节点 3-4）移回 custom\_nodes

7

重复直到找到单个有问题的节点

- 重复直到找到单个有问题的节点

## 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E4%BF%AE%E5%A4%8D%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9%E9%97%AE%E9%A2%98)

修复自定义节点问题

一旦你识别出有问题的自定义节点：

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E9%80%89%E9%A1%B9-1%E6%9B%B4%E6%96%B0%E8%8A%82%E7%82%B9)

选项 1:更新节点

1. 检查 ComfyUI 管理器中是否有可用更新
2. 更新节点并再次测试

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E9%80%89%E9%A1%B9-2%E6%9B%BF%E6%8D%A2%E8%8A%82%E7%82%B9)

选项 2:替换节点

1. 寻找具有类似功能的替代自定义节点
2. 查看 [ComfyUI 注册表](https://registry.comfy.org) 寻找替代方案

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E9%80%89%E9%A1%B9-3%E6%8A%A5%E5%91%8A%E9%97%AE%E9%A2%98)

选项 3:报告问题

联系自定义节点开发者：

1. 找到节点的 GitHub 仓库
2. 创建问题并包含：
 - 你的 ComfyUI 版本
 - 错误消息/日志
 - 重现步骤
 - 你的操作系统

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E9%80%89%E9%A1%B9-4%E7%A7%BB%E9%99%A4%E8%8A%82%E7%82%B9)

选项 4:移除节点

如果没有修复可用且你不需要该功能：

1. 从 `custom_nodes/` 中移除有问题的节点
2. 重启 ComfyUI

## 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E6%8A%A5%E5%91%8A%E9%9D%9E%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9%E5%AF%BC%E8%87%B4%E7%9A%84%E9%97%AE%E9%A2%98)

报告非自定义节点导致的问题

如果问题不是由自定义节点引起的，请参考通过[故障排除概述](https://docs.comfy.org/zh/troubleshooting/overview)了解其他常见问题。

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8A%82%E7%82%B9%E7%89%B9%E5%AE%9A%E9%97%AE%E9%A2%98)

自定义节点特定问题

联系自定义节点开发者：

- 找到节点的 GitHub 仓库
- 创建问题并包含你的 ComfyUI 版本、错误消息、重现步骤和操作系统
- 查看节点文档了解已知问题

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#comfyui-%E6%A0%B8%E5%BF%83%E9%97%AE%E9%A2%98)

ComfyUI 核心问题

- **GitHub**：[ComfyUI Issues](https://github.com/Comfy-Org/ComfyUI/issues)
- **论坛**：[官方 ComfyUI 论坛](https://forum.comfy.org/)

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E6%A1%8C%E9%9D%A2%E5%BA%94%E7%94%A8%E9%97%AE%E9%A2%98)

桌面应用问题

- **GitHub**：[ComfyUI 桌面问题](https://github.com/Comfy-Org/desktop/issues)

### 

[​](https://docs.comfy.org/zh/troubleshooting/custom-node-issues#%E5%89%8D%E7%AB%AF%E9%97%AE%E9%A2%98)

前端问题

- **GitHub**：[ComfyUI 前端问题](https://github.com/Comfy-Org/ComfyUI_frontend/issues)

对于一般安装、模型或性能问题，请参见我们的[故障排除概述](https://docs.comfy.org/zh/troubleshooting/overview)和[模型问题](https://docs.comfy.org/zh/troubleshooting/model-issues)页面。

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/troubleshooting/custom-node-issues.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/troubleshooting/custom-node-issues)

[如何排查和解决 ComfyUI 中模型相关的问题\\ \\ 上一页](https://docs.comfy.org/zh/troubleshooting/model-issues) [贡献指南\\ \\ 下一页](https://docs.comfy.org/zh/community/contributing)

Ctrl+I