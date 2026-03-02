# gemini-3-pro-image-preview 文生图（chat格式）API对接文档
## 接口概述
本接口为apicore.ai平台提供的**Gemini系列模型文生图chat格式接口**，基于类OpenAI的聊天接口格式实现文生图功能，推荐使用`gemini-3-pro-image-preview`模型，`gemini-2.5-flash-image`和`gemini-2.5-flash-image-hd`模型仅需修改模型名即可复用调用方式，适配多开发语言，生成的图片以Markdown格式链接返回。

## 基础接口信息
| 项目         | 内容                                                                 |
|--------------|----------------------------------------------------------------------|
| 接口功能     | 以chat对话格式实现AI文生图                                           |
| 请求方式     | POST                                                                 |
| 接口地址     | `https://api.apicore.ai/v1/chat/completions`                          |
| 数据格式     | 请求/响应均为`application/json`                                      |
| 模型兼容     | gemini-3-pro-image-preview（推荐）、gemini-2.5-flash-image、gemini-2.5-flash-image-hd |

## 请求参数规范
请求参数分为**请求头（Header）**和**请求体（Body）**两部分，Header参数均为可选，Body参数均为必填。

### 1. 请求头（Header）参数
| 参数名         | 类型   | 是否可选 | 说明 & 示例                          |
|----------------|--------|----------|-------------------------------------|
| Content-Type   | string | 是       | 数据格式，固定填`application/json`  |
| Authorization  | string | 是       | 鉴权参数，格式为`Bearer + 空格 + Token`，示例：`Bearer sk-xxxx` |

### 2. 请求体（Body）参数
| 参数名    | 类型          | 是否必填 | 说明                                                                 |
|-----------|---------------|----------|----------------------------------------------------------------------|
| stream    | boolean       | 是       | 控制是否流式返回结果，示例：`false`（非流式）、`true`（流式）|
| model     | string        | 是       | 指定调用的图像生成模型，示例：`gemini-3-pro-image-preview`           |
| messages  | array[object] | 是       | 对话消息体，数组内每个对象包含`role`（角色）和`content`（提示词内容）两个子字段 |

#### messages子对象参数说明
| 子字段   | 类型   | 说明                     | 示例          |
|----------|--------|--------------------------|---------------|
| role     | string | 消息角色，常用`user`     | `user`        |
| content  | string | 文生图提示词，描述绘图需求 | `draw a cow`  |

## 调用示例
### 1. JSON请求体示例
```json
{
    "stream": false,
    "model": "gemini-3-pro-image-preview",
    "messages": [
        {
            "content": "draw a cow，",
            "role": "user"
        }
    ]
}
```

### 2. cURL命令行示例
```bash
curl --location --request POST 'https://api.apicore.ai/v1/chat/completions' \
--header 'Authorization: Bearer <token>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "stream": false,
    "model": "gemini-3-pro-image-preview",
    "messages": [
        {
            "content": "draw a cow，",
            "role": "user"
        }
    ]
}'
```
> 注：将`<token>`替换为实际的平台鉴权Token。

### 3. 开发语言支持
平台提供全主流开发语言的请求示例代码，直接复用即可快速对接：
Shell、JavaScript、Java、Swift、Go、PHP、Python、HTTP、C、C#、Objective-C、Ruby、OCaml、Dart、R、Httpie、wget、PowerShell

## 响应规范
### 1. 基础响应信息
- 成功状态码：`200 OK`
- 响应数据格式：`application/json`

### 2. 成功响应示例
```json
{
    "id": "chatcmpl-89DmnnBYZKsaltHC80ofG0OoLlMB6",
    "object": "chat.completion",
    "created": 1756692926,
    "model": "gemini-2.5-flash-image",
    "choices": [
        {
            "index": 0,
            "message": {
                "role": "assistant",
                "content": "Here you go: \n![image](https://google.datas.systems/fileSystem/response_images/287/2025/09/01/1756692926176585513_1148.png)"
            },
            "finish_reason": "stop"
        }
    ],
    "usage": {
        "prompt_tokens": 11,
        "completion_tokens": 40,
        "total_tokens": 51,
        "prompt_tokens_details": {
            "text_tokens": 4
        },
        "completion_tokens_details": {
            "content_tokens": 40
        }
    }
}
```

### 3. 响应字段详细说明
| 字段名       | 类型          | 说明                                                                 |
|--------------|---------------|----------------------------------------------------------------------|
| id           | string        | 接口请求的唯一标识                                                   |
| object       | string        | 返回类型，固定为`chat.completion`                                    |
| created      | number        | 请求创建的时间戳（秒级）|
| model        | string        | 实际调用的图像生成模型（可能与请求模型略有差异）|
| choices      | array[object] | 核心返回结果数组，仅含1个结果对象                                    |
| usage        | object        | 令牌（Token）使用详情，用于成本统计                                   |

#### choices子对象字段说明
| 子字段         | 类型   | 说明                                                                 |
|----------------|--------|----------------------------------------------------------------------|
| index          | number | 结果索引，固定为0                                                    |
| message        | object | 助手返回的消息体，含`role`（`assistant`）和`content`（带图片链接的内容） |
| finish_reason  | string | 结果结束原因，固定为`stop`                                           |

#### usage子对象字段说明
| 子字段                  | 类型   | 说明                     |
|-------------------------|--------|--------------------------|
| prompt_tokens           | number | 提示词消耗的令牌数       |
| completion_tokens       | number | 生成内容消耗的令牌数     |
| total_tokens            | number | 总消耗令牌数             |
| prompt_tokens_details   | object | 提示词令牌消耗明细       |
| completion_tokens_details | object | 生成内容令牌消耗明细   |

## 接口核心特点
1. **调用习惯适配**：采用类OpenAI的对话式接口，无需适配全新调用逻辑，降低开发对接成本；
2. **模型兼容性高**：Gemini 2.5系列图像模型仅替换`model`参数值即可调用，无需修改其他配置；
3. **结果易渲染**：生成的图片以Markdown`![image](url)`格式返回，可直接在支持Markdown的平台（如文档、聊天工具）渲染展示；
4. **成本可把控**：返回详细的令牌使用明细，精准统计调用成本；
5. **多语言支持**：提供全主流开发语言的示例代码，适配不同技术栈开发者。