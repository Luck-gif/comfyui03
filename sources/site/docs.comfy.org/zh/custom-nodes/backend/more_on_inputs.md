# Source: https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs

## 

[​](https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs#%E9%9A%90%E8%97%8F%E8%BE%93%E5%85%A5)

隐藏输入

除了在客户端创建对应输入或小部件的 `required`（必需）和 `optional`（可选）输入外，还有三种 `hidden`（隐藏）输入选项，允许自定义节点从服务器请求特定信息。 这些选项通过在 `INPUT_TYPES` 的 `dict` 中返回 `hidden` 字段来访问，其签名为 `dict[str,str]`，可包含 `PROMPT`、`EXTRA_PNGINFO` 或 `UNIQUE_ID` 中的一个或多个。

```
@classmethod
def INPUT_TYPES(s):
    return {
        "required": {...},
        "optional": {...},
        "hidden": {
            "unique_id": "UNIQUE_ID",
            "prompt": "PROMPT", 
            "extra_pnginfo": "EXTRA_PNGINFO",
        }
    }
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs#unique_id)

UNIQUE\_ID

`UNIQUE_ID` 是节点的唯一标识符，与客户端节点的 `id` 属性相同。它通常用于客户端与服务器的通信（参见 [消息](https://docs.comfy.org/zh/development/comfyui-server/comms_messages#%E8%8E%B7%E5%8F%96%E5%BD%93%E5%89%8D%E8%8A%82%E7%82%B9-id-node-id)）。

### 

[​](https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs#prompt)

PROMPT

`PROMPT` 是客户端发送到服务器的完整提示（prompt）。详见 [prompt 对象](https://docs.comfy.org/zh/custom-nodes/js/javascript_objects_and_hijacking#prompt)。

### 

[​](https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs#extra_pnginfo)

EXTRA\_PNGINFO

`EXTRA_PNGINFO` 是一个字典，会被复制到任何保存的 `.png` 文件的元数据中。自定义节点可以将额外信息存储在该字典中用于保存（或作为与下游节点通信的一种方式）。

注意：如果 Comfy 启动时使用了 `disable_metadata` 选项，这些数据将不会被保存。

### 

[​](https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs#dynprompt)

DYNPROMPT

`DYNPROMPT` 是 `comfy_execution.graph.DynamicPrompt` 的一个实例。它与 `PROMPT` 不同，`DYNPROMPT` 可能会在执行过程中因 [节点扩展](https://docs.comfy.org/zh/custom-nodes/backend/expansion) 而发生变化。

`DYNPROMPT` 仅应在高级场景下使用（如在自定义节点中实现循环）。

## 

[​](https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs#%E7%81%B5%E6%B4%BB%E8%BE%93%E5%85%A5)

灵活输入

### 

[​](https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs#%E8%87%AA%E5%AE%9A%E4%B9%89%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B)

自定义数据类型

如果你希望在自定义节点之间传递数据，定义自定义数据类型会很有帮助。这几乎只需要为数据类型选择一个唯一的大写字符串名称，例如 `CHEESE`。 然后你可以在节点的 `INPUT_TYPES` 和 `RETURN_TYPES` 中使用 `CHEESE`，Comfy 客户端只允许 `CHEESE` 输出连接到 `CHEESE` 输入。`CHEESE` 可以是任意 Python 对象。 需要注意的一点是，由于 Comfy 客户端并不了解 `CHEESE`，你需要（除非为 `CHEESE` 定义了自定义小部件，这属于进阶话题）强制它作为输入而不是小部件。这可以通过输入选项字典中的 `forceInput` 选项实现：

```
@classmethod
def INPUT_TYPES(s):
    return {
        "required": { "my_cheese": ("CHEESE", {"forceInput":True}) }
    }
```

### 

[​](https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs#%E9%80%9A%E9%85%8D%E8%BE%93%E5%85%A5)

通配输入

```
@classmethod
def INPUT_TYPES(s):
    return {
        "required": { "anything": ("*",{})},
    }

@classmethod
def VALIDATE_INPUTS(s, input_types):
    return True
```

前端允许使用 `*` 表示该输入可以连接到任意来源。由于后端并未正式支持此功能，你可以通过在 `VALIDATE_INPUTS` 函数中接受名为 `input_types` 的参数来跳过类型校验。（详见 [VALIDATE\_INPUTS](https://docs.comfy.org/zh/custom-nodes/backend/server_overview#validate-inputs) 了解更多信息。） 节点需要自行处理传入的数据。

### 

[​](https://docs.comfy.org/zh/custom-nodes/backend/more_on_inputs#%E5%8A%A8%E6%80%81%E5%88%9B%E5%BB%BA%E7%9A%84%E8%BE%93%E5%85%A5)

动态创建的输入

如果输入是在客户端动态创建的，则无法在 Python 源码中定义。为了访问这些数据，我们需要一个 `optional` 字典，允许 Comfy 传递任意名称的数据。由于 Comfy 服务器

```
class ContainsAnyDict(dict):
    def __contains__(self, key):
        return True
...

@classmethod
def INPUT_TYPES(s):
    return {
        "required": {},
        "optional": ContainsAnyDict()
    }
...

def main_method(self, **kwargs):
    # 动态创建的输入数据会在 kwargs 字典中
```

感谢 rgthree 提供的这个 Python 小技巧！

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/custom-nodes/backend/more_on_inputs.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/custom-nodes/backend/more_on_inputs)

[图像、潜变量和蒙版\\ \\ 上一页](https://docs.comfy.org/zh/custom-nodes/backend/images_and_masks) [延迟求值\\ \\ 下一页](https://docs.comfy.org/zh/custom-nodes/backend/lazy_evaluation)

⌘I